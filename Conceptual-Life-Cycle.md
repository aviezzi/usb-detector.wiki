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

### Conceptual Video
This video show the above steps, in a conceptual diagram life expirience

![Big Picture](https://github.com/aviezzi/usb-detector/blob/main/img/big_picture.gif)