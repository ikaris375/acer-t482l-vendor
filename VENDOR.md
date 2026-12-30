# Acer One 8 T4-82L (`AcerOne8T482L`) — Vendor Tree Notes

## 2026-12-25 (`v30` bring-up fixes)
- **Error:** `camerahalserver` exited with status 1 (`CANNOT LINK EXECUTABLE "/vendor/bin/hw/camerahalserver": cannot locate symbol "_ZN7android11PropertyMapD1Ev" referenced by "/vendor/lib64/libmtkcam_stdutils.so"`).
- **Fix:** Added `setenv LD_PRELOAD /vendor/lib64/libcam_propertymap_shim.so` to `proprietary/vendor/etc/init/camerahalserver.rc` (paired with `libcam_propertymap_shim` in `device/acer/t482l/shims/`).
- **Error:** `thermal_manager` exited with status 255 on boot because `/proc/mtktz/` does not exist on Linux 6.5 mainline.
- **Fix:** Removed `thermal_manager` and `init.thermal_manager.rc` from `AcerOne8T482L-vendor.mk`.
- **Validation:** Verified `camerahalserver.rc` and `AcerOne8T482L-vendor.mk` diffs locally; full ROM compilation and on-device camera/thermal verification remain pending until the build server is available for `v30`.

## 2026-12-27 (`v41` camera provider & BT audio HALs)
- **Error:** `camerahalserver` logged `Could not get passthrough implementation for android.hardware.camera.provider@2.4::ICameraProvider/internal/0` (`Number of camera devices: 0`, also disabling the Quick Settings Torch tile), and `hwservicemanager` logged `Could not find 'android.hardware.bluetooth.audio@2.0::IBluetoothAudioProvidersFactory/default'` every second.
- **Fix:** Added `proprietary/vendor/lib64/hw/android.hardware.camera.provider@2.4-impl-mediatek.so` (`compile_multilib: "64"`) and `proprietary/vendor/lib{,64}/hw/android.hardware.bluetooth.audio@2.0-impl-mediatek.so` (`compile_multilib: "both"`) from `extract_mainline` into `Android.bp` and `AcerOne8T482L-vendor.mk` (paired with `libcamera_metadata.vendor`, `android.hardware.audio.common@5.0.vendor`, and `android.hardware.bluetooth.audio@2.0.vendor` in `device/acer/t482l/device.mk`).
- **Validation:** Included in `v41` server build (`DONE RC=0`, `2026-12-26T22:49Z`, `951M`, SHA-256 `0163fdbbaa6b169f3944176e8451bd187cba2e08844abe8af36672b352237dbb`); on-device camera/torch/BT audio testing pending.
