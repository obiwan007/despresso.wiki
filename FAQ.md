# Is despresso developed by Decent?
No, despresso is a community-driven project, lead by Markus Miertschink.

# Will despresso replace the DE1 app?
No, this is an alternative app to use the Decent espresso machine

# What is a recipe?
A recipe is a profile, the used beans, data about input and output weight, temperature adjustments as well as settings for steam and hot water.

# Where do I find the profiles?
To find the profiles you need to edit a recipe or create a new one.
## Video:
[![Profiles Video](https://img.youtube.com/vi/9t9nQ6yElOM/0.jpg)](https://www.youtube.com/watch?v=9t9nQ6yElOM "Profiles Video")

# How do I edit profiles?
Open a recipe and select the profile you want to edit and click ""edit"" in the top right corner. At the moment the app only offers an editor for basic profiles. Advanced profiles and d-flow will follow.

You can also go to the menu, open profiles there and edit a recipe independent of a recipe.

# How do I remove a recipe?
Just swipe it to the left and the recipe is deleted. The used profile will not be deleted in this step, so it can be used for new recipes again.

# How does adjusting the temperature work in a recipe?
If you select a recipe the temperature of the first step is shown as initial temperature. If you now adjust the temperature, all the steps are now shifted/adjusted up or down by this value. This allows the temperature change of all the step with a single click. Similar options are available in the DE1app - it should behave the same way - except that you only adjust the recipe and not the profile itself.

# How do I import a profile from Visualizer.coffee?
In the profile view you can select "visualizer code". In the prompt you add your 4 digit code you received from the sharing function on visualizer.coffee
## Video:
[![Profiles Video](https://img.youtube.com/vi/Bw4eLbjfzgA/0.jpg)](https://www.youtube.com/watch?v=Bw4eLbjfzgA "Profiles Video")

# The app connects to the wrong scale!
At the moment the app connects to the first DE1 and scale it finds. There is the plan to support multiple scales and define one as brewing scale. If you are a developer, feel free supporting us to bring this feature faster. Here is our repository: [https://github.com/obiwan007/despresso](https://github.com/obiwan007/despresso)

# I'm missing the steam tab!
The steam tab is only visible if milk is part of you recipe. Go to the recipe and click on the pen to edit it. Scroll down and activate the steam switch.
## Video:
[![Steam Tab Video](https://img.youtube.com/vi/WMVY2IFCA4c/0.jpg)](https://www.youtube.com/watch?v=WMVY2IFCA4c "Steam Tab Video")

# Why is the steam heating takes so long even after the machine is in use for some time.
If the machine is in eco mode there is no heating going on per default in the steam channel of the system. To make sure the steaming is ready fast you need to set the temperature of the steam **> 130°C.**
Make sure that your recipe has steam enabled.

# I'm missing the hot water tab!
The hot water tab is only visible if hot water is part of you recipe. Go to the recipe and click on the pen to edit it. Scroll down and activate the hot water switch.

# I'm missing the flush tab!
Since it is mainly relevant to non-GHC machines, the flush tab is hidden by default. To activate it, open the menu and go to the settings and activate "Show flush" in the "Coffee pouring" settings.

# Where is the advanced editor?
It is still in the works, but will be added in future versions. If you are a developer, feel free supporting us to bring this feature faster. Here is our repository: [https://github.com/obiwan007/despresso](https://github.com/obiwan007/despresso)

# Where is the d-flow editor?
It is still in the works, but will be added in future versions. If you are a developer, feel free supporting us to bring this feature faster. Here is our repository: [https://github.com/obiwan007/despresso](https://github.com/obiwan007/despresso)

# How do I clean/descale?
It is still in the works, but will be added in future versions. If you are a developer, feel free supporting us to bring this feature faster. Here is our repository: [https://github.com/obiwan007/despresso](https://github.com/obiwan007/despresso)

# Does it work with the included tablet?
Yes, but since it doesn't have the playstore installed, it needs to be downloaded here: [https://github.com/obiwan007/despresso/releases](https://github.com/obiwan007/despresso/releases)

# How do I install despresso on the included tablet (teclast)?
1. Download the latest apk file from the releases area of github: [https://github.com/obiwan007/despresso/releases](https://github.com/obiwan007/despresso/releases)
2. Open the file on the tablet and install the app
The same process can be used to update the app. In some cases you need to allow the installation from unknown sources first. This should be set by default on the tablets delivered by Decent.
## Video:
[![APK install Video](https://img.youtube.com/vi/Ih-8D7E2OQc/0.jpg)](https://www.youtube.com/watch?v=Ih-8D7E2OQc "APK install")

# How do I install despresso?
Android: If you have the Google Play Store installed the easiest way is to download it from there:
[https://play.google.com/store/apps/details?id=com.mmmedia.despresso](https://play.google.com/store/apps/details?id=com.mmmedia.despresso)

Apple iOS:
Download the app from the app store: [https://apps.apple.com/de/app/despresso-for-de1/id1670065281](https://apps.apple.com/de/app/despresso-for-de1/id1670065281)

# How do I upload shots to visualizer?
Open the menu, go to settings and add your credentials to the settings in "Cloud and Network". The shots are then uploaded automatically.

# My DE1 or scale doesn't connect
Check if the Decent app is still running in the background. If a device is already connected it will not connect to the despresso app. (Check Android task manager or iOS app switcher, in case you see the app, close it). If this doesn't help a restart of the devices might work.

# How do I upgrade my Decent firmware?
Please use the official DE1 app. despresso doesn't offer this functionality.

# How do I backup/transfer my settings? 
Go to settings / "Backup settings". There you can backup and restore your settings to back them up or transfer them to another device.

# How can I import my settings from the DE1 app?
At the moment there is no option to import previous shots planned. Visualizer.coffee might be a good solution for previous shots. 
Check the videos and descriptions how to import profiles.

If you are a developer, feel free supporting us to bring this feature to live. Here is our repository: [https://github.com/obiwan007/despresso](https://github.com/obiwan007/despresso)

# Why are there not more supported languages?
Because we don't speak more 😉 If your language is missing and you're willing to help with translations, please reach out to us. We use a tool called [Localizely ](https://localizely.com/) that allows easy translations without programming knowledge.

# How do I use the REST API?
Endpoint: http://YOUR_IP:8888/api/state

You can use GET to get the state or POST the following payload:
switch on:
```json
{
    "state": "idle",
    "subState": "no_state"
}
```

switch off:
```json

{
    "state": "sleep",
    "subState": "no_state"
}
```

# How do I get my DE1 state in Home Assistant?
Enable MQTT in the settings and add the following snippet to your HA config:

```yaml
mqtt:
  switch:
    - command_topic: "despresso/0/de1/setstatus"
      payload_off: "sleep"
      payload_on: "idle"
      name: Decent Switch
      unique_id: sensor.decent_switch
      state_topic: "despresso/0/de1/status"
      state_on: "idle"
      state_off: "sleep"
  
  sensor:
    - state_topic: "despresso/0/de1/status"
      name: Decent MQTT Status
      #json_attributes_topic: "despresso/decent/de1/shot"

    - state_topic: "despresso/0/de1/substatus"
      name: Decent Substatus

    - name: "Decent Espresso Weight"
      state_topic: "despresso/0/de1/shot"
      unit_of_measurement: "g"
      value_template: "{{ value_json.weight }}"
      unique_id: sensor.decent_espresso_weight

    - name: "Decent Espresso Mix Temperature"
      state_topic: "despresso/0/de1/shot"
      suggested_display_precision: 1
      unit_of_measurement: "°C"
      value_template: "{{ value_json.mixTemp }}"
      unique_id: sensor.decent_espresso_mixTemp

    - name: "Decent Espresso Head Temperature"
      state_topic: "despresso/0/de1/shot"
      suggested_display_precision: 1
      unit_of_measurement: "°C"
      value_template: "{{ value_json.headTemp }}"
      unique_id: sensor.decent_espresso_headTemp
      
    - name: "Decent Espresso Group Pressure"
      state_topic: "despresso/0/de1/shot"
      suggested_display_precision: 3
      unit_of_measurement: "bar"
      value_template: "{{ value_json.groupPressure }}"
      unique_id: sensor.decent_espresso_groupPressure
      
    - name: "Decent Espresso Group Flow"
      state_topic: "despresso/0/de1/shot"
      suggested_display_precision: 2
      unit_of_measurement: "ml/s"
      value_template: "{{ value_json.groupFlow }}"
      unique_id: sensor.decent_espresso_groupFlow
```