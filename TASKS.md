# j127 bring-up ledger — 2026-12-14

Device: iPad Pro 9.7-inch (Wi-Fi), j127, A9X S8001, iPadOS 13.3, ECID 000e496e00f82226.
Host: M5 Ultra; USB-C-to-Lightning for the checkra1n route.
Goal: Linux RAM hardware evidence, then Omarchy A desktop, then the animated-skelly-web app (Wi-Fi, Bluetooth, microphone).
Legend: DONE · CODE (change committed, not verified) · BUILD (payload being built) · OPEN · BLOCKED.

| ID | Item | Owner | Status | Evidence / next | Blocker |
|---|---|---|---|---|---|
| J127-01 | Board data from RAM hardware-check | FTRST | DONE | orchard e758cc51; docs/compatibility regenerated; j127 row Wi-Fi ✅, Charges ✅, Rotation ✅, Battery/Display/Motion/Storage ✅; Bluetooth/Sound/Sleep 🤔; GPU/Mic ❌ | – |
| J127-02 | Headset-mic capture (CS42L83 HS) | FTRST | CODE + BUILT, PCM PENDING | linux 1a04fffb7: mca0 gets RX SmartIO 0x29 (`dmas = <&sio 0x28>, <&sio 0x29>; dma-names = "tx", "rx"`); DTB 91c90390 confirms tx/rx; payload 73795298 built 13:02 | fresh boot to prove pcmC0D0c |
| J127-03 | Built-in hardware microphone | FTRST | CODE + BUILT, PCM PENDING | sound_mics card dropped (shared mca0/jack_codec gave ASoC -19); built-in Jack HS input is captured through the Headphones card "Headset Mic" route; DTB 91c90390 has Headset Mic, no separate card | capture proof pending |
| J127-04 | GPU bind at boot | FTRST | DONE | run2 GPU `[PASS] powervr bound to 201000000.gpu, render node /dev/dri/renderD128`, firmware gfx-s8001.bin, autosuspend 1000 ms; boot init `exp_hw_support=1` + omarchy-a modprobe.d | – |
| J127-05 | New RAM hardware-check payload | FTRST | BUILT (audio patch) | DTB 91c90390 (mca0 tx/rx, no microphones card); `linux.bin` 73795298 (13:02, 20,500,416 B); `linux.bin.json` names 91c90390. Supersedes the run2 payload a5969c92 (booted 12:55) | fresh boot to prove pcmC0D0c |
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
