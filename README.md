<div align="center">

<img src="assets/ferrite.svg" width="180" alt="Ferrite — a magnetically attractive status bar">

# 🧲 Ferrite

**A magnetically attractive, low-CPU, configurable status bar for [sway](https://swaywm.org/) — written in Rust.**

[![Rust](https://img.shields.io/badge/Rust-1.88-000000?style=for-the-badge&logo=rust&logoColor=white)](https://www.rust-lang.org/)
[![sway](https://img.shields.io/badge/sway-1.12-00A8E8?style=for-the-badge)](https://swaywm.org/)
[![i3bar](https://img.shields.io/badge/protocol-i3bar-4B8BBE?style=for-the-badge&logo=i3&logoColor=white)](https://i3wm.org/docs/i3bar-protocol.html)
[![Wayland](https://img.shields.io/badge/platform-Wayland-FFBC00?style=for-the-badge&logo=wayland&logoColor=black)](https://wayland.freedesktop.org/)
[![License](https://img.shields.io/github/license/4q4r/Ferrite?style=for-the-badge)](https://github.com/4q4r/Ferrite/blob/main/LICENSE)
[![Tests](https://img.shields.io/badge/tests-14%20passed-brightgreen?style=for-the-badge)](#-testing)

[Features](#-features) · [Installation](#-installation) · [Usage](#-usage) · [Architecture](#-architecture) · [Configuration](#-configuration) · [Testing](#-testing)

</div>

---

## 📑 Table of Contents

- [Features](#-features)
- [The Bar](#-the-bar)
- [Performance](#-performance)
- [Installation](#-installation)
- [Usage](#-usage)
- [Configuration](#-configuration)
- [Click Events](#-click-events)
- [Architecture](#-architecture)
- [Project Structure](#-project-structure)
- [Testing](#-testing)
- [Security](#-security)
- [Possible extensions](#-possible-extensions)
- [License](#-license)

---

## ✨ Features

Ferrite is a reimagining of a typical `swaybar` bash script — **the same information on the bar**, but with the fork/exec storm and the `sleep 1`-inside-`awk` stalls removed. The binary is meant to be placed in your sway config **without a `timeout` wrapper** and still idle the CPU between ticks.

The name: _ferrite_ is a magnetically attracted material — and this bar is _magnetically attractive_.

|                                  |                                                                                                                                                                                |
| -------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| 🪶 **Near-zero CPU**             | ~0.35 s of core-time over a 30 s window — **1.2 %** of one core, almost entirely two throttled fork-helpers (`pamixer`, `iw`); the 13 sysfs/D-Bus/IPC modules sum to ≈ 0.04 s. |
| 🧠 **Event-driven, not polled**  | Bluetooth via `org.bluez` D-Bus; now-playing via MPRIS2 D-Bus. **0 CPU between changes.** (`lang` is the one exception — see below.)                                           |
| 🎨 **i3bar protocol done right** | Colors, click events, and Pango markup — the bash bar had none.                                                                                                                |
| 🌈 **Pywal colors**              | `[colors]` palette with a `source = "pywal"` mode that fills unset slots from `~/.cache/wal/colors.json`; explicit TOML always wins.                                           |
| 🧩 **Fully customizable layout** | One template string: `{module}` placeholders + arbitrary literal separators — as many different separators per line as you want.                                               |
| 🔣 **Pluggable icon packs**      | Built-in `nerd` / `emoji` / `unicode` / `none`, plus custom TOML packs and per-key overrides.                                                                                  |
| 🖱️ **Clickable, config-driven**  | Every module is clickable by its layout name; `[click_actions.<name>]` maps button numbers → shell commands (pipes/`$vars` ok).                                                |
| 🦀 **Rust-tight**                | `clippy::pedantic` + `nursery` with `-D warnings`; no `unwrap` on I/O paths; graceful on partial hardware.                                                                     |
| 📦 **Tiny**                      | Stripped release binary ≈ **1.8 MiB**; resident memory ≈ **4 MiB**.                                                                                                            |

## 📊 The Bar

A live `--plain` sample (Nerd Font glyphs render as icons in a real terminal):

```text
RU |  󰈛 3%  󰏅 6.4G  󰸹 50°C  󰂢 79% 2h15 |  󰤨 TP-Link_E5DA  98%  192.168.0.108  󰌄 On  󰲓 On  󰕃 0%  󰃠 100% |  󰏔 12  󰝚 Daft Punk - Aerodynamic  11:51 | 26 июня
```

Grouped by the layout template — `lang | cpu mem temp bat | net vpn bt vol bri | packages mpris date` — with `|` between groups and a space within. Blocks whose backing tool is absent (no VPN, no player, no pending updates) hide themselves.

## ⚡ Performance

- **One writer thread** renders a snapshot of shared state to stdout every `render_interval_ms` (default 250 ms) and sleeps the rest of the tick.
- **Event-driven modules** block until the thing they watch actually changes:
  - `bt` (Bluetooth) subscribes to `org.bluez` `PropertiesChanged` on the system D-Bus — 0 forks, 0 CPU between connect/disconnect events.
  - `mpris` (now-playing) subscribes to MPRIS2 `PropertiesChanged` + `NameOwnerChanged` on the session D-Bus — 0 forks, 0 CPU between track/playback changes.
- **Zero-fork sysfs/proc readers** for `cpu`, `mem`, `temp`, `bat` (incl. time-remaining), `bri`, `disk`, `load`, `vpn`, and the network rx/tx rate — a handful of micro-reads per tick, no subprocesses.
- **Multi-interface `net`** — enumerates every connected physical NIC (PCI/USB), not just the default-route one, so Wi-Fi and LAN show at once. `modules.net.interfaces` selects which kinds appear: `["wifi"]`, `["lan"]`, or `["wifi","lan"]` (default). Virtual links (`lo`, bridges, `veth`, `docker*`, tun/tap VPNs) are filtered out via `/sys/class/net/<dev>/device`; a NIC shows only when `operstate=up` or `carrier=1`.
- The only forks are throttled, timeout-guarded helpers (`iw`, `ip`, `pamixer`, `checkupdates`) fired at most once per multi-second interval (packages defaults to 30 min), each killed hard if it hangs.
- When sway hides the bar it sends `SIGSTOP`; the kernel freezes the process and CPU goes literally to zero. No external `timeout` is needed — the stream is continuous, sway never waits for a one-shot reply.

### 📐 Measured footprint

Direct `ferrite --plain --config <cfg>` starts (no sway, no swaybar) measured over a 30 s wall-clock window each. **core-time counts self _and_ forked helpers** (`utime+stime+cutime+cstime`) — `pamixer`/`iw`/`ip` are real work the bar triggers, so their CPU is included. core-time / RAM are hardware-independent; "% of machine" scales with your core count.

Configs measured:

- **`user-live`** — `~/.config/ferrite/config.toml` (the real bar the author runs: `lang cpu mem temp bat net bt vol bri date`).
- **`full-default`** — `assets/default-config.toml` (every module enabled at once: all 15).
- **`solo-<m>`** (×15) — the default config with `layout` reduced to a single module, to isolate each module's cost.
- **`pair-<a>-<b>`** (×105) — every two-module combination, to test that per-module costs are additive.

Test environment:

```text
OS          : Arch Linux, kernel 7.0.13-zen1-1-zen (x86_64)
Compositor  : sway 1.12 (Wayland)
CPU         : AMD Ryzen 5 PRO 4650U  — 6 cores / 12 threads, base 2.1 GHz
RAM         : 16 GiB
```

Headline (30 s each):

```text
user-live     : 0.350 s core-time  →  1.17 % of one core  /  0.10 % of machine (of 12)
full-default  : 0.360 s core-time  →  1.20 % of one core  /  0.10 % of machine (of 12)
VmRSS         : 4 264 kB (user-live) / 4 636 kB (full-default), stable over 30 s
Pss           : 1 539 kB (user-live) / 2 715 kB (full-default)   (shared pages divided out)
Threads       : 13 (user-live) / 20 (full-default)
Binary        : 1 797 320 bytes (≈ 1.71 MiB), ELF x86-64 PIE, stripped
```

Per-module solo cost (30 s, sorted by core-time; `0.000` = below the 10 ms `/proc` tick resolution — a 60 s re-run of the 13 non-forking modules together measured 0.080 s, i.e. ≈ 0.04 s / 30 s, and `lang` alone 0.010 s / 60 s):

| Module     | core-time / 30 s | % of one core | VmRSS kB | threads | Cost driver                                     |
| ---------- | ---------------: | ------------: | -------: | ------: | ----------------------------------------------- |
| `vol`      |          0.250 s |        0.83 % |    3 568 |       2 | forks `pamixer` every `interval_ms`             |
| `net`      |          0.110 s |        0.37 % |    3 672 |       2 | forks `iw`/`ip` every `interval_ms`             |
| `cpu`      |          0.010 s |        0.03 % |    3 596 |       2 | `/proc/stat` Δ, no fork                         |
| `bat`      |          0.010 s |        0.03 % |    3 544 |       2 | sysfs, no fork                                  |
| `lang`     |          0.000 s |        0.00 % |    3 428 |       2 | sway IPC `get_inputs` poll, no fork             |
| `mpris`    |          0.000 s |        0.00 % |    4 096 |       7 | MPRIS2 D-Bus (session), no fork                 |
| `bt`       |          0.000 s |        0.00 % |    3 860 |       4 | bluez D-Bus (system), no fork                   |
| `bri`      |          0.000 s |        0.00 % |    3 480 |       2 | sysfs, no fork                                  |
| `mem`      |          0.000 s |        0.00 % |    3 572 |       2 | `/proc/meminfo`, no fork                        |
| `temp`     |          0.000 s |        0.00 % |    3 456 |       2 | sysfs, no fork                                  |
| `disk`     |          0.000 s |        0.00 % |    3 584 |       2 | `statvfs`, no fork                              |
| `load`     |          0.000 s |        0.00 % |    3 556 |       2 | `/proc/loadavg`, no fork                        |
| `date`     |          0.000 s |        0.00 % |    3 564 |       2 | `time` crate, no fork                           |
| `packages` |          0.000 s |        0.00 % |    3 344 |       2 | forks `checkupdates` every 30 min (0 in window) |
| `vpn`      |          0.000 s |        0.00 % |    3 472 |       2 | sysfs operstate, no fork                        |

**Where the CPU actually goes:** `vol` (0.250 s) + `net` (0.110 s) = **0.360 s**, which is the entire `full-default` figure. The other 13 modules — including the `lang` IPC poller — sum to ≈ 0.04 s / 30 s, i.e. noise. So the bar's CPU is almost entirely the two throttled fork-helpers, **and both are tunable**: raise `[modules.volume].interval_ms` and `[modules.net].interval_ms` to fork less often and the core-time drops proportionally. `lang`'s once-per-second `get_inputs` round-trip costs ≈ 0.17 ms / s — negligible.

**Additivity (the 105 pair runs):** `|measured − (soloA + soloB)|` averaged 0.007 s, max 0.050 s (one fork-timing jitter spike). Modules run on independent threads and CPU core-time is additive across threads, so any combination's CPU ≈ the sum of its solo rows — you can read any subset's cost off the table above. RAM is _not_ additive (shared pages, one binary): the full 15-module bar is 4.6 MiB, not 53 MiB.

Reproduce (core-time = self + reaped children; field 14–17 of `/proc/<pid>/stat`):

```sh
PID=$(pgrep -f '/home/.*ferrite' | head -1)
a=$(awk '{print $14+$15+$16+$17}' /proc/$PID/stat); sleep 30; b=$(awk '{print $14+$15+$16+$17}' /proc/$PID/stat)
echo "core-time: $(awk -v d=$((b-a)) -v c=$(getconf CLK_TCK) 'BEGIN{printf "%.3f", d/c}') s"
grep -E '^(VmRSS|VmHWM|VmPeak):' /proc/$PID/status
```

## 🚀 Installation

**Prerequisites:** Rust 1.88+ (the MSRV in `Cargo.toml`; edition 2024) and a Linux/Wayland session running sway.

```sh
git clone https://github.com/4q4r/Ferrite.git
cd Ferrite
cargo install --path .          # from a clone
# or copy the release binary directly:
cargo build --release
cp target/release/ferrite ~/.cargo/bin/
```

### 🧷 Wire it into sway

In `~/.config/sway/config`:

```text
bar {
    status_command = "ferrite"     # no `timeout` — see "Performance" above
    # ...your colors, position, fonts, etc.
}
```

Then `swaymsg reload`. Ferrite writes `~/.config/ferrite/config.toml` on first run (if absent) and continues with the defaults.

## 🔧 Usage

```text
ferrite [--plain] [--config <path>] [--print-config]
```

| Flag              | Effect                                                                                                                                     |
| ----------------- | ------------------------------------------------------------------------------------------------------------------------------------------ |
| `--plain`         | Text output (like the old bash bar), no JSON/colors. Handy for debugging in a terminal.                                                    |
| `--config <path>` | Load config from `<path>` instead of `~/.config/ferrite/config.toml`.                                                                      |
| `--print-config`  | Dump the built-in default config to stdout and exit (`ferrite --print-config > ~/.config/ferrite/config.toml` to seed a hand-edited file). |

## 🧰 Configuration

Config lives at `~/.config/ferrite/config.toml` (or `$XDG_CONFIG_HOME/ferrite/config.toml`). Run `ferrite --print-config` to see every option with comments — it dumps exactly the file below, which is the complete, valid default.

<details>
<summary><strong>📖 Full default config</strong> (<code>--print-config</code> output)</summary>

```toml
# Ferrite — default configuration.
# Place at ~/.config/ferrite/config.toml (auto-generated on first run if absent).
# Icon packs live in ~/.config/ferrite/packs/<name>.toml and are selected via
# [icons].pack. Run `ferrite --print-config` to dump this file to stdout.

[bar]
render_interval_ms = 250   # how often the bar re-renders (ms). 250 = smooth clock.
protocol = "i3bar"          # "i3bar" (colors/clicks/pango) | "plain" (text like the old bash)
markup = "pango"            # "none" | "pango"  (sway supports pango markup)
# Layout template: {module} placeholders interleaved with arbitrary literal text.
# The literal text between placeholders IS the separator — so you can put as
# many *different* separators in one line as you like. Defaults: " " (space)
# within a group, " | " (pipe) between groups. Remove a {name} to hide its block.
layout = "{lang} | {cpu} {mem} {temp} {bat} | {net} {vpn} {bt} {vol} {bri} | {packages} {mpris} {date}"
default_color = "#cdd6f4"   # Catppuccin Mocha "text"; applied to every block w/o its own color
separator_block_width = 0   # extra px gap after each block; 0 = the layout's separators carry all spacing (bash look)
click_events = true         # emit click_events:true so sway forwards stdin clicks

[icons]
pack = "nerd"               # nerd | emoji | unicode | none | <custom pack from packs/>
# Override individual glyphs on top of the selected pack:
[icons.overrides]
# cpu = "CPU "

# Color palette. `source = "static"` uses the literals below; `source = "pywal"`
# fills any *unset* color from ~/.cache/wal/colors.json (special.foreground →
# default, color1 → urgent, color3 → warn, color2 → good, color5 → mute). An
# explicit key here always wins over pywal. Resolved once at startup.
[colors]
source = "static"           # "static" | "pywal"
default = "#cdd6f4"         # base text color (overrides [bar].default_color when set)
urgent  = "#f38ba8"         # critical battery / temperature
warn    = "#f9e2af"         # weak wifi / low battery
good    = "#a6e3a1"         # reserved
mute    = "#fab387"         # muted volume

# Click actions: key = module name (as written in [bar].layout); value = a table
# of "button number" → shell command. Buttons: 1=left 2=middle 3=right 4=wheel-up
# 5=wheel-down. "*" matches any button not listed. Commands run via `sh -c`, so
# pipes, $vars and quotes work. Fire-and-forget (reaped, no zombies). Cost: zero
# unless you actually click.
[click_actions]
vol = { 1 = "pamixer -t", 4 = "pamixer -i 5", 5 = "pamixer -d 5" }
bri = { 4 = "brightnessctl set 5%+", 5 = "brightnessctl set 5%-" }
date = { 1 = "swaymsg exec 'rofi -show calendar'" }
net  = { 1 = "swaymsg exec rofi-network-manager" }
bt   = { 1 = "swaymsg exec rofi-bluetooth" }
cpu  = { 1 = "swaymsg exec '$term -e btop'" }
mem  = { 1 = "swaymsg exec '$term -e btop'" }
lang = { 1 = "swaymsg input '*' xkb_switch_pattern next" }
packages = { 1 = "swaymsg exec '$term -e paru -Syu'" }
vpn  = { 1 = "swaymsg exec '$term -e zerotier-cli info'" }
mpris = { 1 = "playerctl play-pause", 3 = "playerctl next", 2 = "playerctl previous" }

# Per-module tuning. Which modules run is decided by the {name} placeholders in
# [bar].layout above — a module not referenced there is neither spawned nor shown.
[modules]

[modules.lang]
shorten = 2                 # take first N chars of the layout name, uppercased
fallback = "KB"             # shown when sway has no layout info
interval_ms = 1000          # sway emits NO event on xkb layout change, so the
                            # block re-queries get_inputs this often. Raise to
                            # cut IPC traffic (clamped ≥250 ms).

[modules.net]
interval_ms = 3000          # how often to refresh wifi SSID/signal (iw fork)
signal = "percent"          # "percent" | "dbm"
interfaces = ["wifi", "lan"] # which links to show: ["wifi"], ["lan"], or both (every connected physical NIC)
show_ip = true              # append IPv4
show_rate = true            # append rx/tx throughput from /proc/net/dev
rate_threshold_kb = 1       # below this, show "0B/s" instead of flickering decimals

[modules.bluetooth]
interval_ms = 5000          # only used by the bluetoothctl fallback backend
backend = "dbus"            # "dbus" (event-driven, 0 forks) | "bluetoothctl" (throttled poll)

[modules.volume]
interval_ms = 2000
timeout_ms = 800            # kill pamixer if it hangs

[modules.brightness]
interval_ms = 2000
device = "auto"             # "auto" (first /sys/class/backlight/*) or a backlight dir name

[modules.cpu]
interval_ms = 1000         # Δ-sampling window for /proc/stat
icon = ""

[modules.mem]
interval_ms = 2000
format = "used"             # "used" | "used_total"
icon = ""

[modules.temp]
interval_ms = 2000
zone = "auto"               # "auto" (first /sys/class/thermal/thermal_zone*) or an absolute path
icon = ""
critical = 75               # °C above which the block turns urgent/red

[modules.battery]
interval_ms = 5000
device = "auto"             # "auto" (first BAT*) or "BAT0"/"BAT1"/...
show_time = false           # append estimated time remaining (zero-fork sysfs)
time_format = "auto"        # "auto" (2h15 / 45m) | "h:m" (always H:MM)
warn = 30                   # % at which a discharging battery turns warn-yellow
crit = 15                   # % at which a discharging battery turns urgent/red

[modules.disk]
interval_ms = 10000
mounts = ["/", "/home"]     # statvfs each; missing mounts are skipped silently

[modules.load]
interval_ms = 2000          # /proc/loadavg (1-min average) + uptime

[modules.date]
interval_ms = 1000
# `time` crate format items (compile-time-checked where used). See:
# https://time-rs.github.io/book/api/format-description
format = "[hour]:[minute] | [day] [month repr:long]"
locale = "en"              # "en" (time crate default) | "ru" (Russian genitive months: "26 июня")

[modules.packages]
interval_ms = 1800000      # fork `command` at most this often (30 min default)
timeout_ms = 60000         # kill it if it hangs (a slow DB sync won't freeze the bar)
command = "checkupdates"   # any stdout-line-counting helper (pacman-contrib)
hide_when_zero = true      # hide the block when there are no pending updates

[modules.vpn]
interval_ms = 2000         # zero-fork: reads /sys/class/net/<dev>/operstate
patterns = ["zt*", "wg*", "tun*", "tap*"]  # interface name globs that count as VPN
show_when_off = false      # show an explicit "Off" block when no VPN is up

[modules.mpris]
max_len = 24               # truncate "artist - title" to N chars (0 = no limit, … appended)
format = "{artist} - {title}"  # {artist} / {title} placeholders; bare title if no artist
show_when_stopped = false  # show an idle icon when a player exists but is paused/stopped
```

</details>

### Layout template

`layout` is a single template string. `{name}` is replaced by that module's block; **any text between placeholders is a literal separator**. So `"{cpu} {mem}"` separates with a space, `"{cpu} · {mem}"` with a middot, `"{cpu}{mem}"` with nothing — as many different separators per line as you want. Remove a `{name}` to hide its block; reorder by moving placeholders around. The `date` format uses the [`time` crate's format description syntax](https://time-rs.github.io/book/api/format-description.html).

### Icon packs

`icons.pack` selects a built-in pack: `nerd` (Nerd Font glyphs, matching the original bash bar), `emoji`, `unicode` (plain ASCII/box-drawing), or `none` (no icons). A per-key override in `[icons.overrides]` wins over the pack.

Custom packs live at `~/.config/ferrite/packs/<name>.toml` (see `assets/packs/example.toml`):

```toml
[icons]
cpu = "CPU "
mem = "MEM "
wifi_excellent = "█"
# ...any of the logical keys
```

**Logical icon keys (stable across packs):** `cpu, mem, temp, bat_charging, bat_full, bat_high, bat_mid, bat_low, bat_empty, vol_mute, vol_low, vol_mid, vol_high, bri_low, bri_mid, bri_high, wifi_excellent, wifi_good, wifi_fair, wifi_weak, wifi_off, wired, bt_off, bt_on, bt_connected, lang, net_down, net_up, packages, vpn, music`.

## 👆 Click Events

With `click_events = true` (default for i3bar), sway forwards mouse clicks on stdin and Ferrite routes them **config-driven**: each block carries its layout name, and `[click_actions.<name>]` maps a button number to a shell command. Buttons: `1`=left, `2`=middle, `3`=right, `4`=wheel-up, `5`=wheel-down; `"*"` matches any button not otherwise listed. Commands run via `sh -c` (pipes, `$term`, quotes all work), fire-and-forget and reaped — **zero cost unless you click**.

| Module      | Default action                                                   |
| ----------- | ---------------------------------------------------------------- |
| `vol`       | left → toggle mute (`pamixer -t`); wheel → ±5 %                  |
| `bri`       | wheel → ±5 % (`brightnessctl`)                                   |
| `date`      | left → rofi calendar                                             |
| `net`       | left → rofi-network-manager                                      |
| `bt`        | left → rofi-bluetooth                                            |
| `cpu`/`mem` | left → btop in `$term`                                           |
| `lang`      | left → `xkb_switch_pattern next` (toggle layout)                 |
| `packages`  | left → `paru -Syu` in `$term`                                    |
| `vpn`       | left → `zerotier-cli info` in `$term`                            |
| `mpris`     | left → play-pause; middle → previous; right → next (`playerctl`) |

Add or change an action by editing `[click_actions]` — no code change needed.

> **`lang` is the one polled module.** Sway fires **no** Input event when the layout changes via xkb options (`grp:win_space_toggle`, `grp:alt_shift_toggle`, …) or `xkb_switch_pattern next`, so the block re-queries `get_inputs` on `modules.lang.interval_ms` (default 1 s, clamped ≥250 ms). That is one IPC round-trip per tick — the price of freshness when no event source exists; raise `interval_ms` to cut traffic. The default click action uses `xkb_switch_pattern next`, which is a **no-op when no `grp:*` toggle pattern is configured**; for a robust us↔ru flip that needs no pattern, swap in a `sh -c` snippet that reads the current layout and toggles **by index** (`xkb_switch_layout 0`/`1`) — that is what the author runs in their live config.

## 🧭 Architecture

```mermaid
flowchart LR
    Sway["sway / swaybar"] -->|"status_command = ferrite"| Main["main: parse args<br/>load or seed config"]

    subgraph Ferrite["ferrite process"]
        Main --> Config["config::load_or_init<br/>~/.config/ferrite/config.toml"]
        Main --> Colors["colors::resolve<br/>static or pywal"]
        Main --> Icons["icons::build<br/>pack + overrides"]
        Config --> Layout["layout::parse<br/>{module} + literal separators"]
        Layout --> Spawn["modules::spawn<br/>one thread per referenced module"]
        Spawn --> State[("BarState<br/>Arc&lt;Mutex&lt;HashMap&gt;&gt;")]
        State --> Render["render loop<br/>every render_interval_ms"]
        Render -->|"stdout: i3bar JSON ticks<br/>or --plain text"| Sway
        Sway -->|"click_events on stdin"| Click["click loop"]
        Click -->|"sh -c, fire-and-forget"| Action["[click_actions] command"]
    end

    subgraph Sources["Module data sources"]
        DBus["bluez / MPRIS2 D-Bus<br/>event-driven"]
        Sysfs["/proc + /sys<br/>zero-fork reads"]
        Forks["pamixer / iw / ip /<br/>checkupdates, timeout-guarded"]
        IPC["sway IPC get_inputs<br/>polled once per second"]
    end

    DBus --> Spawn
    Sysfs --> Spawn
    Forks --> Spawn
    IPC --> Spawn
```

The process is deliberately small:

1. **Startup.** `main` parses the CLI, loads `config.toml` (seeding it from the embedded default on first run), resolves the palette once, builds the icon set, parses the layout template, and spawns exactly the modules referenced by `{name}` placeholders. An unknown name is logged and skipped — it produces no block.
2. **Module threads.** Each module owns one thread and publishes its `Block` into `BarState`; a `None` result leaves the previous block in place (anti-flicker). Event-driven modules block on D-Bus signals, sysfs/proc modules re-read cheaply on their interval, and fork-based modules are throttled and hard-killed on timeout.
3. **Render loop.** The writer snapshots `BarState`, walks the parsed layout, inserts literal separators as their own zero-width blocks, applies bar-wide markup/color defaults, and writes one i3bar tick per `render_interval_ms` (clamped to ≥20 ms). A closed stdout means sway exited — the loop stops quietly.
4. **Click loop.** When `click_events = true`, a separate thread reads the i3bar "infinite array" click stream from stdin, strips the leading `[`/`,` framing, routes each click by block name and button number through `[click_actions]`, and runs the command via `sh -c` on a throwaway thread so a slow helper never blocks dispatch.

### 🩺 Graceful on partial hardware

Modules return an empty block (or simply don't render) when their backing file/device is absent — a desktop without a battery, a machine without Bluetooth, or an unplugged Wi-Fi adapter never panic and never flash a placeholder. Transient read failures leave the last good value in place (anti-flicker).

### Module list

| Module     | Source                                | Mode         |
| ---------- | ------------------------------------- | ------------ |
| `lang`     | sway IPC `get_inputs`                 | polled       |
| `bt`       | bluez D-Bus (`bluetoothctl` fallback) | event-driven |
| `mpris`    | MPRIS2 D-Bus (session bus)            | event-driven |
| `net`      | `/proc/net/*` + throttled `iw`/`ip`   | hybrid       |
| `cpu`      | `/proc/stat` Δ jiffies                | zero-fork    |
| `mem`      | `/proc/meminfo`                       | zero-fork    |
| `temp`     | `/sys/class/thermal/.../temp`         | zero-fork    |
| `bat`      | `/sys/class/power_supply/BAT*`        | zero-fork    |
| `bri`      | `/sys/class/backlight/*/brightness`   | zero-fork    |
| `disk`     | `statvfs(2)`                          | zero-fork    |
| `load`     | `/proc/loadavg`                       | zero-fork    |
| `vpn`      | `/sys/class/net/<dev>/operstate`      | zero-fork    |
| `vol`      | throttled `pamixer` (timeout-guarded) | fork         |
| `packages` | throttled `checkupdates` (30 min)     | fork         |
| `date`     | `time` crate                          | zero-fork    |

## 📁 Project Structure

```text
Ferrite/
├── src/
│   ├── main.rs            CLI args, config load/seed, module spawn, render loop, stdin click loop
│   ├── config.rs          serde TOML model, defaults, first-run seeding, load_from/load_or_init
│   ├── colors.rs          palette resolution (static / pywal), once at startup
│   ├── icons.rs           pack resolution + per-key overrides
│   ├── layout.rs          {module} template parser + module-name extraction
│   ├── protocol.rs        i3bar header/tick framing, block styling, plain mode
│   ├── state.rs           Block model, shared BarState (Arc<Mutex>), Ctx
│   ├── util.rs            sysfs/proc readers, statvfs, glob match, timeout-guarded subprocess runner
│   └── modules/
│       ├── mod.rs         registry + poller helper (interval clamped ≥50 ms)
│       ├── bluetooth.rs   event-driven zbus system bus + bluetoothctl fallback
│       ├── mpris.rs       event-driven zbus session bus MPRIS2 now-playing
│       ├── lang.rs        polled sway IPC get_inputs (no event on layout change)
│       ├── net.rs         multi-NIC enumeration, rx/tx rate, throttled iw/ip
│       ├── vpn.rs         zero-fork operstate glob match
│       ├── packages.rs    throttled, timeout-guarded checkupdates fork
│       ├── cpu.rs         Δ /proc/stat jiffies
│       ├── mem.rs         /proc/meminfo
│       ├── temp.rs        sysfs thermal zone
│       ├── brightness.rs  sysfs backlight
│       ├── volume.rs      throttled pamixer
│       ├── disk.rs        statvfs + battery sysfs
│       ├── load.rs        /proc/loadavg + uptime
│       └── date.rs        time crate formatting + locales
├── assets/
│   ├── default-config.toml    embedded default (--print-config and first-run seed)
│   ├── ferrite.svg            logo
│   └── packs/example.toml     custom icon-pack template
├── Cargo.toml                 dependencies, release profile, clippy lint levels
├── Cargo.lock                 locked dependency graph
├── LICENSE                    MIT
└── README.md
```

## 🧪 Testing

The repository has **no CI workflow**; all checks run locally. The suite is 14 unit tests embedded in the source modules:

```sh
cargo test --locked          # 14 tests
cargo clippy --all-targets   # Cargo.toml: pedantic = deny, nursery = warn
cargo build --release        # LTO + strip, opt-level "z"
```

| Test file         | Tests | Covers                                                                                                 |
| ----------------- | ----: | ------------------------------------------------------------------------------------------------------ |
| `src/main.rs`     |     4 | i3bar click-stream framing: first `[{...}` line, comma-prefixed events, lone `[`, malformed JSON       |
| `src/layout.rs`   |     5 | placeholder/separator tokenization, empty braces, unterminated braces, name dedupe, Unicode separators |
| `src/colors.rs`   |     3 | static defaults, pywal mapping with explicit TOML override, missing pywal keys fallback                |
| `src/protocol.rs` |     2 | layout name injection when unset, explicit name/instance preservation                                  |

## 🔐 Security

Ferrite runs entirely as your user. It opens no network listener, reads no credentials, and needs no elevation; its inputs are local sysfs/proc files, the sway IPC socket, D-Bus, and `~/.config/ferrite/config.toml`.

The one executable surface is intentional: `[click_actions]` values are run through `sh -c`, so treat the config as code you trust and keep it under your control. Forked helpers (`pamixer`, `iw`, `ip`, `checkupdates`, `bluetoothctl`) are hard-killed after their configured timeouts (`util::run_with_timeout`), and a missing helper simply hides its block.

## 🔭 Possible extensions

weather (wttr.in, 30 min), per-core/GPU temperature via hwmon, a second timezone, calendar week, caps/num-lock, notification count (mako/dunst). Adding a module = a new file under `src/modules/` plus one arm in the `spawn` registry in `src/modules/mod.rs`.

## 📜 License

MIT © 2026 4q4r. See [LICENSE](LICENSE).
