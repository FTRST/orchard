# j127 bring-up ledger — 2026-12-14

Device: iPad Pro 9.7-inch (Wi-Fi), j127, A9X S8001, iPadOS 13.3, ECID 000e496e00f82226.
Host: M5 Ultra; USB-C-to-Lightning for the checkra1n route.
Goal: Linux RAM hardware evidence, then Omarchy A desktop, then the animated-skelly-web app (Wi-Fi, Bluetooth, microphone).
Legend: DONE · CODE (change committed, not verified) · BUILD (payload being built) · OPEN · BLOCKED.

| ID | Item | Owner | Status | Evidence / next | Blocker |
|---|---|---|---|---|---|
| J127-01 | Board data from RAM hardware-check | FTRST | DONE | orchard e758cc51; docs/compatibility regenerated; j127 row Wi-Fi ✅, Charges ✅, Rotation ✅, Battery/Display/Motion/Storage ✅; Bluetooth/Sound/Sleep 🤔; GPU/Mic ❌ | – |
| J127-02 | Headset-mic capture (CS42L83 HS) | FTRST | DONE | linux 1a04fffb7: mca0 RX SmartIO 0x29; DTB 91c90390, payload 73795298 booted 13:03; run3 Audio `[PASS] capture PCM: pcmC0D0c` (pcm0c id `s8000-mca-cs42l42 cs42l42-0`); report 43181d4f | – |
| J127-03 | Built-in hardware microphone | FTRST | DONE | Hardware-verified capture: TCA7408 lines 2/5 high (`dmic_bclk_en`, `dmic_aop_en`), AOP line 9 low; `arecord -D hw:1,0 -f S32_LE -r 48000 -c 2`; 1 kHz speaker tone produced 1000.0 Hz peak in both channels. Driver patches in OrchardLinux/linux#511 (`s8000-mca` enables TX/SCLK for capture-only; `cs42l42` sets PWR_CTL1 bit0 on ADC PMU, clears on PMD, and drives the DMIC clock GPIOs from DT). `0x1101` is 0x7b during capture, 0xfe after; reset GPIOs low after tests to avoid suspend hang | UCM/PipeWire source + auto GPIO enable DONE in J127-11 |
| J127-04 | GPU bind at boot | FTRST | DONE | run2 GPU `[PASS] powervr bound to 201000000.gpu, render node /dev/dri/renderD128`, firmware gfx-s8001.bin, autosuspend 1000 ms; boot init `exp_hw_support=1` + omarchy-a modprobe.d | – |
| J127-05 | New RAM hardware-check payload | FTRST | DONE | DTB 91c90390, `linux.bin` 73795298 (13:02, 20,500,416 B) booted 13:03 in 13.7 s; device tree has no `sound-mics` and `/dev/snd` has pcmC0D0c, proving the RX patch; run3 report 43181d4f, dmesg 30d41c9b | – |
| J127-06 | Omarchy A install and desktop | FTRST | DONE | orchard install --ibss --no-split --yes --ssh; boot entry `omarchy-a-d12f7078`; installed kernel `7.3.0-rc1-orchard-apple-16k`; rootfs ext4 rw; SSH dropbear works with Orchard + personal ed25519 keys; PAM PIN auth verified | – |
| J127-07 | Bluetooth headphones test | FTRST | PENDING | Omarchy BlueZ/PipeWire: A2DP output and HFP mic; no Lightning headphones available | after J127-06 |
| J127-08 | Publish local forks | FTRST | PENDING | push `j127-bringup` in FTRST/orchard, FTRST/omarchy-a, FTRST/linux; PRs later | after verification |
| J127-09 | Touchscreen and buttons in RAM | FTRST | DONE | live evdev reads with the reader open before the action: event2 `ABS_MT_TRACKING_ID` (type 3, code 0x39), event0 `EV_KEY` code 0x73 = KEY_VOLUMEUP; IRQ counters Home 2, Power 11, Volume Down 5; drivers apple_z2 and gpio-keys | `hardware-check touch/keys` FAILed only because no reader was open during their 20 s windows |
| J127-10 | Lock-screen PIN auth | FTRST | DONE | `/var/lib/orchard` shipped 0700 root:root; lock screen runs PAM as user tablet, so `pam_faillock` could not reach the user-owned `pin-tally` dir and rejected the correct PIN. Fixed live with `chmod 711 /var/lib/orchard`; installer now ORs `0o011` on the parent; `pam_authenticate("omarchy-lock-password", tablet, 926010)` returns 0 Success as tablet, tally stays 0 bytes | upstream patch in `boot/initramfs/install/install_device.py` + test assertion |
| J127-11 | Built-in mic in PipeWire/UCM + auto-enable DMIC GPIOs | FTRST | DONE | PipeWire source `alsa_input.platform-sound-headphones.pro-input-0` records with no userspace GPIO helper: cs42l42 requests `cirrus,dmic-bclk-en-gpios`, `cirrus,dmic-aop-en-gpios`, `cirrus,aop-mclk-gpios` from DT and asserts them on ADC PRE_PMU / releases on POST_PMD. Hardware: TCA7408 `05:27` while recording, `05:03` after PCM close; PWR_CTL1 `0x1101` is `0x13` (bit0 set) during capture and `0xfe` after. Desktop app `org.omarchy.mictest` records/plays and was verified in a screenshot. PRs: OrchardLinux/linux#511 (driver+DTS), OrchardLinux/omarchy-a#516 (desktop app), OrchardLinux/orchard#940 (catalog audio status). Follow-up: DMIC bypasses the ADC volume register (0x1d03 at 0/0x0c gives the same level), so the mic is quiet at PipeWire 100%; the app now raises the PipeWire source to 150% (+10.6 dB software gain) and routes playback explicitly to the speaker sink (the CS42L83 Headphones sink is phantom when no jack is present) | desktop app live; auto GPIO verified |
| J127-12 | Hardware H.265 decode | FTRST | DONE | GStreamer `v4l2slh265dec` on `/dev/video0` (apple-vxd, S265 -> NV12): 30/30 320x240 and 10/10 1280x720 frames bit-exact vs FFmpeg software decode; 10 720p frames decoded in 49 ms; no kernel errors | – |
| J127-13 | GPU probe / GPU desktop | FTRST | DONE | `DRM_IOCTL_PVR_DEV_QUERY` on `/dev/dri/renderD128` reports BVNC 9.13.12.1, 3 phantoms; `gpu-probe` PASSes on Zink/Vulkan 1.2 with `mesa-dev 1:27.0.0.15.233707.g01c4f6e791f-1` (includes mesa#151 A9X device info; stable `mesa 1:27.0.0.15-1` predates it and fails); after reboot login-session logs `GPU desktop after 0.3 s: GPU-PROBE PASS renderer=zink ... PowerVR Apple A9X`, display cannot import GPU buffer so compositor copies frames | – |
| J127-14 | Skelly e2e stack on the iPad (backend + web console) | FTRST | IN PROGRESS | Replaced the Pi deployment on j127: built `skelly-example-server` (Rust 1.100.1, aarch64 LinuxHost with BlueZ/PipeWire; `pkgconf`, `dbus`, `expect`, `espeak-ng` installed) and `animated-skelly-web` (Next.js 15 standalone, Node 22.24.0). systemd units `skelly-backend.service` (:3102) and `skelly-web.service` (:3100) enabled/running. Checks with no prop: `/health` ok, `/status` UNKNOWN, `/setup` → `Animated Skelly not advertising` after ~15 s without crashing, `/scan` returns LE devices, `/api/ultravox/call` creates an agent call and hangup ends it, `/` returns 200. Test URL on iPad: `http://localhost:3100` (secure context for WebRTC). README at `/home/tablet/skelly/README-j127.md`. Blocked only on prop hardware for the full BLE/A2DP test; kiosk-mode container planned after e2e passes | – |
| J127-15 | Cameras (ISP + rear/front) | FTRST | IN PROGRESS | NOT WORKING on installed J127: `/dev/video0`/`/dev/video1` are `apple-vxd`; `t8010_isp` not loaded; no ISP video nodes. ADT `arm-io/isp` sensor-type read from `DeviceTree.adt` = **0x8c** (J128 is 0x8d). `s8001-j127.dts` currently omits the J128-style `&isp { apple,platform-id = <0x8c>; status = "okay"; }` and `&dart_isp { status = "okay"; }`. Firmware `apple/isp-s8000.bin` is already in `devices/j127/firmware.json`. Next: patch DTS, rebuild DTB, boot, load `t8010_isp`, verify rear/front NV12 capture | – |

## Debug commands

- Build progress: `ps -p 70831 -o pid=,etime=,%cpu=,stat=`
- Kernel output: `ls -lt /Users/256ms/linux/.orchard-out/apple-16k/output | head`
- Payload output: `ls -lt /Users/256ms/orchard/examples/hardware-check/out/apple-16k | head`
- Device state: `orchard --json devices`
- RAM shell: `orchard exec -- sh -c '...'`
- Hardware report: `orchard pull /run/hardware-check.txt <local>`
- Kernel log: `orchard pull /run/dmesg.txt <local>`

## Notes

- The hardware-check report and dmesg from the 2026-12-14 run are in `/Users/256ms/.hermes/profiles/omarchy_ipad/notes/`.
- The checkra1n route is proven on this iPad with USB-C; the USB-A Checkmate dropped before download mode, USB-C found the already-pwned download mode and booted Linux in RAM.
- Hardware-check `gpu` may still flag stale boot error lines; the live powervr bind and renderD128 are the proof.
- Hardware-check `Kernel log` FAIL on the DART line is a false positive: the line reports `error 00000000`.
