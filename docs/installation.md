# Installation

An unlocked bootloader, a Linux computer, adb, fastboot and pmbootstrap are
required. Back up Android and any existing Linux installation first. Partitioning
and image installation erase data. See [hardware support](hardware.md) for known
limitations.

## Build Nura

Use the Marble pmaports checkout with pmbootstrap. Select `xiaomi-marble`, the
desired user interface and a username during initialization. Add the Nura upstream
remote once before initialization; pmbootstrap reads channel information from it.

```sh
git -C ../pmaports remote add upstream https://gitlab.nura.eco/nura/pmaports.git
git -C ../pmaports fetch --no-tags upstream main
pmbootstrap --aports ../pmaports init
pmbootstrap --aports ../pmaports build firmware-xiaomi-marble linux-xiaomi-marble device-xiaomi-marble
```

Optional userspace patches are described in [development](development.md);
they are not required for installation.

For dual boot, create separate boot and root filesystem images:

```sh
pmbootstrap --aports ../pmaports --boot-size 1024 install --split --no-sparse --filesystem ext4
pmbootstrap --aports ../pmaports export
```

For Linux in userdata, omit `--split` to create a combined disk image. Marble
requires 4096-byte sectors; the device package sets this image sector size.

## Build and install U-Boot

`build-u-boot` needs an ARM64 cross compiler, make, bison, flex, OpenSSL, gzip,
Python with setuptools and pyelftools, swig, xxd and mkbootimg. Supply a backup
of the phone's original Android boot image as the reference image.

```sh
CROSS_COMPILE=aarch64-linux-gnu- ./build-u-boot ../u-boot-marble ../u-boot-build ../boot-reference.img
```

With the phone in fastboot mode, write the generated image to slot B:

```sh
fastboot flash boot_b ../u-boot-build/boot-uboot.img
fastboot set_active b
fastboot reboot
```

Slot A must contain a working Android installation if Android dual boot is
required. Switch back to slot A through fastboot to boot Android.

The U-Boot menu starts Linux after five seconds. Volume buttons stop the
countdown and move between entries; Power selects an entry. Holding Volume Down
at startup opens the menu without a countdown.

## Write the Linux images

Choose **USB mass storage** in U-Boot and identify the exported UFS disk with
`lsblk -o NAME,SIZE,MODEL,TRAN,LOG-SEC,PARTLABEL,MOUNTPOINTS`. Use the whole disk,
not a partition. Unmount its target filesystems before installation. The examples
below use `/dev/sdX`; replace it with the phone's disk.

| Layout | Image files | Effect |
| --- | --- | --- |
| `dual` | Boot and root filesystem images | Allocates Linux partitions and reduces Android userdata |
| `userdata` | Combined disk image | Replaces Android userdata with Linux |
| `reinstall` | Boot and root filesystem images | Replaces Linux in existing `linux_boot` and `linux_root` partitions |

For a new dual-boot layout, inspect the installation plan:

```sh
sudo ./marble-install /dev/sdX --layout dual --boot /tmp/postmarketOS-export/xiaomi-marble-boot.img --rootfs /tmp/postmarketOS-export/xiaomi-marble-root.img
```

Add `--apply` to write the displayed targets. `--rootfs-size 64G` and
`--boot-size 1G` set the Linux allocations. Creating a dual-boot layout requires
formatting the reduced Android userdata partition in Android recovery before
Android can boot again; the installer does not shrink its filesystem.

To use the entire userdata allocation for Linux:

```sh
sudo ./marble-install /dev/sdX --layout userdata --image /tmp/postmarketOS-export/xiaomi-marble.img
```

Inspect the plan and add `--apply` to install. A GPT backup does not back up
Android or Linux file contents.

For an existing dual-boot installation, use `--layout reinstall` with the split
images. For an existing userdata installation, use `--layout reinstall --image`
with the combined image. These operations replace the installed Linux system.

## Updates

Update Nura packages normally with `/boot` mounted. Kernel updates regenerate
extlinux and leave U-Boot in the Android boot slot. Boot and root filesystem
images must come from the same installation.
