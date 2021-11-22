The application life cycle consists in the following steps:

1. User navigate by browser to ```https://host.my```
2. The web page try to connect to local SignalR hub but it is not preset
3. The web page show the status of hub connection to ```DISCONNECTED``` and the usb status to ```UNPLUGGED```
4. The web page wait 5 seconds and retry to connect to SignalR hub
5. The user install the windows service
6. When the service is installed the client connected to it and the hub status is updated to ```CONNECTED```
7. The user plug a usb stick on the PC
8. The web page show usb status to ```PLUGGED```
9. The user unplug the usb stick by the PC
10. The web page show usb status to ```UNPLUGGED```

![Big Picture](https://github.com/aviezzi/usb-detector/blob/documentation/img/big_picture.gif)