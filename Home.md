This demo project shows how to recognize when an USB stick is plugged into a PC. For this purpose it use both a windows service and a WASM Blazor client.

## Blue-Print
This solution aims to make WASM Blazor client responsive when an USB stick is plugged into a PC.

## Big Picture
The solution consist of two projects a ```Worker Project``` a WindowsService installed on local PC and a ```Client Project``` a WASM Blazor client that runs on local PC browser.

### Client
When an user navigates to ```http://localhost:6001``` the client attempt to connect to the SignalR worker hub.
If the worker is not running yet then the client will retry the connection every 5 seconds and the homepage will display the hub connection status as disconnected.
If the worker is running, then the client will connect to worker's SignalR hub and update home page status as connected and will wait for pushes from the worker.

### Worker
Its purpose is spy windows management system by regularly making WQL (SQL like) queries. When the USB stick is plugged or unplugged it will push to the client through SignalR Hub (on ```http://localhost:5000```).

### Bootstrapped Ecosystem
When ecosystem is bootstrapped the client is connected to worker SignalR hub, and wait for worker push USB stick is plugged or unplugged. The below image shows the mechanism.

![Big Picture](https://github.com/aviezzi/usb-detector/blob/main/img/big_picture_cut.gif)

## Complete Life Cycle

The application conceptual life cycle is described by the following steps:
1. User navigate by browser to ```https://host.my```
2. The web page try to connect to local SignalR hub but it is not preset
3. The web page show the status of hub connection to ```DISCONNECTED``` and the usb status to ```UNPLUGGED```
4. The web page wait 5 seconds and retry to connect to SignalR hub forever
5. The user install the windows service
6. When the service is installed the client connected to it and the hub status is updated to ```CONNECTED```
7. The user plug a USB stick on the PC
8. The service detect USB key and via SignalR push the client
9. The client update the web page to show usb status to ```PLUGGED```
10. The user unplug the USB stick by the PC
11. The service detect USB key is unplugged and via SignalR push the client
12. The web page show USB status to ```UNPLUGGED```


![Big Picture](https://github.com/aviezzi/usb-detector/blob/main/img/big_picture.gif)