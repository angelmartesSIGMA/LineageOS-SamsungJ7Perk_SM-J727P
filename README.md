# Samsung Galaxy J7 Perx SM-J727P LineageOS Install Guide

Install LineageOS on the Samsung Galaxy J7 Perx / `SM-J727P` using Linux, ADB, Heimdall, and TWRP.

This guide documents the exact path that worked on a J7 Perx that was still running stock Android 7.0 firmware.

> [!WARNING]
> This process wipes the phone. Back up anything important first.
>
> Flashing custom recovery or a custom ROM trips Samsung warranty state / Knox. This is expected.

## Quick Summary

- Working phone model: `SM-J727P`
- Stock firmware tested: Android `7.0`, bootloader `J727PVPU3ARC2`
- Working recovery: TWRP `3.1.1.0`
- Working ROM: LineageOS `14.1` / Android `7.1.2`
- Current known bug: Camera

> [!IMPORTANT]
> LineageOS 16.0 bootlooped on this phone while it was still on Android 7.0 firmware.
> Use LineageOS 14.1 unless your phone has already been updated to stock Oreo firmware.

## Contents

- [Device Notes](#device-notes)
- [Downloads](#downloads)
- [Install Linux Tools](#install-linux-tools)
- [Prepare the Phone](#prepare-the-phone)
- [Extract TWRP](#extract-twrp)
- [Flash TWRP](#flash-twrp)
- [Boot TWRP](#boot-twrp)
- [Format Data](#format-data)
- [Patch the ROM Device Check](#patch-the-rom-device-check)
- [Install LineageOS 14.1](#install-lineageos-141)
- [Optional GApps](#optional-gapps)
- [First Boot](#first-boot)
- [Troubleshooting](#troubleshooting)

## Device Notes

During this install, Android reported the phone correctly:

```text
SM-J727P
j7popltespr
7.0
J727PVPU3ARC2
```

Old TWRP reported the same phone as:

```text
product:omni_j7poplteusc model:SM_J727R4 device:j7poplteusc
```

Because of that TWRP device-name mismatch, the LineageOS installer assert had to be patched to accept both `j7popltespr` and `j7poplteusc`.

## Downloads

Save downloaded files to:

```text
~/Downloads
```

### Required

TWRP 3.1.1.0:

- Link: https://androidfilehost.com/?fid=746010030569960106
- Expected file: `twrp-3.1.1.0-j7poplteusc.tar`
- Expected size: about `16 MB`

LineageOS 14.1:

- Link: https://androidfilehost.com/?fid=746010030569948931
- Expected file: `lineage-14.1-20180124-UNOFFICIAL-j7popltespr.zip`
- Expected size: about `483 MB`

### Optional

OpenGApps ARM64 / Android 7.1 / pico:

- Link: https://sourceforge.net/projects/opengapps/files/arm64/20220503/open_gapps-arm64-7.1-pico-20220503.zip/download
- Expected file: `open_gapps-arm64-7.1-pico-20220503.zip`

Only flash GApps if you want Play Store / Google services. Flash it before the first LineageOS boot.

### Avoid Unless You Have Oreo Firmware

LineageOS 16.0:

- Link: https://androidfilehost.com/?fid=1899786940962576314

This build bootlooped on Android 7.0 firmware. It requires stock Oreo firmware first.

## Install Linux Tools

This setup was done on Bazzite / Fedora Atomic using `distrobox`.

Create a Fedora container for Android flashing tools:

```bash
distrobox create -Y --name android-tools --image registry.fedoraproject.org/fedora:latest
```

Install build dependencies:

```bash
distrobox enter android-tools -- bash -lc 'sudo dnf install -y cmake gcc-c++ libusb1-devel qt6-qtbase-devel make git'
```

Build and install Heimdall:

```bash
distrobox enter android-tools -- bash -lc '
set -e
cd /tmp
rm -rf Heimdall-grimler
git clone --depth 1 https://git.sr.ht/~grimler/Heimdall Heimdall-grimler
cd Heimdall-grimler
mkdir -p build
cd build
cmake -DCMAKE_BUILD_TYPE=Release -DDISABLE_FRONTEND=true ..
make -j$(nproc)
sudo cp bin/heimdall /usr/local/bin/
heimdall version
'
```

Expected Heimdall version used here:

```text
v2.2.2
```

ADB must also be available on the host:

```bash
adb version
```

## Prepare the Phone

On the phone:

1. Open Settings.
2. Go to About phone.
3. Tap Build number 7 times.
4. Go to Developer options.
5. Enable USB debugging.
6. Enable OEM unlocking.
7. Connect USB.
8. Accept the RSA debugging prompt.

Verify from the PC:

```bash
adb devices -l
adb shell 'getprop ro.product.model; getprop ro.product.device; getprop ro.build.version.release; getprop ro.bootloader'
```

Expected for the tested phone:

```text
SM-J727P
j7popltespr
7.0
J727PVPU3ARC2
```

## Extract TWRP

Heimdall needs the raw `recovery.img`, not the Odin `.tar` file.

```bash
mkdir -p ~/j7-perx-lineage/twrp311
tar -xf ~/Downloads/twrp-3.1.1.0-j7poplteusc.tar -C ~/j7-perx-lineage/twrp311
file ~/j7-perx-lineage/twrp311/recovery.img
```

Expected output should include:

```text
Android bootimg
```

## Flash TWRP

Boot the phone into Download Mode:

```bash
adb reboot download
```

Wait about 10 seconds, then verify that the phone is in Download Mode:

```bash
lsusb | grep -i samsung
distrobox enter android-tools -- heimdall detect
```

Flash the raw TWRP recovery image:

```bash
distrobox enter android-tools -- heimdall flash \
  --RECOVERY ~/j7-perx-lineage/twrp311/recovery.img \
  --no-reboot
```

Success looks like:

```text
RECOVERY upload successful
```

## Boot TWRP

After the flash succeeds:

1. Unplug USB.
2. Pull the battery.
3. Wait 30 seconds.
4. Put the battery back in.
5. Hold Volume Up + Home + Power.
6. When the Samsung logo appears, release Power only.
7. Keep holding Volume Up + Home until the Team Win / TWRP menu stays on screen.

> [!TIP]
> If TWRP 3.3.1 or 3.7.0 flashes blue and reboots, use TWRP 3.1.1.0 from this guide.

## Format Data

In TWRP:

1. If prompted, swipe to allow modifications.
2. Tap Wipe.
3. Tap Format Data.
4. Type `yes`.
5. Confirm.

Keep the phone in TWRP. Do not reboot to Android yet.

## Patch the ROM Device Check

Connect USB while TWRP is open.

Verify TWRP ADB:

```bash
adb devices -l
```

If TWRP reports `j7poplteusc`, patch the LineageOS zip so it accepts both codenames:

```bash
python3 - <<'PY'
import zipfile
from pathlib import Path

src = Path.home() / "Downloads/lineage-14.1-20180124-UNOFFICIAL-j7popltespr.zip"
dst = Path.home() / "j7-perx-lineage/lineage-14.1-20180124-UNOFFICIAL-j7popltespr-patched.zip"
script_name = "META-INF/com/google/android/updater-script"

with zipfile.ZipFile(src, "r") as zin:
    script = zin.read(script_name).decode("utf-8", errors="replace")
    script = script.replace(
        'getprop("ro.product.device") == "j7popltespr"',
        'getprop("ro.product.device") == "j7popltespr" || getprop("ro.product.device") == "j7poplteusc"',
    )
    script = script.replace(
        'getprop("ro.build.product") == "j7popltespr"',
        'getprop("ro.build.product") == "j7popltespr" || getprop("ro.build.product") == "j7poplteusc"',
    )

    with zipfile.ZipFile(dst, "w", compression=zipfile.ZIP_DEFLATED, allowZip64=True) as zout:
        for item in zin.infolist():
            data = zin.read(item.filename)
            if item.filename == script_name:
                data = script.encode("utf-8")

            zi = zipfile.ZipInfo(item.filename, item.date_time)
            zi.comment = item.comment
            zi.extra = item.extra
            zi.internal_attr = item.internal_attr
            zi.external_attr = item.external_attr
            zi.create_system = item.create_system
            zi.compress_type = zipfile.ZIP_DEFLATED
            zout.writestr(zi, data)

print(dst)
print(dst.stat().st_size)
PY
```

## Install LineageOS 14.1

Push the patched ROM to the phone:

```bash
adb push \
  ~/j7-perx-lineage/lineage-14.1-20180124-UNOFFICIAL-j7popltespr-patched.zip \
  /sdcard/lineage-14.1-20180124-UNOFFICIAL-j7popltespr-patched.zip
```

Wipe system and install the ROM:

```bash
adb shell twrp wipe system
adb shell twrp install /sdcard/lineage-14.1-20180124-UNOFFICIAL-j7popltespr-patched.zip
adb shell twrp wipe cache
adb shell twrp wipe dalvik
```

Successful output includes:

```text
Target: samsung/lineage_j7popltespr/j7popltespr:7.1.2
Patching system image unconditionally...
script succeeded: result was [1.000000]
```

## Optional GApps

Only do this before the first LineageOS boot.

```bash
adb push ~/Downloads/open_gapps-arm64-7.1-pico-20220503.zip /sdcard/
adb shell twrp install /sdcard/open_gapps-arm64-7.1-pico-20220503.zip
adb shell twrp wipe cache
adb shell twrp wipe dalvik
```

If the phone already booted LineageOS without GApps, it is usually cleaner to format data again before adding GApps.

## First Boot

Reboot:

```bash
adb reboot
```

First boot can take several minutes.

After boot, verify:

```bash
adb devices -l
```

Working output from this install:

```text
product:lineage_j7popltespr model:SM_J727P device:j7popltespr
```

## Troubleshooting

### TWRP flashes blue then reboots

Use TWRP 3.1.1.0:

```text
twrp-3.1.1.0-j7poplteusc.tar
```

TWRP 3.3.1 and 3.7.0 may fail to stay open on Android 7.0 firmware.

### Installer says the phone is `j7poplteusc`

Patch the ROM updater-script using the command in [Patch the ROM Device Check](#patch-the-rom-device-check).

The stock Android system can correctly report `SM-J727P / j7popltespr`, while old TWRP reports `j7poplteusc`.

### LineageOS 16 bootloops instantly

Do not use LineageOS 16 while the phone is on Android 7.0 firmware.

Use LineageOS 14.1, or update/flash stock Oreo firmware first.

### Phone shows `Kernel is not seandroid enforcing`

This is normal after flashing custom software on Samsung.

You may also see:

```text
Set warranty bit: kernel
```

### Phone is stuck in Download Mode

1. Unplug USB.
2. Pull the battery.
3. Wait 30 seconds.
4. Reinsert the battery.
5. Boot normally, or boot TWRP with Volume Up + Home + Power.

## Working Files

Useful files from this install were kept in:

```text
~/j7-perx-lineage
```

Key generated files:

```text
~/j7-perx-lineage/twrp311/recovery.img
~/j7-perx-lineage/lineage-14.1-20180124-UNOFFICIAL-j7popltespr-patched.zip
```
