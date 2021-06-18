# Downstream Linux

3.4.48: `git clone https://github.com/hansemro/kernel_omap_otter-common/ -b p-android-omap-3.4`

3.0.72: `git clone https://github.com/hansemro/kernel_omap_otter-common/ -b cm-11.0`

3.0.31: `git clone https://github.com/hansemro/kernel_omap_otter-common/ -b linux_native`

## Toolchain Matrix (for older kernels and U-Boot)
Source | Status | Additional Comments
-- | -- | --
[CodeSourcery](https://sourcery.mentor.com/sgpp/lite/arm/portal/subscription3053) | - | Contains links to other versions. A license may be needed for some.
[CodeSourcery arm 2010q1-188](https://sourcery.mentor.com/sgpp/lite/arm/portal/package6493/public/arm-none-eabi/arm-2010q1-188-arm-none-eabi-i686-pc-linux-gnu.tar.bz2) | good for building 3.x kernel | Safe option for old kernels
[CodeSourcery arm 2009 and 2010q1-202](https://osdn.net/projects/sfnet_iadfilehost/) | untested |  
[Linaro ARM EABI GCC 4.9-2016.02](https://releases.linaro.org/components/toolchain/binaries/4.9-2016.02/arm-eabi/) | good for u-boot 2014 |
[Linaro ARM GLIBC GCC 5.1-2015.08 Linux HardFloat](https://releases.linaro.org/components/toolchain/binaries/5.1-2015.08/arm-linux-gnueabihf/) | good for 3.0.72 |  
[Linaro ARM GLIBC GCC 5.5-2017.10 Linux HardFloat](https://releases.linaro.org/components/toolchain/binaries/5.5-2017.10/arm-linux-gnueabihf/) | good for 3.0.72, 3.4.48 |  
[Linaro ARM GLIBC GCC 6.5-2018.12 Linux HardFloat](https://releases.linaro.org/components/toolchain/binaries/6.5-2018.12/arm-linux-gnueabihf/) | good for 3.4.4.8, bad for 3.0.72 |  
[Bootlin MUSL/GLIBC/uClib toolchains for armv7 HardFloat](https://toolchains.bootlin.com/releases_armv7-eabihf.html) |  - |  Not everything from Bootlin works
[Bootlin ARM HF GLIBC GCC 5.4](https://toolchains.bootlin.com/downloads/releases/toolchains/armv7-eabihf/tarballs/armv7-eabihf--glibc--stable-2017.05-toolchains-1-1.tar.bz2) | good for 3.0.72 |  
[Bootlin ARM HF MUSL GCC 5.4](https://toolchains.bootlin.com/downloads/releases/toolchains/armv7-eabihf/tarballs/armv7-eabihf--musl--stable-2017.05-toolchains-1-1.tar.bz2) | good for 3.0.72, 3.4.48 |  
[Bootlin ARM HF GLIBC GCC 6.3](https://toolchains.bootlin.com/downloads/releases/toolchains/armv7-eabihf/tarballs/armv7-eabihf--glibc--stable-2018.02-2.tar.bz2) | good for 3.4.48, bad for 3.0.72 |  
[Google ARM EABI GCC 4.8](https://android.googlesource.com/platform/prebuilts/gcc/linux-x86/arm/arm-eabi-4.8) | good for u-boot 2011-2014 | clone as git repo

## Build kernel

TODO

## Rootfs

ODROID Debian rootfs: http://odroid.us/odroid/odroidu2/debian/

## Install

### Preparation: 
- (optional) Backup user data
- Root kindle fire
- Install FFF bootloader and TWRP. 
- Have a computer with adb prepared.

### Backup partitions using TWRP or dd or the entire memory block with adb

TWRP for system, data (easy)
dd if=/dev/block/mmcblk0pN of=/sdcard/mmcblk0pN.img bs=64K
adb pull /dev/block/mmcblk0 mmcblk0.img
/dev/block/mmcblk0: 1 file pulled, 0 s...6 MB/s (7734296576 bytes in 1115.803s)

Unpack zip somewhere.

wipe external storage/sd 

Make partition and format adjustments:

Adjustments will be made to partitions 12 to accommodate partitions 13 (for linux itself: ~4-5 GB) and 14 (for linux boot image: ~100 MB).
For reference:
```
 (parted) print
 print
 Model: MMC MMC08G (sd/mmc)
 Disk /dev/block/mmcblk0: 7818MB
 Sector size (logical/physical): 512B/512B
 Partition Table: gpt
 
 Number  Start   End     Size     File system  Name         Flags
  1      131kB   262kB     131kB                xloader
  2      262kB   524kB     262kB                bootloader
  3      524kB   11.0MB    10.5MB               dkernel
  4      11.0MB  212MB     201MB   ext4         dfs
  5      212MB   229MB     16.8MB               recovery
  6      229MB   296MB     67.1MB  ext4         backup
  7      296MB   307MB     10.5MB               boot
  8      307MB   312MB     5243kB  ext4         splash
  9      312MB   849MB     537MB   ext4         system
 10      849MB   2041MB    1192MB  ext4         userdata
 11      2041MB  2309MB    268MB   ext4         cache
 12      2309MB  2400MB    90.5MB  fat16        media       msftres
 14      2400MB  2500MB    100MB                linuxboot
 13      2500MB  7690MB    5190MB  ext4         linux
```

### Repartition and Install Procedures:

Reboot to recovery and connect the device to the computer. (Confirm device is connected with: adb devices
Enter the following commands
```
$ adb shell
# parted /dev/block/mmcblk0
(parted) resize
Partition number? 12
Start? [2309MB]? 2309
End? [7690MB]? 2500
(parted) mkpart 13 2500 7690
(parted) name 13 linux
(parted) resize
Partition number? 12
Start? [2309MB]? 2309
End? [2500MB]? 2400
(parted) mkpart 14 2400 2500
(parted) name 14 linuxboot
(parted) quit
# mke2fs -T ext4 /dev/block/mmcblk0p13
```

Transfer rootfs to root of partition 13

Context: using debian 6.1 wheezy because of lower kernel version requirement.

Enter the following commands to install Linux:

```
$ adb shell
# mkdir /mnt
# mount /dev/block/mmcblk0p13 /mnt 
# exit
$ adb push rootfs.tgz /mnt
$ adb shell
# cd /mnt
# tar -xzvf rootfs.tgz
Install rc.local to /mnt/etc:
$ adb push rc.local /mnt/etc
$ adb shell chmod +x /mnt/etc/rc.local
$ adb shell umount -r /mnt
```

Install Linux boot image to partition 14:
```
$ adb shell
# idme bootmode 4002 
Once in fastboot mode, enter the following commands:
$ fastboot flash linuxboot ‘09022012 boot.img’
(Optional) Install custom bootloader to quickly boot into linux without computer
Enter the following commands:
$ fastboot flash bootloader ‘u-boot (1).bin’
$ fastboot oem idme bootmode 4000
$ fastboot reboot 
```

### Post-Install

#### Wifi

Install firmware at `lib/firmware`:
```
$ git clone https://github.com/TI-OpenLink/firmwares TI-firmwares
$ adb push TI-firmwares/ti-connectivity /system/lib/firmware/
```

Check dmesg to see if the firmware gets loaded properly.

#### Touchscreen

With downstream 3.0.X and 3.4.48 Android kernels, I was able to get touchscreen up and running by adding a udev rule and letting `libinput` handle touch events.

`/etc/udev/rules.d/90-touch-dev.rules `:
```
KERNEL=="event[0-9]*", SUBSYSTEMS=="input", ATTRS{name}=="ilitek_i2c", ENV{ID_INPUT}="1", ENV{ID_INPUT_TOUCHSCREEN}="1"
KERNEL=="event[0-9]*", SUBSYSTEM=="input", ENV{ID_INPUT}="1", ENV{ID_INPUT_TOUCHSCREEN}="1"
KERNEL=="input[0-9]*", SUBSYSTEMS=="input", ATTRS{name}=="ilitek_i2c", ENV{ID_INPUT}="1", ENV{ID_INPUT_TOUCHSCREEN}="1"
```
