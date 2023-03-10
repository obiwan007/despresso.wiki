# How to install despresso
Here you can request access: [https://forms.gle/ieqZPcWMxFV5D8p66 ](https://forms.gle/ieqZPcWMxFV5D8p66 )
* Android: [https://play.google.com/store/apps/details?id=com.mmmedia.despresso](https://play.google.com/store/apps/details?id=com.mmmedia.despresso) or as an APK from [https://github.com/obiwan007/despresso/releases](https://github.com/obiwan007/despresso/releases) (if no Play Store is installed)
* Apple: https://testflight.apple.com/

# How to give feedback
There is a feedback form available: [https://forms.gle/oJXA1tMH3cBYkQCQ9 ](https://forms.gle/oJXA1tMH3cBYkQCQ9 )
If you are a preview tester, please take some time to give feedback to us.

If you would like to give feedback to specific errors or a screenshot, you can use the built-in feedback function in the menu.

<img width="457" alt="feedback" src="https://user-images.githubusercontent.com/1748883/224033424-88e896d5-bfb9-428a-a42a-d2f3239d2429.PNG">


# How to use the despresso app
## Basic concepts
The app uses the concept of recipes. A recipe contains a profile, coffee information, the output, temperature adjustment as well as steaming and (machine) settings.


Recipes can be created and saved. This allows you to easily switch all the settings to make your flat white in your big cup with the right beans.

# Connectable devices
despresso supports the following peripheral devices:
* Acaia scales (Pearl + Lunar, probably not the newer ones)
* Decent scale
* Felicita Parallel, Incline, Arc
* Eureka Precisa (BLE version)
* Hiroia Jimmy (currently untested since no device was available)
* Atomax Skale 2
* Meater thermometer for steaming auto-stop

The app connects to the first device that was found per device type. If for example multiple DE1s are available in BLE range it is currently not possible to select the desired device. The first found device will be connected.

If you have multiple BLE scales please make sure that only the one you like to connect is switched on. 

# Limitations
The app is developed for Android and iOS. Still there are some platform-specific limitations (App shutdown, screen saver, app suspend). 

## Background tasks
iOS heavily limits background tasks. So the MQTT and the webservice will only work if the screen is on and the app is active on it. This cannot be changed.
However there is a screensaver workaround in place which will will dimm the screen.
You could prevent the lockscreen from going live - Settings/Brightness…/Do not let tablet go to…

# Problem solving
## My machine or scale doesn’t connect.
Check if the Decent app is still running in the background. If a device is already connected it will not connect to the despresso app.
(Check Android task manager or iOS app switcher, in case you see the app, close it).
# Disclaimer
This app has no relation to the espresso machine manufacturer Decent. It is developed as a hobby project. So expectations should be accordingly.

In the beginning of the project a crowdfunding campaign was started to cover external costs as app store fees and test devices. There is no pledge needed to get access to the app.

