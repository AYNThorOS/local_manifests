# ThorOS local manifest

ThorOS is LineageOS 24.0 for the AYN Thor (`odin2thor`). This manifest adds the
ThorOS device, kernel, hardware and vendor repositories on top of the LineageOS
24.0 tree.

```bash
repo init -u https://github.com/LineageOS/android.git -b lineage-24.0 --no-clone-bundle
mkdir -p .repo/local_manifests
curl -fsSL -o .repo/local_manifests/thoros.xml \
  https://raw.githubusercontent.com/AYNThorOS/local_manifests/thoros-24.0/thoros.xml
repo sync -c -j4
source build/envsetup.sh
source vendor/lineage/vars/aosp_target_release
lunch lineage_odin2thor-${aosp_target_release}-userdebug
m kernel
m bacon
```

The build needs a lot of memory: Soong's analysis peaks at about 43 GB, and the
full-LTO kernel link at about 30 GB. On a 64 GB machine, build the kernel first
(`m kernel`), then run `m bacon`, and keep other heavy programs closed.

Google apps come from [MindTheGapps](https://gitlab.com/MindTheGapps/vendor_gapps)
(`cinnamonbun`, Android 17) in `vendor/gapps`, and are built in when that
directory exists. Its large APKs are stored with Git LFS, so install `git-lfs`
before syncing. For a build without Google apps, remove the `vendor_gapps`
project from the manifest and delete `vendor/gapps`.

The vendor blobs in `proprietary_vendor_ayn_*` were extracted from the AYN Thor
20260206 firmware and are proprietary to AYN and Qualcomm.
