### Basics

The process of installing a custom operating system involves unlocking the bootloader, which if left that way, means that anybody with physical access to the device could replace the OS / make modifications and it wouldn't be easy to detect. We can re-lock the bootloader after installation on some devices, which provides a level of security similar to what you would have with the default OS, making it such that updates need to be signed by a private key. For more details about this, see the [[FAQ]].

### Versions - TODO add more details
1.0: Public key hardcoded in kernel.

2.0: Public key flashed to a dedicated partition on device. Also known as Android Verified Boot.

### Device List

These are the devices which are currently known to support re-locking the bootloader with a custom OS installed. There are more devices which support this functionality, contributions are welcome.

|Device Name|Codename|Version|Rollback Protection|Restrictions|
|:-:|:-:|:-:|:-:|:-:|
|[[Google Pixel and Pixel XL]]|sailfish and marlin|1.0|x|-|
|[[Google Pixel 2 and Pixel 2 XL]]|walleye and taimen|2.0|✓|-|
|[[Google Pixel 3 and Pixel 3 XL]]|blueline and crosshatch|2.0|✓|-|
|[[Google Pixel 3a and Pixel 3a XL]]|sargo and bonito|2.0|✓|-|
|[[Xiaomi Mi A2]]|jasmine_sprout|1.0|?|Oreo bootloader?|
|[[Xiaomi Mi A3]]|laurel_sprout|2.0|?|?|
|[[Motorola Moto X4]]|payton||?|?|

### Notes
1. Format copied from https://github.com/phhusson/treble_experimentations/wiki