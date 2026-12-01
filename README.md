# Samsung Laptop — OpenCore Hackintosh EFI

[![OpenCore](https://img.shields.io/badge/OpenCore-1.0.8-blue.svg)](https://github.com/acidanthera/OpenCorePkg) [![Platform](https://img.shields.io/badge/Platform-Intel-lightgrey.svg)](https://ocboot.com) [![Models](https://img.shields.io/badge/Models-7-green.svg)](https://ocboot.com)

<!-- Optional: place banner.webp in this _github/ folder and uncomment the line below -->
<!-- ![Banner](./banner.webp) -->

Tested OpenCore **1.0.8** EFI configurations for **Samsung Laptop** (Laptop, Intel).
All configurations are maintained and updated at **[ocboot.com](https://ocboot.com)**.

## Supported Models

| Model | CPU | GPU | Verified macOS | Download |
|---|---|---|---|---|
| **Samsung Galaxy Book Flex 15 NT950QCG** | - | - | macOS | [Download 7z](https://github.com/ocboot/Samsung-Laptop-Hackintosh-EFI/releases/download/latest/Samsung-Galaxy-Book-Flex-15-NT950QCG-EFI.7z) · [Details](https://ocboot.com/samsung-galaxy-book-flex-15-nt950qcg-efi/) |
| **Samsung Galaxy Book Flex Alpha 15 NT750QCJ** | - | - | macOS | [Download 7z](https://github.com/ocboot/Samsung-Laptop-Hackintosh-EFI/releases/download/latest/Samsung-Galaxy-Book-Flex-Alpha-15-NT750QCJ-EFI.7z) · [Details](https://ocboot.com/samsung-galaxy-book-flex-alpha-15-nt750qcj-efi/) |
| **Samsung Galaxy Book Ion 13 NP930XCJ** | - | - | macOS | [Download 7z](https://github.com/ocboot/Samsung-Laptop-Hackintosh-EFI/releases/download/latest/Samsung-Galaxy-Book-Ion-13-NP930XCJ-EFI.7z) · [Details](https://ocboot.com/samsung-galaxy-book-ion-13-np930xcj-efi/) |
| **Samsung Notebook 3 15 NP350XAA** | - | - | macOS | [Download 7z](https://github.com/ocboot/Samsung-Laptop-Hackintosh-EFI/releases/download/latest/Samsung-Notebook-3-15-NP350XAA-EFI.7z) · [Details](https://ocboot.com/samsung-notebook-3-15-np350xaa-efi/) |
| **Samsung Notebook 9 Pro 13 2017 NP940X3M** | - | - | macOS | [Download 7z](https://github.com/ocboot/Samsung-Laptop-Hackintosh-EFI/releases/download/latest/Samsung-Notebook-9-Pro-13-2017-NP940X3M-EFI.7z) · [Details](https://ocboot.com/samsung-notebook-9-pro-13-2017-np940x3m-efi/) |
| **Samsung Notebook 9 Pro 13 2019 NP930MBE** | - | - | macOS | [Download 7z](https://github.com/ocboot/Samsung-Laptop-Hackintosh-EFI/releases/download/latest/Samsung-Notebook-9-Pro-13-2019-NP930MBE-EFI.7z) · [Details](https://ocboot.com/samsung-notebook-9-pro-13-2019-np930mbe-efi/) |
| **Samsung Series 9 NP900X3C-NP900X4D** | - | - | macOS | [Download 7z](https://github.com/ocboot/Samsung-Laptop-Hackintosh-EFI/releases/download/latest/Samsung-Series-9-NP900X3C-NP900X4D-EFI.7z) · [Details](https://ocboot.com/samsung-series-9-np900x3c-np900x4d-efi/) |

## Model Notes & BIOS Settings

### Samsung Galaxy Book Flex 15 NT950QCG

• 10nm Ice Lake Iris Plus iGPU acceleration is fully working; the dGPU is automatically disabled to save battery life.

• The utility to eliminate metallic speaker noise is located in `Tools/Audio_Patch`; follow the instructions to add it as a login/startup item after installing macOS.

### Samsung Galaxy Book Flex Alpha 15 NT750QCJ

Samsung Galaxy Book Flex Alpha (NT750QCJ-KC58, 10th Gen i5-10210U) Hackintosh, verified dual-booting with Ventura 13.6.

Notes:
1. Both touchscreen and trackpad are present; the trackpad works while the touchscreen does not.
2. With the stock Intel Wi-Fi card, Bluetooth fails to connect to certain devices (such as some MX Bluetooth keyboards).
3. The Samsung 980 SSD has poor macOS compatibility and may cause stuttering—replacing the SSD is strongly recommended.

Disable Secure Boot in BIOS.

• Convertible input, keyboard, trackpad, and Wi-Fi 6 card work well.

### Samsung Galaxy Book Ion 13 NP930XCJ

Universal Hackintosh EFI for Samsung 930XCJ / 931XCJ / 930XCR (i7-10510U)—one EFI covers all three models.

• Vibrant QLED display with working brightness control.

• Trackpad, keyboard, and Wi-Fi 6 card work properly.

### Samsung Notebook 3 15 NP350XAA

• Budget everyday office laptop with full iGPU acceleration and working onboard Realtek Ethernet.

### Samsung Notebook 9 Pro 13 2017 NP940X3M

Samsung NP940X3M-K02HK (i7-7500U) Hackintosh, verified on Ventura 13.6.8.

Important Notes: Possibly due to a BIOS quirk on this Samsung laptop, even with Secure Boot disabled it always defaults to booting Windows and only recognizes the Windows Boot Manager automatically; to boot macOS, you must manually open the boot menu at startup and select the entry.

• Trackpad, keyboard, audio, Wi-Fi, and Bluetooth all tested working.

### Samsung Notebook 9 Pro 13 2019 NP930MBE

Samsung 930MBE (i7-8565U, 13.3-inch touchscreen laptop) Hackintosh, verified on Monterey 12.6.3 (a relatively uncommon Samsung model).

Both trackpad and touchscreen work. The only drawback is audio: neither the speakers nor the headphone jack work, so you will need Bluetooth speakers or a USB audio adapter.

• Trackpad works normally.

• Audio is affected by the Intel Smart Sound Technology (SST) controller; requires a specific audio patch or external USB/Bluetooth audio.

### Samsung Series 9 NP900X3C-NP900X4D

• Classic Ivy Bridge ultrabook with full HD 4000 iGPU acceleration.

• Trackpad, keyboard backlight, and audio all work properly.

---

## Usage

1. Download the `.7z` archive for your exact model from the **[Releases](https://github.com/ocboot/Samsung-Laptop-Hackintosh-EFI/releases)** page.
2. Generate your own unique SMBIOS (`PlatformInfo -> Generic`) using GenSMBIOS before booting (serial numbers are intentionally cleared).
3. Refer to the model-specific notes above for BIOS configuration.

Maintained by **[OCBoot](https://ocboot.com)**.
