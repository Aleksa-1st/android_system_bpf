# SM-T560 LineageOS 19.1 Preview 2

This repository supplies `system/bpf` for the Wi-Fi Samsung Galaxy Tab E SM-T560 (gtelwifi), Android 12L. Allow startup with the legacy kernel BPF configuration.

The `lineage-19.1-preview2` branch starts from upstream commit `bb1485f836d496570a337f6d7b809a3e44191f71`. Credit remains with the upstream authors and the Preview 2 port contributors. [Upstream project](https://android.googlesource.com/platform/system/bpf).

Use the project in the pinned manifest at the checkout path above. From the Android checkout, source `build/envsetup.sh`, run `lunch lineage_gtelwifi-userdebug`, then `m bacon` after the host tools, GCC 4.8 and vendor inputs are in place. [Pinned setup and build instructions](https://github.com/NikeDudeeGAMER/android_manifest_gtelwifi_preview2).

Preview 2 uses permissive SELinux and the Android test OTA key. This branch represents the source-equivalent inputs prepared for the released package. A fresh build and hardware test of these commits remain pending. [Preview 2 release](https://github.com/NikeDudeeGAMER/lineage-19.1-gtelwifi/releases/tag/preview-2).

Upstream licensing files retained at this revision include `NOTICE`. Individual files retain their notices.
