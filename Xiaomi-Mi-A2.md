The Xiaomi Mi A2 supports Verified Boot 1.0

### Notes
* While the device does have the 'vbmeta' and 'avb_custom_key' partitions which may make it seem like the device supports AVB, it's still using the old Nexus / Pixel 1 style implementation, with the verity public key embedded in the kernel.

### Issues
It seems that something has changed with the Pie update, and ever since the first build I haven't been able to get verified boot working. It shows the yellow screen, but then just bootloops.
Either we are missing something, or something change in the bootloader broke this.
I have verified that the device is still using Verified Boot 1.0 by checking the stock images with `avbtool`.

Known Working: V9.6.17.0.ODIMIFE (Oreo)

Broken: V10.0.1.0.PDIMIFJ and above (All Pie builds)

### References
1. https://forum.xda-developers.com/mi-a2/how-to/ota-v9-6-5-0-odimife-t3823445