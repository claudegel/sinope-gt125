## Home Assistant Sinope-gt125 Custom Components

[🇫🇷 Version française](doc/readme_fr.md)
> 💛 **Enjoying this integration?**  
> If you'd like to support its ongoing development, you can contribute here:
> [![Support via PayPal](https://cdn.rawgit.com/twolfson/paypal-github-button/1.0.0/dist/button.svg)](https://www.paypal.me/phytoressources/) or 
> [![Donate via Interac](https://img.shields.io/badge/Interac-Don-orange?style=for-the-badge)](doc/Donations.md)

This repository has been split up into two.
- sinope-gt125 for Miwi devices management via direct connection to the gt125 web gateway.
- sinope-1 for Miwi devices management via [Neviweb](http://neviweb.com) portal.

If you already use this custom_component, make a backup of your file devices.json before first update via Marketplace. Devices.json will be removed. 
You'll need to copy your devices data to config/.storage/sinope_devices.json after first run of device.py (see below).

Custom component to suport [Sinopé technologies](http://sinopetech.com/) Miwi devices in [Home Assistant](http://www.home-assistant.io) 
via a direct connection to the GT125 gateway from Sinopé Technologies to interact with their smart devices like thermostats, light switches/dimmers 
and load controllers. It also supports some devices made by [Ouellet](http://www.ouellet.com/en-ca/products/thermostats-and-controls/neviweb%C2%AE-wireless-communication-controls.aspx).

## Issue

Report a problem or suggest an improvement: [Open an issue](https://github.com/claudegel/sinope-gt125/issues/new/choose)

## Table of contents

- [Supported devices](#supported-devices)
- [Prerequisite](#prerequisite)
- [Installation](#installation)
- [Configuration](#configuration)
- [First run](#first-run)
- [Devices discovery](#devices-discovery)
- [Custom services](#custom-services)
- [Troubleshooting](#troubleshooting)
- [Outside temperature](#outside-temperature)
- [Customization](#customization)
- [Floorplan](#floorplan)
- [Current Limitations](#current-limitations)
- [TO DO](#to-do)
- [Contributing](#contributing)


## Supported Devices
Here is a list of currently supported devices. Basically, it's everything that can be added in Neviweb.
- Thermostats
  - Sinopé TH1120RF-3000 Line voltage thermostat
  - Sinopé TH1120RF-4000 Line voltage thermostat
  - Sinopé TH1121RF-3000 Thermostat for public areas
  - Sinopé TH1121RF-4000 Thermostat for public areas
  - Sinopé TH1300RF Floor heating thermostat
  - Sinopé TH1400RF Low voltage thermostat
  - Sinopé TH1500RF Double-pole thermostat
  - *Ouellet OTH2750-GT Line voltage thermostat
  - *Ouellet OTH3600-GA-GT Floor heating thermostat
- Lighting
  - Sinopé SW2500RF Light switch
  - Sinopé DM2500RF Dimmer 
- Specialized Control
  - Sinopé RM3200RF Load controller 40A
  - Sinopé RM3250RF Load controller 50A

*Not tested, but should be working well. Your feedback is appreciated if a device doesn't work.

## Prerequisite
You need to connect your devices to your GT125 web gateway before being able to interact with them within Home Assistant. Please refer to the instructions manual of your device or visit [Neviweb support](https://www.sinopetech.com/blog/support-cat/plateforme-nevi-web/).

There are two custom component giving you the choice to manage your devices via the Neviweb portal or directly via your GT125 gateway:
- [Neviweb](https://github.com/claudegel/sinope-1) custom component to manage your Miwi devices via Neviweb portal.
- [Sinope](https://github.com/claudegel/sinope-gt125) custom component to manage your Miwi devices directly via your GT125 gateway.

You need to install only one of them but both can be used at the same time on HA.

## Installation 
### (see [GT125_connect.md](custom_components/GT125_connect.md) for more specific info)
There are two methods to install this custom component:
- via Home Assistant Marketplace (prefered method):
  - Install 'Sinope GT125' from the store, and use the configuration.yaml example below.
- Manually via direct download:
  - Download the zip file of this repository using the top right, green download button.
  - Extract the zip file on your computer, then copy the entire `custom_components` folder inside your Home Assistant «config» directory (where you can find your `configuration.yaml` file).
    - homeassistant-supervised (Hass.io): /config/
  - Your «config» directory should look like this:

    ```
    «config»/
      configuration.yaml
      .storage/
        sinope_devices.json
        sinope_devices_2.json  (if you have two GT125)
      custom_components/
        sinope/
          __init__.py
          light.py
          switch.py
          climate.py
          helpers.py
          device.py
          const.py
          services.yaml
          crc8.py
      ...
    ```
    on Hass.io it look like it is very hard to add python library so we have added crc8.py to the sinope folder.
    
## Configuration

To enable Sinope management in your installation, add the following to your `configuration.yaml` file, then restart Home Assistant.

```yaml
# Example configuration.yaml entry
sinope:
  server: "<Ip adress of your GT125>"
  id: "<ID written on the back of your GT125>" no space
  api_key: "<Api_key received on first manual connection with the GT125>" #run device.py for that
  server_2: "<Ip adress of your second GT125>" <Optional>
  id_2: "<ID written on the back of your second GT125>" <Optional> no space 
  api_key_2: "<Api_key received on first manual connection with the second GT125>" <Optional> #run device.py for that 
  my_city: "<the nearest city>" # ex. 'Montreal', needed to get sunrise and sunset hours for your location. <Optional>
  scan_interval: 120 #you can go down to 60 if you want depending on how many devices you have to update. Default set to 180 <Optional>
  ```
Make sure the parameters are between quotation mark "" except for the scan_interval which is a number. 

DK_KEY and MY_WEATHER parameter have been removed.

## First run

To setup this custom_component, login via ssh to your Rpi and cd to the directory config/custom_components/sinope, where you have copied the files. Or use the package «advanced ssh & Web Terminal» to get a terminal inside HA (prefered method). You will need to have the following data handy:
On start device.py will ask which GT125 you want to configure; server #1 or server #2
- IP adress of the GT125,
- GT125 device ID, written on the back of the device,
- Port number to connect to the GT125. should be 4550 (default),
if you have to configure two GT125 you need to have both data handy. With device.py you can run it many time to add devices to any of your two GT125. If you have only one GT125 just homit the parameter for the second one.
- For homeassistant-supervised (Hass.io) you already run as root so you don't need the sudo command.
- To findout if python is installed run: python --version in the terminal or type python and hit the TAB key. This should display python, python3 and python3-xx where xx is the version installed in HA.
- For easyer install on homeassistant-supervised (Hass.io) add the package «advanced ssh & Web Terminal». With this you don't need to install SSH and you'll be able to edit your config and run device.py directly in a web console inside of HA.

Execute the command: 'python3 device.py' in console (for python3.10: 'python3.10 device.py'). Sudo is required for file permission fix. In homeassistant-supervised (Hass.io) you don't need sudo. Make sure you are in the config/custom_components/sinope directory when you run device.py or it won't run. Running device.py is required to install the data above and to get the Api_Key and later the deviceID for each Sinopé devices connected to your GT125. On first run, device.py ask for IP, Api ID and port number then send a ping request to the GT125. It will then ask you to push de "WEB" button on the GT125. This will give you the Api Key.

- Once you get your Api_Key, all data will be written in the config file '«config»/.storage/sinope_devices.json' or '«config»/.storage/sinope_devices_2.json for the second GT125.
- On the next run of device.py, you will start to get the device_id for all devices connected to your GT125.  See devices discovery bellow. Each time you run device.py it will ask for which Gt125, #1 or #2 you want to add devices.

You're ready to setup your Sinopé devices. I've put lots of comment in the code so I think you will understand.

Main difference with Neviweb is that with the GT125 we don't have command to request all data and info 
from one device at once. We need to issue one data read request for each info or data we want. 
ex:
- open a connection
- login to the GT125
- send data read request for room temperature
- send data read request for setpoint temperature
- send data read request for mode (manual, auto, off, away)
- send data read request for heat level
- etc
- close connection and start over for next device.

This is the same for data write request but in that case we normally send one data like changing temperature or mode 
to one device. One exception is when we sent request to change mode to auto. We need to send correct time prior to send write request for auto mode.

For the data report request it is possible to send data to all device at once by using a special deviceID = FFFFFFFF, using the service sinope.set_outside_temperature and entity_id: all, this special deviceID will be picked automatically to send outside temperature to all thermostats.
To send time, date, sunset and sunrise hour, just use the service set_xxxx_basic_data with any device to broadcast to all device at once.
To set all device to away mode, use PRESET_AWAY in climate.set_preset_mode, away mode is broadcasted to all devices.

## Devices discovery
Look like the GT125 use a different deviceID then the Neviweb portal. Once you have your Api_key written in sinope_devices.json, you will need to run device.py to request deviceID for each devices on your network one by one. The program will wait for you to push on both button of your device to revceive there deviceID. Then, device.py will ask for device data like name, type and connected watt load. To get the list of devices types just type "h" when asked for device type. This will display all known types and then ask for your device type. If you don't have all information just hit enter to leave those fields blank. It will be possible to add missing data later. All devices ID and data will be written in the file 'config/.storage/sinope_devices.json' or 'config/.storage/sinope_devices_2.json' to insure that any new update won't overwrite it. Once you have all your devices, hit "q" at the end to quit the program. Edit 'config/.storage/sinope_devices.json' and add the name, type and wattage (for light devices) for each devices if needed. Light connected watt load is not measured by the light devices but instead written in Neviweb devices on setup of light devices. We need to write it to 'config/.storage/sinope_devices.json' (kind of Neviweb portal equivalent) to finish the devices setup. ex:

```yaml
["IP", "Api Key", "Api ID", "PORT"] <- do not erase this line
["id", "name", "type", "watt"] <- do not erase or edit this line
["00470100", " ", " ", " "] <- once discovered by device.py, add devices info between the " "
["2e320100", "Office heating", "10", " "] <- thermostat ex.
["5a2c0100", "Office light", "102", "60"] <- light ex.
["6a560100", "Outside timer", "120", " "] <- power control ex.
["00470100", "Dimmer TV Room", "112", "110"] <- Dimmer ex.
```
For power switch devices, RM3250RF and RM3200RF, you need to push on the top blue ligth (with the wifi logo) to get the deviceID.
Each time you will add a new device to your GT125 you will need to run that device.py setup.
![](https://github.com/claudegel/sinope-gt125/blob/master/www/scan-device.jpg?raw=true "device discovery")

## Custom services
Automations require services to be able to send commande. Ex. light.turn_on. For the Sinopé devices connected via GT125 it is possible to use custom services to send specific information to devices or to change some devices parameters. Those custom services can be accessed via development tool/services or can be used in automation:

- sinope.set_second_display, allow to change setting of the thermostats second display from setpoint temperature to outdoor temperature. This need to be sent only once to each devices.
- sinope.set_outside_temperature, allow to send outdoor temperature to thermostat second display. This need to be sent at least once per hour or the thermostat will revert to setpoint temperature. You can use the special device «all» which is used to broadcast data to each devices at once, or you can send the data to only one device.
- sinope.set_climate_keypad_lock, allow to lock the climate devices keypad.
- sinope.set_light_keypad_lock, allow to lock the light devices keypad.
- sinope.set_switch_keypad_lock, allow to lock the switch devices keypad.
- sinope.set_light_event_timer, this is used to set a timer to the light devices events for them to send notice when they are activated.
- sinope.set_switch_event_timer, this is used to set a timer to the switch devices events for them to send notice when they are activated.
- sinope.set_backlight_state to set backlight state, 0 = full intensity, 1 = variable intensity when idle, 2 = off when idle, 3 = always variable intensity.
- sinope.set_backlight_idle to set backlight intensity when idle, 0 = off, 1 to 100 intensity.
- sinope.set_led_indicator, this allow to change led indicator color and intensity on light devices for «on» and «off» state. you can send any color in the RGB list via the three color parameters red, green and blue and you can set intensity of the led indicator.
- sinope.set_climate_basic_data, this service send date, time, sunset and sunrize data to each devices for accurate operations. It need to be sent once a day for proper operation via automation. You need to specify one devices only and all devices will be updated. Needed to be done on only one devices, climate, light or switch. 
- sinope.set_light_basic_data, this service send date, time, sunset and sunrize data to each devices for accurate operations. It need to be sent once a day for proper operation via automation. You need to specify one devices only and all devices will be updated. Needed to be done on only one devices, climate, light or switch.
- sinope.set_switch_basic_data, this service send date, time, sunset and sunrize data to each devices for accurate operations. It need to be sent once a day for proper operation via automation. You need to specify one devices only and all devices will be updated. Needed to be done on only one devices, climate, light or switch.
The last three services take into account the time zone set in HA or use the default time zone America/Toronto. They also manage the time changes for DST.

## Troubleshooting

home-assistant.log is no longer available and it have been replaced by a file sinope_log.txt in your config directory. It contain only logging about 
this custom_component. New logger create an empty file at startup and do a log rotation each time le file reach 2 meg in size.

To have a maximum of information to help you, please provide a snippet of your sinope_log.txt file. I've added some debug log messages that 
could help diagnose the problem.

You can also post in one of those threads to get help:
- https://community.home-assistant.io/t/sinope-line-voltage-thermostats/17157
- https://community.home-assistant.io/t/adding-support-for-sinope-light-switch-and-dimmer/38835

### Turning on Sinope debug messages in `home-assistant.log` file

Add thoses lines to your `configuration.yaml` file
   ```yaml
   logger:
     default: warning
     logs:
       custom_components.sinope: debug
   ```
This will set default log level to warning for all your components, except for Sinope which will display more detailed messages.

## Outside temperature
### Sending outside temperature to thermostats

Before using this service you must set the second display setting for each thermostats you want outdoor temperature to be displayed. This is done via dev tool only once with service sinope.set_second_display.
After you just need to create and automation that will send that outside temperature to your thermostats every hour or more frequently is you wish.
The temperature must be sent at least onece per hour or thermostat will revert to setpoint temperature display.
Automation example:
```yaml
#################################
### Send outside temperature to thermostats
#################################
  - id: hourly outside temp
    alias: send outside temperature
    initial_state: true
    trigger:
      platform: time_pattern
      minutes: "/59"  ## intervall to send data every hours ajust as needed
    action:
      - service: climate.set_outside_temperature
        data_template:
          entity_id: climate.sinope_climate_office  ## you can add many devices to be updated at once or a group of devices
          outside_temperature: "{{ state_attr('weather.openweathermap', 'temperature') }}"
   ```
   you can use any temperature provider; Openweathermap, Environment canada, even an ouside sensor that give you your local temperature.
   
## Customization
As  [Custom-Ui](https://github.com/Mariusthvdb/custom-ui) is becoming deprecated. You can use Mod-card instead. 
This can be installed via Home Assistant Marketplace:

Icons for heat level: create folder www in the root folder config/www
copy the six icons there. You can find them under local/www
feel free to improve my icons and let me know.

![](https://github.com/claudegel/sinope-gt125/blob/master/icon_view2.png?raw=true "Example")

For each thermostat add this code in Lovelace card

For type picture-elements:

```yaml
type: picture-elements
elements:
  - entity: climate.neviweb130_climate_salon
    type: image
    image: /local/heat-0.png
    card_mod:
      style:
        hui-image $: |
          #image {
            {% set power = state_attr(config.entity, 'heat_level')|int(0) %}
            {% if power < 1 %}
              content: url(/local/heat-0.png)
            {% elif power < 21 %}
              content: url(/local/heat-1.png)
            {% elif power < 41 %}
              content: url(/local/heat-2.png)
            {% elif power < 61 %}
              content: url(/local/heat-3.png)
            {% elif power < 81 %}
              content: url(/local/heat-4.png)
            {% else %}
              content: url(/local/heat-5.png)
            {% endif %};
          }
    state_color: false
    style:
      transform: translate(-50%,-50%) scale(0.25, 0.25)
      left: 26%
      top: 15%


For type Entities:
```yaml
type: entities
entities:
  - entity: climate.neviweb130_climate_salon
    card_mod:
      style:
        hui-generic-entity-row $ state-badge $: |
          ha-state-icon {
            display: none; 
          }
        hui-generic-entity-row $: |
          state-badge {
            background-image: 

            {% set power = state_attr(config.entity, 'heat_level')|int(0) %}
            {% if power < 1 %}
              url(/local/heat-0.png)
            {% elif power < 21 %}
              url(/local/heat-1.png)
            {% elif power < 41 %}
              url(/local/heat-2.png)
            {% elif power < 61 %}
              url(/local/heat-3.png)
            {% elif power < 81 %}
              url(/local/heat-4.png)
            {% else %}
              url(/local/heat-5.png)
            {% endif %};
          }
```

## Floorplan

Under www/floorplan you will find what can be done to add Sinopé devices in your floorplan with the icons you need in svg format.
My floorplan was created with inkscape and I use the same icon used for thermostat customisation.

## Current Limitations
- Home Assistant doesn't support operation mode selection for light and switch entities. So you won't see any dropdown list in the UI where you can switch between Auto and Manual mode. You can only see the current mode in the attributes. TODO: register a new service to change operation_mode and another one to set away mode.

- If you're looking for the away mode in the Lovelace 'thermostat' card, you need to click on the three dots button on the top right corner of the card. That will pop a window were you'll find the away mode switch at the bottom.

## TO DO
- Document each available services for every platforms + available attributes.
- Explore how to automatically setup sensors in HA that will report the states of a specific device attribute (i.e. the wattage of a switch device)
- Leave socket open to listen for events from devices state changes and answers from our data request. For now I open, send request, get result then close socket.
- Detect events from light dimer and switch so we can receive state changes from the GT125 without polling the devices (faster).
- Improve logging and debug.

## Contributing
You see something wrong or something that could be improved? Don't hesitate to fork me and send me pull requests.
