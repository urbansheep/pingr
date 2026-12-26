# pingr — specification

Status: implemented as `~/.local/bin/pingr` (single Python file, stdlib only, macOS).
This document records the decisions taken during design and the internals that follow
from them, so future changes can be judged against the original intent.

## Problem

`pingr` used to be a one-line zsh function that resolved the router once and then ran
`ping` forever, flooding the terminal. After a network switch it kept pinging a stale
address until restarted by hand. `mtr` was the desired look (coloured per-sample history)
but needs root on macOS and crashes when the network changes.

## Goals

1. One screen of history instead of a scrolling log: seconds, minutes and hours at once.
2. Re-read network parameters continuously so a changed gateway is picked up without a manual
   restart, without flapping.
3. Never misreport a network change or a laptop sleep as packet loss.
4. Say which half of the path broke: LAN, uplink, or HTTP.
5. No root, no dependencies beyond the Python standard library.

## Non-goals

- Per-hop tracing (the only thing mtr actually provided). No traceroute, no TUI of hops.
- Remediation: no DHCP renew, no radio toggling, no Tailscale re-up. Read-only monitoring.
- Configuration files or a plugin system. Targets, bins and intervals are constants.
- Background/daemon operation. Foreground only; history is persisted, events are logged.

## Decisions

| # | Question | Decision |
|---|----------|----------|
| 1 | Deliverable | Standalone script, not an inline shell function, not an mtr wrapper |
| 2 | Language | Python 3 + stdlib `curses`; Go/Rust rejected because ICMP needs a subprocess either way and curses is free |
| 3 | Sampling | `/sbin/ping -n -i 1 -W 900` per ICMP target with `stderr=STDOUT` (macOS blocks unprivileged ICMP sockets from scripts; `-n` avoids stalling on reverse DNS) |
| 4 | Self-heal | Re-resolve in a dedicated thread; report `no route`/`no gateway` with a since-time; no privileged remediation |
| 5 | Targets | Router + two public ICMP anchors + two `generate_204` HTTP endpoints + one resolver lookup, all timed as rows |
| 6 | HTTP semantics | 30 s TTFB probes are a liveness/latency signal, not throughput; real throughput is a manual `t` keypress (10 MB from `speed.cloudflare.com/__down`, HTTP 200 checked, footer progress bar while it runs, `#`/`-` under `--ascii`) |
| 7 | Layout | mtr-style rows per target, one active zoom, other zooms compressed to two bottom rows for the worst target; footer legend repeats the glyphs in their graph colours; status notes sit one line above the legend (auto-expiring after 60 s, dismissible with `Esc`), hotkeys bold cyan against dim labels |
| 8 | Colour | Fixed bins per target class, calibrated on real medians, plus a Δ-vs-hour-median column |
| 9 | Persistence | Incremental per-minute aggregates in memory, flushed atomically to disk every 60 s (24 h retention), per-second history in memory (1 h) |
| 10 | Install | `~/.local/bin/pingr`, old function deleted from both zsh files, copy in `~/scripts/pingr-legacy.zsh` |
| 11 | Down rule | 3 consecutive losses on a target; one loss is noise. Both anchors lost + HTTP alive = `ICMP filtered`, not `uplink down`. Anchor-down transition wakes `http_probe` immediately (with one quick confirmation retry) |
| 12 | Discontinuities | Gateway change → `│` marker; sample gap > 5 s → `~`, excluded from loss counting; `recent()` stops at markers so pre/post-discontinuity losses never combine |
| 13 | CLI | `-q`, `-1`, `--ascii`, `--no-http`; non-TTY stdout implies `-q` |
| 14 | Keys | `1/2/3`, `t`, `s`, `p`, `r` (also wakes immediate re-resolve), `?`, `Esc` (dismiss note), `q` |
| 15 | VPN context | Header shows interface, LAN IP, router, default-route device and the Tailscale exit-node name refreshed from `ts_probe`'s single `tailscale status --json` call |
| 16 | ts path | `tailscale ping` on demand (`s`, overlap-guarded), not periodic — it takes seconds and would fight the 1 s cadence |
| 17 | ts hosts | While Tailscale is up, online peers are ICMP-pinged in parallel once per 10 s (`ping -n -c 1`) and drawn as `ts` rows under the main targets (keyed by short `DNSName`, falling back to `HostName`); 20 min of history, informational only, never part of the mode |

## Architecture

Six kinds of threads plus the renderer, all sharing one `State` guarded by a `Lock` (all reads/writes go through `State` methods; `log()` has its own `_LOG_LOCK`).

- **clock** (1 Hz): detects sleep gaps (isolated from blocking subprocess I/O so slow lookups never trigger false `~` gaps), recomputes the mode, triggers a rising-edge wakeup on `http_probe` when both anchors drop, refreshes per-target hour medians every 15 s outside the lock, and persists minute aggregates every 60 s.
- **resolver**: dedicated thread re-resolving network parameters every 5 s (or immediately when `r` sets `resolve_wake`) with a two-read confirmation. Uses `scutil --nwi` when the default route points at a tunnel (≤ 3 subprocesses behind VPN), falling back to hardware ports only if needed.
- **pinger ×3**: one per ICMP target. Holds a `/sbin/ping -n` subprocess with `stderr=STDOUT`, parses RTT and ICMP errors (`timeout`, `No route`, `sendto`, `Unreachable`, `Time to live exceeded`, `Communication prohibited`, `Host is down`), reaps exited children and backs off 0.5 s on EOF. Restarts when `State.gen` changes (network change, manual `r`, gap) or when the target disappears. Every live subprocess is registered in `State.procs`, and `SIGTERM`/`SIGHUP` trigger clean exit so no orphaned `ping` remains.
- **renderer**: `curses` loop blocking on `scr.timeout(1000)` (200 ms while a throughput test runs) so keypresses are instant while idle redraws stay at 1 Hz. Draws strictly from an atomic snapshot taken under `State.lock`, handles `KEY_RESIZE`/`curses.error` safely, reserves legend/note/help lines before drawing rows, and shows a "terminal too small" notice below 40×10.
- **http_probe**: sequentially fetches both 204 endpoints every 30 s via shared `probe_http()` (monotonic RTT, `conn.close()` in `finally`), records TTFB or `None`, maintains consecutive-failure counters, checks pause at loop top (~0.5 s resume), and wakes immediately on the rising edge of both anchors going down (running one quick confirmation retry if all endpoints fail once).
- **dns_probe**: one timed resolver lookup every 30 s via shared `probe_dns()` (monotonic RTT), recorded like the other rows; informational only, never changes the mode. Note: on macOS, `socket.getaddrinfo()` goes through `mDNSResponder`, so repeat lookups often reflect local DNS cache hits rather than upstream resolver RTT.
- **ts_probe**: every 10 s discovers the CLI via `ts_bin()` (`PATH` or app bundle; backs off 60 s when absent), runs `tailscale status --json` once to update both `ts_exit` and online peers (keyed by short `DNSName`, falling back to `HostName`, deduplicated on collision), drops offline peers, and ICMP-pings online peers' tailnet IPv4 in parallel via shared `probe_icmp()` (`-n -c 1`). Unknown peers never flip the mode; the list is capped at `TS_MAX`.

### Data model

```
series[name] : deque[(ts, rtt | None | "gw" | "gap")]
    lan/wan1/wan2  maxlen 3600   (1 h at 1 Hz)
    dns/gstatic/cloudflare  maxlen 120  (1 h at 30 s)
minutes[name] : {minute_epoch: [sum, count, losses]}   persisted, 24 h retention
ts[name] : deque[(ts, rtt | None)]   online Tailscale peers, maxlen 120 (20 min at 10 s)
http_fail[name] : consecutive failed 204 probes
dev / gw / route_dev / ip / ts_exit / mode / since / detail / gen / paused / note
```

`"gw"` and `"gap"` are markers stored in the same series so they land in the right column
of every zoom; they are filtered out before any loss or latency computation.

### Zoom rendering

`bucketize(points, now, window, cols)` maps the last `window` seconds onto `cols` columns and
returns `(value, peak)` per bucket:

- markers win over data (so a `│` is never hidden by a sample in the same bucket);
- any lost sample marks the bucket lost → bold red `x`;
- otherwise the colour class comes from the bucket **median**, which keeps a single outlier
  from painting the whole band; if the bucket peak exceeds the red bin, the dot is forced red.

Zoom windows: 600 s (10 m), 3600 s (1 h), 86400 s (24 h). The 24 h band is built from
`minutes` (emitting `None` whenever a minute's loss count `v[2] > 0`, so partial losses
still show as red `x`); the other two come from `series`. Column count follows the terminal
width, so a 5 s bucket at 120 columns and 1 s buckets are only possible when 600 columns fit.

### State machine

```
no route      route -n get default yields no interface
no gateway    route exists, but no active port reports a DHCP router
LAN down      router lost 3 consecutive samples
ICMP filtered both anchors lost 3 samples but a 204 endpoint still answers
uplink down   both anchors lost 3 samples and HTTP is failing too (or --no-http)
HTTP blocked  both 204 endpoints failed twice in a row
ok            otherwise
```

Checked in that order each second; a change updates `since`, `detail`
(`route=<dev> gw=<dev>/<ip>`) and appends a log line.

### Network change detection

`resolve()` returns `(gateway device, router, default-route device, ip)`. The gateway device
is the default-route interface when it is not a tunnel and has a router option (normal
Wi-Fi/Ethernet); otherwise `scutil --nwi` supplies active non-tunnel IPv4 interfaces in order
(falling back to `networksetup -listallhardwareports` only if needed) — keeping steady-state
resolution at ≤ 3 subprocesses while a Tailscale tunnel owns the default route.

A candidate change counts only after `CONFIRM = 2` identical reads 5 s apart. On adoption:
update `dev`, `gw`, `route_dev`, `ip`, and `detail` immediately (even while `mode == ok`),
write a `│` marker into every ICMP series, bump `gen` so pingers restart with the new target,
and log `network change <old> -> <new> via <dev>`.

### Sleep handling

The clock measures the interval between its own ticks; above 5 s it writes `~` into the ICMP
series, bumps `gen` (stale subprocesses are killed and restarted) and logs the gap. Gaps are
excluded from loss counts and from the 3-loss down rule, so a resumed laptop does not
announce an outage.

### Persistence

Minute buckets `[sum, ok_count, loss_count]` are updated incrementally in O(1) as samples
arrive (keeping exact float sums in memory, ignoring `"gap"` and `"gw"`), so ring eviction
past `maxlen` never shrinks a completed minute. Every 60 s, and on exit, entries older than
24 h are pruned and the rounded snapshot is written atomically (`.tmp` + `os.replace`) to
`history.json` only if the payload changed (`State.last_payload` updates only after replace
succeeds). `load_history()` validates keys and bucket shapes on startup. The renderer's 24 h
band reads from `minutes`, so history survives restarts; per-second detail does not.

## Verification

- `pingr --selftest`: bucketing (2-tuples, markers, loss, median, peak, zero guards),
  severity bins, mode transitions, `recent()` discontinuity stopping, `select_worst()` at 0%
  and >0% loss, `parse_ping_line()` RTT/ICMP errors/`SKIP`, `online_peers()` short `DNSName`
  keying/dedup/filtering, `parse_nwi_ipv4()`, `State.update_network()` updating `detail`
  while `mode == ok`, incremental minute persistence/roll-off/duplicate-skip/validation,
  24 h loss rendering, note TTL expiry, and `t`/`s` overlap guards.
- `pingr -1`: six live probes run concurrently via shared helpers (exits 0 if all pass, 1 if any fails).
- pty sessions at `40x10` and `120x30` driving `1/2/3`, `p`, `r`, `?`, `q`; no tracebacks, clean exit.
- `SIGTERM` test confirming zero orphaned `/sbin/ping` processes.
- Real measurements: 204 TTFB 280–540 ms through the Tailscale exit node, 10 MB throughput
  14–19.7 Mbps, `tailscale ping` reporting a direct path.
- `zsh -l -i -c 'command -v pingr'` resolves to `~/.local/bin/pingr` with the function removed.

## Risks / open edges

- Colour bins are calibrated to one network (Wi-Fi through a Tailscale exit node). Wired or a
  nearer exit node needs lower `BINS` values.
- `p` stops sampling; an in-flight probe finishes its current request before pausing.
- On macOS, `dns` uses `socket.getaddrinfo()` via `mDNSResponder`, which caches answers, so
  the row reflects local resolution time more than uncached upstream DNS latency.
- The Tailscale exit node is resolved by exact-matching `ExitNodeStatus.ID` against peer IDs; a
  Tailscale change to that JSON shape degrades to "no ts exit", not to an error.
- Terminal narrower than ~60 columns truncates the stats column; below width 47 only stats
  are drawn without the sparkline.
