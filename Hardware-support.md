This page is a compilation of remarks that will help you choose the best hardware for your intended use case. Please remember that NircadaOS has been made to transform a dedicated machine into a game console.

## Which systems are supported?
This table shows which systems can be emulated on each of our supported hardware.

|                 |RPi0     |RPi1 |RPi2 |RPi3 |PC |
|-----------------|---------|-----|-----|-----|---|
|2048             |A        |A    |A    |A    |A  |
|3DO              |-        |-    |-    |-    |A  |
|Atari 2600       |?        |A    |A    |A    |A  |
|Atari 7800       |?        |-    |-    |A    |A  |
|Atari Jaguar     |?        |?    |?    |?    |A  |
|Atari Lynx       |?        |A    |A    |A    |A  |
|Cave Story       |?        |B    |A    |A    |A  |
|Dinothawr        |?        |A    |A    |A    |A  |
|Doom             |?        |A    |A    |A    |A  |
|FB Alpha         |-        |C    |B    |A    |A  |
|FFmpeg           |-        |D    |?    |?    |B  |
|Game Boy         |A        |A    |A    |A    |A  |
|Game Boy Advance |C        |B    |A    |A    |A  |
|Game Boy Color   |A        |A    |A    |A    |A  |
|Game Gear        |A        |A    |A    |A    |A  |
|Lutro            |-        |?    |?    |A    |A  |
|Master System    |A        |A    |A    |A    |A  |
|Mega Drive       |A        |A    |A    |A    |A  |
|NES              |A        |B    |A    |A    |A  |
|Neo Geo Pocket   |-        |-    |A    |A    |A  |
|Nintendo 3DS     |-        |-    |-    |-    |A  |
|Nintendo 64      |-        |-    |C    |B    |A  |
|Nintendo DS      |-        |-    |-    |-    |A  |
|Nintendo GC      |-        |-    |-    |-    |A  |
|PCEngine         |A        |A    |A    |A    |A  |
|PCEngine CD      |B        |B    |A    |A    |A  |
|PC-FX            |-        |-    |-    |-    |A  |
|PlayStation      |-        |-    |B    |A    |A  |
|PSP              |-        |-    |C    |B    |A  |
|Quake            |?        |?    |?    |?    |?  |
|Sega 32X         |?        |?    |A    |A    |A  |
|Sega CD          |?        |?    |?    |?    |?  |
|SuperNES         |C        |C    |B    |B    |A  |
|Vectrex          |A        |A    |A    |A    |A  |
|Virtual Boy      |-        |-    |-    |-    |A  |
|WonderSwan Color |-        |-    |?    |A    |A  |

Note: The hardware of a PC can vary significantly, this impacts performance accordingly. Also note that Nintendo 64 currently fails on 32 bit PC.

Meaning of grades:
    
    A = Most games are playable at full speed
    B = Sometimes lag, or may need overclocking, or need a little frameskipping
    C = Slow, but some games are playable, could be improved in the future
    D = Very slow, but at least one game is playable
    - = Not packaged, or will never be playable, or has a huge bug preventing playing
### Raspberry Pi

**CPU:** BCM2835  
**GPU:** VideoCore IV

**Pros:** Silent with no fan. Cheap like $35. Very good compatibility with TVs. Open source video API. Well documented and a large community of users. Uses the normal HDMI cable. Powered with micro USB. Uses SD or microSD cards. Easy to dual boot.

**Cons:** Weak, can't even run snes9x_next at full speed. Obsolete since the RPi2 is out. No SATA. No eMMC. No NAND. No WiFI. No Bluetooth.

**Conclusion:** Buy a RPi3

### Raspberry Pi 2

**CPU:** BCM2836  
**GPU:** VideoCore IV

**Pros:** Powerful enough to run most SNES games with snes9x_next at full speed. Silent with no fan. Cheap like $35. Very good compatibility with TVs. Open source video api. Well documented with a large community of users. Uses the normal HDMI cable. Powered with micro USB. Uses SD or microSD cards. 4 USB ports. Easy to dual boot. Officially supported by OpenELEC.

**Cons:** Still weak, can't run N64 and PSP games at full speed. Some CPS3 arcade games are slow. No SATA. No eMMC. No NAND. No WiFI. No Bluetooth.

**Conclusion:** Invest in a RPi3.

### Raspberry Pi 3

**CPU:** BCM2837  
**GPU:** VideoCore IV

**Pros:** Powerful enough to run most SNES games with snes9x_next at full speed. Silent with no fan. Cheap like $35. Very good compatibility with TVs. Open source video api. Well documented with a large community of users. Uses the normal HDMI cable. Powered with micro USB. Uses SD or microSD cards. 4 USB ports. Easy to dual boot. Officially supported by OpenELEC/LibreELEC. Intagrated Wi-Fi and bluetooth.

**Cons:** Can't run heavy games like PSP games at full speed.

**Conclusion:** A good choice for beginners who want a cheap hardware and a lot of documentation.

### Generic PC

**CPU:** i386, x86_64  
**GPU:** Intel/Nvidia/Radeon

PCs can work very well. In fact, performance depends on its hardware.

Nvidia and Intel graphic cards should work. If you have to choose, choose Intel HD graphics for now.

On PC, you will have to flash a USB drive. This drive can be used as a live environment, allowing you to try NircadaOS on your hardware without installing it. The drive can also be used to install NircadaOS on your PC, but still does not support dual booting so it would be better to use a dedicated machine like a NUC.

**Pros:** Can virtually run any core. The live USB mode is convenient. The shaders can work well. Modular. Officially supported by LibreELEC. Less input lag.

**Cons:** Can be noisy. IO can be slow if not using an SSD. Very expensive. You will see a lot of messages on boot, like the BIOS and the syslinux bootloader. Not easy to dual boot. Not easy to unplug the hard drive to mount it on your laptop.

**Conclusion:** If you want to build the ultimate emulation console with no care for money, choose PC.

## Joypads

All USB joypads can be configured with some efforts. The most common USB joypads are pre-configured. When plugged they will work automatically. Here is [the list of auto-configured joypads](https://github.com/libretro/retroarch-joypad-autoconfig/tree/master/udev) so far. Joypads with no central button can use a L3+R3 combo to trigger the menu.

The best joypads to use with Lakka are:

- XBox 360 wired controller
- Xbox ONE controller
- XBox 360 wireless controller + Microsoft adapter
- Dualshock 3 controller

We also support:

 - 8bitdo NES30Pro
 - Dualshock 4 controller