# AD-RC Car TT02 Ver.1.00 Setup

## [OS]
Raspberry Pi OS / Raspberry Pi Imager
https://www.raspberrypi.com/software/

Raspberry Pi OS (32-bit) : 2023-05-03 Released 

Initial user: adrccar
Initial pass: adpi2023 

## [Setup]
1. Connect internet : Wifi / Ethernet

2. Update OS

`sudo apt update`<br>
`sudo apt upgrade`<br>

3. (日本語化)
[[日本語化]]

4. Camera setup 
check camera availability

`vcgencmd get_camera`

may return 
`supported=0 detected=0, libcamera interfaces=0`

**if `supported` is 0**
 - open "/boot/config.txt" file with admin permission
   (`sudo geany /boot/config.txt`)

 - add following in [all] section at last of the file<br>
   `dtoverlay=imx219`<br>
   (see also [ラズパイの【libcamera】を使ってみた。](https://qiita.com/yutaka_m/items/019d05a19b206cbcf571))
 
 - update camera libraries<br>
   `sudo apt install -y python3-libcamera`<br>
   `pip3 install picamera2 --upgrade` <br>
   `sudo apt upgrade`<br>

 - reboot
 - testing camera<bt>
   `libcamera-hello`


