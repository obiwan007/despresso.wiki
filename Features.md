# Features

The app is a complex and growing space so we might not cover all features we currently provide.

## Compatibility

- Android tablets (pls use the most recent version. We tested with Galaxy Tab A8 with Android 13 and with the latest Teclast tab from decent).
- iOS tablets (tested with iPad Air gen 6, IOS 16).

Please be aware that we do not prevent taht you install the app on a phone - but the UI is not developed for non-widescreen panels nor for the limited space of a phone. So it could be working for you - maybe not.

## BLE Devices

Here is a list of the currently supported BLE devices
* Acaia scales (Pearl + Lunar, probably not the newer ones)
* Decent scale
* Felicita Parallel, Incline, Arc
* Eureka Precisa (BLE version)
* Hiroia Jimmy (currently untested since no device was available)
* Atomax Skale 2
* Meater thermometer for steaming auto-stop

## Network connectivity

We have two main connection points to the network.

1.) despresso supports a real-time push of data to a MQTT server. This makes it possible to see the state of the machine in realtime. Additionally the battery data of the tablet are possible to send to the message queue.
This service was tested using iobroker.

2.) Additionally we provide a simpel REST API to get the status of the machine and also be able to switch it on or off (idle, sleep mode).
If you connect to the table IP (found in the settings page in despresso) - you can also connect to a little webpage to see the status of the de1 and also be able to change the idle/sleep mode.

3.) Uploading of shots to visualizer.coffee is possible if you provide your registration credentials (in the visualizer.coffee). We do not know these credentials nor do we push them to any other service. The connection is done via https - so it is rather secure.

4.) Importing a visualizer.coffee stored shared profile via code. If you have a share code from visualizer.coffee you can import the profile to despresso.
No credentials are needed here as the profile is open already.

5.) Bug reporting and feedback via sentry.io. The app is using sentry.io to report crashes and other occuring exceptions to sentry.io. This is also true if you give feedback via the embedded feedback feature. Here alot of data like screenshots, annotations etc. could be given.
Keep in mind that sentry.io is not our service and they have a lengthy GDPR documentation out (we have a link there in the settings section if you are interested). No private data will be shared so we would claim this as a secure to be used service. In case you do not want any reporting to this service, you can switch this function off in the settings. 
During the first phase it will be an opt-out.

