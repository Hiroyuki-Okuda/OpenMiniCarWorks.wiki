# Wifi Acceleration

Wifi of the Raspberry Pi sometime respond very slowly.
Two ways to fix.

## Approach 1
Use following command to disable power management feature;

`sudo iwconfig wlan0 power off`

to make the setting permanent, open the startup commands' script 

`sudo geany /etc/rc.local`

and write below before 'exit' statement:

`sudo iwconfig wlan0 power off`


## Approach 2
Fix the options for network interface;

`sudo vim /etc/modprobe.d/8192cu.conf`

or

`sudo geany /etc/modprobe.d/8192cu.conf`

Edit and write as follows;

``# Disable power saving``<br>
``options 8192cu rtw_power_mgnt=0 rtw_enusbss=1 rtw_ips_mode=1``

Save it and reboot
`sudo reboot`




