# j127 bring-up ledger — 2026-12-14

Device: iPad Pro 9.7-inch (Wi-Fi), j127, A9X S8001, iPadOS 13.3, ECID 000e496e00f82226.
Host: M5 Ultra; USB-C-to-Lightning for the checkra1n route.
Goal: Linux RAM hardware evidence, then Omarchy A desktop, then the animated-skelly-web app (Wi-Fi, Bluetooth, microphone).
Legend: DONE · CODE (change committed, not verified) · BUILD (payload being built) · OPEN · BLOCKED.

| ID | Item | Owner | Status | Evidence / next | Blocker |
|---|---|---|---|---|---|
| J127-01 | Board data from RAM hardware-check | FTRST | DONE | orchard e758cc51; docs/compatibility regenerated; j127 row Wi-Fi ✅, Charges ✅, Rotation ✅, Battery/Display/Motion/Storage ✅; Bluetooth/Sound/Sleep 🤔; GPU/Mic ❌ | – |
| J127-02 | Headset-mic capture (CS42L83 HS) | FTRST | CODE + BUILT, PCM FAIL | linux ca3731181 headphones capture link; payload a5969c92 booted 12:55; run2 Audio `[FAIL] no capture PCM (playback-only)`, cards only Headphones/Speakers, `/dev/snd` pcmC0D0p pcmC1D0p | capture DAI link does not instantiate a PCM |
| J127-03 | Built-in hardware microphone | FTRST | CODE + BUILT, DTB TAKEN, CARD FAIL | DTB f63a7487 booted: `/proc/device-tree/sound-mics` present, name "iPad Pro Microphones"; dmesg `s8000-mca ... already bound to card "iPad Pro Headphones"`, `ASoC: failed to instantiate card -19`, `-ENODEV: parse error` | shared mca0/jack_codec DAI refused; needs separate DAI link/card instance or headset fallback |
| J127-04 | GPU bind at boot | FTRST | DONE | run2 GPU `[PASS] powervr bound to 201000000.gpu, render node /dev/dri/renderD128`, firmware gfx-s8001.bin, autosuspend 1000 ms; boot init `exp_hw_support=1` + omarchy-a modprobe.d | – |
| J127-05 | New RAM hardware-check payload | FTRST | DONE | payload a5969c92 booted in RAM 12:55; `/proc/device-tree/sound-mics` proves DTB f63a7487; report c14138b1, dmesg 6dfaa41c (`notes/j127-*-20261214-run2.txt`) | – |
| J127-06 | Omarchy A install and desktop | FTRST | PENDING | orchard install from omarchy-a; split choice; orchard launch; touch/display/GPU | after J127-05 |
| J127-07 | Bluetooth headphones test | FTRST | PENDING | Omarchy BlueZ/PipeWire: A2DP output and HFP mic; no Lightning headphones available | after J127-06 |
| J127-08 | Publish local forks | FTRST | PENDING | push `j127-bringup` in FTRST/orchard, FTRST/omarchy-a, FTRST/linux; PRs later | after verification |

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
