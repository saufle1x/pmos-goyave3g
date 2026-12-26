# postmarketOS XFCE 0.7 for Samsung SM-T116 (goyave3g)

Experimental community port maintained by saufle1x. This repository contains documentation. The installer and recovery are hosted on [XDA](https://xdaforums.com/t/rom-linux-2026-12-19-vibecoded-unofficial-sm-t116-postmarketos-xfce-0-7-for-samsung-galaxy-tab-3-lite-7-0-3g-goyave3g.4813653/).

[Hardware status](#hardware-status) · [Downloads](#downloads) · [Installation checklist](#before-installation) · [Sources and licensing](#sources-and-licensing)

**Device:** Samsung Galaxy Tab 3 Lite 7.0 3G  
**Model:** SM-T116  
**Codename:** goyave3g  
**Version:** 0.7  
**Status:** Unofficial (experimental) build  
**Maintainer and tester:** saufle1x  
**Tested recovery:** TWRP 3.7.0

**Warning:** This is an experimental build. Flash and use it at your own risk. Back up your data and keep a tested stock firmware restoration package available before proceeding.

For first-login details see the XDA thread. Change the default password before connecting to a network.

## About this project

This project is an experiment to give the Samsung Galaxy Tab 3 Lite 7.0 3G another use.

The stock firmware for this device is based on Android 4.4.4 KitKat. On my tablet, the outdated Google services and included browser no longer meet my needs.

I used the device's stock firmware and the existing postmarketOS device-port information on Nura Wiki as references.

This thread describes an unofficial community build. It is not an official postmarketOS release or a package currently available in the Nura repositories.

## Project status

According to the [Nura Wiki device page](https://wiki.nura.eco/wiki/Samsung_Galaxy_Tab_E_7.0_(SM-T116)_(samsung-goyave3g)), the device has been tested with Nura, but its device package has not yet been added to the Nura repositories and therefore cannot currently be selected in pmbootstrap. The wiki reports: “Kernel compiles, boots.”

The build described in this thread was tested separately on an SM-T116, board revision 0004.

## Overview

This experimental port is based on postmarketOS v23.12 and Alpine Linux 3.19 for armv7, with the XFCE 4 desktop environment.

On the tested SM-T116, the tablet reached the XFCE desktop in landscape at 1024 x 600. The display, touchscreen and touch input are working and map correctly.

Version 0.7 includes a Broadcom BCM43430A1 Bluetooth firmware file and changes to Bluetooth startup. The Bluetooth changes still need confirmation on the device. XFCE volume-key bindings are also included.

This build is intended for experimentation and further development. It is not recommended as a daily-use operating system.

## Tested configuration

- Device: Samsung Galaxy Tab 3 Lite 7.0 3G
- Model: SM-T116
- Codename: goyave3g
- Board revision: 0004
- Recovery: TWRP 3.7.0
- Architecture: armv7
- Display resolution: 1024 x 600
- Orientation: Landscape
- Desktop environment: XFCE 4

## Hardware status

- **Boot and XFCE 4:** Working on the tested SM-T116.
- **Display and landscape:** Working at 1024 x 600.
- **Touchscreen and touch input:** Working and mapping correctly.
- **Wi-Fi:** Connects after selecting a network and entering its password in Network Adapter.
- **Bluetooth:** v0.7 includes a proposed BCM43430A1 firmware and startup change. Controller discovery and pairing are unverified.
- **Audio:** Speaker output works after selecting Speaker instead of Microphone in Audio Mixer. Other audio paths need testing.
- **3D acceleration:** Untested. Nura Wiki notes that it needs the proprietary Mali driver, or an attempt to set up the open-source Lima driver with this manufacturer kernel. See [Mesa Lima driver documentation](https://docs.mesa3d.org/drivers/lima.html).
- **Camera:** Untested. Nura Wiki states that it needs proprietary firmware.
- **Cellular modem, calls, SMS and mobile data:** Untested.
- **Sensors, suspend/resume, battery life and SD card:** Untested.

These results are from one reported test unit. This build does not provide full hardware support.

## Changelog

**Version 0.7**

- Added a Broadcom BCM43430A1 Bluetooth firmware file.
- Changed Bluetooth startup configuration.
- Added XFCE volume-key bindings.

The Bluetooth changes are experimental. Controller detection, scanning and pairing have not been confirmed.

## Downloads

**postmarketOS XFCE v0.7 installer:**

[postmarketOS-Goyave3g-SM-T116-XFCE-v0.7-TWRP-install.zip](https://xdaforums.com/attachments/postmarketos-goyave3g-sm-t116-xfce-v0-7-twrp-install-zip.6426752/)

**Approximate size:** 369 MiB

**TWRP recovery package:**

[twrp-3.7.0_9-0-goyave.img.tar](https://xdaforums.com/attachments/twrp-3-7-0_9-0-goyave-img-tar.6426751/)

**Official TWRP download page:**

[TWRP downloads for goyave](https://dl.twrp.me/goyave/)

The TWRP package is a separate recovery download and is not part of the postmarketOS installer ZIP.

The build was tested using TWRP 3.7.0. Compatibility with other recovery versions has not been confirmed.

**SHA-256 checksum:**

```
304CF1D9AEEB96FFEC57C97057F38B021DD972F3C108AC67DA89249BB8B8369C
```

See the XDA thread for first-login details.

**Screenshots:**

[XFCE desktop screenshot](https://xdaforums.com/attachments/photo_2026-12-19_20-04-43-jpg.6426664/)

## Before installation

- Confirm that the tablet is an SM-T116 / goyave3g.
- Do not flash this package on the Wi-Fi-only SM-T113 or another model.
- Back up personal files and device-specific EFS/radio data.
- Keep a tested stock firmware restoration package available.
- Make sure the tablet has sufficient battery charge.

## Part 1: Install TWRP with Odin

Skip this part if TWRP 3.7.0 is already installed and working on your tablet.

**Requirements:**

- Samsung Galaxy Tab 3 Lite 7.0 3G (SM-T116).
- Windows PC with Samsung USB drivers installed.
- Samsung Odin.
- USB data cable.
- TWRP package: twrp-3.7.0_9-0-goyave.img.tar.

Download the recovery package from the official page:

[TWRP downloads for goyave](https://dl.twrp.me/goyave/)

**Warning:** Installing a custom recovery modifies the device. Back up important data and keep a compatible stock firmware restoration package available.

## Enter Download Mode

1. Disconnect the tablet from the PC.
1. Power off the tablet completely.
1. Press and hold Volume Down + Home + Power at the same time.
1. When the Download Mode warning screen appears, release the buttons.
1. Press Volume Up to confirm and enter Download Mode.
1. Connect the tablet to the PC with the USB cable.

**Download Mode buttons:** Volume Down + Home + Power

## Flash TWRP in Odin

1. Start Odin on the Windows PC.
1. Check that Odin detects the tablet. The ID:COM field should be highlighted and Odin should show an Added message.
1. Click AP. In some older Odin versions, this button is labelled PDA.
1. Select twrp-3.7.0_9-0-goyave.img.tar.
1. Open the Options tab.
1. Disable Auto Reboot.
1. Make sure Re-Partition is disabled.
1. Leave F. Reset Time at its default setting.
1. Do not select PIT, BL, CP or CSC files for this recovery installation.
1. Check that the selected AP file is the TWRP package.
1. Click Start and wait for Odin to finish.
1. Continue only if Odin displays PASS.

**Odin settings:**

```
AP: twrp-3.7.0_9-0-goyave.img.tar
Auto Reboot: Disabled
Re-Partition: Disabled
F. Reset Time: Default
PIT, BL, CP and CSC: Not selected
```

**Do not disconnect the cable, power off the tablet or interrupt Odin while flashing is in progress.**

If Odin displays FAIL, stop. Check the device model, recovery package, drivers, USB connection and Odin log before trying again.

## Boot directly into TWRP after flashing

After Odin displays PASS, boot directly into TWRP. A normal boot into stock Android may restore the original recovery.

1. Disconnect the USB cable after Odin reports success.
1. Hold Power until the tablet exits Download Mode or restarts.
1. As soon as the display turns off, press and hold Volume Up + Home + Power.
1. When the Samsung logo appears, release Power but continue holding Volume Up and Home.
1. Release the remaining buttons when TWRP starts.
1. If TWRP displays a prompt about system modifications, read it and choose the option that matches your needs.

## Enter Recovery Mode when TWRP is already installed

1. Power off the tablet completely.
1. Press and hold Volume Up + Home + Power.
1. When the Samsung logo appears, release Power.
1. Continue holding Volume Up and Home until TWRP starts.
1. Release the buttons.

**Recovery Mode buttons:** Volume Up + Home + Power

The build was tested with TWRP 3.7.0. Button timing and Odin steps should be confirmed on the target device. Proceed only after verifying that TWRP starts correctly on the SM-T116.

## Part 2: Install postmarketOS XFCE v0.7

1. Confirm again that the device is an SM-T116 / goyave3g.
1. Back up personal files and device-specific EFS/radio data, and make sure the stock firmware restoration package is available.
1. Copy postmarketOS-Goyave3g-SM-T116-XFCE-v0.7-TWRP-install.zip to internal storage or a microSD card.
1. Boot into TWRP.
1. Choose Install and select the postmarketOS installer ZIP.
1. Swipe to confirm the installation.
1. Wait for the SYSTEM and KERNEL writes and read-back verification to finish.
1. Do not interrupt power or reboot while installation is in progress.
1. After installation completes, reboot to System.
1. Wait for XFCE to start. The first boot may take longer than usual.

The installer writes the SYSTEM and KERNEL partitions, replacing the existing Android system partition. It checks the expected block devices and verifies image hashes before and after writing.

TWRP compatibility has not been confirmed for every recovery build.

Change the default password immediately after the first boot. Do not reuse it for other accounts or services.

## Configure Wi-Fi

1. Open Network Adapter.
1. Select your wireless network.
1. Enter the network password.
1. Connect.

Wi-Fi connection was reported working on the tested device.

## Configure speaker audio

1. Open Audio Mixer.
1. Select Speaker instead of Microphone.
1. Check speaker output and adjust the volume.

Speaker output works on the tested device with Speaker selected. Other audio paths need testing.

## Known limitations and reporting

- This is an experimental, unofficial port. Missing hardware support and regressions are possible.
- Bluetooth is not confirmed. When testing it, report whether an HCI controller appears, scanning works and pairing succeeds.
- 3D acceleration has not been tested for this build. Nura Wiki mentions the possible need for the proprietary Mali driver, or an attempt to set up the open-source Lima driver with this manufacturer kernel.
- The camera is untested. Nura Wiki states that it needs proprietary firmware.
- Cellular modem, calls, SMS, mobile data, sensors, suspend/resume, battery life and SD card support are untested.
- Include the board revision, recovery version, build version and relevant error output when reporting problems.
- Do not post IMEI numbers, serial numbers, Wi-Fi passwords or EFS contents.

## Support

Support for this build must be provided within this XDA thread. Do not direct users to off-site platforms or media for support.

## Build details

**Operating system:** postmarketOS v23.12  
**Base distribution:** Alpine Linux 3.19  
**Architecture:** armv7  
**Desktop environment:** XFCE 4  
**Device port:** samsung-goyave3g  
**Target device:** Samsung Galaxy Tab 3 Lite 7.0 3G (SM-T116)  
**Release:** v0.7, experimental / unofficial  
**Tested recovery:** TWRP 3.7.0

## Sources and licensing

**Exact kernel/device-port source used for this build:**
The exact kernel revision, patches and defconfig for this build still need verification. The references below are not a complete build source archive.

**Kernel package and source code:**
[linux-samsung-goyave3g - postmarketOS kernel package and source code](https://codeberg.org/JoseskVolpe/pmaports/src/branch/v23.12/device/testing/linux-samsung-goyave3g)

**Kernel source repository:**
[android_kernel_samsung-goyave3g](https://codeberg.org/JoseskVolpe/android_kernel_samsung-goyave3g)

**Device port source (postmarketOS v23.12):**
[device-samsung-goyave3g](https://codeberg.org/JoseskVolpe/pmaports/src/branch/v23.12/device/testing/device-samsung-goyave3g)

**Device documentation:**
[Nura Wiki - Samsung Galaxy Tab E 7.0 (SM-T116) (samsung-goyave3g)](https://wiki.nura.eco/wiki/Samsung_Galaxy_Tab_E_7.0_(SM-T116)_(samsung-goyave3g))

**Stock firmware reference (third-party mirror):**
[Samsung SM-T116 official stock firmware T116XXU0AQA2 (SEK)](https://samfw.com/firmware/SM-T116/SEK/T116XXU0AQA2)

Used only as a reference for device-specific files. Redistribution rights for any proprietary firmware in the installer remain unverified.

**Related projects:**

- [postmarketOS](https://postmarketos.org/)
- [Alpine Linux](https://alpinelinux.org/)
- [XFCE](https://www.xfce.org/)
- [TWRP downloads for goyave](https://dl.twrp.me/goyave/)
- [Mesa Lima driver documentation](https://docs.mesa3d.org/drivers/lima.html)

The links above identify upstream references. Check that the published sources include the exact versions and modifications used for this build, and follow the licenses that apply to each component.

## Contributors

- **[saufle1x](https://github.com/saufle1x)** maintains the build and tests it on the SM-T116.
- **OpenAI Codex** helped prepare the installation guide, verify the installer checksum and publish the v0.7 release.

## Credits

- JoseskVolpe - Kernel and device-port repositories.
- postmarketOS contributors.
- Alpine Linux contributors.
- XFCE contributors.
- Team Win Recovery Project contributors.
- Nura Wiki device-documentation contributors.
- Samsung stock firmware - Used as a reference for device-specific firmware files.

Thanks to the postmarketOS and Alpine Linux contributors, maintainers of the upstream goyave3g device port, Nura Wiki documentation contributors, and everyone working to support older devices.
