For the Raspberry Pi, there are two alternative installation methods that allows multiboot. Some users want to dual boot NircadaOS and OpenELEC. NOOBS is the prefered method.

## NOOBS

Works for RPi1 and RPi2.

<http://www.raspberrypi.org/help/noobs-setup/>

 1. Format your SD card as FAT32
 2. Download NOOBS lite from here <http://www.raspberrypi.org/downloads/>
 3. Extract NOOBS lite to your SD card
 4. Get the latest __NircadaOS-RPi.*-noobs.tar__ from here <http://sources.bandanet.org/NircadaOS/Tooronto/RPi.arm/>
 5. Extract __NircadaOS-RPi.*-noobs.tar__ to the __os__ folder in your SD card
 6. Boot your RPi with your SD card, NircadaOS should appear in the OS list

## PlopKexec Boot Manager

If you want to install NircadaOS on a PC that does not support USB booting, but has a CD drive.

<https://www.plop.at/en/bootmanagers.html>

> PlopKexec is a Linux Kernel based boot manager for autodetecting and chainloading Linux distributions from USB and CD/DVD. It works even if no Bios USB support is available. 