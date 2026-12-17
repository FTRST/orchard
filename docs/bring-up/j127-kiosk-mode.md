# J127 always-on / kiosk mode strategy

Status: **planning** (2026-12-17, FTRST)
Device: iPad Pro 9.7-inch Wi-Fi (j127), Omarchy A, kernel `7.3.0-rc1-orchard-apple-16k`.

## Goal

Keep the iPad usable for prolonged periods as an always-on appliance:

- Screen can go **dark / off** after an idle timeout.
- A **tap on the screen wakes it** directly to the running kiosk app.
- It **never locks, signs out, or suspends** while in kiosk mode.
- A **PIN gates exiting** the kiosk app (not waking it).
- Maintenance mode keeps the normal PIN lock screen.
- The WebRTC app runs full-screen outside a normal browser tab, later in a container.

The existing desktop PIN lock stays intact for maintenance. Kiosk mode is a separate
session/mode, not a PIN-less modification of the normal desktop lock.

## Current state (verified on the device)

| Area | Current behaviour | Evidence |
|---|---|---|
| Idle lock | `shell.json` has `idle.lock = 300`, `idle.screensaver = 0` | `/home/tablet/.config/omarchy-ipad/shell.json`; `omarchy-shell idle status` |
| Idle sequence | `ON -> GRACE (8 s) -> SETTLING (lock) -> SUSPENDING`; 5 min desktop timeout, 10 s dim warning | `omarchy-powerd` journal; `docs/power-and-lock.md` |
| Screen-off setting | None in Settings; Display has brightness/rotation only; Power has battery/profiles/CPU/GPU | `settings/DisplayPage.qml`, `settings/PowerPage.qml` |
| Lock screen | greetd autologin; session sets `OMARCHY_START_LOCKED=1`; lock screen always requires PIN | `desktop/configuration/login-session`, `plugins/lock/Service.qml` |
| PIN-less unlock | No unlock IPC; only PAM success unlocks; `lock` IPC exposes `lock/woke/isLocked/status/preview/hidePreview` | `plugins/lock/Service.qml` |
| Screen-off without lock | No state for it: `m_darken` always blocks input and requests lock; `DARK` only holds for playback/inhibitor and returns to `SETTLING` | `desktop/configuration/powerd.c` state machine |
| Wake sources | `DARK` wakes on `power`, `home`, `wake`; dark-screen touch taps are ignored | `docs/power-and-lock.md` transitions; `powerd.c` |
| Suspend | `wakeup_irq=45` wakes the tablet without a press; repeated suspend/wake while locked; NVMe/rootfs suspended breaks PIN auth | `omarchy-powerd` journal; 2026-12-17 lockout incident |
| Current workaround | `systemd-inhibit --what=sleep` (4 h) keeps it awake; powerd logs `suspend-blocked -> DARK` | live inhibitor list |
| Kiosk app | Skelly backend `:3102` and web `:3100` running; Brave installed and open; full e2e blocked on prop hardware | `TASKS.md` J127-14 |

## Design decisions

1. **Two modes, one image**
   - **Maintenance mode** (current default): desktop, PIN lock screen, normal idle/suspend once suspend/resume is fixed.
   - **Kiosk mode**: starts unlocked (`OMARCHY_START_LOCKED=0`), never requests the lock (`idle.lock=0`), runs the full-screen WebRTC kiosk app, and blanks the screen after a kiosk timeout. Exit requires the kiosk PIN inside the app; a separate maintenance escape (PIN/SSH/physical recovery) remains.

2. **Add a `blank` (screen-off-only) idle mode to `omarchy-powerd`**
   - New state or mode where idle fades the backlight to 0 and keeps the display pipeline ready, but does **not** block input, request a lock, or suspend.
   - Any touchscreen tap / Home / Power wakes to `ON` in the same unlocked session.
   - `omarchy-powerctl` gets a `blank` / `screen-off` request and a status that distinguishes `ON`, `BLANK`, `DARK` (locked), `SUSPENDING`.
   - Keep `idle-config` semantics for the normal lock path; add a kiosk/blank timeout config (`idle.blank` or `idle.kiosk`), and expose it through Settings.

3. **Wake on touch in blank mode**
   - Today `powerd` only feeds `EV_WAKE` from `power`/`home`/`wake`; touch input is only counted for activity while `ON`/`GRACE`.
   - In the new blank state, any input device event (touchscreen `BTN_TOUCH`/`ABS_MT_TRACKING_ID`, key, mouse) feeds `EV_WAKE` and lights the screen. The first tap is consumed by the wake, so it does not press a button in the kiosk app.

4. **No suspend in kiosk mode**
   - Kiosk mode holds a persistent `systemd-inhibit --what=sleep` (or powerd `no_suspend`) so the device stays awake; this is also the workaround until `wakeup_irq=45` is fixed.
   - Separately diagnose the suspend/resume wake source; once fixed, maintenance mode can keep normal suspend while kiosk mode still opts out.

5. **PIN model**
   - Normal desktop lock stays PIN-gated.
   - Kiosk starts unlocked and never locks; the kiosk app's own **Exit** action opens a PIN prompt (reuse `/etc/orchard/pin` PAM check or app-local PIN check, fail-closed, rate-limited) before returning to maintenance desktop.
   - No global "unlock without PIN" switch; this avoids leaving the maintenance desktop open.

6. **Settings UI**
   - Add a **Screen & Lock** group (Display page or a new Power/Display section):
     - `Screen off after` (`idle.blank`, e.g. 1/5/10/30 min, Never)
     - `Lock after` (`idle.lock`, existing 5 min default; Never / Stay Awake)
     - `Kiosk mode` switch (starts unlocked, never locks/suspends; PIN to exit)
   - Persist through `shell.json` (`persistShellConfig`/plugin config mutation), not by editing user JSON by hand.
   - Add regression tests to `tests/` for the config model and powerd state transitions.

## Implementation phases

### Phase 0 — Guardrails (now, low risk)
- Keep the 4 h sleep inhibitor for testing; do not change `idle.lock` yet.
- Verify `omarchy-powerd` dark path (backlight 0, screen dark, Home wake) and document `screen_off` in the catalog.
- Confirm `systemd-inhibit --what=sleep` keeps powerd in `DARK` (`suspend-blocked`) and does not interfere with the lock screen.
- Back up `/home/tablet/.config/omarchy-ipad/shell.json` before any kiosk experiment.

### Phase 1 — Settings + config
- Add `idle.blank` (and kiosk flag) to `shell.json` schema/defaults.
- Add `Screen off after`, `Lock after`, `Kiosk mode` controls to Settings; persist via shell config API.
- Tests: `tests/test_idle_settings.py` (config parsing, defaults, clamping, kiosk flag).

### Phase 2 — `omarchy-powerd` blank mode
- Add `BLANK` state (or `idle_mode=blank`) to the state machine and `omarchy-powerctl` command; update `docs/power-and-lock.md`.
- Transition: `ON --idle(blank mode)--> BLANK` (dark, no block, no lock, no suspend); `BLANK --input--> ON` (light, consume wake); `BLANK --lock/sleep-signal-->` normal lock/suspend path if requested.
- Touch/input wake handling; tests in `tests/test_powerd.py` for every reachable state and invariant.
- Deploy rebuilt `omarchy-powerd`/`omarchy-powerctl` to the iPad and verify with `omarchy-powerctl status` + journal.

### Phase 3 — Kiosk session and app
- Add a kiosk session path in `arch-ipad-login-session` (env `OMARCHY_KIOSK=1`): `OMARCHY_START_LOCKED=0`, `idle.lock=0`, `idle.blank=<kiosk timeout>`, start the full-screen kiosk app; never sign out.
- Containerized WebRTC app: embedded Chromium/Tauri/Electron (or Chromium `--kiosk` under cage/labwc) with the Skelly UI; container gets Wayland socket, PipeWire/Pulse socket, D-Bus and `/dev/dri` (or runs host-side first and containerizes after validation).
- App-level PIN exit: `Exit` button → PIN prompt → return to maintenance session; watchdog restarts the app if it crashes; no logout path for users.
- Validate microphone/WebRTC/speaker inside kiosk before declaring done.

### Phase 4 — Suspend/resume and soak
- Diagnose `wakeup_irq=45`: `/sys/power/pm_wakeup_irq`, `wakeup_count`, `suspend_stats`, `dmesg` around resume; identify whether Wi-Fi/USB/GPIO/charger wakes it.
- Fix suspend/resume or add a kiosk-mode permanent inhibit; keep maintenance mode suspend-safe.
- Soak test: 24–72 h plugged in, screen blanks on timeout, tap wakes to app, no lock screen/PIN prompt, no sign-out, Tailscale SSH alive, check battery/thermal/logs; verify maintenance PIN still works.

## Acceptance criteria

- After `idle.blank` timeout, screen is dark and backlight is 0; first touch lights it in <1 s, unlocked, kiosk app still running, no PIN prompt.
- No suspend/resume events while in kiosk mode (`journalctl -u omarchy-powerd`); no lock requests (`omarchy-shell lock status` stays unlocked).
- `systemctl`/process watchdog restarts kiosk app; Tailscale SSH remains reachable; audio/mic still work.
- Settings controls change the timeouts and persist across reboot.
- Maintenance mode still boots locked and requires the PIN; kiosk exit requires its PIN.
- Catalog: `screen_off` updated to working after blank path verified; kiosk/always-on documented.

## Risks and mitigations

- **Security:** kiosk wake is PIN-less by design; exit and maintenance escape stay PIN-gated; do not leave the normal desktop unlocked.
- **Power/thermal:** always-on with screen dark needs charging/charge-limit policy and thermal monitoring; keep `power-saver` profile, screen off, suspend disabled only in kiosk mode.
- **Suspend bug:** a permanent inhibitor hides the bug; keep a separate maintenance test path and fix `wakeup_irq=45`.
- **Display burn-in:** blank backlight rather than showing a static image for long periods.
- **Touch wake vs app input:** consume the first wake tap; test touchscreen and physical Home/Power.
- **Upstream:** changes to `powerd.c`, `powerctl.c`, `login-session`, and Settings need tests and upstream PRs; keep maintenance mode default unchanged.

## Upstream-first PR sequence

General Omarchy improvements go to `OrchardLinux/omarchy-a` `main` first; j127-specific work
stays on our fork/branches and rebases on the merged upstream.

1. **Upstream `omarchy-a` — `feat/powerd-blank-screen`** (general) — **PR #521 opened**
   (`https://github.com/OrchardLinux/omarchy-a/pull/521`, branch `feat/powerd-blank-screen`, base `main` `444fc81`)
   - Separate screen-off from locking in `omarchy-powerd`: a blank/screen-off-only idle mode that
     darkens the backlight without locking or suspending; input is held so the first touch/Home/Power
     only lights the screen. `idle.lock` still locks while blanked.
   - `omarchy-powerctl blank` and `blank-config SECONDS`; `idle.blank` config alongside `idle.lock`;
     tests in `tests/test_powerd.py` (133 pass on Linux); `docs/power-and-lock.md`.
2. **Upstream `omarchy-a` — `feat/settings-screen-lock`** (general, stacked after 1) — **PR #522 opened**
   (`https://github.com/OrchardLinux/omarchy-a/pull/522`, branch `feat/settings-screen-lock`, includes #521's commit)
   - Settings UI: **Display → Always on display** (Stay Awake) and **Screen off after** (`idle.blank`);
     **Security → Lock & PIN** with **Require PIN on wake** (`security.requirePin`, pinless lock bypass and
     startup-lock skip) and **Lock after** (`idle.lock`); shared `IdleSettingsModel.js`; persist through
     `shell.json`; tests in `tests/test_settings_layout.py` and `tests/test_lock_request_retry.py`; docs.
   - Tested on iPad before opening: 167 tests OK (`test_powerd` 133, settings, lock, idle refresh, upstream files);
     live pinless boot, pinless lock request, blank, always-on display and lock-after paths verified; Settings
     pages open with `contentReady: true`.
   - This is the general fix for the missing settings and the PIN-required gap; kiosk mode is not
     required for general users.
3. **Upstream `omarchy-a` — optional generic `Stay awake` / `Disable sleep` control** if the
   kiosk soak shows the sleep-inhibit primitive is broadly useful; keep j127-specific suspend
   workaround out of upstream unless it is a general fix.
4. **Upstream `OrchardLinux/linux` / `orchard`** — camera DTS (`s8001-j127.dts` platform-id 0x8c,
   `&isp`/`&dart_isp`), audio PR #511, GPU stable Mesa rebuild, catalog/docs sync.
5. **j127 project branch (`fork/j127-bringup` / kiosk branch)** — kiosk session
   (`OMARCHY_KIOSK=1`, `OMARCHY_START_LOCKED=0`, `idle.lock=0`, `idle.blank`), containerized
   WebRTC Skelly app, app-level PIN exit, watchdog, and j127 config; rebased after upstream merges.
   If a generic kiosk-session primitive is cleanly reusable later, upstream it separately.

Rule: upstream PRs contain only general changes + tests + docs; no j127-only paths, PINs, Skelly
app code, or device-specific workarounds. Project specifics are layered on top after the upstream
merge.

## References

- `docs/power-and-lock.md` — state machine, idle/lock/suspend transitions, wake rules.
- `desktop/configuration/powerd.c`, `desktop/configuration/powerctl.c` — daemon/CLI.
- `desktop/shell/shell/plugins/services/idle/Service.qml` — shell `idle.lock`/`idle.blank`/`idle.screensaver` -> `idle-config`/`blank-config`.
- `desktop/shell/shell/plugins/lock/Service.qml` — lock screen, PIN PAM, `OMARCHY_START_LOCKED`.
- `desktop/configuration/login-session` — greetd autologin and `OMARCHY_START_LOCKED=1`.
- `desktop/shell/shell/settings/DisplayPage.qml`, `PowerPage.qml`, `SettingsLayout.js` — current settings surfaces.
- `TASKS.md` J127-14 (Skelly e2e), J127-16 (suspend/wake loop), J127-17 (kiosk container app).
