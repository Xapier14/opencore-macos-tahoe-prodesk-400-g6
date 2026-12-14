# OpenCore EFI for HP ProDesk 400 G6 (Tahoe debug)

The original EFI from this repo, kept for reference. It was used with macOS Tahoe on an HP ProDesk 400 G6 running on the integrated Intel UHD Graphics 630.

It's set up for troubleshooting rather than daily use: it uses a debug build of OpenCore, has verbose boot and logging on, and has Apple Secure Boot off.

> **Looking for the current EFI?** Use [`main`](../../tree/main) for iGPU only, or [`wx3200`](../../tree/wx3200) for the AMD Radeon Pro WX 3200.

## Differences from `main`

| Setting | `tahoe-debug` | `main` |
| --- | --- | --- |
| OpenCore build | Debug (older) | 1.0.7 release |
| `SecureBootModel` | `Disabled` | `Default` |
| Boot args | `-v debug=0x100 keepsyms=1 alcid=20` | No `-v` |
| `AppleDebug` / `Target` | On / `67` (logging on) | Off / `3` |
| Picker | Text (built-in) | OpenCanopy (GoldenGate) |
| Boot chime (AudioDxe) | No | Yes |
| NVMeFix | No | Yes |

The other kexts, ACPI tables, iGPU settings, USB map and the `iMac20,1` SMBIOS are the same as `main`.

## Hardware

| Component | Details |
| --- | --- |
| Machine | HP ProDesk 400 G6 |
| CPU | Intel Core i5-9600 (Coffee Lake) |
| GPU | Intel UHD Graphics 630 (`AAPL,ig-platform-id` = `0x3E9B0007`) |
| Audio | Realtek onboard (AppleALC, `alcid=20`) |
| Ethernet | Realtek RTL8111 |

## Before you boot

The serial number, MLB, system UUID and ROM in `PlatformInfo > Generic` are left blank. Generate your own for `iMac20,1`:

1. Run [GenSMBIOS](https://github.com/corpnewt/GenSMBIOS) and generate a serial for `iMac20,1`.
2. Fill in `SystemSerialNumber`, `MLB` and `SystemUUID` in `EFI/OC/config.plist`.
3. Set `ROM` to your Ethernet MAC address, without colons.
4. Check the serial on [Apple's coverage page](https://checkcoverage.apple.com). It should come back as **not valid**.
