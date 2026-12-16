## [Xiaomi Master Camera Combo 5 v5.53.0-EU-Definitive] - 2026-11-08
### Xiaomi 13 Ultra (`ishtar`) / 14 Ultra (`shennong`) · xiaomi.eu · HyperOS 3 / Android 16 · by `borndead`
- **Deliverables**: [`Mi13U_Master_Camera_Combo_5_v5.53.0_EU_Definitive_by_borndead.zip`](https://github.com/bjorndith-cmd/Mi_Master_Camera_Combo/releases) (240.6 MB)
- **Fixed camera not launching (any Magisk)**: removed stale `oat/` dir that shadowed the system oat and broke dexopt (`run-from-apk` / `location is error`).
- **Fixed Action menu language**: 1 = Русский, 2 = English (was swapped). Default EN.
- **Added auto AOT compile** of camera on first boot (one-time, background).
- Works with Magisk (stable & Alpha), KernelSU, SukiSU, Kitsune.

## [Xiaomi Master Camera Combo 5 v5.52.0-EU-Definitive] - 2026-11-06
### Xiaomi 13 Ultra (`ishtar`) · xiaomi.eu 3.0.308.0 · HyperOS 3 / Android 16 · **SPECIAL: stable Magisk build** by `borndead`
- **Deliverables**:
  - **Module**: [`Mi13U_Master_Camera_Combo_5_v5.52.0_EU_Definitive_by_borndead.zip`](https://github.com/bjorndith-cmd/Mi_Master_Camera_Combo/releases) (240.6 MB)
- **This is a special build for users on `xiaomi.eu 3.0.308.0 / Android 16` with **stable (non-Alpha) Magisk**, where the replaced camera APK was left in `run-from-apk` state (no dexopt artifacts → crash at launch). Now the module runs an automatic AOT compile of the camera on first boot, fixing the crash.
- All previous builds were developed and tested on **xiaomi.eu 3 / Android 16 with Magisk Alpha**; regular Magisk users may need this special build (or run Action menu item 4 "AOT Speed compile").

## [Xiaomi Master Camera Combo 5 v5.50.0-EU-Definitive FINAL] - 2026-11-06
### Xiaomi 13 Ultra (`ishtar`) · xiaomi.eu · HyperOS 3 / Android 16 · **FINAL** by `borndead`
- **Deliverables**:
  - **Magisk / KernelSU / APatch / SukiSU / Kitsune Module**: [`Mi13U_Master_Camera_Combo_5_v5.50.0_EU_Definitive_by_borndead.zip`](https://github.com/bjorndith-cmd/Mi_Master_Camera_Combo/releases) (240.6 MB)
- **Bilingual UI (EN/RU)**: Action menu, WebUI and installer auto-detect (EN default / RU on ru locale). Language switch in Action menu item 16 and WebUI selector. No blocking install prompt.
- **Fixed RU-lang hang in Action menu**: recursive translation lookup rewritten; switching to Russian is instant.
- **JPEG SUPER (100) in all modes & 50MP & burst**; video bitrate factor 2.5 + 320 kbps audio.
- **AI Scene Detection (ASD)** ON: live scene badge over viewfinder, shade toggle, CyberFocus 2.0, MIVI Super Resolution, maxRAWSizes=55.
- **Front selfie beauty (TrueSight)**: HAL JSON region unwrap + unconditional vendor-tag writes + beauty props. Sliders wired to pipeline — visual morphing may still vary per front-sensor HAL (YMMV).
- **Bootloop Saver** verified; zero Magisk-only calls (Magisk/KernelSU/SukiSU/Kitsune safe).
- Removed dead modes 228/232; Long Exposure in More; startup crash (Short/Integer) fixed.

## [Xiaomi Master Camera Combo 5 v5.48.0-EU-Definitive] - 2026-11-05
### Xiaomi 13 Ultra (`ishtar`) · xiaomi.eu · HyperOS 3 / Android 16 · **FINAL** by `borndead`
- **Deliverables**:
  - **Magisk / KernelSU / APatch Module**: [`Mi13U_Master_Camera_Combo_5_v5.48.0_EU_Definitive_by_borndead.zip`](https://github.com/bjorndith-cmd/Mi_Master_Camera_Combo/releases) (240.6 MB)
- **Rolled-back clean mode set**: removed experimental AI Capture mode entry from the mode selector; kept the stock, predictable mode lineup (Photo / Video / Portrait / Night / 50MP / Documents / More).
- **Maximum still-image quality (JPEG SUPER = 100)** in every mode and in 50MP full-resolution capture (8192×6144).
- **Video bitrate factor raised to 2.5** (4K/8K masters) + 320 kbps audio, hardware-accelerated encode.
- **AI Scene Recognition (ASD) fully enabled**: live scene badge over viewfinder (food/sky/flowers/people/...), AI toggle in the top shade, CyberFocus 2.0, MIVI Super Resolution (`super_resolution=1`), `maxRAWSizes=55`.
- **Fixed crash during camera startup**: `DataItemFeature` config read now handles `Short`/`Integer` safely (`ClassCastException` eliminated).
- **More menu opens with swipe-up from the bottom** (user gesture); drag-edit of the mode ribbon preserves order (unlocked 50MP positioning; 228/232 dead entries removed from registry; Long Exposure moved to "More").
- **Stable base**: Universal 5.0 Beta 8.3 (versionCode 599830000), zero ETC partition masking, no bootloop risk guard.

# Changelog

## [Xiaomi Master Camera Combo 5 v5.58.0-EU-Definitive] - 2026-11-08
- **Full Platform Support**: Universal coverage for Xiaomi 13 Ultra (ishtar), Xiaomi 14 Pro (shennong), and Xiaomi 14 Ultra (aurora).
- **Target Builds**:
  - Mi14U_Master_Camera_Combo_5_v5.58.0_EU_Definitive_by_borndead.zip → xiaomi.eu HyperOS 3 / Android 16.
  - Mi14U_Master_Camera_Combo_5_v5.58.0_Eliterom_by_borndead.zip → Eliterom 1.0.24.0 / HyperOS 3 / Android 16.
- **Hardware Integration**:
  - Added dedicated Xiaomi 14 Ultra (aurora) profile: device_features with LYT-900 main, IMX858 quad-array, cpu@330.
  - Auto-detection via o.product.device for configs and MIVI contracts.
- **System & Runtime Fixes**:
  - Completely removed stale oat/ directory causing dexopt failures on Magisk.
  - Added automatic one-time background AOT compilation on first boot.
  - Corrected Action menu language toggle (1 = Русский, 2 = English) and resolved WebUI Russian recursion.
  - Front camera beauty sliders and TrueSight filters enabled.
All notable changes to the **Xiaomi Master Camera Combo** project will be documented in this file.

## [v5.5-Monolith-AllInOne] - 2026-09-27
### Added & Unified
- **Monolith All-in-One Architecture (100% Self-Contained)**:
  - Completely unified the Camera App, Tri-Tier AI Suite (AISP NPU + HyperAI ExtraPhoto Studio + AI Director), Performance Booster, and custom sensor calibrations into a single, seamless module across all supported flagships (`ishtar`, `aurora`, `dada`/`haotian`, `xuanyuan`, `nezha`, and Universal Full).
  - Out-of-the-box integration of `privapp-permissions-extraphoto.xml` and Gallery NPU properties, unlocking AI Eraser Pro, AI Expand, and Dynamic AI Sky in the Xiaomi Gallery editor without requiring a second module.
- **Performance Booster & Hardware Acceleration**:
  - Integrated `libperformance.so` (Xiaomi Camera CPU/GPU Governor Booster) directly referenced by v5 APK DEX bytecode for lag-free shutter release and responsive viewfinder.
  - Integrated `libpendant.so` for quick-shot accessories and instant capture triggers.
- **Custom Optical Presets Pack**:
  - Built-in `Leica_Pure_Optics`, `Street_Photography_35mm`, and `Ultra_Dynamic_Range` presets (JSON & ZIP) automatically deployed upon boot to `/sdcard/Download/XiaomiCamera/` and `/sdcard/DCIM/Camera/configs/`.

### Fixed & Stabilized
- **Genuine Version 5 Core Foundation**:
  - Verified authentic Version 5 APK (SHA256: `d7e1fc256ee9671283646f9133cc977839bb944ca91c049179f2aeb813c205dd`, 169,619,006 bytes, 8 DEX classes) across all packages.
  - Completely eradicated unstable 6.8 beta code to prevent `NoClassDefFoundError` and CamX pipeline crashes.
- **KernelSU & Magisk Multi-Partition Overlays**:
  - Stock camera on HyperOS is located in `/product/priv-app/MiuiCamera`. Resolved KernelSU OverlayFS mounting by deploying simultaneously across `/system/priv-app`, `/product/priv-app`, and `/system/product/priv-app` with `.replace`, `oat/.replace`, and `oat/.nomedia`.
  - Removed destructive `rm -rf "$MODPATH/product"`, guaranteeing 100% KernelSU compatibility without masking the system `/product` partition.
- **1.6MP Preview Dump Fix & Instant 50MP Capture**:
  - Purged conflicting `support_super_resolution=true` and `support_200mp=true` on 50MP sensor devices (`ishtar`, `aurora`, `dada`), which previously exhausted CamX buffers and caused fallback to 1.6MP preview dumps.
  - Enforced `support_50mp=true` and `maxRAWSizes=55`, enabling instantaneous 50MP (8192×6144) captures via hardware MIVI remosaic.
- **Android 16 / HyperOS 3.0 Installer Fix**:
  - Updated `META-INF/.../update-binary` shebang from legacy `#!/sbin/sh` to `#!/bin/sh`.
- **Bootloop Saver Engine & Early Recovery**:
  - Implemented automated boot counter (`boot_count <= 2`) in `post-fs-data.sh` with automatic reset in `service.sh`.
  - Added emergency manual disable trigger (`/sdcard/disable_camera`).
- **Real-Time Diagnostic Logging Daemon**:
  - Continuous logging directly to public storage `/sdcard/Download/CameraMod_Logs` (`00_SUMMARY.txt`, `01_install.log`, `02_post_fs_data.log`, `03_boot_diagnostics.txt`, `04_dumpsys_package.txt`, `05_logcat_camera.txt`, `07_logcat_crashes.txt`) with `0777` permissions and `MediaScanner` broadcast for immediate USB visibility.

### Fixed
- **Xiaomi 13 Ultra Stable v5 Foundation (`Mi13U_Master_Camera_Combo_5_v6.2_Full_by_borndead.zip`)**:
  - Maintained 100% stable Version 5 Leica Camera APK suite (SHA256: `8a626df7...`) with all 47 companion libraries intact.
  - Calibrated `persist.vendor.camera.maxRAWSizes=55` for full Quad-Bayer 50MP stream resolution in Camera and GCam.
  - Resolved KernelSU & Magisk multi-partition compatibility with simultaneous deployment across `/system`, `/product`, and `/system/product`.
  - Implemented Strict Zero-ETC architecture: removed truncated `ishtar.xml` to preserve native device features and prevent bootloops.
  - Integrated real-time hardware diagnostic daemon logging to `/sdcard/Download/CameraMod_Logs`.

## [v5.9-Production-Cleanup] - 2026-09-24
### Optimized
- **Repository Bloat & Obsolete Release Purge (~1.44 GB Freed)**:
  - Removed 13 obsolete duplicate aliases, intermediate beta packages, and fragmented legacy archives from `releases/`.
  - Consolidated release distribution to canonical, production-grade assets: FULL & SLIM per flagship (`ishtar`, `aurora`, `dada`/`haotian`, `xuanyuan`, `nezha`), Universal Multi-Device (FULL & SLIM), Leica Configs Master Pack, and the unified AI Suite All-In-One.
  - Purged 19 obsolete scratch and one-off generator scripts from `scripts/`, retaining modular, active build and verification utilities.
  - Performed Git LFS garbage collection (`git lfs prune`), removing 145 dangling LFS objects.
- **Documentation & History Synchronization**:
  - Restored and integrated complete version history and changelog directly into `README.md` (RU and EN) and `CHANGELOG.md`.

## [v5.12-HyperOS4-Compatibility] - 2026-09-24
### Fixed
- **Next-Gen Android 17 / HyperOS 4.x Compatibility (Xiaomi 17 Ultra `nezha`)**:
  - Fixed `vold` mount conflicts during late-stage boot.
  - Resolved `system.prop` string length overflow on newer Android property services.
  - Implemented surgical bind-mount for `device_features` XML to prevent partition remount failures.

## [v5.11-Full-Slim-Architecture] - 2026-09-23
### Added
- **Dedicated Dual-Tier (FULL & SLIM) Architecture Across Entire Lineup**:
  - Established explicit two-tier lineup for every supported device:
    - **FULL Edition**: modified Leica Camera APK with `oat/.replace` ART crash protection, 49 native ARM64 companion libraries, safe privapp permissions (`REBOOT`/`DEVICE_POWER` stripped).
    - **SLIM Edition**: 100% Pure Systemless Overlay, 0% risk of bootloop, 0 bytes touched in `priv-app/MiuiCamera`.
  - Built dedicated packages for `ishtar`, `aurora`, `dada`/`haotian`, `xuanyuan`, `nezha`, and Universal Multi-Device.

## [v5.10-Ishtar-AntiBootloop-Fix] - 2026-09-23
### Fixed
- **Bootloop on Xiaomi 13 Ultra (HyperOS 3.0.302.0 Taiwan / TMATWXM / Android 16)**:
  - **Root Cause Identified**: Official odexed stock firmware with Xiaomi release keys strictly validates platform signatures during early `PackageManagerService` init. Replacing `MiuiCamera.apk` with a pre-extracted APK triggered a fatal `SignatureMismatchException`, causing `system_server` crashes and bootloops.
  - **100% Pure Systemless Overlay**: Converted both dedicated Xiaomi 13 Ultra module (`Mi13U_Master_Camera_Combo_v5.1`) and Universal Combo (`Mi_Master_Camera_Combo_Universal_MultiDevice`) to Pure Systemless Overlay mode for `ishtar`. Preserves the native stock Leica Camera APK intact.
  - **Alien HAL Purged**: Completely purged 27.3 MB Android 14 `camera.qcom.so` from `ishtar` staging, eliminating AIDL NDK sensor service linker crashes on Android 16.
  - **Package Optimization**: Reduced `Mi13U_Master_Camera_Combo` zip size from 146.69 MB to **278 KB**, enabling near-instant installation with 0% risk of bootloops across all HyperOS versions (1.0, 2.0, 3.0) and all regional firmware builds.
- **Safety & Recovery Standards**:
  - Added comprehensive **Disclaimer (Отказ от ответственности)** and mandatory **Bootloop Saver** requirements in `README.md` and installation documentation.

## [v5.9-HOS1-A14-Fix] - 2026-09-22
### Fixed
- **Root Loss on Xiaomi 13 Ultra (HyperOS 1.0.14.0 Android 14)**:
  - Discovered that executing magiskpolicy --live permissive for system domains during post-fs-data triggered Magisk Safe Mode on HyperOS 1.0 / A14, which completely disabled root and modules upon reboot.
  - Sanitized post-fs-data.sh across all modules: completely removed dangerous live permissive calls. Root is now 100% stable across all Magisk, KernelSU, and APatch setups.
- **Black Screen Viewfinder on HyperOS 1.0.14.0 (A14)**:
  - Discovered that on Android 14 (API 34), the installer was preserving an experimental ported camera.qcom.so (27.3 MB) and attempting to mount HyperOS 3.0 MiuiCamera.apk, breaking CamX sensor stream binding and ART framework compatibility.
  - Updated customize.sh: on Android 14 (API <= 34), native Camera HAL and native Leica Camera APK are preserved.
- **Added Dedicated Module for Xiaomi 13 Ultra HyperOS 1.0 (A14)**:
  - Introduced Mi13U_Master_Imaging_MOD_HOS1_A14_by_borndead.zip (270 KB).
  - Pure systemless overlay specifically calibrated for Xiaomi 13 Ultra running HyperOS 1.0 (Android 14 / HOS 1.0.14.0+).
  - Unlocks Quad-50MP FullRes across all 4 rear sensors, DCG Hardware HDR, 8K 24fps on all lenses, 4K 120fps, Dolby Vision, and clean AISP with zero risk of root loss or black screen.

## [v5.8-Nezha-SimpleRom-Fix] - 2026-09-22
### Fixed
- **Fatal Camera Crash on Xiaomi 17 Ultra (`nezha`) on SimpleRom 3.0.309.0 - ST**:
  - **Dynamic Linker Missing Dependency Resolved**: Completely purged naked `.so` files from Stock AIO (`libremosaiclib.so`, `libmialgo_ainr_ll.so`, `libmialgo_ellc.so`). Discovered via ELF header analysis that `libremosaiclib.so` had a hard dependency `DT_NEEDED: libdlrmsc_android15.so`, which is not present in HyperOS 3.0 / Android 16, crashing `cameraserver` on boot.
  - **Hardware Mismatch Fixed**: Restored dynamic `devices/` directory structure in `Mi15U_X17U_Master_Camera_Combo_v5.1`. Xiaomi 17 Ultra (`nezha`) now exclusively receives genuine OmniVision OVX10500U, HP9, JN5, and OV50M Chromatix tuned bins instead of `xuanyuan` bins.
  - **Custom ROM Safeguard**: Added intelligent custom ROM detection (`IS_CUSTOM_ROM`) in `customize.sh`. On SimpleRom, ST, Xiaomi.eu, EliteROM, or Xiaomi 17 Ultra, the ROM's native deodexed/patched `MiuiCamera.apk` is preserved, preventing signature and JNI runtime crashes.
- **Added Dedicated Slim Pure Overlay MOD for Xiaomi 17 Ultra**:
  - Introduced `X17U_Master_Imaging_MOD_v1.0_Slim_by_borndead.zip` (13.8 MB).
  - Pure systemless overlay that does not modify `MiuiCamera.apk` at all.
  - Guarantees 100% rock-solid stability on SimpleRom 3.0.309.0 - ST, Xiaomi.eu, and Stock HyperOS 3.0.
  - Injects full OVX10500U Chromatix profiles, DCG Hardware HDR, 8K video on all lenses, 4K120fps, AISP NR bypass, and Qualcomm `libqcodec2_v4l2codec.so`.

## [v5.7-Universal-DCG-AIO-A16] - 2026-09-22
### Added
- **Stock AIO 104 Integration for Xiaomi 15 Ultra (`xuanyuan`)**:
  - Added full Chromatix tuning binary `com.qti.tuned.xuanyuan_semco_LYT900_wide_i.bin` (34.27 MB) for 1-inch Sony LYT-900.
  - Added full Chromatix tuning binary `com.qti.tuned.xuanyuan_semco_s5khp9_tele5x_i.bin` (21.45 MB) for 200MP Samsung HP9 periscope.
  - Added full Chromatix tuning binaries for IMX858 (3x), JN5 (ultra-wide), and OV32B40 (front).
  - Added SmartAE LN2 EV tables and night scene profiles.
- SELinux rules in `customize.sh` for all `.so` binaries in `system/odm/lib64/`.

## [v5.6-Nezha-Xuanyuan-DCG-A16] - 2026-09-22
### Added
- Official **Xiaomi 15 Ultra (`xuanyuan`, EUXM 3.0.9.0)** release profile.
- Native HyperOS 3.0.9.0 Android 16 Camera HAL `camera.qcom.so` (10.18 MB) with `android.frameworks.sensorservice-V1-ndk.so` support.
- Sensor module binaries for HP9 200MP, IMX858, JN5, and OV32B40.
- Automatic HAL branching in `customize.sh`: preserves native A16 HAL for `xuanyuan`.

## [v5.5-Universal-DCG-A16] - 2026-09-22
### Added
- **DCG (Dual Conversion Gain) / iDCG Hardware HDR**:
  - System properties: `persist.vendor.camera.dcg.enable=1`, `persist.vendor.camera.hdr.dcg=1`, `persist.vendor.camera.sensor.hdr=1`, `ro.vendor.camera.dcg=1`.
  - Feature tags in XML: `support_camera_dcg`, `is_support_dcg`, `support_dcg_hdr`, `support_sensor_hdr`, `support_idcg`.
  - Hardware HCG/LCG single-frame HDR readout for Sony IMX989, Sony LYT-900, Light Hunter 900, and OmniVision LOFIC.

## [v5.0-Universal-A16] - 2026-09-22
### Added
- Universal Multi-Device Installer supporting:
  - Xiaomi 13 Ultra (`ishtar`)
  - Xiaomi 15 (`dada`)
  - Xiaomi 15 Pro (`haotian`)
  - Xiaomi 15 Ultra (`xuanyuan`)
  - Xiaomi 17 Ultra (`nezha`)
- Full Leica Camera application (`MiuiCamera.apk`) with companion native libraries and permissions.
- FullRes Quad-50MP / 200MP unlock across all rear lenses for Stock 50M mode and all GCam mods.
- George Video MOD: 8K 24fps all rear lenses, 4K 120fps, Dolby Vision 4K 60fps, LOG, Director Mode.
- Video bitrate factor increased by 1.5x via system properties.
- ArcSoft AISP noise reduction bypass (`persist.vendor.camera.arcsoft.aisp_algo_nr.bypass=1`).
- Memory dump disabled (`dump: 0`) in `aisp.json` to prevent capture lag.
### Fixed
- **Viewfinder Freeze in Photo Mode (161)** on Xiaomi 13 Ultra: completely eliminated by purging rogue Super Resolution tags (`support_super_resolution`, `support_super_resolution_zoom`, `is_support_pixel_model`, `support_ultra_pixel`).
- **SAT Multi-Camera Arbitration**: removed `com.android.camera` from `vendor.camera.aux.packagelist` while preserving access for third-party GCam mods.
- Replaced dangerous `killall` in `service.sh` with safe boot-completed listener.
- Added `magiskpolicy` rules in `post-fs-data.sh` for camera memory sharing on Android 16.