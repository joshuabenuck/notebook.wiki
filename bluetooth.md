### Bluetooth

Bluetooth 'classic' is very [different from version 4.0](https://en.wikipedia.org/wiki/Bluetooth#Bluetooth_v4.0). The [Tessel BLE Getting Started Guide](https://github.com/tessel/t1-docs/blob/master/tutorials/ble-getting-started.md) is a great place to start.

## edison process

    configure_edison --setup
    rfkill unblock bluetooth
    rfkill list
    bluetoothctl
    scan on
    discoverable on
    agent on
    pair MAC_ADDR
    trust MAC_ADDR
    exit
    wget http://downloadmirror.intel.com/24909/eng/SPP-loopback.py
    python SPP-loopback.py &

[MS article](http://windows.microsoft.com/en-us/windows/choose-com-port-bluetooth#1TC=windows-7) on setting up a bluetooth COM port.

On Windows 8, right click on bluetooth in the taskbar and select "Open Settings". In the COM port tab, add an outgoing COM port. Browse for the edison. If the python script is running, you will be able to add a COM port. If not, it will complain that the device does not have a serial port.

### BLE

The Windows APIs are [horribly broken](http://stackoverflow.com/questions/19959261/how-to-scan-for-bluetooth-low-energy-devices-in-windows-8-desktop) (at least until Windows 10). There is no way to enumerate BLE devices.

The tessel [BLE module](https://github.com/tessel/ble-ble113a) uses a [BlueGiga BLE113](https://www.bluegiga.com/en-US/products/ble113-bluetooth-smart-module/#login-modal).

BLE113:

* [Docs](http://www.silabs.com/support/pages/document-library.aspx?p=Wireless%20-%20Bluetooth&f=Bluetooth%20Smart%20Modules&pn=BLE113)
* [Module doc](http://www.silabs.com/Support%20Documents/TechnicalDocs/bluegiga-module-documentation.pdf)
* [Hidden Costs](http://www.silabs.com/Support%20Documents/TechnicalDocs/six-hidden-costs-of-a-99-cent-soc.pdf) - Intriguing write up on why a module may be better than a SoC. BlueGiga offers both.

