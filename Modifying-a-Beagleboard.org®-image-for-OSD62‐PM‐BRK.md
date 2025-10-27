This page will walk you through the steps you need to follow to generate a Beagleboard.org® image for OSD62-PM-BRK



## Preparing an SD card
1. Download Beagleplay image from this link: https://files.beagle.cc/file/beagleboard-public-2021/images/beagleplay-debian-12.7-xfce-arm64-2024-09-04-12gb.img.xz
2. Uncompress the file:
   ```
   unxz beagleplay-debian-12.7-xfce-arm64-2024-09-04-12gb.img.xz
   ```
3. Conect SD card to Host computer
4. Determine the name of SD card:
   ```
   lsblk
   ```
5. Flash the image to the SD card (Repalce sdX with appropriate path for your SD card):
   ```
   sudo dd if=beagleplay-debian-12.7-xfce-arm64-2024-09-04-12gb.img of=/dev/<sdX> bs=10M conv=fdatasync status=progress
   ```
The SD card is now prepared with a default Beagle image. You will need to modify this SD card to boot OSD62-PM-BRK using the following steps.


## Generating images for OSD62-PM-BRK:
1. Install TI Processor SDK from this link: https://dr-download.ti.com/software-development/software-development-kit-sdk/MD-PvdSyIiioq/10.01.10.04/ti-processor-sdk-linux-am62xx-evm-10.01.10.04-Linux-x86-Install.bin

2. Run TI SDK installation:
   ```
   ./ti-processor-sdk-linux-am62xx-evm-10.01.10.04-Linux-x86-Install.bin
   ```

4. Follow instructions on screen. Choose Destination location: SDK_PATH
5. Run setup.sh to install dependencies and setup SDK - follow prompts
   ```
   cd <PATH TO SDK>
   ./setup.sh
   ```
6. Clone this repository:
   ```
   git clone https://github.com/octavosystems/osd62-pm-brk-tisdk
   ```
7. Change directory to this repository location
   ```
   cd osd62-pm-brk-tisdk/
   ```
8. Make osd625_brk_sdk_setup script executable
   ```
   chmod +x osd625_brk_sdk_setup.sh
   ```
9. Run the setup script from osd62-pm-brk-tisdk(BRK_PATH) location
   ```
   ./osd625_brk_sdk_setup.sh <PATH TO SDK>
   ```
10. Change directory to SDK_PATH
   ```
   cd <PATH TO SDK>
   ```
11. Build u-boot
   ```
   make u-boot
   ```
12. Build Linux device trees
   ```
   make linux-dtbs
   ```
13. Install u-boot binaries:
    ```
    make u-boot_install DESTDIR=/media/<user_name>/BOOT/
    ```
14. Install OSD62-PM-BRK board device tree
    ```
    sudo cp board-support/ti-linux-kernel-6.6.58+git-ti/arch/arm64/boot/dts/ti/k3-am625-osd625-brk.dtb /media/<user_name>/BOOT/ti/
    ```
15. Set new root directory to the root directory of the SD card
    ```
    sudo chroot /media/<user_name>/rootfs
    ```
16. Change directory to graphical.target.wants
    ```
    cd /lib/systemd/system/graphical.target.wants/
    ```
17. Enable lightdm service for display by creating a symbolic link in graphical.target.wants directory
    ```
    ln -s ../lightdm.service
    ```
18. Change directory to multi-user.target.wants
    ```
    cd /lib/systemd/system/multi-user.target.wants/
    ```
19. Enable NetworkManager service for display by creating a symbolic link in multi-user.target.wants directory
    ```
    ln -s ../NetworkManager.service
    ```
20. Exit out of root directory of the SD card
    ```
    exit
    ```
15. [#Optional] Install Display panel device tree overlay
    ```
    sudo cp board-support/ti-linux-kernel-6.6.58+git-ti/arch/arm64/boot/dts/ti/k3-am625-osd625-brk-microtips-mf101hie-panel.dtbo /media/<user_name>/BOOT/overlays/
    ```
16. [#Optional] Install CSI Camera overlay
    ```
    sudo cp board-support/ti-linux-kernel-6.6.58+git-ti/arch/arm64/boot/dts/ti/k3-am625-osd625-brk-csi2-ov5640.dtbo /media/<user_name>/BOOT/overlays/
    ```
17. [#optional] Enable Display+Camera overlay.To enable the the overlay for Display/Camera/both, add the following variable to label "microSD (default)" in file /media/<user_name>/BOOT/extlinux/extlinux.conf
    ```
    fdtoverlays /overlays/k3-am625-osd625-brk-microtips-mf101hie-panel.dtbo /overlays/k3-am625-osd625-brk-csi2-ov5640.dtbo
    ```
18. Unmount the SD card
    ```
    sudo umount /media/<user_name>/*
    ```
The SD card is now ready. You can insert the SD card into OSD62-PM-BRK's SD card slot.

## Powering your OSD62-PM-BRK board
### Via USB
1. Using a USB cable to connect the USB-C Upstream Facing Port(UFP) and host computer's USB port will initialize a USB RNDIS interface
2. In your browser you can use this address: https://192.168.7.2:3000/?folder=/home/debian to open the VSCode server hosted by OSD62-PM-BRK
3. Clicking on Terminal>New Terminal will bring up the command line interface

### Using UART console
1. Connect USB to UART adapter to Host machine USB port
2. Connect UART side of the USB to UART adapter to UART header(JP1) of OSD62-PM-BRK
3. Connect accessories: Camera/Display. Note that the display comes with it's own power supply. Display needs to be powered separately from the board
4. Bring-up a terminal application(Putty/Minicom/picocom) on host machine for the USB to UART adapter:
   ```
   picocom -b 115200 /dev/ttyUSB[x]
   ```
5. Use a USB-C cable to connect the host machine to OSD62-PM-BRK
6. Bootlogs should appear on the terminal application
7. Board login username: "debian". Password is "temppwd". You will be prompted to change it on your first login
8. Start your application development!

For technical support, please visit: https://octavosystems.com/forums/