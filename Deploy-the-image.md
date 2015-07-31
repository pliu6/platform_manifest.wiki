1. Make sure your hammerhead device has USB debugging enabled.
2. Enter the bootloader and unlock the device

    adb reboot-bootloader

    fastboot oem unlock

3. Flash the device, and reboot it

    fastboot -w update \<image\>

    fastboot continue
