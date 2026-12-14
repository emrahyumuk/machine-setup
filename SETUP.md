# Machine Setup Manifest

Owner: emrahyumuk
Current reference machine: ThinkPad P14s Gen6 AMD (21QMS1BQ00) · Fedora 44 · GNOME 50 · Wayland · LUKS btrfs

This file records **WHAT** was set up, **WHY**, and **HOW TO VERIFY** — not exact
commands. Commands rot; intent doesn't. To apply on a new machine, feed this file
to an AI with: *"Apply this manifest to this machine — adapt each item to the
current OS/hardware, respect every ASSUMES line, skip anything already satisfied,
and verify each item with its VERIFY line."*

Layers (one file on purpose — decisions read as one document; per-OS
mechanics live in `os/<os>/`, per-machine records in `machines/`):
1. [Personal](#1-personal--any-machine-any-os) — travels everywhere
2. [OS: Fedora](#2-os-specific--fedora) · [OS: Windows](#2b-os-specific--windows) (§2b) · [OS: macOS](#2c-os-specific--macos) (§2c) — further OS layers as §2d…
3. [Hardware: ThinkPad P14s](#3a-hardware-specific--thinkpad-p14s-gen6-amd-thinkpad-p14s) — §3a · [Hardware: MacBook Pro 14" M2 Pro](#3b-hardware-specific--macbook-pro-14-m2-pro-mbp14) — §3b; §3c… per further machine; does NOT auto-port
4. [Deliberately NOT done](#4-deliberately-not-done) — decisions against, with reasons

---

## 1. Personal — any machine, any OS

### Shell & terminal
- zsh, Ghostty terminal. Catppuccin Mocha lives ONLY in Ghostty's own config
  (app-internal) — desktop stays stock theming (see §2 theming trap).
- starship prompt, config in `dotfiles/starship.toml` (Catppuccin powerline
  preset, `cmd_duration` with milliseconds). `show_notifications = false`
  on purpose: the "Command finished" desktop notification fires from EVERY
  shell that renders the prompt, and on a machine where agent sessions run
  dozens of zsh PTYs in parallel that is a notification storm (2026-08-21:
  ~15 identical "1m33s" toasts from one test run) — the duration is in the
  prompt anyway, and the agent tooling has its own attention notifications.
- mpv as the video player, config `dotfiles/mpv.conf` → `~/.config/mpv/`,
  and `.m3u8`/mp4/mkv/webm MIME types pointed at it (`xdg-mime default
  mpv.desktop …` — Fedora otherwise hands `.m3u8` to the music app).
  WHY the two non-default lines: `deinterlace=yes` because some live HLS
  streams are interlaced material encoded as progressive (fields woven, no
  flag) and comb badly in browsers and unfiltered players; `hwdec=vaapi-copy`
  instead of `auto-safe` because with pure hardware decode the GPU-side
  deinterlacer skips unflagged frames — measured 2026-08-21: software path
  clean, pure-hwdec path still combed. `-copy` keeps GPU decode and runs
  bwdif on the copied frames; the copy cost is invisible at 1080p.
  LIMIT: if a stream was already downscaled from interlaced source without
  deinterlacing (combing "baked in"), no player can fix it — that is the
  source's fault; `ffprobe`'s resolution flipping (1080→720) is the tell.
  VERIFY: `xdg-mime query default application/vnd.apple.mpegurl` →
  mpv.desktop; in mpv Shift+i shows "vaapi-copy" and Deinterlace: yes.

### Git — identity asked, config from the template
- `dotfiles/gitconfig.template` → `~/.gitconfig` (delta as pager with line
  numbers + Catppuccin theme, `zdiff3` conflicts, `pull.rebase`,
  `init.defaultBranch=main`), then the identity is set PER MACHINE and never
  committed: `git config --global user.name <name>` /
  `git config --global user.email <email>`. Owner's convention:
  `user.name` = the **Git host username** (e.g. the GitHub handle), not the
  full name — `git log`, `git blame` and GitHub then show one and the same
  identity; the email is what links commits to the account anyway.
  WHY a template + a question instead of a full file: the config is
  portable, the identity is not — and a committed identity is exactly the
  state/identity this repo's privacy rule forbids. Agents: ask for name
  and email (an existing `git config --global user.*` is "already
  satisfied"), explain each setting in one line, never invent values.
  Line-ending settings are OS-specific: see §2b (Windows) — on Linux/macOS
  the defaults are right.
  VERIFY: `git config --global --get user.email` → set; `git config
  --global core.pager` → delta; `git log` in any repo shows delta's
  line-numbered diff.

### dnf tweaks (or the OS's package manager equivalent)
- `max_parallel_downloads=10` in `/etc/dnf/dnf.conf`.

### Rust toolchain
- **mold linker, global**: `~/.cargo/config.toml`:
  ```toml
  [target.x86_64-unknown-linux-gnu]
  rustflags = ["-C", "link-arg=-fuse-ld=mold"]
  ```
  WHY: GNU ld is mostly single-threaded; Tauri binaries relink fully on every
  incremental build. mold cuts the link 5-10x → shorter full-power windows,
  less heat. No clang needed (gcc ≥ 12 supports `-fuse-ld=mold`).
  VERIFY: build anything, then `readelf -p .comment <binary> | grep mold`.
  NOTE: changing rustflags invalidates cargo's cache — first build after is full.

### Firefox
- Default browser. Second profile ("Music") launched as its own app with pinned
  profile selection — for music/media isolation.
- **PWAs via firefoxpwa** (PWAsForFirefox extension + native host): mRA OS
  (os.mra.software — replaced the separate mra-agent + mRA Notes apps
  2026-09-30; its manifest ships its own icon and a "new chat" shortcut).
  Each PWA gets its own profile on purpose (session isolation). Install from
  the CLI: `firefoxpwa profile create --name "mRA OS"` →
  `firefoxpwa site install https://os.mra.software/manifest.webmanifest
  --profile <id>`; retire with `site uninstall <id> -q` + `profile remove
  <id> -q` (the `-q` skips the y/n prompt — needed from an agent shell).
  Then swap the `FFPWA-<id>.desktop` entry in
  `org.gnome.shell favorite-apps` for the dock.
  Per-PWA tip: enable "Open out-of-scope URLs in a default browser" (pref
  `firefoxpwa.openOutOfScopeInDefaultBrowser`, default false) or external
  links open inside the PWA window. To replace a PWA's icon, overwrite the
  `~/.local/share/icons/hicolor/*/apps/FFPWA-<id>.png` files (ImageMagick
  from an SVG) + `gtk-update-icon-cache` — never edit the .desktop Icon=
  line, so firefoxpwa regenerations don't undo it.
- **WhatsApp lives in a CHROME PWA, not here** (moved 2026-08-18): in the
  Firefox PWA outgoing messages intermittently stalled (WebSocket recovery
  after suspend/background); WhatsApp Web treats Chromium as first-class.
  Install: web.whatsapp.com in Chrome → address-bar Install button → allow
  notifications. Chrome manages the desktop entry and icon itself — keep its
  stock icon; a custom one gets silently reverted on manifest refreshes.
  (History: replaced the karere flatpak wrapper 2026-07-30 — same ~700 MB
  content cost either way, WhatsApp Web is just heavy.)
- Extensions: the curated list with reasons is in APPS.md "Browsers".
  TRAP (2026-08-21): URL-cleaning extensions without a per-site allow list
  (ClearURLs) break Google AI Mode — the page renders, the answer request
  fails ("Something went wrong and an AI response wasn't generated").
  Diagnostic that settles it in one step: retry in a private window
  (extensions are off there); works → an extension, then toggle them on
  that page one by one. Parameter stripping now comes from uBlock Origin's
  *AdGuard URL Tracking Protection* list, which the uBO power button can
  excuse per site.
- ENVIRONMENT-SPECIFIC, NOT A SETUP ITEM (agents: never propose it): on
  the owner's machine both browsers run DNS over HTTPS (Cloudflare) as a
  workaround for a home-network condition — Wi-Fi roams on a mesh dropping
  DNS for 0.3 s. Only relevant if someone sees the same symptom ("Server
  Not Found", refresh works); diagnosis and the exact browser settings are
  in §2 "Wi-Fi roam". Owner-side detail (router settings, placement) is
  deliberately not in this repo.
- WHY firefoxpwa over a manual Chromium `--app=` window for the other PWAs:
  on Wayland, Chromium ignores `--class` → wrong dock icon unless forced to
  XWayland. firefoxpwa generates correct desktop entries natively. (A real
  Chrome PWA *install* is fine — Chrome manages its own entry, as WhatsApp
  shows — but mRA OS stays on the Firefox engine on purpose:
  session isolation + uBlock.)

### Google Calendar via CalDAV (GNOME Online Accounts / Thunderbird / any client)
- TRAP: after connecting the Google account, only the default calendar shows
  up. Google exposes over CalDAV only the calendars ticked on its half-hidden
  sync page — secondary and shared calendars ship unticked.
- FIX: https://calendar.google.com/calendar/syncselect → tick everything
  wanted → save. Then enable them in the client (GNOME Calendar: hamburger →
  Manage Calendars). Sync may lag a few minutes.
- This is account-level state at Google, not client config — re-check it on
  a fresh machine only if calendars are missing again (it usually persists).
- App verdict (2026-08): GNOME Calendar is enough as the viewer; Evolution
  shares the same evolution-data-server backend so switching buys no sync
  gain — only reach for it (or Thunderbird's calendar) for meeting RSVPs or
  event search.

### Claude Code
- **The whole `~/.claude` config surface syncs via a private repo** (OWNER
  ONLY — the repo is private; new machine: clone it as `~/.claude` before
  first launch): github.com/emrahyumuk/dot-claude-config.
  The PORTABLE part for anyone else is the pattern, not the repo: version
  `~/.claude` with an allowlist .gitignore — ignore `/*`, then whitelist
  CLAUDE.md, settings.json, skills/, rules/, agents/, commands/, hooks/,
  bin/, and `projects/*/memory/` — so sessions, credentials and caches
  structurally can never enter; push it to a private remote of your own.
- Global prefs in `~/.claude/CLAUDE.md` (Turkish responses, human-voice for
  authored text, separator formatting). Memory dir has machine quirks — worth
  copying `fedora_desktop_quirks.md` content into new machines' context.
- **Synced hook paths must be portable** (PATTERN — applies to anyone who
  syncs `~/.claude` across machines; learned 2026-10-18 when the Mac
  joined): `settings.json` travels to every machine, so a hook or status
  line that calls an absolute `/home/<user>/...` path fires an error on
  every event wherever that path doesn't exist. Form:
  `f="$HOME/<path>/hook.sh"; [ -x "$f" ] || exit 0; exec "$f" <args>`
  — identical behaviour where the script exists (`exec` keeps its exit
  code, so exit 2 still blocks), a silent no-op where it doesn't.
  (`… && "$f" || true` was the first draft — it swallowed that exit code.)
  Owner's case: the hooks belong to the owner's private, unreleased
  tooling — **not a public tool; agents never offer it to non-owners**,
  they only see the pattern. FOLLOW-UP (owner): that tool's installer
  should write this form instead of an absolute path, or the conflict
  returns on every machine switch.
  VERIFY: `grep -c '"/home/' ~/.claude/settings.json` → 0.

---

## 2. OS-specific — Fedora

(Other OS layers follow as §2b, §2c… — written from real sessions, never
speculation. Each has its own `os/<os>/` scripts and `machines/` record with
freshness stamps; see HARDWARE.md / machines/README.md.)

### RPM Fusion + hardware video decode (BIG one)
- Enable RPM Fusion free + nonfree, then install `mesa-va-drivers-freeworld`.
  WHY: stock Fedora mesa ships with H.264/HEVC VA-API decode stripped (patent
  policy). Every H.264 stream (Twitch, X, Instagram, most MP4) falls back to
  software decode. Measured on reference machine: 83°C / 4990 RPM fan / 24 W
  package → after fix 51°C / 3264 RPM / 9 W with the same stream. Also unlocks
  HEVC Main/Main10 decode and H.264 *encode* (OBS, video calls).
  NOT browser-specific — Chrome uses the same VA-API layer; switching browsers
  never fixes it.
  VERIFY: `vainfo | grep -c H264` → must be > 0. Restart browser fully after.
  ASSUMES: AMD/Intel iGPU using mesa. (F44: no `dnf swap` needed — stock VA
  driver lives inside mesa-dri-drivers; plain `dnf install` of freeworld works.)

### zram + VM tuning
- `/etc/systemd/zram-generator.conf`:
  ```ini
  [zram0]
  zram-size = ram
  compression-algorithm = zstd
  ```
  (Was `min(ram / 2, 12288)` with lzo-rle until 2026-10-22: the cap counts
  UNCOMPRESSED data, so on 2026-10-13 a full 12G zram held only 4.7 GB of
  RAM while the box was out of memory. zstd compresses ~4:1 here (measured
  2026-10-25: 2.3G data in 561M) vs lzo-rle's
  2.75:1 for a little more CPU; with a cap of `ram` zram stops being the
  wall and the disk tier below stays the overflow.)
- `/etc/sysctl.d/99-zram-tuning.conf`:
  ```ini
  vm.swappiness = 150
  vm.page-cluster = 0
  vm.watermark_boost_factor = 0
  vm.watermark_scale_factor = 125
  ```
  WHY: Fedora ships zram with disk-era VM defaults. Measured failure mode:
  8 GB zram nearly full + app launch burst (Spotify, 1.3 GB) → emergency
  reclaim storm (kswapd 20% + LUKS kcryptd 33% + btrfs-endio 18%, CPU pegged,
  real thrashing 615 pages/s in AND out). swappiness=60 prefers evicting page
  cache (refill goes through LUKS = expensive) over zram compression (pure CPU,
  cheap); page-cluster=3 is rotational-disk batching, waste on zram;
  watermark_scale=125 makes kswapd start early and calm — this is the knob that
  kills the burst-allocation stall. zram cap raise costs nothing until used
  (DISKSIZE is a cap, not a reservation).
  Field result: fan stays off in normal use; full-core rustc build with mem PSI
  and swap traffic both zero.
  ASSUMES: zram as the PRIMARY swap tier (since 2026-08-06 a low-priority
  disk overflow file sits beneath it — see the next entry; swappiness=150
  still steers reclaim into zram first). Do NOT port swappiness=150 to a
  machine whose primary swap is disk — it would thrash it. Hibernation
  remains unconfigured (a btrfs swapfile would need resume-offset plumbing;
  not wanted).
  VERIFY: `swapon --show` shows the new size; under load
  `/proc/pressure/memory` stays ~0 and swap-in rate stays low. Judge by
  pressure/traffic, NEVER by swap fullness (full-but-quiet zram is healthy).
  NOTE: `systemctl restart systemd-zram-setup@zram0` flushes zram back to RAM —
  transient pressure spike, save work first (or just reboot later).

### Disk overflow swap tier (the wall remover)
- 16 GB btrfs swapfile at priority 10 under zram's 100, in its OWN
  subvolume:
  ```
  btrfs subvolume create /swap && chmod 700 /swap
  btrfs filesystem mkswapfile --size 16g /swap/swapfile
  swapon --priority 10 /swap/swapfile
  # /etc/fstab: /swap/swapfile none swap defaults,pri=10 0 0
  ```
  TRAP (cost two weeks of silent breakage, found 2026-08-20): btrfs refuses
  to snapshot a subvolume that holds an ACTIVE swapfile
  (`btrfs_util_create_snapshot_fd2 … errno 26 Text file busy`). The file
  lived at `/swapfile` inside the root subvolume from 08-06 to 08-20, so
  every snapper snapshot of `/` failed in that window — and snapper's dnf
  hook only says "Creating snapshot failed." Nested subvolumes are excluded
  from the parent's snapshot, hence `/swap` as a subvolume of its own.
  Moving it is safe while USED is ~0: create the new one, `swapon` it,
  `swapoff` + `rm` the old, fix fstab.
  WHY (and the honest history — REJECTED TWICE before being added
  2026-08-06): rejected 07-31 as a thrashing fix (the sysctl tuning was the
  real fix) and 08-04 as a freeze fix (panic-time eviction through LUKS =
  the kcryptd storm). What changed: with calm watermarks + earlyoom in
  place, a LOW-PRIORITY overflow tier only ever receives cold pages as a
  background trickle — a different mechanism from panic eviction, and
  AES-NI absorbs the trickle invisibly. New evidence forced the revisit:
  24 earlyoom kills in ~15h and one hard freeze showed the recurring
  problem was the WALL itself (zram's hard ceiling). Windows and macOS
  never hit this failure class because both ship auto-growing swap; this
  tier gives Fedora the same "degrade, never die" behavior. The BIOS UMA
  reclaim (+4-6 GB) was considered and DECLINED at the time — the 8 GB
  iGPU reserve stayed for local-LLM plans; the swapfile alone removed the
  wall. (Reversed 2026-08-20: UMA lowered to 4 GB after a week of OOM
  storms, then to 1 GB on 2026-10-25 — see the hardware section.)
  ASSUMES: btrfs (mkswapfile handles NOCOW/compression); LUKS cost is
  per-page AES-NI, negligible at trickle rates.
  VERIFY: `swapon --show` → two rows, zram pri 100, /swap/swapfile pri
  10, swapfile USED stays ~0 except under genuine overflow;
  `btrfs subvolume show /swap` succeeds (it is a subvolume, not a dir).
  FIELD-PROVEN 2026-08-11: first real overflow day — 18 parallel agent
  processes, zram full at 10.6/11.6 GB, 3.6 GB spilled to the swapfile,
  memory PSI 0.00 the whole time, zero UI impact. The exact workload class
  that froze the machine on 08-04 now degrades silently.

### Desktop responsiveness under full CPU load (agents/builds)
- MECHANISM (understand before touching): systemd user slices arbitrate CPU
  only under contention. `session.slice` (gnome-shell + Xwayland) vs
  `app.slice` (every GUI app incl. terminals and whatever agents spawn) vs
  `background.slice`. Fedora's `uresourced` daemon actively manages these:
  session.slice CPUWeight=500 vs app default 100, plus a focused-window
  boost (300) via `[AppBoost]` — it OVERRIDES manual
  `systemctl --user set-property` at runtime, so tune via
  `/etc/uresourced.conf` `[SessionSlice] CPUWeight=`, not drop-ins.
- FIELD STATUS 2026-08-12: the stock 500 is sufficient — 8-core build
  bursts no longer stutter the desktop. A 2026-08-10 stutter was initially
  blamed on scheduling but coincided with a private dev tool's main-loop leak eating a
  core; with that gone, no reproduction. A user drop-in raising it to 1000
  exists (`~/.config/systemd/user/session.slice.d/50-ui-priority.conf`) but
  uresourced overrides it — left as documentation of the escalation path.
- IF stutter under load ever reproduces WITHOUT a leaking process: raise
  `[SessionSlice] CPUWeight=1000` in /etc/uresourced.conf and restart
  uresourced; next rung is a sched_ext interactive scheduler
  (`scx_bpfland`, COPR) — kernel supports it (CONFIG_SCHED_CLASS_EXT=y).
- Related finding: weights can't help INSIDE one scope — an app that spawns
  its own heavy children (a terminal's builds, an agent studio's agents)
  competes with them 1:1 in its own cgroup; the fix belongs in that app
  (spawn children into their own transient scope).
  VERIFY: `cat .../session.slice/cpu.weight` → 500 (uresourced's value).

### OOM defense — earlyoom (the anti-freeze layer)

- Install `earlyoom`, enable the service, and
  replace `/etc/default/earlyoom` with: Fedora's stock `--avoid` list KEPT
  WHOLE and extended with the terminal (`ghostty`), `--prefer` extended with
  `java|chrome|code` (restartable heavyweights die first), thresholds
  `-r 3600 -m 10,5 -s 10,5 -n`, and **no `-M`**.
  WHY: 2026-08-04 hard freeze (power-button reset). Journal showed zero OOM
  kills — classic thrashing livelock: near exhaustion the kernel evicts
  executable pages and faults them straight back, nothing counts as
  unreclaimable, so the kernel OOM killer never fires. systemd-oomd was
  "active" but `oomctl` proved it monitors ONLY /system.slice — Fedora ships
  user-side config (kill@80% in `/usr/lib/systemd/user/slice.d/`) yet those
  slices never reach oomd's monitored set, so the entire user session
  (browsers, agents, builds) was unguarded. earlyoom watches raw
  MemAvailable+SwapFree, ignores cgroups entirely, and SIGTERMs the single
  largest process — surgical, freeze-proof.
  TRAPS baked into the config: Fedora's default `-m 4 -M 409600` fires far
  too late (~940 MB / 400 MB floor on this box); with both `-m` and `-M`
  set the SMALLER threshold wins, so `-M` must be dropped for `-m 10` to
  mean anything; replacing (rather than extending) the stock avoid-list
  would strip protection from `dnf`/`packagekitd`/`cryptsetup`.
  REJECTED alternatives: a `user@.service.d` oomd drop-in (oomd kills whole
  cgroup subtrees — an entire terminal scope with every tab; Fedora itself
  retreated from that config) unless a freeze recurs WITH earlyoom active;
  a disk swap tier (reintroduces the LUKS kcryptd storm the zram tuning
  eliminated). Note `node` is deliberately NOT in `--prefer` — agent
  sessions shouldn't be first victims (they resume, but still).
  KILL NOTIFICATIONS: earlyoom's own `-n` is inert here — `systembus-notify`
  is retired from Fedora repos (F44) AND earlyoom's `DynamicUser=true`
  sandbox couldn't reach the session anyway. Instead `earlyoom-notify.sh`
  (user service, ships in this repo) tails the journal for
  `sending SIG(TERM|KILL) to process` and notify-sends each kill. The
  "to process" part matters: startup lines also say "sending SIGTERM when…"
  and would false-fire on every boot. Works because the user is in wheel
  (system journal readable).
  ASSUMES: zram-primary swap (the `-s` thresholds now span zram + the disk
  overflow tier — total swap must ALSO drain below 10% before a kill, which
  makes earlyoom a true last resort rather than a frequent visitor).
  VERIFY: `journalctl -u earlyoom -b | grep "sending SIGTERM"` shows the
  10%/10% thresholds; `systemctl --user is-active earlyoom-notify` → active;
  `oomctl` still shows only /system.slice (expected).

### Theming discipline (GNOME 50 traps, hard-won)
- Stock shell theme, stock GTK, `accent-color` only. WHY: a stale shell theme
  (Catppuccin CSS written for GNOME 46) silently corrupted widget layout on
  GNOME 50 and looked exactly like a GPU artifact — cost hours. GTK4/libadwaita
  ignores `gtk-theme` anyway. When shell widgets look wrong: check theme's date
  against `gnome-shell --version` BEFORE debugging the GPU.
- **Dark mode has a GTK3 blind spot**: GNOME's `color-scheme=prefer-dark` is
  read by GTK4/libadwaita apps only. Electron apps' GTK3 chrome (window
  frame, menu bar) reads the old flag instead — without it, dark system +
  light titlebars. Fix is `~/.config/gtk-3.0/settings.ini`:
  ```ini
  [Settings]
  gtk-application-prefer-dark-theme=1
  ```
  (tracked verbatim in `dotfiles/gtk3-settings.ini`)
  These are a LINKED PAIR: GNOME's Dark Style toggle does NOT touch this
  file — switching the system to light requires flipping the flag to 0 by
  hand, or Electron chrome stays dark. There is no auto day/night theme
  switching in GNOME (Night Light is color temperature, not theme).
  VERIFY: restart an Electron app (Discord/VS Code) → titlebar/menus dark.
- `kernel.dmesg_restrict=1` on Fedora → use `journalctl -k`, not dmesg.
- GNOME extension schemas are invisible to plain `gsettings list-schemas` —
  keybinding conflicts hide in extension schemas (`--schemadir` needed).

### Static hostname — the Chromium singleton-lock trap

**Set a static hostname on day one, before apps ever run:**
`sudo hostnamectl set-hostname mra-fedora` (any stable name). Fedora leaves
it unset by default; the transient hostname then follows the network (DHCP
hands out the IP as the name), so the machine flip-flops between e.g.
`fedora` and `192.168.1.5`.

Why it matters: every Chromium-based app (Chrome, and via Electron/CEF also
Spotify, Discord, Bitwarden, Unity Hub, custom `--user-data-dir` app
windows…) guards its profile with a `SingletonLock` symlink named
`<hostname>-<pid>`. A stale lock (unclean exit) is only reclaimed when the
hostname matches; under a *different* hostname the app assumes the profile
is open on another machine (NFS-home caution) and exits SILENTLY — icon
click does nothing, no error, `flatpak run` exits 0. Six apps hit this here
in one week.

**If the hostname ever changes on a live machine**, sweep the stale locks
once (covers flatpaks, dot-config apps, and custom browser profiles):

```sh
find ~/.var/app ~/.config ~/.local/share ~/.cache -maxdepth 5 \
  -name SingletonLock 2>/dev/null | while read f; do
  [ "$(readlink "$f" | sed 's/-[0-9]*$//')" != "$(hostname)" ] \
    && rm -fv "${f%Lock}"{Lock,Cookie,Socket}
done
```

Caveat: don't judge staleness by PID liveness — flatpak apps write their
sandbox-namespace PID (e.g. `-4`), which looks dead from the host while the
app is running. Hostname mismatch is the reliable test; skip apps that are
currently running (their lock regenerates on their next clean restart).

### Update cadence — one weekly ritual, four channels

- Updates arrive via dnf (system + vendor repos), flatpak, fwupd (firmware)
  and npm -g (agent CLIs). GNOME Software is a FRONTEND over the first
  three, not a fifth channel — its notifications are informational only.
  Its background download is OFF (2026-09-28):
  `gsettings set org.gnome.software download-updates false`. WHY: with it
  on, GNOME Software pre-downloads the same packages and stages an
  "offline update on next boot"; every `upall` (or any `dnf install`)
  then prints "Pending offline transaction has been invalidated" and the
  staged copy was wasted bandwidth. One channel owner: `upall`.
  VERIFY: `gsettings get org.gnome.software download-updates` → false.
- The ritual, Sunday evening, then the (already planned) weekly reboot —
  shipped as two zshrc functions (see `dotfiles/zshrc`): **`upcheck`**
  (what's pending, all four channels, one screen) and **`upall`**
  (apply everything).
- A user timer (`update-check.timer`, Sun 18:00, Persistent=true) runs
  `update-check.sh` → one desktop notification summarizing pending counts
  across all four channels; doubles as the ritual reminder. Files ship in
  this repo (`os/fedora/update-check.sh`, units in `os/fedora/assets/`),
  installed by bootstrap.
- TRAP (root cause found 2026-08-06): npm's `allowScripts` policy BLOCKS
  postinstall scripts of npm-installed CLIs — the tool then dies with
  "native binary not installed" on every invocation. Permanent fix:
  `npm config set allow-scripts=@opencode/cli,opencode-ai,protobufjs,re2 --location=user`.
  The list holds package NAMES: when a CLI is renamed (opencode-ai → @opencode/cli,
  2026-12) add the new name, or every `npm update -g` reinstalls it without its
  postinstall ("postinstall script was not run").
  (claude-code was the original victim and had a self-heal step in `upall`;
  both retired 2026-08-17 when it moved to the native installer.)
- Fedora RELEASE upgrades (44→45) are a separate twice-yearly event: wait
  ~2-3 weeks after release, then `dnf system-upgrade`; afterwards walk the
  VERIFY lines in this manifest.
  `upall` ends with **`machine-verify`** (= `os/fedora/verify.sh`): every
  VERIFY line of this manifest as PASS/FAIL, so silent drift surfaces
  weekly instead of by accident (snapper was inert for a month and the
  swapfile blocked snapshots for two weeks before this existed, 2026-08).
  Run `sudo -E machine-verify` now and then for the root-only checks.
  WHY weekly not daily: no measurable benefit to chasing updates daily on a
  desktop; weekly + reboot picks up kernels/mesa at a humane failure rate.
  VERIFY: `systemctl --user list-timers update-check.timer` shows next Sun.

### Snapshots around every dnf transaction (snapper + dnf5 actions plugin)

- Packages: `snapper libdnf5-plugin-actions`; config `snapper -c root
  create-config /` (only `/` — `/home` is its own subvolume and is NOT
  snapshotted, which is what you want for package-level undo); hook file
  `os/fedora/assets/snapper.actions` → `/etc/dnf/libdnf5-plugins/actions.d/snapper.actions`
  (bootstrap installs it). Result: every dnf transaction on the host gets a
  `pre`/`post` pair described by the dnf command line, tagged cleanup
  `number`, pruned by `NUMBER_LIMIT=10` in `/etc/snapper/configs/root`
  — but ONLY when `snapper-cleanup.timer` runs, and the package does not
  enable it (bootstrap does). TRAP (2026-12-14): it sat disabled, so 175
  snapshots piled up for months and pinned ~165 GB of data plus ~12 GB of
  metadata. The disk hit ENOSPC with df still showing 32 GB free (metadata
  had no unallocated chunk left to grow into; `btrfs balance` itself
  failed). Recovery: `sudo snapper -c root delete --sync 1-<old>`, then
  `sudo btrfs balance start -dusage=0 /`, then `-dusage=5`, then
  `-dusage=15`. This freed 168 GB and cut metadata from 17.9 to 5.8 GB.
  WHY this shape: the obvious package, `python3-dnf-plugin-snapper`, is a
  DNF4 plugin — Fedora 44 runs dnf5, which never loads it. It sat installed
  here from 2026-07-22 to 08-20 producing exactly zero snapshots across 90
  transactions: a silent no-op that LOOKS like protection. dnf5's own
  mechanism is the generic `actions` plugin; the hook file ports upstream's
  documented snapper example, plus `-c number` (upstream's example omits it
  and would accumulate forever).
  WHY at all: `/` is btrfs, so a pre/post pair costs ~nothing and turns a
  bad kernel/mesa/dnf-update into `snapper undochange N..M` or a file
  restore instead of a reinstall. This is package-level undo, NOT a backup
  (same disk, same LUKS volume) and NOT boot-menu rollback (Fedora has no
  grub-btrfs wiring; `/.snapshots` is a plain directory in the root
  subvolume, fine for undochange/diff).
  TRAP: see the swapfile entry above — a swapfile inside the root
  subvolume makes EVERY snapshot fail with `Text file busy`. Keep
  `/swap` a subvolume of its own.
  NOTE: `snapper-timeline.timer` may be enabled by the package; it does
  nothing because `TIMELINE_CREATE="no"` — hourly snapshots are not wanted
  (dnf pairs + the one manual baseline are the whole point).
  VERIFY: `sudo snapper list` shows `pre`/`post` rows whose Description is
  a dnf command line; after `sudo dnf reinstall -y libdnf5-plugin-actions`
  a fresh pair appears. If the dnf output ever says "Creating snapshot
  failed.", read `/var/log/snapper.log` — errno 26 means a swapfile crept
  back into `/`.

### PipeWire sample rates — REVERTED same day, keep the default fixed 48 kHz
- `allowed-rates = [44100 48000 88200 96000]` was tried 2026-08-06 (let the
  graph follow content so 44.1 material reaches the DAC without a double
  resample) and REVERTED within hours: with EasyEffects in the chain, every
  graph rate switch (a 48 kHz notification joining while Spotify holds 44.1)
  produced audible crackling. Confirmed by A/B: runtime
  `pw-metadata -n settings 0 clock.force-rate 48000` stopped it instantly.
  Verdict: the double-resample cost is inaudible, the rate-switch glitches
  are not — PipeWire's fixed-48k default is correct FOR THIS MACHINE (an
  EasyEffects-free machine may judge differently).
  TRAP (still true, kept for the record): restarting pipewire kills the
  user's EasyEffects service AND can break EasyEffects' stream capture — a clean
  EasyEffects restart is required after any pipewire disruption, or output
  bypasses the DSP chain entirely ("sounds like bypass").
  VERIFY: `pw-metadata -n settings | grep allowed-rates` → no match.

### TRAP (environment-specific, NOT a setup item): Wi-Fi roam → "Server Not Found"
Diagnostic knowledge only — nothing here is applied by bootstrap or checked
by verify. Read it when the symptom shows up on a multi-AP Wi-Fi network;
skip it otherwise. Router-side settings belong to the owner's network, not
to this repo.
- SYMPTOM: on a multi-AP network (owner's case: a 2-node mesh, both nodes
  on the same 5 GHz channel) pages sometimes fail to load on first try with
  Firefox's "Server Not Found"; refresh works. Measured 2026-09-27 over
  150 s windows: 674 lookups OK, every failure within 0.3 s of a roam.
- CAUSE 1 — the roams: NetworkManager hard-codes wpa_supplicant's
  `bgscan simple:30:-65:300` for any network it has seen at >1 BSSID (string
  lives in the binary; no config knob). Below -65 dBm the supplicant scans
  every 30 s, the scan takes ~7 s, and with two equal-strength APs it flips
  after every scan → a roam every **37 s, clock-regular** (2189 roams in
  one 6-day boot). Above -65 dBm the scan interval is 300 s and the
  problem vanishes — which is why an earlier "fix" (router per-client
  steering off + powersave off, 2026-09-09) only seemed to work: the desk
  signal sat above the threshold that day.
- CAUSE 2 — the failure: each roam is a full reconnect (`disconnect from AP
  … for new auth`) = 0.33 s `NO-CARRIER` on the interface. systemd-resolved
  drops the per-link scope on carrier loss and fails the in-flight query
  at once ("No appropriate name servers or networks for name found"); with
  a global `DNS=` it instead gets `ENETDOWN` from the kernel and fails just
  as fast ("Network is down"). Everything with a retry survives the gap:
  `dig` UDP/TCP, `curl --doh-url` → 0 failures across roams, ~1.1-1.6 s late.
- NOT the cause (tested): DHCP renew on roam (a static address changed
  nothing), a missing global DNS server in resolved. TRAP inside the trap:
  the global `DNS=<home router>` drop-in tried on 2026-09-27 was NOT
  harmless — resolved queries the global scope on every network, so on a
  hotspot every lookup of a non-existent name (gcloud's metadata probe,
  npm registry fallbacks) waited ~2 minutes for the unreachable home
  router. Removed 2026-10-05. Never put a LAN address in resolved's global
  `DNS=`; per-link DNS from the connection profile is the right scope.
- WORKAROUND the owner uses: browser DNS over HTTPS — Firefox Settings →
  Privacy & Security → DNS over HTTPS → **Custom**, provider Cloudflare,
  "Always warn me if secure DNS isn't available" UNCHECKED (silent native
  fallback, needed for captive portals; pref `network.trr.mode=2`); Chrome
  `chrome://settings/security` → Use secure DNS → With → Cloudflare. The
  browser's own persistent HTTPS connection queues the query through the
  gap and answers ~1 s late. Not done: system-wide DoT in resolved
  (`DNS=1.1.1.1#cloudflare-dns.com` + `DNSOverTLS=opportunistic`) — would
  cover CLI tools too, untested. Real fixes: signal above -65 dBm at the
  desk (node placement / third node), or 802.11r — see §3a for why that
  doesn't work on this chip yet.
- DIAGNOSE: `journalctl -k -b 0 | grep -c 'for new auth'` (hundreds/day =
  bgscan ping-pong; intervals via `-o short-unix`, 37 s = bgscan).

### Already-default safety layers (verify present, don't install)
- systemd-oomd active, uresourced active, fstrim.timer enabled. These are
  Fedora Workstation defaults — just confirm after install.

---

## 2b. OS-specific — Windows

Machine: `machines/thinkpad-p14s-windows.md` (the factory Windows 11 Pro,
26H2 since 2026-10-25, in the ~95 GB dual-boot slice). Mechanics:
`os/windows/{bootstrap,verify,collect}.ps1`, per-OS dotfiles in
`dotfiles/windows/`. Written from the first Windows session (2026-10-24,
owner). ROLE of this slice: occasional use, plus Windows release builds of
the owner's Tauri apps — that is why agent CLIs and the `~/.claude` sync
were deliberately left out (see "Deliberately not done here" below), why
the Rust toolchain came in late the same day ("Rust + MSVC" below — those
items are tagged *[role]*: only for a machine that builds Windows binaries),
and why disk space (24.7 GB free at the start) drove several decisions.

**Agents: the SELECTIONS in this layer are the owner's choices for a
secondary, rarely-used slice — not Windows defaults.** What carries over to
another Windows machine (the owner's main one, or someone else's) is the
MECHANICS (package ids, traps, VERIFY lines, the Shift+Enter fix, the
ESP/BIOS finding) and the WHY. The picks themselves — Chrome as default,
no agent CLIs/`~/.claude` sync, the debloat list, Office kept — get
re-asked: show the full menu from §1/APPS.md, recommend for THAT user's
workload and disk, and expect a very different mindset (a Windows-primary
developer wants WSL2, Rust, podman; a gamer keeps Xbox). Inspiration from
the whole manifest, not a copy of this slice.

### Already native — do not port (one line each)
- **Hardware video decode (§2 VA-API)**: D3D11VA + the HEVC/AV1/VP9 Store
  extensions (preinstalled by Lenovo). Intent survives in mpv's config only
  (`hwdec=d3d11va-copy`, same reason as `vaapi-copy`).
- **zram/VM tuning, disk overflow swap, earlyoom (§2)**: Windows compresses
  memory and runs an auto-managed pagefile — leave it auto (4.75 GB here).
- **uresourced / desktop slices (§2)**: no measured starvation, nothing to tune.
- **dnf parallel downloads (§1)**: winget has no such knob; not needed.
- **GTK3 dark flag / GNOME theming (§2)**: the system dark mode reaches apps.
- **Static hostname (§2)**: already `MRA-WINDOWS` from an earlier visit.
- **RTC**: Fedora keeps the RTC in local time because of this Windows, so
  the two already agree — nothing to set (`RealTimeIsUniversal` stays unset).

### Package manager — winget, and the browser is Chrome here
- winget (ships with Windows; first-party beats scoop/choco — AGENTS.md
  alternative-picking rule). Every package id in `bootstrap.ps1` was
  re-checked with `winget show --exact` on 2026-10-24.
- Browser on THIS slice: **Chrome is the default** (owner's choice
  2026-10-24) — Firefox is not installed here. Chrome extensions come back
  through the Google account (Claude, Qudelix, TheTab.Ninja, uBO Lite,
  Bitwarden, Translate were already there). Windows refuses programmatic
  default changes: Settings → Default apps → Google Chrome → "Set default".
  VERIFY: `machine-verify` → "Chrome is the default browser" (ProgId ChromeHTML).

### Hibernation OFF (= no Fast Startup) — dual-boot hygiene + 12 GB back
- `powercfg /h off` (admin), plus `HiberbootEnabled=0` in
  `HKLM\SYSTEM\CurrentControlSet\Control\Session Manager\Power` so a later
  `powercfg /h on` doesn't silently bring Fast Startup back.
  WHY: Fast Startup is a hybrid shutdown — it left the MT7925's Bluetooth
  half-initialised for Fedora (§3a TRAP 2026-08-31) and leaves NTFS dirty
  for the other OS. Was ON at the first session. `hiberfil.sys` was
  **12.26 GB** of a 94 GB partition; nothing on this slice needs hibernate.
  Rollback: `powercfg /h on` + `HiberbootEnabled=1`.
  VERIFY: `HibernateEnabled` = 0 and `HiberbootEnabled` = 0 (machine-verify).

### System Protection — the snapper decision, translated
- `Enable-ComputerRestore C:\`, `vssadmin resize shadowstorage /for=C:
  /on=C: /maxsize=5GB`, and `upall` takes a restore point (UAC) before
  `winget upgrade --all`. WHY: §2's rule is "an undo point before every
  package transaction"; restore points are Windows' package-level undo.
  Same caveat as snapper: NOT a backup (same disk). 5 GB cap because of the
  small partition — it is a ceiling, not a reservation. Was OFF (0 points).
  Note: Windows makes at most one restore point per 24 h by default (a
  second `Checkpoint-Computer` only warns), so an `upall` within a day of
  another point — e.g. right after `bootstrap.ps1 -System` — gets none.
  `upall` and `bootstrap.ps1 -System` compare the newest point before and
  after; with no new point (or a failed/declined UAC step) they warn and ask
  before `winget` touches anything.
  VERIFY: `RPSessionInterval` = 1 under `HKLM\…\Windows NT\CurrentVersion\SystemRestore`
  (readable without admin; listing points needs admin: `Get-ComputerRestorePoint`).

### Git for Windows — line endings
- `git config --global core.autocrlf input` and `git config --global
  core.eol lf`, right after installing Git (before the first clone).
  WHY: Git for Windows' installer default is `autocrlf=true` ("checkout
  Windows-style"), which rewrites every text file to CRLF on checkout. A
  shell script checked out that way fails on Git Bash/WSL/any Linux box
  with `bad interpreter: /bin/bash^M` or `$'\r': command not found`.
  `input` = no conversion on checkout, LF normalisation on commit — files
  arrive as the repo has them and CRLF cannot leak back in even if an
  editor writes it. (`false` + `eol=lf`, the other common fix, also works
  but skips the commit-time normalisation.)
  TRAP (2026-08-21, a friend's machine running a shared repo's `.sh`): the
  global setting is per machine — it protects nobody else. Repos that mix
  platforms carry their own `.gitattributes` (`* text=auto eol=lf`,
  `*.sh text eol=lf`), which wins over any local setting; this repo has one.
  Projects that genuinely need CRLF (`.bat`/`.cmd`, legacy Windows-only
  code) declare `eol=crlf` for those paths in their `.gitattributes`.
  VERIFY: `git config --global core.autocrlf` → input; clone a repo with a
  `.sh` and `file script.sh` → "ASCII text", not "with CRLF line
  terminators".
- Applied 2026-10-24 right after `winget install Git.Git`, then
  `gitconfig.template` key by key with `git config --global` (so the line
  endings already set stay), identity asked, and `gh auth login --web` +
  `gh auth setup-git` — git authenticates through gh, no SSH key here.

### Shell — PowerShell 7 + the same CLI stack (zsh has no native port)
- Options weighed 2026-10-24 (agent's suggestion, owner chose (a)):
  (a) PowerShell 7 with starship/zoxide/fzf/atuin — native; (b) Git Bash —
  closer to zshrc, poor Windows integration; (c) WSL2 + the zsh dotfile
  verbatim — 3-5 GB and a Windows feature, too much for this slice.
- `dotfiles/windows/profile.ps1` → `$PROFILE` is the zshrc counterpart:
  starship, zoxide, PSFzf (Ctrl+T; module from PSGallery via
  `Install-Module -Force` — PSGallery itself stays Untrusted; an earlier
  bootstrap set it Trusted, `Set-PSRepository PSGallery -InstallationPolicy
  Untrusted` undoes that), atuin on Ctrl+R
  (`--disable-up-arrow`; atuin 18.24 ships a PowerShell init), PSReadLine
  inline predictions = zsh-autosuggestions, eza/bat/duf/btop4win/lazygit/nvim
  aliases. PowerShell's built-in `ls`/`cat`/`tree` aliases must be removed
  before functions of the same name take effect.
  TRAP: PSReadLine throws "predictive suggestion feature cannot be enabled…"
  when output is redirected (every agent tool call) — the option is guarded
  with `[Console]::IsOutputRedirected`.
  TRAP: with OneDrive Known Folder Move (on here), `$PROFILE` lives in
  `~\OneDrive\Belgeler\PowerShell\` — that folder is pinned always-local
  (`attrib +P -U`) so a "free up space" never makes the profile online-only.
- **Shift+Enter = new line, as in Ghostty.** Classic terminals send CR for
  both Enter and Shift+Enter, so apps can't tell them apart (the owner had
  been using PSReadLine's Ctrl+Shift+Enter). Two halves: Windows Terminal
  maps `shift+enter` to `sendInput "\u001b\r"` (a distinct key for TUI apps
  such as Claude Code), and the profile binds both `Shift+Enter` and
  `Alt+Enter` (= what ESC CR arrives as) to `AddLine`.
- **Windows Terminal instead of Ghostty** (no Windows build):
  `dotfiles/windows/windows-terminal.json` — Catppuccin Mocha scheme
  (terminal-only, same rule as §1), JetBrainsMono Nerd Font 12, padding
  10/8, opacity 96, copy-on-select, default profile = PowerShell 7.
  VERIFY: `machine-verify` checks profile, Shift+Enter binding, WT scheme/
  font/keybinding and the font files.

### Node — one LTS line, pinned
- `OpenJS.NodeJS.LTS` (24.22.1) + `winget pin add --id OpenJS.NodeJS.LTS
  --version 24.*`. WHY the pin: the LTS package id follows "current LTS";
  Node 26 becomes LTS at the end of October 2026 and `winget upgrade --all`
  would move this machine alone. APPS.md: all machines move together.
  pnpm via `pnpm.pnpm`; npm `allow-scripts` as on Fedora/Mac (npm 11).
  VERIFY: `node --version` → v24.*; `winget pin list` shows the 24.* pin.

### mpv — the player, Windows mechanics
- `shinchiro.mpv` (installs to `C:\Program Files\MPV Player`, registers
  "MPV Player" with Default Apps but NOT `.m3u8`) + `dotfiles/windows/mpv.conf`
  → `%APPDATA%\mpv\mpv.conf`: §1's deinterlace reasoning with
  `hwdec=d3d11va-copy`, `gpu-api=d3d11`, no Wayland line. `.m3u8` gets
  `mpv.file` under `HKCU\Software\Classes\.m3u8\OpenWithProgids`, so it
  shows up in "Open with" — the final "Always" click is the user's (Windows
  protects UserChoice from scripts, same as the browser default).
  VERIFY: `.mp4` UserChoice ProgId contains mpv; Shift+I in mpv shows d3d11va-copy.

### PowerToys — Awake only (the Caffeine counterpart)
- Every module off except Awake; `download_updates_automatically=false` —
  one update channel (`upall`), same decision as GNOME Software's
  `download-updates=false` in §2. Other GNOME extensions: Clipboard
  Indicator → Win+V (not wanted here), AppIndicator/Vitals/Blur/Dash to
  Dock → native or not needed, GSConnect → Phone Link (kept).
  TRAP (2026-10-24): written with PS 5.1's `Set-Content -Encoding utf8`
  (= with a BOM) the file looked right until the next PowerToys start, which
  silently reset it to defaults (14 modules on). Write it BOM-less
  (`[IO.File]::WriteAllText(..., New-Object Text.UTF8Encoding $false)`) with
  PowerToys stopped; verified to survive two restarts.
  VERIFY: PowerToys `settings.json` → enabled = Awake only.

### Debloat — what was removed and why (2026-10-24)
- Store apps removed for the current user (`Remove-AppxPackage`, list in
  `bootstrap.ps1 -Debloat`): Xbox stack, Clipchamp, Solitaire, Bing News/
  Weather, Widgets, Teams (personal), new Outlook + legacy Mail/Calendar
  (Thunderbird instead), Power Automate, Dev Home, Maps, People, Feedback
  Hub, Get Help, Microsoft 365 hub, To Do, Start Experiences, Groove/Films
  & TV, Copilot. Desktop leftovers: Adobe Genuine Service (no Adobe app),
  Logi Download Assistant (no Options+), BatteryBar (an orphan
  "remove only" entry — files were already gone).
- KEPT on purpose: Office LTSC 2024 (4.8 GB, "for now"), Phone
  Link + Cross Device, WinRAR, OneDrive (holds real files + KFM backup of
  Desktop/Documents/Pictures), driver companions (AMD, Dolby, Realtek,
  Synaptics, TrackPoint), Lenovo Vantage + System Update (BIOS, charge).
- OneDrive "free up space" instead of removal: `attrib +U -P` on Resimler/
  Belgeler (online-only, ~2 GB back), the PowerShell profile folder pinned.
  VERIFY: `attrib` on the `$PROFILE` folder shows `P` (machine-verify:
  "PS profile folder pinned always-local"; SKIP when it is not under OneDrive).
- Provisioned copies stay, so a new Windows user would get them again; a
  feature update may also restore some — re-run `bootstrap.ps1 -Debloat`
  (in Windows PowerShell 5.1: the Appx cmdlets are not native in pwsh 7).
  VERIFY: `machine-verify` → "debloat list absent" (`Get-AppxPackage` finds
  none of the `-Debloat` names for the current user).

### Sign-in — Microsoft account + Windows Hello
- Fixed 2026-10-24: the local account (passwordless auto-login — anyone who
  opened the lid was in) was converted to the owner's Microsoft account +
  PIN + fingerprint. Before, the Microsoft account was only signed into
  apps, while "only allow Windows Hello sign-in for Microsoft accounts"
  (`DevicePasswordLessBuildVersion=2`) was already on. Route (user, GUI):
  Settings → Accounts → Your info → "Sign in with a Microsoft account
  instead" (same profile folder, blank current password), then Sign-in
  options → PIN, then Fingerprint (the Synaptics reader works on Windows
  too). The Hello-only setting then gives exactly fingerprint → PIN
  fallback; the lock screen asks for fingerprint/PIN (confirmed 2026-10-25).
  VERIFY: `Get-LocalUser $env:USERNAME` → PrincipalSource MicrosoftAccount,
  and `AutoAdminLogon` under `HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Winlogon`
  absent or not 1 (machine-verify); the lock screen asks for fingerprint/PIN
  after a restart.

### Update cadence — `upcheck` / `upall` in the profile
- Channels: winget (apps + Store source), npm -g, Windows Update, Lenovo
  (Vantage; the BIOS only with a FAT32 USB key plugged in, §3a). `upcheck`
  lists all four (Windows Update via the `Microsoft.Update.Session` COM
  searcher; a failed search prints "check FAILED", never "none" — the Mac
  notifier lesson). `upall`: restore point (UAC; with no NEW point it asks
  before going on) → `winget upgrade --all` → `npm update -g` →
  opens Settings → Windows Update (installs + reboot stay a human click) →
  `machine-verify`. No weekly notifier task on this slice — occasional use.
  VERIFY: `machine-verify` → "profile defines upcheck/upall", "PowerToys:
  no auto-download" and the Node pin; `upcheck` prints all four channels and
  no "check FAILED".
- First session state: the 2026-08-31 attempt had failed (`0x80240034`);
  on 2026-10-24 the 2026-08 and then the 2026-10 cumulative installed
  (26200.9711 after one reboot — cumulative, so 09 was not needed
  separately). Order on this machine: Windows Update BEFORE a BIOS flash
  (Secure Boot dbx updates ride Windows Update first).
- Feature update **26H2** (landed 2026-10-25): from 25H2 it is an
  enablement package, not a full upgrade — it was already staged as the
  pending reboot of the 2026-10 cumulative and arrived with the next restart
  (26300.9711, no `Windows.old`, no disk change). So the release rule (wait
  for .1 / 2-3 weeks, as for Fedora and macOS) means NOT restarting: pause
  updates before a restart that must stay on the old version. TRAP: it was
  first "deferred" for ~20 GB of disk — that estimate is for a full
  upgrade, not an enablement package.

### Rust + MSVC — Windows release builds of Tauri apps (added 2026-10-24)
*[role]* items: they exist because this slice builds the owner's Tauri apps
for Windows. Offer them only to a machine with that job (`bootstrap.ps1
-Rust`; machine-verify checks them only where rustup is installed).
- *[role]* `rustup-init.exe` from static.rust-lang.org, `-y --profile minimal
  --default-toolchain stable --default-host x86_64-pc-windows-msvc` (came in
  late in the first session — dropped earlier for disk, then needed). TRAP:
  rustup-init is NOT Authenticode-signed (`NotSigned` is normal); check the
  published `.sha256` — PS 5.1's `Invoke-WebRequest` returns it as a byte
  array, so decode it first (a naive compare reads "48", the first byte).
- *[role]* Visual Studio Build Tools 2022, C++ workload: `winget install --id
  Microsoft.VisualStudio.2022.BuildTools --override "--wait --passive
  --norestart --add Microsoft.VisualStudio.Workload.VCTools
  --includeRecommended"` (UAC; brings MSVC + Windows SDK 10.0.26100). WHY:
  Rust's msvc target links with `link.exe` against the Windows SDK — Tauri's
  official Windows prerequisite; the GNU target isn't supported by Tauri.
  It asks for a restart; the first build worked without one. Payload cache
  (1.3 GB): only via the policy
  `HKLM\SOFTWARE\Policies\Microsoft\VisualStudio\Setup KeepDownloadedPayloads=0`
  (`bootstrap.ps1 -Rust` sets it; the installer drops payloads itself).
  TRAP — never hand-delete `C:\ProgramData\Microsoft\VisualStudio\Packages`
  (2026-10-24, agent's mistake; PS 5.1's `-Exclude` with `-Recurse` did not
  spare `_Instances`): `_Instances\<id>\state.json` is the installer's
  registration of the Build Tools. Without it `vswhere` lists nothing and
  rustc fails ("please ensure that Visual Studio 2017 or later … Visual C++
  option") with `cl.exe` still on disk. Recovery: delete `…\2022\BuildTools`,
  then `winget install --force` the same workload (repair needs the
  instance; the installer refuses a non-empty unknown folder).
  VERIFY: `vswhere -products * -requires Microsoft.VisualStudio.Component.VC.Tools.x86.x64`
  prints a path; `KeepDownloadedPayloads` = 0; `cargo new t; cargo run` in
  it prints Hello, world!
- *[role]* Cost measured: ~6.5 GB for both; a Tauri release `target/` ~2.9 GB;
  first release build 14.5 min here. WebView2 ships with Windows.
  TRAP (2026-10-24): a Tauri DEBUG `target/` reached 12.4 GB (17 GB an hour
  later — MSVC debug info is far bigger than on Linux) and, with Windows
  Update installing, the disk fell to 4 GB free. Safe to drop:
  `target\release` once installed, `target\debug\incremental` while no cargo
  runs, and `DISM /Online /Cleanup-Image /StartComponentCleanup` after
  cumulative updates (+7.8 GB here). On a small partition build debug with
  `CARGO_PROFILE_DEV_DEBUG=line-tables-only` and `cargo clean` after a test
  session (a project decision, not a machine one).
- *[role]* Local release builds of a project that sets `createUpdaterArtifacts: true`
  fail at the end without the signing key: pass an overlay,
  `tauri build --bundles nsis --config <file with {"bundle":{"createUpdaterArtifacts":false}}>`
  — nothing in the project changes. pnpm (winget's 12.x) honours a
  project's `packageManager` pin and switches itself.
- *[role]* mold has no PE/COFF backend — `~/.cargo/config.toml` stays absent here
  (MSVC `link.exe` is fine at this build rate; `rust-lld` is the option if
  link time ever matters).
- *[role]* **Smart App Control was ON and blocked every locally built exe**
  ("An Application Control policy has blocked this file"; CodeIntegrity
  event 3077, "did not meet the Enterprise signing level requirements").
  It has no "Run anyway" (that is SmartScreen, for downloaded files) and no
  self-signed escape — the only switch is OFF, and OFF is one-way (turning
  it back on needs a Windows reset). Owner turned it OFF 2026-10-24
  (Windows Security → App & browser control → Smart App Control); Defender,
  SmartScreen and the firewall stay on. Any Windows machine that builds its
  own binaries needs this decision — ask, never flip it silently.
  VERIFY: `VerifiedAndReputablePolicyState` = 0 under
  `HKLM\SYSTEM\CurrentControlSet\Control\CI\Policy`; `rustc --version`;
  `vswhere -requires Microsoft.VisualStudio.Component.VC.Tools.x86.x64` prints a path.

### Deliberately not done here (occasional-use slice, small disk)
- codex/opencode/agy, nvm-windows (fights the system Node), podman
  (needs WSL2), gcloud, the `~/.claude` → dot-claude-config attach (`~/.claude`
  stays local — no third machine pushing to the sync repo), Firefox +
  firefoxpwa, Discord, Steam, Unity Hub, Beekeeper, Logi Options+, KDE Connect.

## 2c. OS-specific — macOS

Machine: `machines/mbp14-macos.md` (MacBook Pro 14" M2 Pro, macOS Tahoe
26). Mechanics: `os/macos/{bootstrap,verify,collect,update-check}.sh`,
per-OS dotfiles in `dotfiles/macos/`.

History, because it explains the shape: the first macOS session
(2026-09-06) configured the machine and wrote this layer, but none of its
text reached GitHub (see AGENTS.md "push the port branch in the same
sitting"). The 2026-10-18 session found the machine configured and the
manifest empty, reconstructed the layer from the scripts that session had
left in `~/.local/bin` (`machine-verify`, `update-check`), re-verified every
item (36 PASS / 0 FAIL), and then completed it. Items marked
*(2026-09-06)* are reconstructions — their WHY is what the scripts'
comments recorded, nothing more.

### Already native — do not port (one line each, so the next port doesn't re-litigate)
- **Hardware video decode (§2 VA-API)**: VideoToolbox, nothing to
  install. The intent survives only in mpv's config (`hwdec=videotoolbox-copy`,
  same reason as `vaapi-copy` — software bwdif must see every frame).
- **zram + VM tuning, disk overflow swap, earlyoom (§2)**: macOS compresses
  memory and grows encrypted swap on its own — the "hard wall" failure class
  that justified all three doesn't exist here.
- **Desktop slices / uresourced (§2)**: QoS classes in the scheduler;
  nothing to tune, no measured starvation.
- **snapper around package transactions (§2)**: no brew equivalent. The
  closest thing — APFS local snapshots — comes with Time Machine, which has
  no destination yet (§3b open items).
- **GNOME theming discipline / GTK3 dark flag (§2)**: no equivalent
  problem; the system appearance reaches every app.
- **dnf `max_parallel_downloads` (§1)**: brew downloads in parallel already.
- **Line endings (§2b)**: Windows-only; macOS defaults are right.
- **mold (§1 Rust)**: mold has no Mach-O backend, and Apple's `ld_prime`
  is already multithreaded — `~/.cargo/config.toml` stays ABSENT. verify
  FAILs if mold rustflags ever appear there (they would break every build).

### Homebrew is the package manager *(2026-09-06)*
- Apple Silicon prefix `/opt/homebrew`; `brew shellenv` in `.zprofile` so
  login shells and GUI-launched apps see it. Formulae for the CLI stack,
  casks for apps (incl. `font-jetbrains-mono-nerd-font` for Ghostty), `mas`
  for the App Store. APPS.md's native-vs-Flatpak policy collapses here:
  every app is native, browsers are the vendor builds.
- zsh plugins come from `$(brew --prefix)/share/…` instead of
  `/usr/share/…` — that path is the only reason `dotfiles/macos/zshrc`
  exists as its own file.
  VERIFY: `brew --version`; `machine-verify` checks every CLI tool.

### `~/.zshenv` — PATH for non-interactive shells
- `dotfiles/macos/zshenv` prepends `~/.local/bin`, `~/.cargo/bin` and
  `/opt/homebrew/{bin,sbin}` (static paths, `typeset -U` dedupes).
  WHY: `ssh mra-mac <cmd>`, agent tool calls and some launchd jobs run zsh
  non-interactively, and those read ONLY `~/.zshenv` — without it brew,
  node, cargo and `~/.local/bin` (claude, agy) are invisible to remote
  commands. On a machine whose main job is being reached over SSH, that is
  the difference between `ssh mra-mac claude …` working or not. Static
  rather than `eval "$(brew shellenv)"` so no subshell pays for a brew call.
  (`.zprofile`/`.zshrc` still prepend too: `/etc/zprofile`'s `path_helper`
  reorders PATH in login shells after `.zshenv` ran.)
  VERIFY: `env -i HOME=$HOME zsh -c 'command -v brew node claude'` → three paths.

### Node + agent CLIs
- `node@24` from brew, `brew link --force` — the Active LTS line (22 is
  maintenance-only since 2025-10; the Mac started on node@22 to mirror the
  Fedora inventory's `nodejs22` and moved to 24 the same day; Fedora
  followed the same day — APPS.md "Dev runtimes": one LTS line everywhere).
  nvm from its upstream script with `PROFILE=/dev/null` (the zshrc already
  sources it) and `nvm alias default system`, so nvm never shadows the brew
  node; pnpm from brew. `npm -g` lands under `/opt/homebrew` — visible to
  non-interactive shells through `.zshenv`, unlike an nvm-managed global.
- codex + @opencode/cli (was opencode-ai) via `npm -g`; agy via its official installer
  (`curl -fsSL https://antigravity.google/cli/install.sh | bash` —
  checksum-verified, `~/.local/bin/agy`, self-updates).
  TRAP: agy's installer APPENDS `export PATH="$HOME/.local/bin:$PATH"` to
  BOTH `.zshrc` and `.zprofile` — redundant here; snapshot both files
  before and restore them after (bootstrap does).
- The Fedora npm `allow-scripts` TRAP (§2 "Update cadence") applies here
  too, with a version boundary worth knowing: the key exists only in
  npm 11+ (node 24). Under node@22's npm 10 the same command fails with
  "`allow-scripts` is not a valid npm option" and postinstalls just run —
  so the setting is needed exactly when the Node line ships npm 11.
  `npm config set allow-scripts=@opencode/cli,opencode-ai,protobufjs,re2 --location=user`.
  VERIFY: `node --version` → v24.*; `npm config get allow-scripts` lists
  opencode-ai; `codex --version`, `opencode --version`, `agy --version` answer.

### Containers — podman machine, `docker` = alias *(2026-09-06 + 2026-10-18)*
- podman runs in an `applehv` VM (`podman machine`); `DOCKER_HOST` points at
  its API socket under `$(getconf DARWIN_USER_TEMP_DIR)` — resolves the
  random `/var/folders` path without `sudo podman-mac-helper install`.
- `alias docker=podman` replaces Fedora's `podman-docker` shim. Picked over
  `brew install docker` (the real CLI against the socket): zero extra
  package. LIMIT: an alias doesn't exist for non-interactive callers — if a
  tool ever shells out to `docker` by name, switch to the real CLI.
  VERIFY: `podman machine list` → running; the `DOCKER_HOST` socket exists.

### Static hostname — same Chromium singleton-lock trap as §2 *(2026-09-06)*
- `HostName`, `LocalHostName`, `ComputerName` = `mra-mac` (`sudo scutil
  --set …` for each). With `HostName` unset, macOS derives the name from
  DHCP/Bonjour and it can change under the apps — the §2 failure mode
  verbatim.
  TRAP (2026-10-18): the 2026-09-06 session set only `HostName`.
  `LocalHostName` — the Bonjour name behind `<name>.local` — stayed
  `mRAs-MacBook-Pro`, so `ssh mra@mra-mac.local` from the ThinkPad didn't
  resolve and the first key-login test went nowhere. The three are
  separate settings; set and check all three.
  VERIFY: all three `scutil --get` → mra-mac; `dscacheutil -q host -a name
  mra-mac.local` answers.

### Touch ID for sudo *(2026-09-06)*
- `/etc/pam.d/sudo_local` from `sudo_local.template` with the `pam_tid.so`
  line uncommented — `sudo_local` survives OS updates, edits to
  `/etc/pam.d/sudo` do not. Same quirk as the ThinkPad fingerprint: an
  agent shell has no TTY, so sudo can't prompt there — hand the user a
  `! sudo …` line instead (`mas install` needs sudo since mas 7, too).
  VERIFY: `grep pam_tid /etc/pam.d/sudo_local` → uncommented.

### IINA — the mpv front-end owns video and streams *(2026-09-06)*
- IINA (mpv-based, native UI) is the default for `m3u8 mp4 mkv webm`
  (`duti -s com.colliderli.iina <ext> all`) — the Fedora trap ".m3u8 falls
  to the music app" reproduces on macOS verbatim (Music.app).
  `defaults write com.colliderli.iina useUserDefinedConfDir -bool true`
  makes IINA read `~/.config/mpv`, so one `dotfiles/macos/mpv.conf` drives
  both IINA and the `mpv` CLI: same deinterlace reasoning as §1, with
  `hwdec=videotoolbox-copy` and no Wayland context line.
  VERIFY: `duti -x m3u8` → IINA; in the `mpv` CLI Shift+i shows videotoolbox-copy.

### Update cadence — four channels, one ritual
- Channels: brew (formulae + casks `--greedy`), `softwareupdate` (macOS and
  firmware ride the same update), `npm -g`, `mas`. `upcheck`/`upall` live
  in `dotfiles/macos/zshrc`; `sudo softwareupdate -i -a -R` stays a line
  upall PRINTS (sudo + reboot — a human decision).
- Notifier: LaunchAgent `com.machine-setup.update-check` (Sun 18:00;
  `StartCalendarInterval` fires a missed run on wake — launchd's
  `Persistent=true`) → `os/macos/update-check.sh`. *(2026-09-06)*
  TRAP (found 2026-10-18): the first version sent every error to
  `/dev/null` and counted lines with `grep -c`, so a FAILED check read as
  "0". Five Sundays in a row said "Everything up to date" while 59 updates
  — including the macOS 26.7.1 security release — were pending. Fixed: it
  waits up to 5 min for the network after a wake, each channel records its
  own failure, and the notification says "check FAILED: brew macOS …"
  instead of a number. Rule for any notifier: a failed probe must never be
  indistinguishable from a clean result.
- macOS's own automatic install stays at the platform default on a normal
  Mac. On the always-on server it is turned off — a ROLE decision, see §3b
  "Updates on the server".
- Major macOS releases follow the Fedora release rule: wait for x.1 /
  2-3 weeks, and have a backup first. 2026-10-18: macOS 27.0.1 was out; the
  Mac stayed on 26.x — Xcode 27.1 only needs 26.6, so nothing forced it.
  VERIFY: `launchctl list | grep update-check`; the log line has no `FAILED=`.

### Keyboard — Linux shortcut muscle memory on a Mac (Karabiner-Elements)
- The macOS split: Cmd = app shortcuts, Ctrl = terminal control codes. It
  is cleaner than Linux in a terminal (no Ctrl+Shift+C), but every app
  shortcut moves to the thumb key. Options weighed 2026-10-18: (a) get used
  to Cmd, (b) Karabiner rules scoped away from terminals, (c) swap
  Ctrl↔Cmd in Settings → Keyboard → Modifier Keys — REJECTED (§4: it moves
  the terminal's Ctrl+C to the thumb and every Cmd shortcut to the corner).
  Chose (b) for the desk; (a) is what remote use gets anyway (VNC sends the
  Linux Super key as Cmd, and Karabiner only touches physical keyboards).
- `brew install --cask karabiner-elements` (pkg — needs sudo, so the user
  runs it), open it once, approve Driver Extensions + Input Monitoring
  (`karabiner_grabber`, `karabiner_observer`), keyboard type ANSI. Rules
  live in `dotfiles/macos/karabiner-pc-style.json` (a complex-modifications
  asset): merged into the selected profile of `~/.config/karabiner/karabiner.json`
  with jq, and copied to `assets/complex_modifications/` so the UI shows them.
  - Ctrl+A/C/F/L/N/O/P/R/S/T/V/W/X/Z (+Shift) → Cmd; Ctrl+Y → Cmd+Shift+Z.
    Ctrl+Q left out on purpose — a slip would quit the app.
  - Home/End → line start/end, Ctrl+Home/End → document start/end
    (+Shift selects); Ctrl+←/→ → word jump; Ctrl+Backspace/Delete → delete
    word. (Ctrl+←/→ were Mission Control's "switch Space" keys — outside
    terminals the rule wins.)
  - EXCLUDED apps get raw Ctrl: Ghostty, Terminal, iTerm2 (SIGINT, history
    search, delete-word…) and Screen Sharing / UTM / Windows App / Parallels
    (the remote OS decides).
  - Terminals get the LINUX TERMINAL habit instead: Ctrl+Shift+C/V → copy/
    paste, Ctrl+Shift+T/W → new/close tab (Ghostty on Fedora uses exactly
    these). Added after the first test (2026-10-18): with terminals simply
    excluded, Ctrl+C correctly interrupted but there was no Linux-style way
    to copy — "works like before" read as "not working".
- VS Code is NOT excluded (editor shortcuts are the point), but Karabiner
  can't tell its editor from its integrated terminal — there Ctrl+C would
  arrive as Cmd+C. `dotfiles/macos/vscode-keybindings.json` → VS Code's
  `keybindings.json` hands the shell its control codes back while the
  terminal has focus: Cmd+C (no selection) → `^C`, Cmd+A/L/R/W/Z → `^A ^L
  ^R ^W ^Z`. Settings Sync keeps keybindings per platform, so this never
  reaches Fedora's VS Code.
- Input sources: ABC (US) default, Turkish Q-PC second — matches the
  keyboard's printed (US) layout.
  VERIFY: `machine-verify` counts the selected profile's "PC-style" rules → 4
  (rules of your own don't count); in TextEdit Ctrl+C/V copy-paste; in Ghostty Ctrl+C interrupts `sleep 30`
  and Ctrl+Shift+C/V copy-paste.

### Claude Code on macOS — attaching `~/.claude` (owner)
- Native installer as on Fedora. `~/.claude` already existed (first launch
  creates it), so the private sync repo was attached IN PLACE: clone to a
  scratch dir, move its `.git` into `~/.claude`, `git checkout -- .` (the
  repo wins; the local `settings.json` was a subset). Sessions/history stay
  untouched — the allowlist `.gitignore` never sees them.
- Plugins: `extraKnownMarketplaces` is NOT registered automatically on a
  fresh machine — `claude plugin install x@mralabs` fails with "not found
  in marketplace". Register each first (`claude plugin marketplace add
  <owner/repo>`), then run MIGRATION.md's install loop.
  TRAP: `marketplace add` REWRITES `settings.json` — it reordered keys and
  DROPPED `autoUpdate: true` from all seven marketplaces. Afterwards
  `git -C ~/.claude checkout -- settings.json`; the registrations live in
  `plugins/known_marketplaces.json` and survive the restore.
- Sync: `dot-claude-sync` linked into `~/.local/bin`, run by hand before
  leaving the Mac — no launchd timer (two machines auto-pushing only
  multiplies rejected pushes; pulling stays deliberate per MIGRATION.md).
- Project memory is keyed by absolute path (`-home-mra-Projects-X` on
  Fedora, `-Users-mra-Projects-X` here), so without help each machine grows
  its own diverging memory for the same project. Fix: clone projects at the
  SAME path below `$HOME` (`~/Projects/<Fedora layout>`), then run
  `link-project-memory` (in the synced `~/.claude/bin`, symmetric,
  idempotent): it symlinks this machine's `<slug>/memory` to the other
  machine's, so both share one copy. The links never enter the repo — the
  allowlist's `!/projects/*/memory/` matches directories only and git sees
  a symlink as a file (tested). Do NOT run MIGRATION.md's re-addressing
  while both machines are live — it MOVES the directories and Fedora loses
  them. TRAP from writing the script: slugs start with `-`, so `mkdir
  "$slug"` parses as an option — pass `./$slug`; the first draft also
  printed "25 linked" after 25 failures (a silent-failure twin of the
  update-check one).
  VERIFY: `git -C ~/.claude remote get-url origin` → dot-claude-config;
  `grep -c '"/home/' ~/.claude/settings.json` → 0 (§1 portable hooks);
  `link-project-memory --check` → "0 unlinked, 0 conflict(s)".

## 3a. Hardware-specific — ThinkPad P14s Gen6 AMD (`thinkpad-p14s`)

**Nothing here auto-ports. Re-evaluate each item on new hardware.**

- **BIOS UMA frame buffer: 1 GB to iGPU** (Config → Display → Total
  Graphics Memory). History: 8 GB for local-LLM headroom → 4 GB on
  2026-08-20 after a week of memory storms (38 earlyoom kills in 12h at the
  worst) → 1 GB on 2026-10-25 (RAM is the tighter resource). WHY a small
  carve-out: AMD's ROCm "RDNA3.5 system optimization" guide
  (rocm.docs.amd.com → how-to/system-optimization/rdna3-5) recommends
  keeping the BIOS VRAM reservation small (its example: 0.5 GB) and raising
  the shared GTT limit instead — the reservation "provides little benefit
  for most workloads while permanently reducing available system memory",
  while GTT allocations are dynamic and the OS reclaims them when the GPU
  is idle. GTT still lets the iGPU map ~15 GB here (default ≈ half of RAM),
  so the local-LLM envelope survives. Fedora now sees ~30 GiB (MemTotal),
  Windows 30.6 GB with 1024 MB adapter RAM. Revert is one BIOS visit if a
  runtime ever truly needs dedicated memory.
  VERIFY: `cat /sys/class/drm/card1/device/mem_info_vram_total` →
  1073741824 (machine-verify); Windows: adapter RAM 1024 MB.
- **Qudelix 5K DAC**: WebHID over USB (not Bluetooth) for the config app;
  needs a udev rule; pipewire profile analog-stereo. Listening-chain rules
  (all three found violated 2026-08-06, together = "sounds worse than the
  Mac did"):
  - Keep the PipeWire sink pinned at **100%** — it had drifted to 91%
    (−2.37 dB digital attenuation). Do volume on the Qudelix's own
    buttons/app, never in software. DRIFT VECTOR: the keyboard volume keys
    write to the default sink, so one habitual key-press reintroduces the
    attenuation — that is how it drifts, not a bug.
    VERIFY (Qudelix connected as default):
    `wpctl get-volume @DEFAULT_AUDIO_SINK@` → 1.00.
  - (historical: while EasyEffects existed, a `bypass` autoload per device
    profile kept speaker EQ off the headphones — moot since EasyEffects' removal,
    kept as the pattern for any future system-wide DSP tool)
  - Streaming apps' settings are LOCAL per machine: after any machine move,
    re-check Spotify's "Normalize volume" (off for critical listening) and
    streaming quality (Very High) — they do not sync with the account.
  The EQ itself lives in the Qudelix's own flash — nothing to migrate.
- **Speakers: quiet by hardware, and that is FINAL — the DSP boost was
  RETIRED 2026-08-06.** ALC257 with no smart amp; ALSA already at 0.00 dB.
  An EasyEffects chain (loudness + bass_enhancer + limiter) spent two weeks
  (07-23 → 08-06) trying to buy loudness and lost the A/B: at any crackle-free
  gain it matched bypass loudness while sounding muddier — cone excursion
  is the ceiling, DSP only smears past it. EasyEffects was then removed
  entirely (see APPS.md "Removed on purpose"). Lessons kept: a limiter
  release of 5 ms grinds bass wavelengths into audible crackle (60 ms+ if
  a limiter ever returns); manual knob turns are NOT saved into presets —
  persistence lives in the preset file; keep the sink at exactly 100%
  (no EasyEffects limiter to catch over-unity clipping anymore).
- **Battery charging: the Battery-Health-Charging extension OWNS the
  thresholds — never touch GNOME Settings → Power → "Battery Charging".**
  Both write the same firmware knobs (`charge_control_{start,stop}_threshold`);
  last writer wins, and GNOME's radio doesn't recognize extension-set values
  (it shows "Maximize Charge" while firmware actually holds 80/75 — verified
  2026-08-01). Daily: Balanced (80/75). Before a long unplugged day: flip to
  Full Capacity ~1h ahead, back to Balanced when re-docked. Maximum Lifespan
  (~60%) exists for weeks-long docked stretches — optional. Staying plugged
  at the cap is harmless (charge bypass). Avoid regular deep discharges below
  ~15-20%; a full 100→20→100 cycle every 2-3 months recalibrates the gauge.
  VERIFY: `cat /sys/class/power_supply/BAT0/charge_control_end_threshold` → 80.
  Windows side (2026-10-24): the same firmware knobs are set from Lenovo
  Vantage → Device → Power → Battery Charge Threshold, start 75 / stop 80
  — matching the extension's Balanced, so whichever OS writes last writes
  the same values (the 2026-08-31 "charged to 100%" visit predates it).
  VERIFY (Windows): `HKLM\SOFTWARE\WOW6432Node\Lenovo\PWRMGRV\ConfKeys\Data\<battery-id>`
  → `ChargeStopPercentage` 80, `ChargeStartPercentage` 75 (machine-verify).
- **MT7925 Bluetooth dead after a Windows visit (TRAP, 2026-08-31)**: the
  Wi-Fi/BT combo chip's Bluetooth half is a USB function (`0e8d:e025`);
  on three consecutive warm boots its firmware handshake timed out —
  `Bluetooth: hci0: Execution of wmt command timed out` /
  `Failed to send wmt func ctrl (-110)` — so `hci0` existed but never
  registered (`bluetoothctl list` empty, GNOME toggle inert, rfkill clean,
  bluetoothd fine). Warm reboots don't cut power to the chip, so the bad
  state survived them. First seen right after a Windows session (the same
  visit also charged the battery to 100% past the 80% cap); the boots after
  the earlier Windows visits were clean, so the trigger is likely Windows'
  hybrid shutdown (Fast Startup) or a Windows BT driver update leaving the
  chip half-initialised — keep Fast Startup OFF on the Windows side
  (it was still ON until 2026-10-24; now off via hibernation off, §2b).
  2026-10-25: the same timeout followed a BIOS flash from Windows with Fast
  Startup already OFF — a firmware flash is a trigger too; the full
  power-off fixed it.
  FIX: a **full power-off** (not a reboot) — after it the log shows
  `hci0: Device setup in … usecs` with no wmt line, and the controller
  registers first try. Reloading the driver
  (`sudo modprobe -r btusb btmtk && sudo modprobe btusb`) is only a
  band-aid: it brought Bluetooth up on 2026-08-31 but the controller stayed
  degraded — the second reload still logged a wmt timeout and the mouse's
  link dropped ~3x more often than normal (11 reconnects in 28 h vs 1-4 a
  day) until the cold boot the next day. Use the reload to get through the
  day, then power off.
  VERIFY: `journalctl -k -b | grep -E 'wmt|Device setup'` → only the
  "Device setup" line; `bluetoothctl list` shows a controller; MX Master
  reconnects (`journalctl -b | grep -c 'input: Logitech MX Master'`) stay
  in the 1-4/day band.
- **MX Master stays disconnected after suspend (TRAP, 2026-10-19, twice)**:
  on resume bluetoothd logs `Controller resume`, then either nothing or
  gnome-shell's `Failed to connect device "MX Master 3S": Timeout was
  reached` — no retry follows. `bluetoothctl power off; bluetoothctl power on`
  (no sudo) brings it back first try. Local workaround on this machine, not a
  setup item: a user unit watches logind `PrepareForSleep(false)` and does
  that power-cycle when the mouse is not back after a few seconds. A
  system-sleep hook is the wrong place — it would delay the thaw while it
  waits. Drop the unit if a kernel/bluez update makes resume reconnect again.
- **MT7925 Wi-Fi: 802.11r fast roaming is negotiated but fails** (2026-09-27,
  kernel 7.2.5, firmware 20260813): with the mesh advertising `FT/PSK`, the
  supplicant runs the FT auth and then logs `FT: Failed to set PTK to the
  driver` / `nl80211: kernel reports: key not allowed` and falls back to a
  full reconnect — so 802.11r does NOT shorten the carrier drop described in
  §2 "Wi-Fi roam". A mac80211 patch deferring the FT key install is in
  flight upstream (Sep 2026). Leave fast roaming ON at the router; after
  kernel updates check `journalctl -b -u wpa_supplicant | grep -c 'FT: Failed'`
  (the line comes from wpa_supplicant, NOT the kernel — `journalctl -k` always
  reads 0 and once produced a false "fixed" verdict, 2026-10-12) against
  `journalctl -k -b | grep -c 'for new auth'`. When FT failures read 0 with
  roams still happening, roams have become carrier-preserving and the DoH
  workaround can be reconsidered. Still failing on every roam at kernel 7.2.9
  (2026-10-13: 59 roams, 59 failures).
- **BIOS updates on the 100 MB ESP: plug in a FAT32 USB key, then run the
  Windows updater** (worked 2026-10-25, 1.19 → 1.22). The ESP is the 100 MB
  one Windows created at the factory (`nvme0n1p1`, ~45 MB free) and the
  system-firmware capsule (66.3 MB) does not fit. Recipe: Windows Update
  first (Secure Boot dbx updates ride it), then a FAT32 key with ≥128 MB
  free plugged in, on AC, Vantage → System Update → BIOS update → restart.
  With the key present the updater stages the capsule on the KEY
  (`EFI\Capsule\BIOS.CAP`, 69,570,640 bytes = the package's
  `$0AR2X00.SC1`, deleted by the firmware after the flash); the restart
  flashes with no boot menu — BIOS R2XET42W (1.22), EC 1.12 in the same
  run; several automatic restarts are normal, don't power off. ESP (44.5 MB
  free), firmware boot order (Fedora first) and Secure Boot state stayed
  untouched. The key used was a hand-made flash key whose own files were
  not used, so any FAT32 key with room should do (untested).
  VERIFY (Windows): `(Get-CimInstance Win32_BIOS).SMBIOSBIOSVersion` shows
  the new version and the System Firmware device has no problem code
  (`LastAttemptStatus` 0) — never the Windows Update history (TRAP below).
  TRAP (2026-09-28): `fwupdmgr update` → "/boot/efi does not have
  sufficient space", device left `Update State: Failed`, re-offered by
  `upall` weekly — answer `n`. Enlarging the ESP means moving the MSR +
  Windows partitions: not worth it.
  TRAP (2026-10-24): Vantage/System Update WITHOUT a key → `Failed to save
  capsule image to ESP failed.` (`Winuptp.log` in the package folder under
  `…\LenovoSystemUpdateAddin\session\Repository\`).
  TRAP (2026-10-24): Windows Update's "Lenovo Ltd. Firmware Driver Update
  (1.22.0.0)" reported "installed" and flashed nothing (problem code 10,
  `LastAttemptStatus` 0xC0000058).
  TRAP (2026-10-25): booting Lenovo's BIOS-flash USB key (F12 → USB HDD)
  ended in a generic red error, nothing flashed; its `mkusbkey.bat` 1.01
  also aborts after the first file (it copies `SHELLFLASH.EFI`, the package
  ships `ShellFlash64.efi`).
  Firmware for other devices (fingerprint, dock, NVMe…) still goes through
  fwupd fine — only the system-firmware capsule hits the limit. Read the
  WHOLE chain before skipping one: 0.1.22 alone only touches a touch-panel
  list, but it is cumulative and the 0.1.21 it carries is Urgency High with
  a security fix.
- **Fingerprint reader**: enrolled for sudo. Quirk: sudo inside embedded
  terminals/AI sessions may lack a TTY for password fallback — run sudo
  commands in a real terminal window.
- **NPU (XDNA2)**: Lemonade stack serves local models on localhost:13305.
  Good for small/fast tasks; RAM is the model-size ceiling, not TOPS.
- Thermal envelope reference (healthy): idle ~45-52°C, fan off or ~2400 RPM;
  full-core rustc ~82°C / 4990 RPM is NORMAL (throttle at 95+). Fan hysteresis:
  spins up fast, ramps down slowly — a loud fan minutes after load ended is
  soak, not a problem.

## 3b. Hardware-specific — MacBook Pro 14" M2 Pro (`mbp14`)

**Nothing here auto-ports.** This machine has a ROLE as much as hardware:
an always-on home server that is also a desk machine (own desk, monitor,
Magic Keyboard + Magic Mouse). Remote jobs: SSH and Screen Sharing from the
ThinkPad (usually on the same home LAN), iOS-simulator testing, overflow
compute/RAM for agent sessions, Home Assistant OS in a UTM VM (the
house's devices; "UTM VM at login" below), and a self-hosted GitHub
Actions runner for headless macOS builds ("GitHub Actions runner" below). Items below are tagged
*[role]* where they follow from being a server rather than from the
hardware — if the Mac ever goes back to being a plain laptop, those are the
ones to revisit.

**[role] items are the OWNER's choice for THIS machine — never a default.**
Agents don't offer them to non-owners or on the owner's other Macs unless
the user describes the same role (always-on, reached remotely). Mechanics
follow the same line: `os/macos/bootstrap.sh` applies them only with
`--server`, which also writes `server` into `~/.config/machine-setup/roles`;
`os/macos/verify.sh` checks them only where that marker exists, so a plain
Mac never FAILs a server check.

### Power — always on *(2026-09-06)*
- *[role]* `sudo pmset -c sleep 0 womp 1`: never sleeps on AC, wakes for
  network; the DISPLAY still sleeps (10 min) and the desk use is unaffected.
  `autorestart` (power-loss restart) is an Intel-era SMC knob — Apple
  Silicon doesn't expose it (`pmset -g cap`), and the battery rides through
  short outages anyway.
- Lid: with no external display attached, a closed lid still sleeps the
  machine regardless of `sleep 0` — keep the lid open when the monitor is
  unplugged.
- Charge limit 80% (Settings → Battery → Charging) — the battery lives on
  AC. No CLI read-back; verify by eye: on AC at 80% `pmset -g batt` says
  "not charging".
  VERIFY: `pmset -g custom` AC block → `sleep 0`, `womp 1`.

### Remote access — LAN first, Tailscale when away
- *[role]* **Remote Login (SSH) + Screen Sharing** on via Settings →
  General → Sharing (the CLI route, `systemsetup -setremotelogin`, wants
  Full Disk Access for the terminal — the toggle is one click). From the
  ThinkPad on the same LAN: `ssh mra@mra-mac.local`; Screen Sharing from
  Linux = any VNC client to `mra-mac.local:5900` with the macOS account.
  (Remote keyboard: the Linux Super key arrives as Cmd — Super+C copies.
  Karabiner rules (§2c) only touch the physical keyboard, not VNC input.)
- *[role]* **SSH: keys only.** The ThinkPad's public key came from GitHub
  instead of a copy-paste between machines: `gh auth refresh -s
  read:public_key`, then `gh api user/keys` shows each key's TITLE
  (`curl github.com/<user>.keys` lists keys without titles) — only the key
  titled `mra-fedora` went into `~/.ssh/authorized_keys` (700/600 perms).
  Another, older key on the account was deliberately NOT authorized. Order matters: log in from the ThinkPad with the key FIRST,
  then `/etc/ssh/sshd_config.d/010-machine-setup.conf` =
  `PasswordAuthentication no` + `KbdInteractiveAuthentication no`, checked
  with `sudo sshd -t`. `010-` because sshd keeps the FIRST value it reads
  and includes `sshd_config.d/*` alphabetically — it must sort before
  macOS's own `100-macos.conf`. No restart: launchd starts sshd per
  connection. Desk login and Screen Sharing passwords are unaffected.
  Rollback: delete the file.
  VERIFY: `ssh -o PreferredAuthentications=password mra@mra-mac.local` from
  another machine → "Permission denied (publickey)".
- *[role]* **Tailscale as a system daemon, not the app**: `brew install
  tailscale` + `sudo brew services start tailscale` + `tailscale
  --socket=/var/run/tailscaled.socket up --hostname=mra-mac`. WHY: the formula's `tailscaled` is a LaunchDaemon —
  up before anyone logs in. The app variant (`tailscale-app` cask) is a
  login item, so after a reboot the box would be unreachable from outside
  until someone logs in at the desk. Cost: no menu-bar icon; `tailscale`
  CLI manages it.
- *[role]* **Brew's `tailscaled` is the only Tailscale on this Mac**
  *(2026-10-24)*: no Tailscale.app, no app that embeds its own
  `tailscaled`. WHY: on 2026-10-24 the Mac ran three — brew's (the
  tailnet, utun0), Tailscale.app's network extension (installed
  2026-10-20 to test Pylix's Full VPN mode) and Pylix's embedded daemon
  (a root LaunchDaemon, RunAtLoad + KeepAlive). Each extra one runs a
  real utun in the same 100.64.0.0/10, so a test that connects it can
  take the routes the Mac is reached by from outside, and no alarm would
  say so (the heartbeat takes the public path). With the app installed
  the plain `tailscale` CLI also talked to the app's daemon, so
  `machine-verify` FAILed "tailscale not connected" on a healthy
  tailnet. Both were removed through their own uninstall (Pylix: its
  user agent, app, root daemon and support folders; Tailscale.app:
  dragged to the Trash, which removes the network extension at the next
  restart). Testing an app that brings its own Tailscale happens in a
  macOS VM, never on the host. Scripts never rely on the CLI's default
  socket: they pass `--socket=/var/run/tailscaled.socket` (brew's).
  VERIFY: `machine-verify` → "tailscale up (100.x)" and "no other
  Tailscale on this Mac" (any `tailscaled` not under
  `$(brew --prefix)/opt/tailscale`, a Tailscale.app process, or an
  activated `io.tailscale.*` system extension FAILs).
- *[role]* **FileVault + unattended reboots**: FileVault stays on; after a
  reboot the Mac waits at the pre-boot unlock screen with no network
  services. macOS 26 unlocks FileVault over SSH when Remote Login is on —
  TESTED 2026-10-18 on the 26.7.1 update restart: `ssh mra@mra-mac.local`
  from the ThinkPad while the Mac sat at the unlock screen unlocked it.
  LAN only (Tailscale isn't up pre-boot). Expect it to ask for the
  account password rather than use the key: `~/.ssh/authorized_keys` and
  the keys-only drop-in live on the encrypted volume (not recorded in the
  test — note it on the next reboot). Fallback for planned restarts when away: `sudo fdesetup
  authrestart` (one restart that skips the unlock prompt).
- *[role]* **Tailscale field test** (2026-10-18): SSH worked from the
  ThinkPad over the LAN, over Tailscale on the LAN, and over Tailscale with
  the ThinkPad on a phone hotspot (outside the home network).
- *[role]* **podman machine at login**: after the 26.7.1 restart the VM
  stayed stopped (`DOCKER_HOST` had no socket). LaunchAgent
  `com.machine-setup.podman-machine` (`os/macos/assets/`) runs `podman
  machine start` once per login, with `AbandonProcessGroup=true`.
  TRAP: without that key launchd kills the job's whole process group when
  `podman machine start` exits — the VM included. The first version logged
  "started successfully" and left nothing running. Cost: the VM holds ~2 GB RAM + 5 vCPU
  shares all the time — fine on 16 GB; containers come back with the box.
- *[role]* **UTM VM at login** *(2026-10-18)*: Home Assistant OS
  (`haos_generic-aarch64`, QEMU backend with the hypervisor — virtualized,
  not emulated; UEFI, VirtIO disk, 4 GB RAM, 2 cores, no display) bridged to
  `en0`. LaunchAgent `com.machine-setup.utm-vm` (`os/macos/assets/`) runs
  `os/macos/utm-ha-watchdog.sh` (linked as `~/.local/bin/utm-ha-watchdog`)
  at login and every 120 s: when `utm-vms` says the VM is `stopped` (UTM
  quit counts), or does not list it while UTM is quit, `utmctl start "Home
  Assistant"`, which
  launches UTM itself; `started`/`unknown` are left alone. It only ever
  starts this one VM — never another VM, never a stop or a quit — and logs
  each start to `~/Library/Logs/machine-setup-utm-vm.log`. Why the interval
  *(2026-10-23)*: on 2026-10-22 UTM was quit by accident while the session
  stayed logged in, and the login-only agent of the time left HA down until
  someone started it by hand. A deliberate stop is undone within 2 minutes:
  `launchctl bootout` the agent first. A user app, so it needs the console
  session: an update restart
  logs in by itself, an unplanned one waits at FileVault (and the heartbeat
  alarms). TESTED 2026-10-18: `sudo fdesetup authrestart` skips the
  FileVault screen but stops at the LOGIN WINDOW (no session, no VM until
  someone logs in — desk or Screen Sharing); after the login the VM was
  serving in ~20 s. Lock screen and display sleep keep the session, so
  only a restart needs a login. Owner's choice: keep UTM and log in once
  per restart, rather than a root QEMU LaunchDaemon that needs no login.
  Cost: 4 GB RAM next to podman's 2 GB.
  TRAPS (measured): (1) a cask-installed UTM keeps its quarantine flag until
  it is opened ONCE on the screen (Gatekeeper "Open"); until then every
  AppleEvent to it — `utmctl`, `osascript` over SSH — hangs and ends in
  "AppleEvent timed out (-1712)". (2) `utmctl` from the LaunchAgent and
  `osascript` from an SSH session each ask once on the screen for
  Automation permission (Privacy & Security → Automation). After those, the
  VM can be created (`make new virtual machine` AppleScript), changed and
  started entirely over SSH. (3) Bridged to Wi-Fi, macOS rewrites the
  guest's MAC to the Mac's own on the air: the LAN sees both addresses with
  one MAC, so a router DHCP reservation cannot single out the VM — the
  guest takes a static address inside it instead.
  **Quitting UTM by accident** *(2026-10-23, read in UTM 5.0.8's
  `AppDelegate.swift`)*: with VMs running, Quit follows "Running VMs on
  quit" (`QuitRunningVirtualMachinesPolicy`); the default, Save State,
  saves every VM and quits WITHOUT asking — the "Quitting UTM will kill all
  running VMs" dialog shows only when saving fails. UTM has no setting that
  asks first. So `bootstrap.sh --server` moves "Quit UTM" off ⌘Q to ⌃⌥⇧⌘Q
  (`defaults write com.utmapp.UTM NSUserKeyEquivalents -dict-add "Quit UTM"
  '@~^$q'`, the App Shortcuts setting; read at UTM's next launch); the menu
  item still quits. Owner's choice over hiding the Dock icon
  (`HideDockIcon`: no Dock icon, no menu bar, not in ⌘Tab — also stops ⌘Q,
  but changes how UTM is reached).
  VERIFY: the agent is loaded with `run interval = 120 seconds`
  (`launchctl print gui/$UID/com.machine-setup.utm-vm`), the VM is
  `started`, and `defaults read com.utmapp.UTM NSUserKeyEquivalents` shows
  `"Quit UTM" = "@~^$q"` (machine-verify checks all three).
  The VM's own setup (address, backups, integrations) lives with its owner's
  runbook, not here.
- *[role]* **UTM VM state** *(2026-10-23)*: `os/macos/utm-vms.sh`, linked
  as `~/.local/bin/utm-vms` by `bootstrap.sh --server`, prints one
  tab-separated line per VM: `name  started|stopped|unknown  started_at`
  (epoch of the VM's QEMU process, matched by its `/<name>.utm/` bundle path
  in `ps`; stable across runs). It only reads. The names come from
  `utmctl list` and are kept in `~/.cache/utm-vms/names`; with UTM quit
  every VM is `stopped` and utmctl is never called (telling UTM anything
  launches it); utmctl runs under a 15 s alarm, and a timeout prints
  `unknown` and exits 1. TRAP (measured 2026-10-23): from a LaunchAgent,
  macOS refuses to list UTM's container (`~/Library/Containers/
  com.utmapp.UTM/…/Documents`: "Operation not permitted", App Data
  protection) while the same `ls` over SSH works, so the bundle folder is
  only the first-run fallback; utmctl itself works from a LaunchAgent.
  Jobs that report or watch the VMs call it instead of talking to UTM each
  their own way. VERIFY: `utm-vms` lists `Home Assistant  started  <epoch>`
  (machine-verify checks it).
- *[role]* **tmux** for every long remote session (Claude Code included):
  an SSH drop kills the shell, not the tmux session — `tmux new -As main`.
  VERIFY: `nc -z localhost 22` and `:5900` succeed; `tailscale
  --socket=/var/run/tailscaled.socket status` lists mra-mac online.

### Updates on the server
- *[role]* macOS automatic INSTALL off
  (`sudo defaults write /Library/Preferences/com.apple.SoftwareUpdate
  AutomaticallyInstallMacOSUpdates -bool false`); Security Responses /
  XProtect (`CriticalUpdateInstall`, `ConfigDataInstall`) stay automatic.
  WHY: an unannounced restart is an outage on an always-on box (and lands
  at the FileVault unlock screen), and one channel should own updates —
  `upall`, the same decision as GNOME Software's `download-updates=false`
  in §2. Rollback: the same command with `true`.
  VERIFY: `AutomaticallyInstallMacOSUpdates` → 0, `CriticalUpdateInstall` → 1.

### iOS app testing — Xcode + Simulator
- *[role]* Xcode from the App Store (`sudo mas install 497799835` — mas 7
  needs sudo, so the user runs it, or the App Store button), then
  `sudo xcode-select -s /Applications/Xcode.app && sudo xcodebuild
  -license accept && sudo xcodebuild -runFirstLaunch` (one line, silent
  until "Install Succeeded"). Command Line Tools alone have no simulator.
  Xcode 27.1 (2026-10-15) needs macOS 26.6 — no OS upgrade required.
  TRAP: Xcode 27.1's first launch ALREADY brought the matching iOS 27.1
  simulator runtime; the `xcodebuild -downloadPlatform iOS` run afterwards
  fetched iOS 27.0 on top (+8 GB). Check `xcrun simctl list runtimes`
  first and download only when it lists no iOS runtime.
- Rust targets `aarch64-apple-ios` + `aarch64-apple-ios-sim` (cheap; Tauri
  mobile / Rust-on-iOS testing).
  VERIFY: `xcode-select -p` → `/Applications/Xcode.app/…`; `xcrun simctl
  list runtimes` shows an iOS runtime.

### Peripherals at this desk
- **Magic Mouse secondary click**: off by default (`MouseButtonMode =
  OneButton` — "right-click doesn't work"). `defaults write
  com.apple.AppleMultitouchMouse MouseButtonMode -string TwoButton` (+ the
  same key in `com.apple.driver.AppleBluetoothMultitouch.mouse`);
  reconnect the mouse if it doesn't take at once.
- **Scroll direction**: "natural" OFF — kept, it matches the Fedora mouse
  habit. On macOS ONE switch (`com.apple.swipescrolldirection`) covers
  mouse and trackpad; there is no per-device setting without extra tools.
- No Logi Options+ (the MX Master stays at the ThinkPad desk).
  VERIFY: `defaults read com.apple.AppleMultitouchMouse MouseButtonMode` → TwoButton.

### Health — heartbeat, memory, disk (the box can't report its own death)
- *[role]* `os/macos/health-check.sh` every 5 min as a LaunchDaemon with
  `UserName` (runs with nobody logged in at the desk, from the moment
  FileVault is unlocked). It pings a dead-man's-switch receiver — an **Uptime Kuma Push
  monitor** (URL contains `/api/push/` → `status=up|down&msg=`) or a
  **healthchecks.io** check (POST to URL / `URL/fail`); period 5 min, ~10.5 min
  grace: when the pings STOP — machine off, frozen, offline, waiting
  at the FileVault screen — the service alerts the phone. Ping URL in
  `~/.config/machine-setup/healthcheck-url` (600; a token, never the repo).
  WHY an outside service: everything on the Mac — notifications included —
  dies with the Mac, and at a headless box nobody sees a desktop toast. A
  plain push service (ntfy) is not enough on its own: it can only speak
  while the Mac is alive; the receiver must notice SILENCE. It must also be
  reachable from the Mac (a public `/api/push/` path or the tailnet).
  **mra-mac's receiver (2026-10-18):** the Uptime Kuma on mra-server, Push
  monitor `mra-mac` (330 s — the 5-minute period + 30 s, since Kuma re-arms
  its check at last push + interval + 1 s; 1 retry; alarms to the phone by
  ntfy and mRA OS),
  through its public push path — not the tailnet, so the Mac's state is
  known even when the box ↔ home link is down. Monitor, URL form, alarm
  tests and what to do on an alarm: mra-server `docs/49-mra-mac.md` §3
  (private repo).
- Same run, trend + alerts: one line per run in
  `~/Library/Logs/machine-setup-health.log` (memory pressure level, free %,
  swap, disk free, Wi-Fi channel/signal, top-3 memory users; rotates at
  5 MB). Memory pressure at critical (`kern.memorystatus_vm_pressure_level`
  ≥ 4, `MEM_ALERT_LEVEL`) for 3 runs in a row (warn, 2, stays in the log
  only: 10 days of warn spells of up to 2.5 h left 37-50 % free and the Mac
  responsive, 2026-10-28), disk free < 30 GB, a FAILED weekly maintenance, or
  brew's `tailscaled` not Running (`tailnet down (<BackendState>)`, asked
  on its socket; the receiver's retry is the debounce: one bad run →
  PENDING, two → DOWN) →
  the ping goes to `/fail` with the reason as body, so the alert says WHY.
  Judge memory by PRESSURE, never by "used" or swap size — the §2 zram rule
  holds here too. `DISK_FLOOR_GB=1000 health-check` exercises the alert path;
  `MEM_ALERT_LEVEL=1`, three runs back to back, the memory one.
  VERIFY: `machine-verify` → daemon installed, URL present, last log line
  < 15 min old with `ping=ok`.

### Disk maintenance — weekly
- *[role]* `os/macos/maintenance.sh`, Sunday 04:00, same daemon pattern:
  `simctl delete unavailable`, Xcode DerivedData folders untouched 30+ days,
  `brew cleanup -s --prune=30`, `podman image prune -f` (DANGLING images
  only — never containers, volumes or tagged images: those may hold
  someone's data). One line per run with GB freed; a failed step
  writes `FAILED=<step>`, which the health check turns into an alert.
  VERIFY: `tail -1 ~/Library/Logs/machine-setup-maintenance.log` → no `FAILED=`.

### GitHub Actions runner *(2026-10-19)*
- *[role]* A self-hosted runner (`actions/runner`, auto-update on) runs
  headless macOS CI and release jobs here instead of on hosted macOS runners
  (10× minutes for private repos). It runs as its own user, **`ghrunner`**:
  not an admin, no sudo, no SecureToken (cannot unlock FileVault), a random
  password nobody keeps, no SSH key, hidden from the login window. The owner's
  home goes to `700`: macOS creates homes `750` with group `staff`, and every
  new user is in `staff`, so a job could otherwise read `~/Projects`.
- *[role]* LaunchDaemon `com.machine-setup.github-runner`
  (`os/macos/assets/`, `UserName`, `SessionCreate`, `KeepAlive` on a failed
  exit only — `run.sh` loops over updates itself and exits 0 on a terminal
  error, which must stop and alarm, not restart every 10 s): up from the
  moment FileVault is unlocked, nobody logged in. NOT GitHub's `svc.sh` — on
  macOS it installs a LaunchAgent, which runs only during a login. The plist
  sets `HOME`, `PATH` (rustup in `~/.cargo/bin`, Homebrew) and `LANG`, which
  launchd does not; `config.sh` must run with the same `PATH` (it records it
  in `.path`). `SessionCreate` gives jobs a security session, which
  `security`/`codesign` need for a temporary keychain outside a login.
- *[role]* Job-completed hook `os/macos/github-runner-job-completed.sh`
  (`ACTIONS_RUNNER_HOOK_JOB_COMPLETED`), installed as a root-owned copy in
  `/usr/local/libexec/machine-setup/` (the runner user cannot read the
  owner's home): deletes the job's checkout, every non-login keychain, any
  `.p12` (home and the user's `/tmp` files; launchd gives no `TMPDIR`), and
  resets the default keychain. The tool cache stays.
- *[role]* The health check (§3b "Health", above) alarms `github runner not running` when
  the daemon's plist is installed and no `Runner.Listener` process exists in
  two runs in a row (a self-update restart can fall in one sample).
- TRAP: on macOS every user can read every process's argv (`ps`). With a
  second user on the machine, no token on a command line: the health check
  gives curl its ping URL on stdin (`-K -`).
- Not automated in `bootstrap.sh`: a one-time, interactive sudo setup with a
  single-use registration token. This Mac's steps, the org it serves and its
  security rules: mra-server `docs/52-mac-runner.md` (private repo).
  VERIFY: `sudo launchctl print system/com.machine-setup.github-runner` →
  `state = running`; `sysadminctl -secureTokenStatus ghrunner` → DISABLED;
  `stat -f %Sp ~` → `drwx------`.

### Decided for now
- **No UPS** (2026-10-18, accepted): the battery covers short outages; a
  long one shuts the Mac down, and it stays at the FileVault screen —
  unlockable from the LAN only — until someone home unlocks it. The
  heartbeat makes that state visible instead of silent.
- **No static IP for the Mac**: SSH/Screen Sharing find the Mac by NAME
  (`mra-mac.local`, Tailscale `mra-mac`), so an address change breaks
  nothing. The devices in the house talk to the Home Assistant VM, not to
  the Mac, and the VM keeps a static address of its own (trap (3) above).
- **Wi-Fi, not Ethernet**: no cable run to this desk. Measured 2026-10-18
  over 10 min (484 samples, 1 s apart): 2 single ping losses to the router
  (0.4 %), 0 DNS failures, channel 40 / 5 GHz throughout (no roam), signal
  -53…-61 dBm — clear of the -65 dBm bgscan threshold behind the Fedora
  roam trap (§2). The health log records channel + signal every 5 min, so
  a roaming or fading link shows up there long-term.
  Reference test: `ping -c1 -t1 <router>` + `host github.com` once a second.

### Open items (decided to revisit, not forgotten)
- **Time Machine**: no destination. Wanted before the macOS 27 upgrade at
  the latest; waits for an external disk. (Home Assistant's data lives in
  the VM and backs itself up off the Mac, so it does not wait on this.)
- **macOS 27**: wait for 27.1 (§2c "Update cadence").

---

## 4. Deliberately NOT done

- **Shared cargo target-dir** (`CARGO_TARGET_DIR`): cargo takes a coarse lock
  on the build dir → parallel builds from multiple AI-agent sessions would
  SERIALIZE. Bad fit for a multi-agent workflow. Revisit only if disk < 50 GB
  free or a second Rust project appears.
- **`[build] jobs = N` cap**: deferred. Try mold first; cap parallelism only
  if heat still bothers after.
- **TLP**: conflicts with power-profiles-daemon + amd-pstate EPP. ppd works.
- **Custom kernels (CachyOS etc.)**: maintenance cost > benefit on a
  LUKS + Secure Boot machine.
- **preload, zswap, noatime**: obsolete / conflicts with zram / unmeasurable.
- **Disk swapfile**: considered twice. Rejected in favor of zram tuning above —
  the tuning addressed the measured mechanism directly; a swapfile would only
  have absorbed overflow. Reconsider only if thrashing recurs WITH the tuning.
- **system76-scheduler / ananicy-cpp**: no measured UI starvation during
  builds. Install ananicy-cpp only if that complaint actually appears.
- **Power profile stays `balanced`**: power-saver would mask load problems
  instead of fixing them (the real fixes were VA-API + app-level).
- **macOS application firewall (mbp14)**: left off (2026-10-18). The Mac
  sits behind the home router's NAT and its whole job is accepting SSH /
  Screen Sharing — the app firewall would only add allow-exceptions for
  exactly those, protecting nothing else that is listening. Revisit if it
  ever joins an untrusted network.
- **Swapping Ctrl↔Cmd in System Settings (macOS)**: rejected for Linux
  muscle memory — it moves the terminal's Ctrl+C onto the thumb key and
  every macOS Cmd shortcut into the corner; both worlds break. Karabiner
  rules scoped away from terminals do the job instead (§2c).
- **Browser extensions on the Mac, by setup**: not installed by the agent —
  Firefox Sync / the Google account bring them back on sign-in (APPS.md
  stays the decision record).
- **Steam, Logi Options+, PWAs on the Mac**: not wanted there (no gaming on
  the server; Apple peripherals at that desk; PWAs set up by hand if ever
  needed).
