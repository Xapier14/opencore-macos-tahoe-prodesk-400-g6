# OpenCore EFI for HP ProDesk 400 G6 (Radeon Pro WX 3200)

The exact OpenCore EFI from an HP ProDesk 400 G6 running macOS with an AMD Radeon Pro WX 3200 as the display GPU. The Intel UHD 630 stays enabled alongside it.

> **No dedicated GPU?** Use the [`main`](../../tree/main) branch. It's the same EFI set up for the integrated UHD 630 only.

## Status

- This EFI is in daily use on macOS Sequoia 15.7.5.
- It hasn't been tested on macOS Tahoe yet. An earlier iGPU-only version, kept on the [`tahoe-debug`](../../tree/tahoe-debug) branch, was used with Tahoe.

## Hardware

| Component | Details |
| --- | --- |
| Machine | HP ProDesk 400 G6 |
| CPU | Intel Core i5-9600 (Coffee Lake) |
| GPU | AMD Radeon Pro WX 3200 (4 GB, Polaris) + Intel UHD Graphics 630 |
| Audio | Realtek onboard (AppleALC, `alcid=20`) |
| Ethernet | Realtek RTL8111 |
| Storage | NVMe SSD |

## Software

- **OpenCore:** 1.0.7
- **SMBIOS:** `MacPro7,1`
- **iGPU:** `AAPL,ig-platform-id` = `0x3E9B0007`

### Kexts

| Kext | Version |
| --- | --- |
| Lilu | 1.7.1 |
| WhateverGreen | 1.7.0 |
| AppleALC | 1.9.6 |
| VirtualSMC (+ SMCProcessor, SMCSuperIO) | 1.3.7 |
| RealtekRTL8111 | 2.5.0 |
| NVMeFix | 1.1.3 |
| RestrictEvents | 1.1.6 |
| USBToolBox + UTBMap | 1.2.0 / 1.1 |

### ACPI

`SSDT-EC`, `SSDT-PLUG`, `SSDT-PMC`, `SSDT-RTCAWAC`, `SSDT-GPU-SPOOF`

### Drivers

`OpenRuntime`, `HfsPlus`, `OpenCanopy` (GoldenGate picker theme), `AudioDxe` (boot chime)

## WX 3200 specifics

These are the only differences from `main`:

- **`SSDT-GPU-SPOOF.aml`:** spoofs the WX 3200's device ID at `PCI0.PEG0.PEGP` so macOS loads a supported Polaris driver for it.
- **DeviceProperties** for `PciRoot(0x0)/Pci(0x1,0x0)/Pci(0x0,0x0)`:
  - `no-gfx-spoof`: stops WhateverGreen from applying its own spoof on top of the SSDT.
  - `shikigva = 128`: lets the AMD GPU handle hardware DRM decoding.
- **`-radcodec` boot-arg:** makes the Radeon's HDMI/DP audio show up in macOS.
- **`MacPro7,1` SMBIOS:** suits a dGPU-only display setup.
- **RestrictEvents:** hides the MacPro7,1 memory and PCIe warnings.

If the GPU isn't in the first PCIe x16 slot, check its path with `gfxutil` or Hackintool and update both the DeviceProperties key and the SSDT path.

## Before you boot

The serial number, MLB, system UUID and ROM in `PlatformInfo > Generic` are left blank. Generate your own for `MacPro7,1`:

1. Run [GenSMBIOS](https://github.com/corpnewt/GenSMBIOS) and generate a serial for `MacPro7,1`.
2. Fill in `SystemSerialNumber`, `MLB` and `SystemUUID` in `EFI/OC/config.plist`.
3. Set `ROM` to your Ethernet MAC address, without colons.
4. Check the serial on [Apple's coverage page](https://checkcoverage.apple.com). It should come back as **not valid**.

The USB map (`UTBMap.kext`) was made for this board. Remap with [USBToolBox](https://github.com/USBToolBox/tool) if your ports don't work.

## Notes

- Connect your displays to the WX 3200, not the motherboard outputs.
- Verbose boot is off. Add `-v` to `boot-args` when troubleshooting.
- `SecureBootModel` is `Default`. Set it to `Disabled` if you hit boot problems after an update.
