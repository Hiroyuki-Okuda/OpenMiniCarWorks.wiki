# AD-RC Car TT02 Ver.1.00 Setup

## [OS]
Raspberry Pi OS / Raspberry Pi Imager
https://www.raspberrypi.com/software/

Raspberry Pi OS (32-bit) Bullseye : 2023-05-03 Released 
[https://www.raspberrypi.com/software/operating-systems/#raspberry-pi-os-legacy-32-bit](https://www.raspberrypi.com/software/operating-systems/#raspberry-pi-os-legacy-32-bit)

Raspberry Pi OS (Legacy:Bullseye) with desktop : 2023-05-03 Released 
[https://www.raspberrypi.com/software/operating-systems/#raspberry-pi-os-legacy-64-bit](https://www.raspberrypi.com/software/operating-systems/#raspberry-pi-os-legacy-64-bit)

## [Setup]
1. Connect internet : Wifi / Ethernet

2. Update OS

`sudo apt update`<br>
`sudo apt upgrade`<br>
`sudo pip install --upgrade pip`<br>

3. (Language)
[[日本語化]]


***
4. Camera setup 

check camera availability

`cameralib-hello`

**if `cameralib-hello` does not work**
 - open "/boot/config.txt" file with admin permission
   (`sudo geany /boot/config.txt`)

 - add following in [all] section at last of the file<br>
   `[all]`<br>
   `dtoverlay=imx708`<br>
   (see also [ラズパイの【libcamera】を使ってみた。](https://qiita.com/yutaka_m/items/019d05a19b206cbcf571))
   Frenove camera: `dtoverlay=imx219`<br> 
   Raspberry Pi Camera V3:  `dtoverlay=imx708`<br> 

 - update camera libraries<br>
   `sudo apt install -y python3-libcamera`<br>
   `pip3 install picamera2 --upgrade` <br>
   `sudo apt upgrade`<br>

 - reboot
 - testing camera<bt>
   `libcamera-hello`

Test legacy camera interface<br>
`vcgencmd get_camera`<br>
supported=1, detected=0, libcamera interface=1 <br>
(detected can be 0. supported and interface must be 1.)

**if `supported or interface = 0`**
  config and enable legacy camera <br>
  `sudo raspi-config` <br>
  3. Interfaces -> 1. Legacy camera -> enable -> reboot <br>
  then, check `vcgencmd get_camera` again.

***
5. Lidar setup
Setup RPLidar A1M8 for python<br>
`pip install rplidar-roboticia`
Or `sudo pip3 install rplidar-roboticia`

***
6. Open CV <br>
setup numpy and atlas

`pip3 install numpy --upgrade` <br>
`sudo apt install libatlas3-base` <br>
`sudo apt-get install libopenblas-base` <br>
`sudo apt install python3-opencv` <br>

(下記はなぜかものすごい時間がかかったうえ，失敗した) <br>
`pip install opencv-python`

***
7. pigpio setup

(normally not necessary)

`sudo apt install pigpio python3-pigpio`

set auto launch pidpiod

`sudo systemctl enable pigpiod.service `

or open the auto-exec setting file

`sudo geany /etc/rc.local`

and write "pipiod" before exit command

`pidpiod`
`exit 0`


### [Device Tests] 
10. Get AD-RC Car repository for test<br>
Here use home directory for testing for example.<br>
`adrrccar@raspberrypi:~ $ git clone https://github.com/Hiroyuki-Okuda/OpenMiniCarWorks/`

* if you have the error like:

`fetch-pack: unexpected disconnect while reading sideband packet`<br>
`fatal: early EOF`<br>
`fatal: index-pack failed`<br>

execute the following command to extend the buffer:

`sudo git config --global http.postBuffer 524288000`


11. Do tests <br>
`cd OpenMiniCarWorks/scripts/device_test/rccar_tests`<br>

[camera test]
- `cd test_camera`<br> 
- `python camera_test.py` <br>
  you may find 'test.jpg' if camera works.

[Lidar test]
- `cd test_lidar` <br>
- `python RPLidarA1M8_test.py`<br>
  you may see "Got xxx measurements" messages

* if you find the error `ttyUSB0` not found, please check and change micro-USB cable 
to connect RPLidar A1. The power supply to RPLidar can be a problem.

[Encoder test]
- `cd test_encoder` <br>
- `python speed_observer2.py` <br>
  you may see encoder counts and velocity

[Actuation test]
- connect battery of RC Car
- `cd test_PWM`
- `python key_jog.py`
- main switch on <br>
  (beep sound; servo & speed controller alert when PWM signal for neutral position is missing)
- Push keiboard to operate.  <br>
  -- 'a':steer left
  -- 'd':steer right 
  -- 's':speeding up 
  -- 'w':speeding down 
  -- 'n':return to neutral 
  -- 'enter': finish
- Take note for the following values and threasholds
  -- Steering / Speed controller neutral (around 9.6 to 10.1)
  -- Steering left-max, right-max 
  -- Speed forward-max, backward-max

 [Note]<br>
 - You need 'double action' for backward driving; 'back'->'neutral'->'back' command enables backward driving 
 - Beep sounds means lacking of the PWM signal. Check the connection and pin# for PWM
  
   
