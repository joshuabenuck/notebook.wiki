Random notes:

* Freezes whenever wifi is used when running Ubuntu 14.04.3 LTS or 15.10.
* Firmware for Marvell chipset is kept in /lib/firmware/mrvl and is installed by the linux-firmware package.
* When adding a second wifi adapter, the built in interface is renamed from wlan0 to mlan0
* To completely disable mlan0 put "mlan0 inet manual" (or something like that) in /etc/network/interfaces then run sudo service network-manager restart.