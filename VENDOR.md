# Acer One 8 T4-82L (`AcerOne8T482L`) — Vendor Tree Notes

## 2026-12-25 (`v30` bring-up fixes)
- **Error:** `camerahalserver` exited with status 1 (`CANNOT LINK EXECUTABLE "/vendor/bin/hw/camerahalserver": cannot locate symbol "_ZN7android11PropertyMapD1Ev" referenced by "/vendor/lib64/libmtkcam_stdutils.so"`).
- **Fix:** Added `setenv LD_PRELOAD /vendor/lib64/libcam_propertymap_shim.so` to `proprietary/vendor/etc/init/camerahalserver.rc` (paired with `libcam_propertymap_shim` in `device/acer/t482l/shims/`).
- **Error:** `thermal_manager` exited with status 255 on boot because `/proc/mtktz/` does not exist on Linux 6.5 mainline.
- **Fix:** Removed `thermal_manager` and `init.thermal_manager.rc` from `AcerOne8T482L-vendor.mk`.
- **Validation:** Verified `camerahalserver.rc` and `AcerOne8T482L-vendor.mk` diffs locally; full ROM compilation and on-device camera/thermal verification remain pending until the build server is available for `v30`.
