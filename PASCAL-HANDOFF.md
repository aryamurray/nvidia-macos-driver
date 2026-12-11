# Pascal (GTX 1060) on macOS 26 — handoff notes

Fork-only work. Upstream (nullmoth/nvidia-macos-driver) closes AI-written PRs, issues and comments
(AGENTS.md, CONTRIBUTING.md): never open anything upstream from this work. The `upstream` remote's push URL is disabled.
Licence is PolyForm Noncommercial: keep LICENSE/NOTICE, noncommercial use only.

## Machine
i7-8700K, MSI B360 Gaming Plus, UHD 630 (8086:3E92) runs the macOS desktop, GTX 1060 6GB (10de:1c03, GP106) under test.
One monitor on the board (iGPU), one on the 1060. OpenCore 1.0.8, iMac20,1, Tahoe. The install-time config disables the
1060 with `-wegnoegpu`. The SD card (OPENCORE partition) keeps that known-good config as the fallback boot.

## State at handoff (2026-12-10, before the first macOS boot)
- Cabling: one monitor moved to the motherboard's DVI-D (iGPU), one still on the GTX 1060's DVI. Ethernet plugged in.
- Verified from Windows: motherboard monitor attached to Intel UHD 630 (Windows reports the link as HDMI: Intel drives
  DVI-D as TMDS); second monitor on the GTX 1060 DVI. Detection lagged
  a minute after re-plugging, so not a dual-output limitation.
- Next at the machine: BIOS (Del, F7) → Initiate Graphic Adapter = IGD, Above 4G Decoding on, CSM off, Fast Boot off,
  XHCI Hand-off on → F10. The BIOS logo and OpenCore picker should appear on the motherboard-DVI monitor.
  If it stays black: check the monitor's input source (DVI), then that the plug is the I/O-panel DVI-D (not the card's).
- Then F11 → SD card → macOS recovery → Disk Utility (Show All Devices) → erase Samsung 860 EVO 250GB (APFS/GUID) →
  install Tahoe, booting the SD card's OpenCore at every restart. Troubleshooting table: README.md on `I:\handoff\`.
- Windows already set to `RealTimeIsUniversal=1`. Debug OpenCore build at `I:\EFI-debug` if boot hangs early.

## First boot attempt (2026-12-10)
- OpenCore OK, recovery booted (macOS created .fseventsd on the SD card), no panic in NVRAM, but the screen went black
  when the Intel framebuffer took over. The monitor was on the motherboard DVI-D, with all three connectors patched to HDMI
  type. That patch was based on a wrong assumption: this board's iGPU outputs are DVI-D + DisplayPort, not HDMI.
- Changed: connector patches removed (stock 07009B3E = all DP), `igfxonln=1` added, OpenCore DEBUG build active on the
  card (`F:\EFI`, Target 67 → opencore-*.txt on the card). Next try: motherboard DisplayPort.
- Second attempt (DP + stock connectors + igfxonln=1) also black. Debug log (I:\logs\opencore-2026-12-10-230817.txt):
  OpenCore fine through EXITBS (MAT=1, all kexts injected, devprops set).
- Verified against the Tahoe 26.6.2 (25G83) recovery's BaseSystemKernelExtensions.kc: AppleIntelCFLGraphicsFramebuffer
  IOPCIPrimaryMatch = 3E9B 3EA5 3EA6 3E92 3E91 3E98 9BC8 9BC5 9BC4, so 3E92 IS matched natively (no device-id spoof needed;
  a spoof briefly added was removed). Platform 0x3E9B0007 and 0x3E9B0000 are present. The recovery has no Intel
  accelerator kext, only framebuffers.
- Third attempt: `-igfxvesa` (Intel framebuffer off, firmware display only) to get the installer on screen and install.
  After install, debug the iGPU from persistent logs (`log show --last boot` from the next boot or recovery Terminal).
- `-igfxvesa` dropped before it was booted: nullmoth/1401#86 shows Tahoe setup on the generic (IONDRV) framebuffer
  going black ("Fail to create texture!"), and the recovery has no Intel accelerator.
- Fourth attempt: `AAPL,ig-platform-id 00009B3E` (Dortania: 07009B3E black-screens on 10.15.5+), igfxonln=1, GTX 1060
  monitor unplugged, BIOS DVMT Pre-Allocated raised to 64MB or more (a Tahoe UHD 630 thread needed more than 64MB).
  Lilu/WEG confirmed to have no MaxKernel.
- If still black: DP BusID walk (con0 alldata `01xx0900 00040000 C7030000`, xx=01..06; con1/con2 BusID 00), or install
  Sequoia (recovery staged in macos/recovery-sequoia, board Mac-7BA5B2D9E42DDD94) and upgrade to Tahoe from macOS.

- Fourth attempt (Tahoe, 00009B3E, DVMT raised, 1060 monitor unplugged): black. Fifth attempt (Sequoia 15.4 recovery,
  kernel 24.4.0, 07009B3E): black, and unlike Tahoe it never touched the SD card's .fseventsd; no panic in NVRAM.
- Constant across all five: OpenCore log "Current FB at 0x4000000000" (iGPU aperture above 4G via Above 4G Decoding).
- Sixth attempt: BIOS back to defaults (Above 4G Decoding OFF) except IGD primary / CSM off / Fast Boot off;
  config at Dortania stock: 07009B3E + stolenmem/fbmem, boot-args `-v keepsyms=1 debug=0x100 -wegnoegpu npci=0x2000`.
  Sequoia recovery active on the card (Tahoe kept as com.apple.recovery.boot-tahoe). Logs: I:\logs\.

## First boot into macOS: do these first
- `sudo trimforce enable`, then reboot. The Samsung 860 EVO SATA SSD is natively supported (SATA is in AHCI mode), but
  macOS only enables TRIM for Apple drives. The warning it prints is normal.
- Disk space is tight: the 250 GB 860 EVO holds macOS (~40 GB) + Xcode (15–40 GB). Put large build trees (Mesa/NVK
  build, OGKM headers, web-driver pkg extraction, kernel-collection test folders) on a 1 TB HDD or the SD card's exFAT
  TRANSFER partition, not the system disk. Keep at least 30 GB free so Tahoe updates and KC rebuilds don't fail.
- Copy `EFI/` from the SD card to the 860 EVO's EFI partition, map the USB ports (USBToolBox), remove `-v`.

## Where Pascal stands upstream (3.4.1)
- `docs/MAXWELL-PASCAL.md`: NVIDIA 387.10.10.10.40.140 web-driver RM kexts (NVDAStartupWeb, NVDAResmanWeb,
  NVDAGM100HalWeb, NVDAGP100HalWeb) + `kexts/NVRMLegacy` bridge + legacy NVK (`nvk/nvk-legacy-rm.patch`).
  Kit: `package/legacyrm/legacyrm_build.sh`, `install-legacyrm.sh` (`--check` test-links into a throwaway KC; `--uninstall`).
  It accepts device ids 0x1340–0x1d7f, so 0x1c03 passes. No legacy NVK build is pinned (`NVK_SHA256=""`), so `--nvk` is refused.
- Upstream issue #720 (GP106M, 26.7.2): the kexts load, NVDA,Display-A..F publish, setMode 2560x1440 works, but
  WindowServer logs `Unable to find display pipe for IOFB service` (~270/s, pins a core). Nothing is scanned out.

## Working hypothesis (unverified on hardware)
WindowServer on Tahoe needs an IOAccelDisplayPipe from an accelerator bound to each framebuffer. GeForceWeb is not
loaded, and NVAccel (`kexts/NVRM/accel/nvrm-accel.cpp`) runs headless, so the NVDA framebuffers have no pipe.
- NVAccel finds NVRMLegacy when there is no NVRM (~line 1985).
- NVAccel slots heads from framebuffer publish notifications keyed on `IOFBDependentIndex` (`fbPublished`, ~line 404).
- Template for a non-NVRMFB head: `kexts/NMGopFB/gopfb.cpp` and `kexts/NMIntelFB` set
  `IOFBDependentID = 0x4E56524D00000001` and `IOFBDependentIndex` before `IOFramebuffer::start`, then answer the
  `NVRM_VRAM_FN_SCANOUT` platform function (kva/phys/width/height/pitch).
- Open question: tag or shim NVIDIA's NVDA framebuffers so NVAccel slots them, or put our own framebuffer in front.

## Plan
1. Dev setup on macOS: Xcode, OGKM 610 headers (`build/build_nvrmlegacy.sh` expects `~/ogkm610`), build NVRMLegacy plus the kit.
2. OpenCore dev config (internal disk EFI): drop `-wegnoegpu`; add NullMoth boot-args; `SecureBootModel=Disabled`;
   `csr-active-config` with bits 0x0A43; AMFIPass.kext. NVRAM>Delete already lists csr-active-config.
3. Reproduce #720 on this desktop. Capture `ioreg -l` of the NVDA framebuffers and NVAccel, `log show` of
   NVAccel/NVRMLegacy/WindowServer, and any panics (`keepsyms=1`).
4. Display-pipe change in the fork (`pascal` branch).
5. Legacy NVK build and pin, Metal for apps, then the desktop on the 1060.

## Dev loop
Kernel change: build, `install-legacyrm.sh --check`, install, reboot (3–5 min), collect logs.
Userland change: rebuild and rerun the test app, no reboot.
Recovery: safe mode `-x`, then `--uninstall`; or boot the SD card's safe config.
