# Acer One 8 T4-82L vendor tree

This repository is used by the Acer T482L LineageOS bring-up. The `lineage-18.1`
branch is based on the upstream `codebht/android_vendor_acer_T482L` `lineage-20.0`
branch and uses its generated proprietary-file makefiles and Android.bp modules.

The blobs originate from the Acer Android 10 / API 29 vendor baseline. The
Android 11 / LineageOS 18.1 build has not yet been completed, so branch naming
describes the intended target rather than verified compatibility.

In the Android source checkout, place this tree at:

```text
vendor/acer/AcerOne8T482L
```

The device product includes `AcerOne8T482L-vendor.mk` and
`BoardConfigVendor.mk`. Device-specific properties, fstab, and VINTF integration
remain in `device/acer/t482l`.

See [`build.md`](build.md) for provenance and ongoing compatibility notes.
