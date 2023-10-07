Follow this guide to attach your CDU to WSL2

⚠️ When attached to WSL2, you don't see the device in HID Explorer.

https://devblogs.microsoft.com/commandline/connecting-usb-devices-to-wsl/

You can then develop and test features directly from your linux wsl2 :) 

For example if you want to test using node.js and js. 
Install [node usb](https://github.com/node-usb/node-usb)
```sh
npm install usb
```
and verify that you can list your device 

```js
import { findByIds } from 'usb';

const device = findByIds(0x0483, 0x5b36);

if (device) {
  console.log(device); // Legacy device
}
```

```console
$ node main.js 
{
  busNumber: 1,
  deviceAddress: 2,
  deviceDescriptor: {
    bLength: 18,
    bDescriptorType: 1,
    bcdUSB: 512,
    bDeviceClass: 0,
    bDeviceSubClass: 0,
    bDeviceProtocol: 0,
    bMaxPacketSize0: 64,
    idVendor: 1155,
    idProduct: 23350,
    bcdDevice: 512,
    iManufacturer: 1,
    iProduct: 2,
    iSerialNumber: 3,
    bNumConfigurations: 1
  },
  portNumbers: [ 1 ]
}
```