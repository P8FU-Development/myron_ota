# Myron changelog

[English](CHANGELOG.md) · [Русский](CHANGELOG.ru.md)

## 2027-01-01 — XiaomiParts, charging and device fixes

- Added XiaomiParts pages for performance, CPU and GPU status, RAM/swap/zRAM and a copyable kernel report. The performance page opens Android Battery Saver settings. CPU/GPU and memory diagnostics are read-only.
- Added a kernel-backed charge limit and live charging status. Lineage Health charging control and bypass use separate MCA votes; enabled SOC limit logging at info level. The limit and bypass behavior still need device testing together.
- Added a touch sampling tile, touch status and session statistics, and optional synchronization of the touch edge filter with display rotation. Added speaker cleaning, improved the thermal scene app picker and reduced redundant foreground app lookups.
- Enabled the SystemUI FPS tile with a dedicated DRM counter. Included the signed Wi-Fi regulatory database, selected the Goodix ultrasonic fingerprint module, and switched rear light sensor suppression to the torch monitor property.
- Moved Novatek files into their respective vendor paths and assigned Leica camera properties to the correct partitions. Adjusted the camera launch GPU hint and disabled the vendor camera cloud BPF property. Updated Dolby profile restoration and the lifecycle of its quick settings tile and effect service.

Kotlin, resources and the changed SELinux rules for the new diagnostics were checked locally. These entries describe source changes; a full build and validation on the phone are still pending.

## 2026-12-31 — MiFace, audio, kernel and power management

- Configured early trusted VM registration, VM autostart and the MiFace preview aspect ratio. Applied the existing MiFace blob fixup for the non-secure camera and WEAK biometric strength; removed Mink/MIEV permissions added for the secure path. Face enrollment and operation still require device testing.
- Disabled duplicate legacy RIL delivery of QCRIL OEM indications and allowed dumpstate to read the subsystem property.
- Fixed MiSound effect switching and deferred Dolby updates during route changes; skipped the unsupported Cirrus A2H call, handled a zero Codec2 metadata offset and disabled unsupported HE-AAC PS and LPCM recorder capabilities.
- Lowered the optional ACDB delta-manager diagnostic to debug in source and in the matching extracted blob.
- Fixed expired alarmtimer durations, SPI runtime PM, bwmon threshold clamping and the vibrator ready state after stopping without braking. Refined diagnostics for optional SPI votes, USB/thermal transitions and late proxy dependencies.
- Synchronized touch recovery waiters, restored FT3683 mode handling and enabled synchronous touch SPI suspend. Fixed Wi-Fi WoW ordering, recovery on suspend failure and late TWT completions; refined diagnostics.
- Refined fingerprint module probing, disabled audio codec node handling and Novatek firmware fallback diagnostics. Added local cp2a aconfigd socket flags.

These are source changes, not a statement of what is included in the published OTA ZIPs. A complete build and device validation of all listed functions have not been confirmed.

## 2026-12-28 — Face unlock and TouchFeature

- Restored the stock trusted VM autostart value and added the OEM VM to the ODM autostart list. MiFace enrollment requires the trusted VM; the previous vendor-only `oemvm` value omitted it.
- Restored all four stock ODM TouchFeature configuration files used for dynamic touch rates and GameTurbo input modes.

## 2026-12-27 — Sensors, biometrics, audio and charging

- Fixed locking, callbacks, queues, wakelock accounting, file descriptors and other resource cleanup in sensors v1/v2 and HalProxy; added poll error backoff and corrected rear light sensor activity tracking.
- Hardened fingerprint lockout state, token conversion, HAL and session lifecycle, binder death handling, callbacks and UDFPS notifications; added missing headers.
- Guarded the vibrator effect cache and file reads and added primitive effect mappings. Enabled HTPR node access through symlinks.
- Synchronized eSIM and IFAA service access, checked mlipay `linkToDeath`, and corrected DSPVolumeSynchronizer receiver registration.
- Added touch binder recovery and report-rate reapplication, MiSound/Dolby compatibility, D2 HDR handling and refresh-rate restoration for the appropriate user.
- Added bypass charging state monitoring, a cutoff below 10% battery and effective charging vote handling in thermal; added `thermalscene_app` to the SELinux compatibility mapping.
- Disabled DPM on CN devices and added LC3 to the audio configuration and the stock three-channel audio backend before vendor inheritance.
- Added per-app thermal scene selection and fixed manual scene application and current scene reporting. Fixed compilation of touch report-rate retry handling.
- Added a final OTA ZIP CRC check that fails the build if the archive is corrupt.

The build check did not finish; audio, biometrics, sensors and charging have not yet been validated on the device after these changes.

## 2026-12-26 — Kernel, audio and USB fixes

- Made ext4 sysfs cleanup idempotent when KernelSU unregisters it before normal unmount, preventing duplicate removal of sysfs attributes.
- Demoted normal audio pinctrl state and absent secondary touchscreen panel messages from error to debug.
- Added an explicit camera-gesture component override to avoid the lock-screen camera resolver.
- Mapped the invalid AGM AIDL mode to blocking and handled a Type-C partner disappearing during USB role lookup.
- Added the TFA DSP header required for compilation and guarded WLAN TX partition setup until IPA contexts are ready.

### Audio configuration and tree organization

- Added stock call transmit noise suppression, microphone noise detection and audio zoom properties, together with video recording feature flags. Added the three-microphone LVACFS tuning files to the extraction list.
- Extracted and installed all 12 stock three-microphone LVACFS calibration and control files into ODM.
- Added the stock `sns_oem_shkcam.json` sensor configuration, which was referenced by `json.lst` but missing from the extracted blobs.
- Added all 10 stock SM8850 GEX AI SR `.dlc` models to ODM so the display stack can find the 1x, 2x and 3x model assets.
- Restored the NT72336 DualDPU capability and EMV display dimensions for Novatek D2.
- Made the camera SHDR blob fixup safe to run again on an already patched blob.
- Fixed rear light sensor fusion state, locking, invalid sample handling and lifecycle cleanup; sensor polling threads now start after derived sensor construction completes.
- Updated the CN device name casing, made TouchReportRateService single-user, and declared the optional FrameMaster AIDL HAL in the compatibility matrix.
- Completed HAL Power directory and symlink permissions, removed stale SELinux declarations, and stopped automatically enabling WLAN packet logging or calling the unavailable `conn_info` tool.
- Declared the Xiaomi CIT sensor AIDL instance in its init service so init can track the service interface.
- Added a device-owned mixer paths configuration and raised call/recording, headset and voice-assistant microphone gains.
- Updated shared audio effect names to the framework AEC/NS names, assigned custom type UUIDs to OZO, LVACFS and MIWNS, and enabled noise suppression for voice recognition.
- Added the OZO license blob and removed `mca_soc_limit.ko` and `sc7601.ko` from normal and recovery module load lists.
- Updated `libwfdservice` fixups for audio common types V6 and the system `libaudiofoundation` library.
- Grouped copied audio configurations under `configs/audio/odm` and `configs/audio/vendor` in the device and common trees, and updated the makefile paths.

- `git diff --check` and makefile audio path checks passed; a ROM build and on-device validation have not been run yet.

## 2026-12-23 — Audio engines, boot diagnostics and build fixes

### Audio and XiaomiParts

- Added the Bose scenario policy manager from lolipuru and integrated it with MiSound. Installed Myron's Bose policy and scenario configuration.
- Added audio engine selection for Dolby, ViPER and combined processing. AudioFlinger now enforces the selected mode.
- Improved LunarisDolby effect state tracking and service recovery. Fixed deferred effect parameter block sizing and reply validation in AudioFlinger and the client library.
- Skipped telephony parameters on USB, remote-submix and Bluetooth auxiliary audio modules.

### Device and security

- Moved D2 service control to display configuration.
- Added SELinux access for the power HAL to thermal and storage resources, and for the QTI init shell to search proc_sched.

### Kernel and diagnostics

- Corrected WLAN per-stream rate statistics. Moved routine IPA wakeups to debug logging, FocalTech informational messages to info, and routine MCA battery and charging messages to info.
- Added first-stage init diagnostics and improved libmodprobe module-loading diagnostics.
- Updated telephony handling of unknown physical channel bands and AIDL noinit values.

### Build

- Enabled aconfigd sockets for cp2a and corrected versioned kernel platform paths in Infinity build rules.
- Declared Soong header cleanup tool dependencies and included Infinity configuration for Infinity products.

### Validation

- Telephony, libaudioflinger and libaudioclient module builds passed during development. Full ROM and kernel builds and device verification of audio switching, combined processing and boot behavior remain pending.

## 2026-12-21 — Audio and XiaomiParts integration

- Restored LunarisDolby Atmos, AIDL DMS and device DAX tuning while retaining MiSound and Dolby Vision.
- Added ViPER4Android-Miuix 2.1.2.3 and the ViPERFX_RE 2.1.2 AIDL driver. Prebuilts live in the vendor tree, with audio routing and SELinux integration in sm8850-common.
- Consolidated MiSound, ThermalScene and VisDisplay into XiaomiParts.
- Moved the Novatek display service prebuilts to vendor and kept d2_qservice_ctl sources in sm8850-common. Moved the power extension to configs/power.
- Module builds and SELinux checks passed. Device testing of the merged services remains pending.

## 2026-12-19 — Charging thermal updates

- Ported K90PM MCA thermal level and sysfs fixes, the optional closed-loop temperature cutoff, and the charging thermal failsafe with 100W SIC support.
- Original author NullCode1337 retained in `sm8850` commits `2cd306d3834b`, `3db38f116e9a` and `78f355b52fb5`. Local thermal bounds checks were retained.
- Clang syntax checking passed for the thermal source using prepared ARM64 headers. Full kernel build and charging tests on the device remain pending.

## 2026-12-18 — Dolby, eSIM and kernel charging fixes

### Audio and eSIM

- Retained LunarisDolby and removed the MiSound, EarpieceEQ and ViPER4Android integrations from the device trees (`myron`: `e4b6253`, `sm8850-common`: `de16036`).
- Updated Dolby 5.1/7.1 subwoofer downmix coefficients (`9350b7b`).
- Hide the eUICC feature declaration on CN devices (`ro.boot.hwc=CN`). Other regions retain the existing eSIM configuration (`c8a51e8`).

### Kernel

- Updated MCA wireless charging startup and added the optional connector protection strategy. The new strategy defaults to disabled unless enabled by the device tree (`sm8850`: `969dd51a8ba8`).
- Fixed MiTEE device tree node reference cleanup and improved error logging (`sm8850`: `6d6248461021`).

### Validation

- Dolby XML, whitespace checks and the Myron system_ext SELinux policy build passed.
- Bazel failed before module compilation because of an undeclared host C++ header. Kernel compilation and device tests remain pending, including charging, eSIM and Dolby playback.

## 2026-12-18 — Camera, audio, kernel 6.12 and device integration

This summary covers the active changes since the December 5 entry. Reverted
NXP Weaver/StrongBox and aconfigd experiments are excluded from the feature list.

### Camera and display

- Updated OS4 camera blobs and adapted Leica UltraRAW and stylization fixups from lolipuru. Added device-side camera configuration handling and recovery access for the camera device (`myron`: `e488e64`; `myron-miuicamera`: `f184692`, `00f7bfc`; vendor: `9796ab9`).
- Added CamX 4K120 EIS settings and extraction fixups. These require camera testing on the device (`myron`: `8749ee6`, `7e91fc4`; vendor: `8423783`).
- Integrated Novatek VisDisplay service, settings and Myron panel tuning/firmware. Removed a duplicate Novatek NDK definition (`sm8850-common`: `d978fa2`, `fc20217`; `myron`: `8749ee6`).
- Enabled screen-off fingerprint resources and system bar burn-in protection. Added the Secure Element overlay for the vendor HAL (`myron`: `526d2a5`).

### Audio and settings

- Added MiSound and expanded XiaomiParts with Bose modes, per-output EQ and tuning controls. Preserved LunarisDolby and coordinated DAP ownership so MiSound does not compete for its control when LunarisDolby is installed (`sm8850-common`: `e037ba6`, `88e61e2`, `864a37c`).
- Ported Myron audio/Dolby tuning from K90PM and selected device Dolby configuration (`myron`: `8749ee6`; vendor: `245bd3d`).
- Gated eSIM controls on advertised eUICC support, removed the hardcoded global radio region and selected market/radio settings by hardware SKU (`sm8850-common`: `6907f1e`, `9a428b5`; `myron`: `04118b4`).
- Added Xiaomi haptic feedback customization and virtual input key mappings (`myron`: `1761c8f`; `sm8850-common`: `ad82051`).

### Power, sensors and recovery

- Switched to Lineage libperfmgr with SM8850 power hints. Updated AVB/AOD/FOD handling and service restart behavior. Added Power HAL access to WALT/KGSL and removed the duplicate power service SELinux context (`sm8850-common`: `f10cb44`, `82b79ef`, `864a37c`).
- Fixed sensor callback ownership and batching state, added recovery touch dependencies and selected the device face HAL. Added touchscreen film/glove models and device NFC/charger module selection (`myron`: `9c24a6f`, `832681a`, `d093b8f`).
- Updated battery model selection to handle missing regional data, haptic brake error handling, MiTEE interrupted waits and the kernel Clang selection. Fixed stale FOD gesture state and declared the CNSS2 pinctrl soft dependency (`sm8850`, `sm8850-modules`).

### Kernel

- Merged Android Common Linux **6.12.122** into the Myron GKI tree (`common`: `585e482953209`).
- Ported BORE, ADIOS, BBRv3, VPNHide, NTSync, IPC namespace support and Unicode fixes from K90PM. Ported associated performance changes (`2fd553e3fefd3`).
- Corrected merge artifacts in KVM, F2FS, Virtio, memory control, Bluetooth and IPv6. Minimized GKI defconfig for Kleaf and removed stale pKVM slot accounting (`6c93a7000beba`, `72664caac0b40`, `27321b6f8ecd6`).
- Disabled SYSVIPC to meet FCM 202504 requirements. Some container workloads may require it (`36916b125122e`).

### Updates and packaging

- Added separate unofficial GApps/Vanilla OTA channels and Updater overlays. Preserved official channel selection (`myron`: `1b2dadf`, `ce96db6`).
- Fixed duplicate Infinity device properties, selected media profiles by target variant, exposed QCOM Wi-Fi Soong namespaces and moved Myron-only modules to the device tree (`myron`: `28fc55a`; `sm8850-common`: `52c86cf`, `f48ad8a`, `9219e31`).

### Validation and limitations

- NXP Weaver and StrongBox integration were removed after device issues. Existing credential behavior still needs device verification.
- WFD public library hashes largely matched the local files. The existing sensor safeguards were retained.
- Source and whitespace checks were performed during the fixes. No ROM/kernel build was started for this changelog. Audio routing, fingerprint unlock, camera modes, power behavior and kernel stability require testing on the device.
- The temporary aconfigd release override was removed and is not included in this update.

## 2026-12-06 — Targeted SELinux fixes, camera paths and unofficial OTA

These changes are committed in the development trees. They have not yet been built and installed as a new release. The OTA feeds currently contain the existing SourceForge packages; this history does not change their contents.

### RIL, Bluetooth provisioning and camera

- Added exact contexts for `ro.fota.oem` and `ro.product.marketname`, identified by tracing property reads alongside RIL SELinux denials (`device sm8850-common`: `1d0746f`). Generic `default_prop` access remains restricted.
- Allowed `nv_mac` to search the existing Bluetooth persist directory and read its files, without write access or calibration relabeling (`device sm8850-common`: `fe8d092`).
- Moved the optional Vega object-tracker override from `/data/local/tmp/objecttrack_params.json` to `/data/vendor/camera/objecttrack.json` in both libraries and added the matching extraction fixup (`device myron`: `d5b2ccc`; `vendor myron`: `91e065b`). Binary sizes, ELF layout, symbols and dependencies are preserved.

### MiTEE and vibration

- Treat interrupted supplicant receive waits (`-ERESTARTSYS`/`-EINTR`) as expected during suspend. Other failures retain their errno and rate-limited logging (`sm8850`: `a83e61382d3a`).
- Preserve brake/recovery errors when stopping haptics, while retaining boost shutdown scheduling and SWR restoration (`sm8850`: `e0a622a032fd`). This improves error propagation; the cause of the rare `HPWR_DISABLED` timeout remains unresolved. Braking parameters, voltages and timeouts are unchanged.

### Audio diagnosis

- Runtime tracing confirmed that Dolby parameters reached the active Deep Buffer stream and the cache successfully. The observed PAL `-22` responses concerned inactive stream types followed by successful cache handling. The user heard the Dolby change; no PAL/DSP workaround was added for this diagnostic result.

### Unofficial OTA

- Added separate GApps/Vanilla Updater overlays for unofficial Myron builds, pointing to this independent `myron_ota` repository while retaining the `UNOFFICIAL` status (`device myron`: `1b2dadf`). The first ROM with the overlay needs manual installation.
- Published separate Android 17 feeds, release instructions and a generator that reads full A/B ZIP metadata, hashes the actual package and can compare it against SourceForge. Initial metadata describes only the existing GApps 4.2 (28 November) and Vanilla 4.2 (23 November) packages (`myron_ota`: `34b2866`).
- Fixed strict AAPT2/Soong overlay merging by keeping both URL resources in each variant directory (`device myron`: `ce96db6`). The original second-directory resource addition failed the ROM build; the failure was reproduced and both corrected overlays passed strict linking.
- Replaced the unconditional GApps assignment with a default before common product inheritance. `WITH_GAPPS=false` from the environment now selects Vanilla consistently, including its OTA channel (`device myron`: `2a9bd0a`). Six full-product make checks passed for unset/true/false variants and both build types.


### Validation

- MiTEE and haptics host tests passed with ASan/UBSan; checkpatch reported no errors or warnings.
- SELinux policy, file-context and property-context host checks passed against adjusted existing expanded build input. This is not a fresh full policy build.
- Camera extraction fixes passed idempotency, exact output and ELF metadata checks.
- Both OTA overlay resource compile/link checks, all four build-type/variant selections and nine metadata-generator tests passed. Published feed and changelog URLs returned HTTP 200.
- A new ROM/kernel build and post-installation validation of these source fixes remain pending.

## 2026-12-05 — Bluetooth restoration, wireless charging and translations

### Camera selection and Russian Dolby interface

- Removed the common Aperture package and its Myron overlay while retaining MiuiCamera (`myron`: `b3333d6`).
- Completed Russian localization of the Dolby interface, including UI labels, messages and profile resources (`vendor/lunaris/dolby`: `aa80aec`). The later 21-language update listed below builds on this work.

### Bluetooth

- Restored the Myron primary audio routes from lolipuru `lineage-24.0`, including hardware A2DP codec encodings and SCO call routes (`myron`: `5e388c5`).
- Restored upstream Bluetooth properties, advanced transport, XPAN defaults and `nv_mac` groups. Removed local property overrides, the unused common primary audio configuration and custom Bluetooth MAC/offload SELinux rules (`sm8850-common`: `4716b17`).
- Bluetooth kernel drivers and DT already match the selected upstream references. Stock OS4.0.8 audio libraries and firmware were retained; this does not reproduce an older proprietary firmware stack.

### Codec2 and wireless charging

- Declared Codec2 AIDL V2 in the vendor manifest and added an idempotent extraction fixup matching the stock service dependency (`device sm8850-common`: `9bcd387`; `vendor sm8850-common`: `34ff5fc`).
- Updated SC96281 initialization for Myron's default pinctrl and separate Hall inputs. Fixed RX interrupt flag collection, probe error propagation, IRQ/work initialization and managed cleanup (`sm8850`: `772dc6bc609e`).
- Changed the MCA wireless interrupt queue to process events in arrival order (`sm8850`: `9ecffb93f728`).

### LunarisDolby

- Completed coverage of 333 interface strings across 21 languages, localized profile overlays, added app language selection and enabled RTL layout (`vendor/lunaris/dolby`: `5a3476e`).
- Preserved existing English/Russian resources and manual translations. New machine-assisted translations require native-speaker review.

### Validation

- Bluetooth property and XML comparisons, route reference checks and host SELinux policy/context checks passed. Policy checks used adjusted existing expanded build input.
- Codec2 extraction tests and an isolated VINTF compatibility check passed. SC96281/FIFO host tests passed with ASan/UBSan; kernel checkpatch reported no errors or warnings.
- Localization coverage, format checks, AAPT2 resource compilation and resource-only linking passed. Working-tree whitespace checks passed.
- No ROM/kernel build or installation was performed for this update. Bluetooth music, incoming calls, bidirectional call audio and wireless charging require device testing after rebuilding. Saved persistent properties may override new ROM defaults.

## 2026-12-04 — Bluetooth, kernel hardening and audio settings

These changes are committed in the development trees. A new ROM/kernel build and
post-installation hardware tests have not been performed for this update.

### Bluetooth calls

- Removed unsupported APTX_PLUS selection from the SoundWire and SLIMbus codec interfaces, completing the earlier SoundWire-only repair. Both tables retain `MIHC=14` and `NO_CODEC=15` (`sm8850-modules`: `55bae831b819`).
- This targets the codec-ID mismatch associated with SCO startup failures and DSP assertions. Resolution of call noise and hangs still requires a rebuilt kernel and device testing.

### Kernel, display and device trees

- Restored the stock MCA boost-source ordering for OTG, wireless and reverse charging (`sm8850`: `473a3aa0e0c2`).
- Hardened MiTEE parameter limits, supplicant error handling, memory/task cleanup and worker failure recovery (`sm8850`: `496d036905c3`).
- Removed the unused USB audio QSRAM probe dependency (`sm8850`: `0f5b34b421d7`).
- Added P11U doze suspend HBM/LBM command handling and aligned the four panel variants with OS4.0.8. The driver and DT changes must be used together (`sm8850-modules`: `6e1024ddea12`; `sm8850-devicetrees`: `2d966c656621`).
- Moved normal Wi-Fi wake interrupt messages to debug level (`sm8850-modules`: `a2483f5dc741`).
- Restored stock Wi-Fi RF clock and MSI-X settings (`sm8850-devicetrees`: `fe0de3705ff7`).
- Added the modem BCL cooling endpoint and aligned DMIC drive strength and flash limits with stock (`sm8850-devicetrees`: `28b0297b422f`, `342e297518b7`).

### USB webcam and Google apps

- SystemUI now queries UVC gadget support through UsbService. Removed its direct vendor-property SELinux grant to satisfy neverallow checks. These are paired changes (`frameworks/base`: `2be0b5b658be`; `sm8850-common`: `a9eccb56b28c`).
- Saved the Google app selection, optional communications suite/AI Core, associated overlays and Google dialer/SMS/gallery defaults (`vendor/pixel/gms`: `309f8009007d`).

### LunarisDolby

- Bundled the offline AutoEQ catalogue and moved catalogue refresh into the background (`374b208`).
- Added saved device profile management and deferred reset for disconnected devices (`8fa251f`).
- Added optional graphic-EQ headroom protection while retaining the requested curve (`8d8108b`).
- Added validated full settings backup and restore (`2c0a602`).
- The Dolby commits above are in `vendor/lunaris/dolby` and were already committed before this update.

### Validation

- Host C checks passed for the codec IDs and mixer labels. All four modified Bluetooth files match the final contents of Xiaomi upstream commit `00d51b1`.
- Earlier source/host checks covered MiTEE error paths, DSI command-table alignment, DT compilation and 144 selected stock panel property values. UVC policy checks also passed during development.
- Whitespace checks passed; the added Google app module definitions exist and the overlay XML parses.
- These checks do not establish device runtime stability. Bluetooth call quality, AOD transitions and the other kernel/DT changes need testing after rebuilding.
- Linux 6.18 migration is a separate experimental project and is not included in this 6.12 update.

## 2026-12-01 — Development summary

Project Infinity-X for Redmi K90 Pro Max / POCO F8 Ultra (`myron`).
This is a cumulative summary of the current device, vendor, kernel and hardware
commits. Reverted experiments are excluded. It is not a declaration that every
feature has been validated in a released build.

### Highlights

- Updated the stock device/vendor base to HyperOS **OS4.0.8.0.XPMCNXM**.
- Updated the source-built GKI kernel to **Linux 6.12.118** with Kleaf integration.
- Integrated **KernelSU Next 3.4.2** and **SUSFS 2.3.0**.
- Fixed eSIM type switching through RadioConfig and updated EuiccGoogle.
- Fixed the MiuiCamera crash when taking photos with the volume buttons; confirmed on the device.
- Fixed VPP startup and its read-only FastRPC session access while keeping SELinux **Enforcing**.

### Camera

- Replaced the unavailable `MiuiSettings.System` call in MiuiCamera with the AOSP Settings API.
- Fixed 4K/8K video saving and supplied missing camera DSP runtime libraries.
- Added MiSys AIDL declarations and corrected the camera pushservice domain.
- Fixed native-window symbol version compatibility in the pendant wrapper.
- Allowed the camera HAL to read its cgroup placement.

### Fingerprint, sensors and recovery

- Added the framework UDFPS long-press sensor and the screen-off fingerprint unlock setting, disabled by default.
- Disabled the legacy background fingerprint scanner on devices using the framework gesture path to avoid duplicate scans.
- Added an AIDL AOD notifier that enables the Xiaomi AOD sensor while dozing.
- Included the FocalTech driver, `xiaomi_touch`/`qts` dependencies, firmware and touch-processing libraries in recovery.

### Audio, Bluetooth and display

- Fixed conflicting AAC/A2DP routing that could leave media playing through the phone speaker.
- Integrated Nahida LunarisDolby and restored the required DAP/DMS components and VINTF declarations.
- Restored I/O-handle updates for tunneled AIDL audio effects.
- Removed unsupported 3-channel spatial-audio routes that did not match the stock PAL resource-manager configuration.
- Enabled A2DP offload and declared AAC-LC for Bluetooth output ports to restore headset routing.
- Kept the WFD HDCP service alive after clients disconnect to avoid its problematic teardown.
- Relocated optional Dolby Vision tuning overrides from shared storage to `/vendor/etc/dv`.

### Kernel and Wi-Fi

- Fixed IPA packet ownership, reinjection queue cleanup and partial-initialization error handling.
- Fixed CNSS suspend rollback when saving PCI state fails.
- Adapted the Wi-Fi monitor callback to the cfg80211 interface.
- Added MCA thermal-level validation and synchronized panel notifier removal with active callbacks.
- Added MiTEE log-reader recovery after ring-buffer overflow.
- Adapted the Xiaomi UFS BSG queue setup to the updated kernel API.

### SELinux and boot configuration

- Added exact contexts for legacy radio, sensor and display configuration properties instead of granting access to generic property areas.
- Fixed audio HAL access to MiEvent and SystemUI access to the USB webcam capability property.
- Added dedicated labels and scoped access for remoteproc coredump controls and the UFS discard limit.
- Removed invalid permission changes on the `modem_diag` symlink.
- Moved legacy radio restart actions to system_ext init without expanding vendor_init access to platform radio properties.
- Updated USB gadget composition tables and Kleaf manifest/configuration dependencies.

### Validation and remaining work

- Source-built Linux 6.12.118 boot, eSIM, fingerprint enrollment, Bluetooth media routing and the camera volume-button fix have been exercised on the device during development.
- VPP startup was checked with SELinux Enforcing. Wi-Fi traffic and IPA initialization were checked without a new driver crash in the observed test window.
- The latest sensor/composer property contexts, Dolby Vision override paths, radio init relocation and boot sysfs labels still need verification after rebuilding and flashing them.
- Recovery touch and AOD brightness behavior still need complete hands-on validation.
- Some SELinux denials remain. Complete removal of all denials and long-term stability have not been established.
