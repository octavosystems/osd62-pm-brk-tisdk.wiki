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