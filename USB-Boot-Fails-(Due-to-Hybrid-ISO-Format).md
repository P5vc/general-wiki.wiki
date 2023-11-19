## Sections

- [Indicator](#indicator)
- [Cause](#cause)
- [Technical Details](#technical-details)
- [Examples](#examples)
- [Workaround](#workaround)
- [Solution](#solution)

## Indicator

When attempting to boot to a USB device from the Heads (or PureBoot) menu, it fails with the following error message:

```
mount: mounting /dev/sdb1 on /media failed: invalid argument
/bin/media-scan: line 25 [: -ne: unary operator expected
!!!!! Something failed during USB boot
!!!!! Starting recovery shell
```

## Cause

A confirmed cause of this issue is attempting to boot from a USB device that has both an [ISO 9660](https://en.wikipedia.org/wiki/ISO_9660) filesystem (which is bootable only from optical media) and a partition table. This commonly occurs when an image utilizing the Hybrid ISO Format (likely created using the [isohybrid](https://wiki.syslinux.org/wiki/index.php?title=Isohybrid) utility) is written to the USB device.

## Technical Details

When using the Heads (or PureBoot) GUI to `USB boot`, a chain of shell scripts is actually running behind the scenes to facilitate the request. Many of these shell scripts begin by using the dot utility to load "libraries" containing common functions or configuration settings into the current environment, to be referenced at a later point. One such "library" is the [`/etc/functions`](https://github.com/linuxboot/heads/blob/1f39d16c25b426b176cefe4f8ef786c8743aed3d/initrd/etc/functions) file, which happens to contain the [`list_usb_storage()`](https://github.com/linuxboot/heads/blob/1f39d16c25b426b176cefe4f8ef786c8743aed3d/initrd/etc/functions#L135) function housing the faulty logic that forms the root cause of this issue.

This function is called by a number of scripts involved in various stages of the USB boot process (or invoked following some alternate menu selections), and after tracing the execution flow starting from the main menu of the GUI and continuing until the error is encountered, it can be confirmed that this function *does* affect the standard USB boot process, and *is* called shortly before the error occurs. Here's a walkthrough of the execution flow:

1. The main menu of the GUI is displayed by the [`show_main_menu()`](https://github.com/linuxboot/heads/blob/1f39d16c25b426b176cefe4f8ef786c8743aed3d/initrd/bin/gui-init#L390) function.
1. The user selects the ` Options -->` item from the menu, resulting in the [`show_options_menu()`](https://github.com/linuxboot/heads/blob/1f39d16c25b426b176cefe4f8ef786c8743aed3d/initrd/bin/gui-init#L423) function [being called](https://github.com/linuxboot/heads/blob/1f39d16c25b426b176cefe4f8ef786c8743aed3d/initrd/bin/gui-init#L412).
1. The user selects the ` Boot Options -->` item from the options menu, resulting in the [`show_boot_options_menu()`](https://github.com/linuxboot/heads/blob/1f39d16c25b426b176cefe4f8ef786c8743aed3d/initrd/bin/gui-init#L484) function [being called](https://github.com/linuxboot/heads/blob/1f39d16c25b426b176cefe4f8ef786c8743aed3d/initrd/bin/gui-init#L445).
1. The user selects the ` USB Boot` item from the boot options menu, resulting in the [`/bin/usb-init`](https://github.com/linuxboot/heads/blob/1f39d16c25b426b176cefe4f8ef786c8743aed3d/initrd/bin/usb-init) script [being executed](https://github.com/linuxboot/heads/blob/1f39d16c25b426b176cefe4f8ef786c8743aed3d/initrd/bin/gui-init#L502).
1. The USB initialization script [executes](https://github.com/linuxboot/heads/blob/1f39d16c25b426b176cefe4f8ef786c8743aed3d/initrd/bin/usb-init#L14) the [`/bin/media-scan`](https://github.com/linuxboot/heads/blob/1f39d16c25b426b176cefe4f8ef786c8743aed3d/initrd/bin/media-scan) script with the argument `usb`.
1. The `usb` argument matches [this logic](https://github.com/linuxboot/heads/blob/1f39d16c25b426b176cefe4f8ef786c8743aed3d/initrd/bin/media-scan#L21) within the `/bin/media-scan` script, resulting in the [`/bin/mount-usb`](https://github.com/linuxboot/heads/blob/1f39d16c25b426b176cefe4f8ef786c8743aed3d/initrd/bin/mount-usb) script [being run](https://github.com/linuxboot/heads/blob/1f39d16c25b426b176cefe4f8ef786c8743aed3d/initrd/bin/media-scan#L23).
1. The `/bin/mount-usb` script [calls](https://github.com/linuxboot/heads/blob/1f39d16c25b426b176cefe4f8ef786c8743aed3d/initrd/bin/mount-usb#L82) the `list_usb_storage()` function, and redirects its output to the file `/tmp/usb_block_devices`.
1. [The option](https://github.com/linuxboot/heads/blob/1f39d16c25b426b176cefe4f8ef786c8743aed3d/initrd/bin/mount-usb#L116-L118) or one of [the options](https://github.com/linuxboot/heads/blob/1f39d16c25b426b176cefe4f8ef786c8743aed3d/initrd/bin/mount-usb#L121-L125) found in the `/tmp/usb_block_devices` file is [set as the value](https://github.com/linuxboot/heads/blob/1f39d16c25b426b176cefe4f8ef786c8743aed3d/initrd/bin/mount-usb#L163) of the `USB_MOUNT_DEVICE` variable.
1. The `mount` command [is called](https://github.com/linuxboot/heads/blob/1f39d16c25b426b176cefe4f8ef786c8743aed3d/initrd/bin/mount-usb#L202) with the `USB_MOUNT_DEVICE` variable supplied as the argument corresponding with the source to be mounted. This is the command that fails with a non-zero exit code and prints the `invalid argument` error message to `stderr`.

When mounting a USB device that has had an image utilizing the Hybrid ISO Format written to it, the block device itself should be the source for the mount operation, not a partition. This is because the filesystem to be mounted is the [ISO 9660](https://en.wikipedia.org/wiki/ISO_9660) filesystem, which was specifically designed for (readonly) optical media. Unlike modern drives which almost universally make use of partition tables, requiring the creation of individual partitions within which to store a filesystem, the ISO 9660 filesystem was meant to be written directly to a disc. Therefore, although the `isohybrid` utility can embed a [Master Boot Record](https://en.wikipedia.org/wiki/Master_boot_record) within the filesystem to portray the existence of a standard partition, thereby meeting the requirements for the block device to be booted from, it does not change the fact that the filesystem itself resides at the root of the block device. As a result, if the `fdisk -l` output for the bootable USB is as follows, the command proper command required to mount the device would be `mount -o ro /dev/sdb /media`, **not** `mount -o ro /dev/sdb1 /media`. Notice that if you try to run the latter command, the `mount` command will fail with an `invalid argument` error message.

Example `fdisk -l` output for the bootable USB:

```
Disk /dev/sdb: 28.9 GiB, 31029460992 bytes, 60604416 sectors
Disk model: USB DISK 3.0    
Units: sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 512 bytes / 512 bytes
Disklabel type: dos
Disk identifier: 0x00000000

Device     Boot Start      End  Sectors  Size Id Type
/dev/sdb1  *        1 12350159 12350159  5.9G 83 Linux
```

If we take a look at the `list_usb_storage()` function's [logic](https://github.com/linuxboot/heads/blob/1f39d16c25b426b176cefe4f8ef786c8743aed3d/initrd/etc/functions#L146-L189) (also found [here](https://source.puri.sm/firmware/pureboot/-/blob/Release-28.2/initrd/etc/functions#L105-139) in PureBoot), we can see that it is designed to only return a block device's partitions, if they exist, and omit the block device itself. In fact, the block device itself is only returned when there are no partitions detected for the device, or if the `disks` argument is supplied when calling the function (in which case no partitions will ever be output). Here's an excerpt from this function containing relevant comments from the developer:

```bash
# If the device has a partition table, ignore it and
# include the partitions instead - even if the kernel
# hasn't detected the partitions yet.  Such a device is
# never usable directly, and this allows the "wait for
# disks" loop in mount-usb to correctly wait for the
# partitions.
```

To tie it all together:

1. The desired USB boot device contains an image utilizing the Hybrid ISO Format.
    - The Hybrid ISO Format writes the ISO 9660 filesystem to the root of a block device.
        + Therefore, the path of the block device (not a partition) must be used as the source when mounting the filesystem.
    - The Hybrid ISO Format embeds a partition table within the ISO 9660 filesystem, to expand boot compatibility to non-optical media.
        + Therefore, the `fdisk -l` output for a device containing an image utilizing the Hybrid ISO Format will show a valid partition table defining a single partition.
1. The USB boot logic used by Heads (and PureBoot) uses `fdisk -l` to check if a potential USB boot device contains one or more partitions. If it does, only those partitions are outputted (and consequently written to `/tmp/usb_block_devices`).
    - Therefore, only the path of the first detected partition on the desired USB boot device will be written to `/tmp/usb_block_devices`, and not the root path of the block device.
1. The contents of the `/tmp/usb_block_devices` file is used to select the source to be provided to the `mount` command.
1. The `mount` command is run with an invalid source argument. This argument, taken from `/tmp/usb_block_devices`, specifies the path of the desired USB boot device's partition as the source, instead of the root path of the block device (which is what contains the mountable ISO 9660 filesystem). Consequently, the command returns an error, and booting from the desired USB device fails.

## Examples

### Qubes OS Installation Media

Beginning with [Qubes OS 4.2 RC3](https://www.qubes-os.org/news/2023/09/03/qubes-os-4-2-0-rc3-available-for-testing/), the Qubes OS builder [began](https://github.com/QubesOS/qubes-builderv2/commit/b170aeba3163ab368f9fff55cee417ed957080d8) passing the `-part_like_isohybrid` argument to [`xorrisofs`](https://www.gnu.org/software/xorriso/man_1_xorrisofs.html) when creating the installation media. This immediately resulted in multiple people running into this issue when attempting to install Qubes OS on a system with Heads (or PureBoot) firmware. Here's [an example](https://forum.qubes-os.org/t/qubesos-4-2-rc3-clean-install-issue-on-librem-14/21051) from the Qubes OS Forum.

## Workaround

There are quite a few ways to work around this issue, some more elegant than others. However, because the target environment is non-persistent (meaning that any changes you make to the above logic will be lost after rebooting), it's recommended to simply use a quick and easy resolution like the one outlined below, rather than spend a significant amount of time attempting to perfectly correct the faulty logic.

A quick and easy workaround:

1. Attempt to boot from the desired USB device. After the error described in this documentation occurs, you should be automatically dumped into a recovery shell.
1. Record the root path of the block device for your bootable USB. If you're not sure what it is, try running `fdisk -l` and examining the output. It is likely that the path will be `/dev/sdb`.
1. Edit the `/bin/usb-autoboot.sh` script to manually write the correct block device path to the `/tmp/usb-autoboot-usb-storage` file, instead of relying on the `list_usb_storage()` function to (incorrectly) determine the correct path(s).
    - You can use `vi` to edit the file, like so:
        1. Open the file in `vi` for editing using the following command: `vi /bin/usb-autoboot.sh`
        1. Use the arrow keys on your keyboard to navigate to the line containing the `list_usb_storage` function call with its output redirected to `/tmp/usb-autoboot-usb-storage`. Alternatively, you can type the following (and then press "Enter") to automatically search for and jump to the line: `/list_usb_storage`
        1. With your cursor at the beginning of the specified line, type `i` to enter Insert Mode, then type `# ` to comment-out the line. Finally, press "Esc" to return to Command Mode.
        1. Press `o` to open a new line below the line we just commented-out and automatically enter Insert Mode. Then type `printf '/dev/sdb\n' > /tmp/usb-autoboot-usb-storage` (replacing `/dev/sdb` with the path you recorded in step 2) to override the `list_usb_storage()` function's output with the correct path. Finally, press "Esc" to return to Command Mode.
        1. Press `:wq!` followed by "Enter" to forcefully save the changes made to the file and then quit `vi`.
1. Run the patched autoboot script using the following command, to successfully boot from the USB device: `/bin/usb-autoboot.sh`

## Solution

The ideal permanent solution would be to correct the faulty logic. This could be accomplished by changing the logic to always include the root block device as a valid boot option. Alternatively, the logic could be expanded to automatically detect if a potential USB boot device contains the ISO 9660 filesystem, and if so, including the root block device as a valid boot option, regardless of whether or not a valid partition is detected.
