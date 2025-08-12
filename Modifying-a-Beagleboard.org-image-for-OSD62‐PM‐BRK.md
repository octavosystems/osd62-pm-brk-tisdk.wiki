This page will walk you through the steps you need to follow to generate a Beagleboard.org image for OSD62-PM-BRK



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
   ./osd625_brk_sdk_setup <PATH TO SDK>
   ```
10. Cahnge directory to SDK_PATH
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
