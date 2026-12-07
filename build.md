# T482L vendor tree log

## 2026-12-08: Fork staged for LineageOS 18.1

- Source repository: `codebht/android_vendor_acer_T482L`, branch `lineage-20.0`.
- Source HEAD: `3c5912b68756ffb95a4d2ea7761a9f00ae6eee6b` (`Rename device to AcerOne8T482L and regenerate blobs`); its parent is the initial vendor blob import.
- Destination: `ikaris375/acer-t482l-vendor`, new branch `lineage-18.1`.
- This branch starts from the upstream generated vendor tree. The device's proprietary vendor makefile installs the extracted blobs and Soong modules. Device-specific build properties and boot configuration stay in `device/acer/t482l`.
- Local comparison against `gpu-work/stock/vendor.img` found 1,247 of 1,293 regular vendor-tree files byte-identical; 35 differ and 11 are additional to that vendor image. The upstream package also contains files sourced for system/ODM destinations, so this comparison does not establish full firmware equivalence.
- No blob content has been modified in this branch. No LineageOS 18.1 build or boot validation has been completed.

## Required validation

1. Confirm `lunch lineage_t482l-userdebug` parses the vendor makefiles and imports the Soong modules on the `lineage-18.1` source branch.
2. Fix any duplicate `PRODUCT_COPY_FILES`, missing-module, or property errors found during the first full build.
3. Check vendor API 29 VINTF and SELinux compatibility against Android 11.
4. Confirm camera, audio, Wi-Fi, sensors, and display service dependencies after first boot.

## 2026-12-08: Published to the user's vendor fork

- Pushed branch `lineage-18.1` to `ikaris375/acer-t482l-vendor` over the user's configured GitHub SSH key.
- Published commit: `9ac20ff` (`Document T482L LineageOS 18.1 vendor setup`). The branch retains the upstream vendor commits in its history; the local `upstream` remote remains `codebht/android_vendor_acer_T482L`.
- The branch adds documentation only; no proprietary blob contents were changed. Any Android 11 compatibility fixes should be recorded here and tested before calling this vendor tree build-ready.
