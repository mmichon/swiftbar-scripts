# SwiftBar Scripts

A collection of useful SwiftBar/xbar plugins for macOS.

## Active Plugins

### 1. System Metrics (`metrics.30s.sh`)
- **Description**: A combined monitor for Memory, CPU, and Network latency.
- **Features**:
  - **Automatic Tailscale exit node**: at home (the Deco at `HOST` answers and lists this Mac as a client) the exit node is turned off, so traffic doesn't hairpin through `hass` on the LAN; away (en0 router isn't `HOST`) it's set to `EXIT_NODE` with LAN access allowed, but only once `captive.apple.com` answers, so a hotel login page isn't blocked. Unsure (Deco query failing, Wi-Fi off) leaves it alone. Tailscale itself stays up, so Funnel keeps working. Uses the `tailscale` CLI (Homebrew or the one inside Tailscale.app); the dropdown shows the state with **Pause/Resume auto exit node**.
  - **Memory**: Displays free GB, badged red only on critical memory pressure (`pressure_level = 4`; `2`/warn is normal steady-state compression on macOS). The dropdown also names the top memory-consuming process (`Top Memory: Google Chrome Helper (Aperitif Renderer) (3401M)`), click-to-kill like the CPU list; `kernel_task`, `WindowServer`, and the root `Google Chrome` browser process are excluded (while individual Chrome helpers remain eligible).
  - **CPU**: Shows usage percentage, temperature (°F via `smctemp`), and thermal throttling status (`pmset` + `powermetrics` signals on Apple Silicon); usage is colored when throttling.
  - **Top Processes**: Lists the top CPU consumers; automatically surfaces the top non-kernel process in the menu bar if CPU usage exceeds 50%. Click any process in the dropdown to kill it — a confirmation dialog appears, then SIGKILL (`-9`) is sent, so even a process that traps or ignores SIGTERM dies immediately; the plugin then redraws right away instead of waiting out the tick.
  - **Sustained CPU-hog warning**: warns proactively when a process stays hot, with no banner or popup — the CPU field in the menu bar gains a ⚠, turns red, and names the culprit (`⚠41%(WeatherMenu)`), and the dropdown promotes a one-click **Kill** row plus **Ignore for 1 hour** to the top. Two tiers, because "a lot of CPU" means different things for different apps: ≥100% sustained 3 minutes (a runaway pegging a core), or ≥50% sustained 5 minutes (a background/menu-bar app that should be idle). A single tick below the threshold resets the streak, so spikes, compiles, and page loads never warn. If a process was killed by hand within the last hour it is treated as a known repeat offender and warns after just 45s, annotated `(killed 22m ago)`; a **Recently killed** section lists those. `kernel_task`, `WindowServer`, `mds*`, `backupd`, and SwiftBar/xbar itself are never flagged. Thresholds are the `HOG_*` tunables near the top of the script. This is the only stateful part of the plugin — streaks, kill history, and cooldowns live in `$TMPDIR/xbar-metrics.$UID/`. Streaks are keyed by PID and names resolved via `ps`, since `top` truncates the command column (`com.apple.weather.menu` → `com.apple.weathe`).
  - **SwiftBar spin watchdog**: the host app is excluded from the hog check above (click-to-kill must never target the app drawing the menu), so it gets its own clock and its own remedy. Menu-bar apps can fall into a self-sustaining `_activeTrackingAreasNeedUpdate → NSCursor set` run-loop cycle and hold a full core indefinitely — SwiftBar, Apple's own weather extra, and WindowServer all at once. If SwiftBar stays ≥60% CPU for 5 minutes (and has been up 10 minutes, so a restart loop is impossible), the plugin **auto-restarts it**, at most once per hour, via a detached helper that outlives the quit; the dropdown then shows `↻ SwiftBar auto-restarted 12m ago` for the rest of the cooldown, and the restart log lives in `$TMPDIR/xbar-metrics.$UID/host_restarts`. One cool tick of grace absorbs `top`'s sampling swings without losing a long streak. The real cause is a **customized accessibility pointer**: with custom fill/outline colors there is no cached cursor, so every `NSCursor set` regenerates the bitmap through `_AXFMouseCursorGenerator` and re-registers it with SkyLight, turning an invisible cycle into a full core. Whenever `cursorIsCustomized` is set, the warning adds a row linking straight to the Pointer pane — resetting those colors is the actual fix; the restart only buys time. Tunables are the `HOST_*` group near the top of the script.
  - **SwiftBar death ledger**: the watchdog above catches a host that is *too busy*; this catches one that is simply **gone**. SwiftBar crashes do leave an `.ips` in `~/Library/Logs/DiagnosticReports/`, but macOS moves them into `Retired/` within the hour and purges that soon after — so each death erases the evidence of the last one, and "it keeps dying" becomes unanswerable. Every tick this **harvests any new report into a durable log before it vanishes**, parsing the crash time, exception/signal, the human-readable reason from `asi` (`SIGTRAP: BUG IN CLIENT OF LIBMALLOC: memory corruption of free block`), how long the host had been up, and the app version — from the first 50 lines only, so the ~180 lines of thread dumps are never read. Deaths that leave *no* report at all (a clean quit, a hang killed by hand, the spin watchdog, a logout) are caught separately by noticing a changed host PID between ticks, and are labelled `watchdog` when `host_restarts` explains them; a crash already logged in the same window is never double-counted. A quit that happened because the session ended (logout or reboot, detected as a `loginwindow` younger than the old host's last tick) is logged as `reboot` and listed dimmed, but is **not counted** as a death — three of the first five "exits" were just the Mac restarting. Once there is anything to answer for, the dropdown leads with `✕ SwiftBar died 3× in 7d — last 41m ago` over a submenu of the last 8, each with cause, uptime, and version; it is silent while the host behaves. Unlike every other stateful part of this plugin, the log lives outside `$TMPDIR` — in `~/Library/Application Support/xbar-metrics/host_deaths`, 90 days of it — because `$TMPDIR` is wiped at every reboot and a reboot is exactly when you most want the history. Necessarily retroactive: the recorder is itself a SwiftBar plugin, so a death is logged on the first tick after the host is back, not while it is down.
  - **Ping**: Monitors network latency (mean ± standard deviation) to 8.8.8.8 and 1.1.1.1.
  - **Compact UI**: Uses ANSI colors for per-metric status in a single line.

### 2. Chrome Remote Desktop Mode (`crd.15s.sh`)
- **Description**: Detects active Chrome Remote Desktop sessions and optimizes system state.
- **Dependencies**: Passwordless sudo for `pmset` (see Installation).
- **Features**:
  - Automatically dims the screen to 0 brightness when a remote session is established.
  - Prevents lock screen by simulating mouse movement via a compiled Swift helper (`.crd-jiggle`), resetting the HID idle timer. It runs every 5s but only moves the mouse after 60s with no input, because the CRD host blocks remote input for a few seconds whenever it sees input it didn't inject.
  - Leaves hot corners alone; if the cursor is parked in a screen corner, the jiggler nudges it inward so it never re-triggers a hot corner.
  - Prevents system and display sleep via `pmset` as a safety net (AC power only).
  - **Leave On mode**: an optional persistent toggle that keeps the system and display awake even when no session is detected. Survives reboots/sleep-wake (flag stored in the plugin dir, not `/tmp`), keeps the local screen visible when idle (only dims while a session is actually active), and shows a filled-pin menu-bar icon.
  - **Battery/lid safeguards**: never keeps the machine awake on battery — unplugging (AC→battery) or running on battery tears down Leave On and session keep-awake, and a closed lid on battery with no session forces a full teardown so it can sleep in a bag. A closed lid on AC (clamshell with external display) is respected, so a manual "Enable CRD Mode" still sticks.
  - **Foreign sleep-blocker detection**: shows 😴 in the menu bar plus a `Sleep blocked by: <process>` status line when another process holds a `PreventSystemSleep`/`InternalPreventSleep` assertion. Those defeat lid-close (clamshell) sleep regardless of this plugin's `pmset` state, so the machine can stay awake in a bag even with CRD mode fully off — this makes the culprit visible at a glance instead of looking like a plugin bug. Where the holder names a beneficiary in its assertion details, that is reported too (`caffeinate→osxphotos`): `caffeinate` is a generic wrapper that tools invoke around themselves, so the bare name says nothing about what to stop or wait for — and because it runs as a child of the real job, it is not where you would look for it in Activity Monitor either.
  - Logs lock state (`locked=0/1`) on every tick and alerts on lock-during-active failures.
  - Restores original brightness and sleep settings when the session ends.
  - Returns the built-in display to its default resolution when the session ends, via a compiled Swift helper (`.crd-default-res`), since CRD leaves the desktop at the client's size. If the lid is closed at that moment, the reset waits until it opens.

### 3. Display Resolution Switcher (`resolution.30s.sh`)
- **Description**: Switches between display layout presets from the menu bar.
- **Dependencies**: [displayplacer](https://github.com/jakehilborn/displayplacer)
- **Features**:
  - Preset layouts: External 2560×1440 clamshell, iPad Sidecar extended, Built-in only.
  - Dynamically detects built-in and external display IDs at runtime.
  - Automatically triggers iPad Sidecar connection via a Shortcuts shortcut if the iPad isn't already connected.
  - Menu bar icon reflects the current display mode (🖥️ / 📱 / 💻).

### 4. Mouse Speed Switcher (`mouse_speed.300s.sh`)
- **Description**: Quickly toggle between different mouse tracking speed profiles.
- **Features**:
  - **Profiles**: Supports "Home" (1.0) and "On-the-Go" (3.0/Fastest) speed settings.
  - **Instant Apply**: Uses a combination of `defaults` writes and a System Settings refresh to ensure hardware speed updates immediately.
  - **Refresh interval**: 5 minutes, not seconds. The speed only ever changes through this plugin's own click action, and that action already carries `refresh=true`, so polling faster just makes SwiftBar rebuild a status item that cannot have changed.
  - **Minimal UI**: Icon-only menu bar title — a `tortoise.fill` SF Symbol for Home, `hare.fill` for On-the-Go, both `template=true` so they invert with the menu bar in light/dark. The full `M:`/`T:` speeds are in the dropdown. If a symbol ever fails to resolve the item renders empty; swap the `sfimage` lines back to plain 🐢/🐇 emoji in that case.

### 5. Background Sounds (`bgs.5s.sh`)
- **Description**: Toggle macOS Background Sounds from the menu bar.
- **Features**:
  - Detects whether the `heard` daemon is playing by inspecting its open `.m4a` files.
  - Shows the current sound name when active.
  - On/off actions invoke the "Background sounds On" / "Background sounds Off" Shortcuts.
  - **Self-guarding**: `lsof` walks the whole open-file table and blocks for as long as an unreachable SMB mount takes to time out. Since SwiftBar re-fires a plugin every interval whether or not the last run returned, a stalled probe used to queue a dozen invocations that then completed in the same millisecond — enough concurrent teardown on one `NSOperationQueue` to corrupt SwiftBar's heap and crash the host. A single-instance lock now prevents any backlog, a 3s watchdog bounds `lsof` itself, and a timed-out probe replays the last answer rather than falsely reporting "Off".

### 6. Desktop Space Indicator (`space.1s.sh`)
- **Description**: Shows the current macOS Desktop Space number in the menu bar, with a per-space summary of what's running in the dropdown.
- **Features**:
  - Uses private CoreGraphics APIs (`CGSCopyManagedDisplaySpaces`, `CGSGetActiveSpace`, `CGSCopySpacesForWindows`) via inline Swift to identify the active space and map each window to its space.
  - Per-space summary: lists the key app(s) on each space, and for Chrome shows the active tab's page title (the "topic") — e.g. `Desktop 4 — Chrome: Travel planning`.
  - Filters out minimized/hidden windows and transient popovers/panels by requiring a real window title, so the summary matches what you actually see on each space.
  - Fully native (one window-list pass plus a per-window space lookup, a few ms) — no AppleScript, polling, or caching.
  - Chrome topics require Screen Recording permission for xbar (to read window titles); without it the summary degrades gracefully to app names only and shows an inline hint.
  - Compiles the inline Swift to a cached binary, recompiling only when the script changes (~20ms/tick vs ~750ms to JIT each tick).
  - **Self-guarding**: a single-instance lock plus a watchdog keep a stalled WindowServer call (during sleep/wake, lock, or fast user switching) from piling 1s ticks into stuck processes — new ticks skip while a run is active, and a wedged run is bounded and killed.
  - Refreshes every second for near-live tracking as you switch spaces.

### 7. Deco Node (`deco.30s.sh` + `.deco.py`)
- **Description**: Shows which TP-Link Deco mesh node this Mac is on as an icon only — `cable.connector` for Main (the wired gateway), `arrow.up` for Upstairs, `arrow.down` for Downstairs, `wifi.exclamationmark` if unknown, a red `exclamationmark.triangle.fill` in place of the node icon whenever any Deco reports offline, `globe` when away from home — tinted red when on 2.4 GHz or on any other issue (weak signal < −70 dBm, jittery or unreachable gateway, unknown node, failed Deco query), default otherwise (5/6 GHz and healthy).
- **Dependencies**: `uv` from Homebrew or the standalone installer (`~/.local/bin`); it resolves `tplinkrouterc6u` + `pyobjc-framework-CoreWLAN` from the helper's inline metadata on first run. Deco admin password in the login keychain of each Mac: `security add-generic-password -s deco -a admin -w`.
- **Hardcoded for one home network** — edit these at the top of `.deco.py` (and `deco.30s.sh`) on any other network:
  - `HOST = "http://10.0.0.1"`: the Deco controller (main node), also the gateway ping target and the `en0` router that marks "at home" (asked of `en0`, not the default route, so a VPN such as a Tailscale exit node doesn't look like being away).
  - `NODE_ICONS`: maps Deco nicknames (as named in the Deco app: `Main`, `Upstairs`, `Downstairs`) to SF Symbols. Unlisted names fall back to `wifi.exclamationmark`.
  - `EXIT_NODE = "hass"`: the Tailscale exit node switched on away from home (see below).
  - Keychain item: service `deco`, account `admin`.
  - `en0`: the Wi-Fi interface power-cycled by **Re-join Wi-Fi** in `deco.30s.sh`.
- **Features**:
  - macOS hides the BSSID from CLI tools (including `sudo wdutil info`), so by default the node comes from the Deco controller by asking each node for its own clients, last-known node first. If you create a 2-action macOS Shortcut named **`Get BSSID`** (**Get Network Details** → **BSSID** of **Wi-Fi**, then **Stop and Output** → **Network Details**), `.deco.py` matches that BSSID directly against the `bssid_2g`/`bssid_5g` addresses returned by `device_list` — detecting roams instantly, skipping the slow per-node `client_list` calls, and still working when the Deco firmware omits this Mac from `client_list`.
  - The Deco API is slow (logins 10-35s, each request 30-47s, so a refresh can take a minute or more; the run lock keeps ticks from piling up) and single-session (it also bumps Home Assistant's `tplink_router` poller), so the answer is cached and re-asked only on a probable roam (band/channel change or ≥12 dB RSSI jump), every 5 min (1 min if no node listed this Mac — a freshly roamed client can take a moment to appear on its new node), or on **Refresh now**. Band, channel, width, RSSI/SNR, and Tx rate come from CoreWLAN every tick for free.
  - Dropdown lists every Deco with model, IP, backhaul level (the better of its 5 and 6 GHz links on tri-band nodes like the XE75), and client count, plus a 5-ping gateway latency ± stddev to separate Wi-Fi jitter from WAN jitter.
  - **Re-join Wi-Fi** (radio off/on) makes macOS re-pick the strongest node.
  - 2.4 GHz is flagged red, even when a Mac is pinned to 2.4 in the Deco app on purpose (Deco firmware tends to lock 5 GHz clients onto the farther Main node).
  - Jitter note: AWDL (AirDrop, Universal Control, Handoff, and even wired Sidecar) time-shares the single Wi-Fi radio and was measured adding 100 ms–3 s stalls; `sudo ifconfig awdl0 down` removes most of it, but Sidecar re-raises AWDL within seconds.
  - Away from home (`en0`'s router isn't `HOST`), the Deco isn't queried: the icon is a neutral `globe` and the dropdown says "Not on the Deco network" with band and signal. The cached node is kept for the next run at home.
  - Same single-instance lock as `bgs.5s.sh`; a failed query keeps the last answer and shows the error.

## Host Watchdog (`.swiftbar-watchdog.sh`)

SwiftBar is a login item, not a launchd job, so nothing relaunches it when it dies. `metrics.30s.sh` restarts a host that is *spinning*, but it cannot notice one that is *gone* — it runs inside SwiftBar, so its ticks stop the instant the host does. The death ledger showed what that cost: a SIGSEGV on 2026-09-20 left the menu bar empty for 3h47m, and a 2026-09-09 death went 116h before the next tick.

This closes the hole from outside the process. A launchd job polls every 60s and relaunches SwiftBar only when it is absent — deliberately *not* `KeepAlive` on SwiftBar itself, which would make launchd own the process and race the login item into two instances. Measured recovery is ~64s.

Install:
```
cp .swiftbar-watchdog.plist ~/Library/LaunchAgents/com.mmichon.swiftbar-watchdog.plist
launchctl load -w ~/Library/LaunchAgents/com.mmichon.swiftbar-watchdog.plist
```

To stop it resurrecting an intentional quit, without unloading the job:
```
touch ~/Library/Application\ Support/xbar-metrics/watchdog_paused
```
Remove that file to resume. Relaunches are logged to `~/Library/Application Support/xbar-metrics/watchdog_log`.

## Installation

1. Install [SwiftBar](https://swiftbar.app/).
2. Point SwiftBar to this directory in its preferences.
3. Ensure the scripts are executable: `chmod +x *.sh`.
4. For the resolution switcher, install `displayplacer`: `brew install displayplacer`.
5. For the CRD plugin, grant passwordless sudo for `pmset`:
   ```
   echo "$USER ALL = (ALL) NOPASSWD:/usr/bin/pmset" | sudo tee /etc/sudoers.d/pmset
   ```
