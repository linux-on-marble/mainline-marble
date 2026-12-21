# Development

The port uses three source repositories:

- [pmaports](https://github.com/linux-on-marble/pmaports): Nura device packages, kernel patches and configuration.
- [u-boot-marble](https://github.com/linux-on-marble/u-boot-marble): the phone's U-Boot support.
- [firmware-xiaomi-marble](https://github.com/linux-on-marble/firmware-xiaomi-marble): device firmware and sensor data.

This repository supplies the installation tools and project documentation.
[origins.json](../origins.json) records kernel and userspace patch provenance and source commits.

## Kernel changes

Build through pmbootstrap so the toolchain and package configuration match Nura.
Select `xiaomi-marble` in a pmbootstrap configuration using this pmaports checkout.

```sh
pmbootstrap kconfig edit linux-xiaomi-marble
pmbootstrap kconfig check linux-xiaomi-marble
pmbootstrap build linux-xiaomi-marble
```

Keep patches in `device/testing/linux-xiaomi-marble`, listed in application order
in its APKBUILD. Follow the Linux kernel coding style and commit message rules.
Keep externally authored patches unchanged; put board-specific adaptations in
separate patches. Update the provenance entry when adding or replacing a patch.

Device-tree changes must describe hardware rather than compensate for userspace
policy. Check affected bindings with `dtbs_check` and compile the Marble DTB with
the complete patch series applied. Test cold boot and resume when changing clocks,
regulators, GPIOs or power domains.

## Device integration

Userspace integration belongs in `device/testing/device-xiaomi-marble`. Keep it
independent of the desktop environment and audio server. Use ALSA UCM for audio
routes and existing Nura services for modem, sensors and boot updates.

Refresh APKBUILD checksums for changed package inputs before building:

```sh
pmbootstrap checksum device-xiaomi-marble
pmbootstrap build device-xiaomi-marble
```

Deploy kernel, modules and DTB together. Confirm that `/boot` is mounted before a
package update. Test affected hardware on the phone; a successful build or a
registered device is insufficient evidence of functional support.

## Optional userspace patches

Camera capture works with the standard libcamera package. The patched libcamera
package in `pmaports/temp/libcamera/` additionally provides sensor-specific gain
handling for Marble. It is not a required device dependency.

To build the patched package manually:

```sh
pmbootstrap --aports ../pmaports build --arch=aarch64 --force libcamera
```

Install matching versions of the library and its IPA and application subpackages.
A suitable cached package can be reused during normal installation.

For GNSS experiments, [ModemManager MR !1463](https://gitlab.freedesktop.org/mobile-broadband/ModemManager/-/merge_requests/1463)
provides AFW client registration and position-report handling. It requires libqmi
with LOC client identification support and is not required for installation.

## Reporting problems

Include the kernel version, installed device package versions, a description of
the failure and relevant kernel and service logs. For regressions, identify the
last working source revision. Avoid sharing SIM identifiers, personal network
details or device-specific calibration data.
