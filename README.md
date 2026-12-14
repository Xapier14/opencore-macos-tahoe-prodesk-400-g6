# OpenCore EFI for HP ProDesk 400 G6 (iGPU)

OpenCore EFI targeting macOS Tahoe on an HP ProDesk 400 G6 using the integrated Intel UHD Graphics 630.

> **Using an AMD Radeon Pro WX 3200?** See the [`wx3200`](../../tree/wx3200) branch. It's the exact EFI from a machine running the WX 3200 as the display GPU, with GPU spoofing, Radeon audio and the MacPro7,1 SMBIOS.

## Status

- An earlier version of this EFI, kept on the [`tahoe-debug`](../../tree/tahoe-debug) branch, was used with macOS Tahoe.
- The current version, synced from a running machine and updated to OpenCore 1.0.7, has only been run on macOS Sequoia 15.7.5. It hasn't been tested on Tahoe yet.

## Hardware

| Component | Details |
| --- | --- |
| Machine | HP ProDesk 400 G6 |
| CPU | Intel Core i5-9600 (Coffee Lake) |
| GPU | Intel UHD Graphics 630 |
| Audio | Realtek onboard (AppleALC, `alcid=20`) |
| Ethernet | Realtek RTL8111 |
| Storage | NVMe SSD |

## Software

- **OpenCore:** 1.0.7
- **SMBIOS:** `iMac20,1`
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
| USBToolBox + UTBMap | 1.2.0 / 1.1 |

### ACPI

`SSDT-EC`, `SSDT-PLUG`, `SSDT-PMC`, `SSDT-RTCAWAC`

### Drivers

`OpenRuntime`, `HfsPlus`, `OpenCanopy` (GoldenGate picker theme), `AudioDxe` (boot chime)

## Before you boot

The serial number, MLB, system UUID and ROM in `PlatformInfo > Generic` are left blank. Generate your own for `iMac20,1`:

1. Run [GenSMBIOS](https://github.com/corpnewt/GenSMBIOS) and generate a serial for `iMac20,1`.
2. Fill in `SystemSerialNumber`, `MLB` and `SystemUUID` in `EFI/OC/config.plist`.
3. Set `ROM` to your Ethernet MAC address, without colons.
4. Check the serial on [Apple's coverage page](https://checkcoverage.apple.com). It should come back as **not valid**.

The USB map (`UTBMap.kext`) was made for this board. Remap with [USBToolBox](https://github.com/USBToolBox/tool) if your ports don't work.

## Notes

- Verbose boot is off. Add `-v` to `boot-args` when troubleshooting.
- `SecureBootModel` is `Default`. Set it to `Disabled` if you hit boot problems after an update.
