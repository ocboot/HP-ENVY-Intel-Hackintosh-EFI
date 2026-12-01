# HP ENVY Intel — OpenCore Hackintosh EFI

[![OpenCore](https://img.shields.io/badge/OpenCore-1.0.8-blue.svg)](https://github.com/acidanthera/OpenCorePkg) [![Platform](https://img.shields.io/badge/Platform-Intel-lightgrey.svg)](https://ocboot.com) [![Models](https://img.shields.io/badge/Models-4-green.svg)](https://ocboot.com)

<!-- Optional: place banner.webp in this _github/ folder and uncomment the line below -->
<!-- ![Banner](./banner.webp) -->

Tested OpenCore **1.0.8** EFI configurations for **HP ENVY Intel** (Laptop, Intel).
All configurations are maintained and updated at **[ocboot.com](https://ocboot.com)**.

## Supported Models

| Model | CPU | GPU | Verified macOS | Download |
|---|---|---|---|---|
| **HP ENVY 15-ae RMN TPN C122** | - | - | macOS | [Download 7z](https://github.com/ocboot/HP-ENVY-Intel-Hackintosh-EFI/releases/download/latest/HP-ENVY-15-ae-RMN-TPN-C122-EFI.7z) · [Details](https://ocboot.com/hp-envy-15-ae-rmn-tpn-c122-efi/) |
| **HP ENVY 17-j TouchSmart TS-17-j173cl** | - | - | macOS | [Download 7z](https://github.com/ocboot/HP-ENVY-Intel-Hackintosh-EFI/releases/download/latest/HP-ENVY-17-j-TouchSmart-TS-17-j173cl-EFI.7z) · [Details](https://ocboot.com/hp-envy-17-j-touchsmart-ts-17-j173cl-efi/) |
| **HP ENVY Laptop 13-aq0xxx** | - | - | macOS | [Download 7z](https://github.com/ocboot/HP-ENVY-Intel-Hackintosh-EFI/releases/download/latest/HP-ENVY-Laptop-13-aq0xxx-EFI.7z) · [Details](https://ocboot.com/hp-envy-laptop-13-aq0xxx-efi/) |
| **HP ENVY x360 Convertible 15-bp1xx** | - | - | macOS | [Download 7z](https://github.com/ocboot/HP-ENVY-Intel-Hackintosh-EFI/releases/download/latest/HP-ENVY-x360-Convertible-15-bp1xx-EFI.7z) · [Details](https://ocboot.com/hp-envy-x360-convertible-15-bp1xx-efi/) |

## Model Notes & BIOS Settings

### HP ENVY 15-ae RMN TPN C122

For HP ENVY 13-d000, 15-as000, and chassis model TPN-C122 equipped with 6th-gen Intel Skylake processors.

Installation & Boot Notes:

1. Adding Boot Entry: HP BIOS from this generation may fail to auto-detect the OpenCore boot entry. If not detected, use DiskGenius or EasyUEFI in Windows to manually add a UEFI boot entry pointing to `EFI\BOOT\BOOTx64.efi` and move it to the top of the boot order.
2. Graphics Note: Only the HD 520 iGPU is supported; the NVIDIA GTX 950M dGPU cannot be driven in macOS and is disabled in the EFI.

### HP ENVY Laptop 13-aq0xxx

For HP ENVY 13-aq, 13-ah, and 17-ce series (Intel Whiskey Lake platform), tested working on macOS Sonoma 14.7.5.

Installation Notes:

1. Storage Support: Only M.2 NVMe SSDs are supported; SATA drives cannot be used to install macOS on this model.
2. Graphics Note: Only the Intel UHD 620 iGPU is supported. The NVIDIA MX250 dGPU cannot be driven and is disabled via SSDT in the EFI to reduce power consumption.
3. BIOS Settings: Disable Secure Boot, TPM, and Fast Boot.

### HP ENVY x360 Convertible 15-bp1xx

For HP ENVY x360 15-bp convertible laptops (e.g., 15-bp1xx) with 8th-gen Intel Kaby Lake-R processors.

Notes:

1. Graphics Note: Intel UHD 620 works with hardware acceleration; the NVIDIA MX150 dGPU cannot be driven and is disabled in the EFI.
2. Compatibility Note: Due to similar core architecture, the same approach can also serve as a reference for contemporaneous Pavilion x360 14-cd or 14-ba (8th-gen) models.

---

## Usage

1. Download the `.7z` archive for your exact model from the **[Releases](https://github.com/ocboot/HP-ENVY-Intel-Hackintosh-EFI/releases)** page.
2. Generate your own unique SMBIOS (`PlatformInfo -> Generic`) using GenSMBIOS before booting (serial numbers are intentionally cleared).
3. Refer to the model-specific notes above for BIOS configuration.

Maintained by **[OCBoot](https://ocboot.com)**.
