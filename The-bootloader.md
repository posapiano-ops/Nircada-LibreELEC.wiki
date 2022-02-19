The bootloader is the software that will boot the Linux kernel, the core component of NircadaOS.

NircadaOS uses the following bootloaders:

  * **syslinux** / **grub** - on the PC
  * **bcm2835-bootloader** - on Raspberry Pi
  * **u-boot** - on other ARM boards

The booloader configuration file is generally present on the first partition of NircadaOS. It contains some useful settings that will be passed to the kernel. The name of this file differs depending on the platform:

  * **On Raspberry Pi** - file name: `cmdline.txt`
  * **On the Generic PC** - file name: `syslinux.cfg` and `EFI/BOOT/grub.cfg`

The name of the argument passed from the bootloader to the Linux kernel is called the **cmdline**.

## Editing the cmdline

### On Raspberry Pi

Edit `cmdline.txt` in the first partition of your SD card. This first partition is FAT32, so you can just plug the SD card in your PC to find that file.

The cmdline on RPi looks like this:

    boot=/dev/mmcblk0p1 disk=/dev/mmcblk0p2 quiet ssh vt.global_cursor_default=0 loglevel=2

### On Generic PC

You can edit the files directly using a text editor, but also from your NircadaOS device, if you have access to the [command line interface](Accessing-NircadaOS-command-line-interface).

Remount the /flash mount r/w:

    mount -o remount,rw /flash

Edit the two config files with nano:

    nano /flash/syslinux.cfg
    nano /flash/EFI/BOOT/syslinux.cfg

There are two files to support both BIOS and EFI boot.

In `syslinux.cfg` cmdline starts with `APPEND`, in `grub.cfg` with `linux`. There are two sections - `Live` and `Installer`, edit the cmdline in the `Live` section.

`syslinux.cfg`:

    LABEL live
      KERNEL /KERNEL
      APPEND boot=UUID=1106-4449 disk=UUID=25c49e90-d6b6-4486-8c2c-12f15a6bef65 tty portable quiet

`grub.cfg`:

    menuentry "Live" {
            search --set -f /KERNEL
            linux /KERNEL boot=UUID=1106-4449 disk=UUID=25c49e90-d6b6-4486-8c2c-12f15a6bef65 tty grub_portable quiet
    }




