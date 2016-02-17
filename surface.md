Random notes:

* Freezes whenever wifi is used when running Ubuntu 14.04.3 LTS or 15.10.
* Firmware for Marvell chipset is kept in /lib/firmware/mrvl and is installed by the linux-firmware package.
* When adding a second wifi adapter, the built in interface is renamed from wlan0 to mlan0
* To completely disable mlan0 put ["iface mlan0 inet manual"](http://unix.stackexchange.com/questions/111256/how-to-permanently-disable-a-network-interface) in /etc/network/interfaces then run sudo service network-manager restart.
* [surface3](https://github.com/rubiojr/surface3-kernel/blob/master/README.md) page with directions on updating firmware for wifi adapter.
* [kernel bug](https://bugzilla.kernel.org/show_bug.cgi?id=69661) about adapter's driver being unstable.
* [MS page](http://www.microsoft.com/surface/en-us/support/install-update-activate/pro-update-history?os=windows-10) containing info about updates to the bios.
* [Ubuntu page](https://help.ubuntu.com/community/BIOSUpdate) about updating the bios.
* [Ubuntu bug](https://bugs.launchpad.net/ubuntu/+source/linux/+bug/1449438) about adapter not working.
* [Disabling IPv6](http://askubuntu.com/questions/440649/how-to-disable-ipv6-in-ubuntu-14-04) sometimes helps with odd name resolution problems under Ubuntu on my home network.
* [Forum post](http://ubuntuforums.org/showthread.php?t=2291388) on the wifi adapter issue.
* To boot from a grub commandline: set root=(hd0,gpt2); chainloader (${root})/efi/Microsoft/Boot/bootmgwfw.efi
* grub> ls (hd0,gpt2)/
* [The tool](https://www.boyans.net/dual-boot-repair-windows-10.html) I used to remove grub and restore the normal Windows boot process.
