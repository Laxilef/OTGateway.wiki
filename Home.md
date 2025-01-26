# Quick Start
1. Flash firmware via [Web Flasher](#flashing-via-web-flasher) or [ESP Flash Download Tool](#flashing-via-esp-flash-download-tool) or PlatformIO
2. Connect to ``OpenTherm Gateway`` hotspot, password: ``otgateway123456``
3. Open configuration page in browser: ``192.168.4.1``
4. Configure the connection to your WiFi network on the **Network settings** page.
5. Configure the connection to the OpenTherm bus in the **OpenTherm settings** section on the **Settings** page. Required parameters: ``In GPIO`` and ``Out GPIO``. If necessary, set up a the ``Master Member ID``.<br />Typical GPIOs for your board can be see [here](https://github.com/Laxilef/OTGateway/wiki/Compatibility#boards).<br />
6. _Optional:_ [Configure](#settings) the indoor and outdoor temperature sensors on the **Sensors settings** page.
7. _Optional:_ Configure MQTT credentials in the **MQTT settings** section on the **Settings** page. Required for integration with Home Assistant.<br />The OTGateway device will be automatically added to Home Assistant if MQTT credentials are correct.

> [!TIP]
> After connecting to your WiFi network, you can go to the web portal at the IP address that ESP received.<br />

# Build firmware
1. It is recommended to use [PlatformIO](https://platformio.org): all necessary dependencies and libraries will be downloaded and installed automatically.
2. To build the file system need to [install Node.js](https://nodejs.org/en/download/package-manager) (for GULP)
3. After installing PlatformIO, download the repository as a zip archive and open it in your IDE or clone the repository in your IDE.
4. Now you need to select your board from the list of environment and click on **Build**.<br />
5. After building the firmware and file system image, they will be placed in the "build" directory.

**Note:** If you get a compilation error on Windows related to ``as.exe``, try moving the project folder to the root of the disk.

# Flashing via Web Flasher
> [!IMPORTANT]
> Supported only with [Google Chrome](https://www.google.com/chrome/) (and Chrome on ***some*** Android devices), [Microsoft Edge](https://www.microsoft.com/edge/), [Opera](https://www.opera.com/) and ***some*** browsers based on Chromium.

1. Open the [Web Flasher page](https://flasher.otgw.app) in a compatible browser
2. On the page choose the desired firmware **Version** and your **Board**
3. Connect your ESP via USB/TTL to PC
4. Press **Connect** and choose COM port with connected ESP
5. Press **Flash** and wait for completion
6. Manually restart the ESP

# Flashing via ESP Flash Download Tool
1. Download the latest version [ESP Flash Download Tool](https://www.espressif.com/en/support/download/other-tools)
2. Download the firmware and filesystem image for your board from the [releases page](https://github.com/Laxilef/OTGateway/releases) (or compile yourself)
3. Run _ESP Flash Download Tool_ as administrator
4. Select the firmware image file, address: `0x0`. **For ESP32 use factory images!**
5. Select the filesystem image file, address:
 * **ESP8266**: `0x300000`
 * **ESP32**: `0x370000`
6. Select the COM port to which the board is connected and the speed (BAUD) `921600`
7. Press ERASE to clear all ESP memory
8. Press START to upload firmware and file system
9. Manually restart the ESP

# Settings
By default, the "Equitherm" and "PID" modes are disabled. In this case, the boiler will simply maintain the temperature you set.
To use "Equitherm" or "PID" modes, the controller needs to know the temperature inside and outside the house.<br>

Some boilers have the ability to connect outdoor temperature sensor. If your boiler supports it, you need to go to the **Sensors Settings** page, open the ``Outdoor temp`` sensor settings and set ``Type/source`` = ``Opentherm, outdoor temp``.

After that you need to check **Outdoor temp** on **Dashboard** or in Home Assistant. If the value is **not available** then the boiler is not reporting the temperature via OpenTherm and you need to use an external sensor or report the temperature from Home Assistant via automation.

## External temperature sensors
The highest accuracy of readings is when using external temperature sensors. I prefer to use DS18B20, but you can use any [compatible sensors](https://github.com/Laxilef/OTGateway/wiki/Compatibility#temperature-sensors). These sensors must be connected directly to the ESP. Some OT adapters already have connectors to connect them.<br><br>
After physically connecting the sensors, you need to configure them. Go to the **Sensors settings** page, open the settings of the configured sensor and change the parameters:
* ``Purpose``, choose sensor purpose: ``Outdoor temperature`` or ``Indoor temperature``
* ``Type/source``, choose sensor type: ``NTC sensor`` or ``DALLAS sensor`` or ``BLE sensor``
* ``GPIO`` for ``NTC sensor`` or ``DALLAS sensor``
* ``Sensor address`` for ``DALLAS sensor`` or ``BLE sensor``.<br>For auto detection of DALLAS sensors leave the default value: ``00:00:00:00:00:00:00:00``

And save the settings. After this you can check the sensors on **Dashboard**.

> [!TIP]
> Of course you can combine temperature sources. For example, you can take the outdoor temperature from an external [compatible sensors](https://github.com/Laxilef/OTGateway/wiki/Compatibility#temperature-sensors), and the indoor temperature [from a Zigbee sensor using automation](#reporting-indooroutdoor-temperature-from-any-home-assistant-sensor).

> [!TIP]
> You can add more than one sensor for ``Purpose`` = ``Indoor temperature`` / ``Outdoor temperature``, the final value for heat carrier temperature calculation using **PID** or/and **Equitherm** will be the average of all sensors.

## Other external sensors
You can use external sensors for these ``Purpose`` if your boiler does not report these parameters via OpenTherm:
* ``Heating, temperature``
* ``Heating, return temperature``
* ``DHW, temperature``
* ``DHW, return temperature``
* ``Exhaust temperature``
 
Or the universal ``Purpose`` = ``Temperature`` for anything.
 
**P.S.** This has no benefit, but it can be useful for collecting statistics in Home Assistant and monitoring the work of the boiler.

## Reporting indoor/outdoor temperature from any Home Assistant sensor
There is a simple automation that takes the temperature from any temperature sensor (eg Zigbee) and reports it to the controller.<br>

Before creating automation you need go to the **Sensors Settings** page, open the ``Indoor temp`` sensor settings and set ``Type/source`` = ``Manual via MQTT/API`` and save the settings.

Use Blueprint to import automation into your Home Assistant:<br>
[![Import Blueprint](/Laxilef/OTGateway/blob/master/assets/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https://raw.githubusercontent.com/Laxilef/OTGateway/master/assets/ha/report_temp_to_otgateway.yaml)
<br>

* **Source entity:** the source sensor from which we take the temperature.
* **Target entity:** to report indoor temperature: ``number.opentherm_indoor_temp``; to report outdoor temperature: ``number.opentherm_outdoor_temp``.

> [!TIP]
> The same code can be used to report the outdoor temperature. For example, if you have a Zigbee temperature sensor that is installed outside.<br>
> But don't forget to set the ``Type/source`` = ``Manual via MQTT/API`` parameter on the **Sensors Settings** page for the ``Outdoor temperature`` sensor.

## Reporting outdoor temperature from Home Assistant weather integration
There is a simple automation that takes the temperature from Home Assistant [weather integration](https://www.home-assistant.io/integrations/weather/) and reports it to the controller. It is important that the address of your home is entered correctly in the Home Assistant settings.<br>

Before creating automation you need go to the **Sensors Settings** page, open the ``Outdoor temp`` sensor settings and set ``Type/source`` = ``Manual via MQTT/API`` and save the settings.

Use Blueprint to import automation into your Home Assistant:<br>
[![Import Blueprint](/Laxilef/OTGateway/blob/master/assets/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https://raw.githubusercontent.com/Laxilef/OTGateway/master/assets/ha/report_temp_to_otgateway_from_weather.yaml)
<br>

* **Source entity:** the source weather from which we take the temperature.
* **Target entity:** target entity number where we set the temperature, usually: ``number.opentherm_outdoor_temp``.

## DHW meter
Some boilers have a water flow rate sensor and report this value via OpenTherm. You can check this, to do this you [need to activate](https://github.com/Laxilef/OTGateway/wiki/FAQ-&-Troubleshooting#how-can-i-activate-deactivated-sensors-and-settings-in-my-home-assistant) the "DHW flow rate" entity. Now when you open a hot water tap, the value of this sensor should change. If the value is non-zero, then your boiler supports this function.

Now we can create a sensor that will calculate the consumption of hot water. It is good practice to use [Home Assistant Packages](https://www.home-assistant.io/docs/configuration/packages/):
1. Add to your ``configuration.yaml``:
```yaml
homeassistant:
  # ...
  packages: !include_dir_merge_named packages/
```
2. Create folders ``packages/dhw_meters`` in the root directory ``/homeassistant``
3. Create file [dhw_meter.yaml](https://github.com/Laxilef/OTGateway/blob/master/assets/ha/dhw_meter.yaml) in the directory ``/homeassistant/packages/dhw_meters``
4. After changing the Home Assistant configuration, you must restart HA.

Once the sensor appears in your Home Assistant, you can add it to your [Energy dashboard](https://www.home-assistant.io/docs/energy/) and monitor your hot water consumption:<br>
<img src="/Laxilef/OTGateway/blob/master/assets/dhw_meter.png" width="500em">

## Advanced Settings
* **Heating min temp** - minimum possible temperature of the heat carrier.
* **Heating max temp** - maximum possible temperature of the heat carrier.
* **Max modulation** - maximum possible modulation level. Can be used to reduce the burner startup frequency.

# Equitherm mode
Weather-compensated temperature control maintains a comfortable set temperature in the house. The algorithm requires temperature sensors in the house and outside.<br> Instead of an outdoor sensor, you can use the weather forecast and automation for HA.

### Ratios
***N*** - heating curve coefficient. The coefficient is selected individually, depending on the insulation of the room, the heated area, etc.<br>
Range: 0.001...10, default: 0.7, step 0.001


***K*** - сorrection for desired room temperature.<br>
Range: 0...10, default: 3, step 0.01


***T*** - thermostat correction.<br>
Range: 0...10, default: 2, step 0.01

### Fit coefficients
> [!TIP]
> I created a [table in Excel](https://github.com/Laxilef/OTGateway/blob/master/assets/equitherm_calc.xlsx) in which you can enter temperature parameters inside and outside the house and select coefficients. On the graph you can see the temperature that the boiler will set.

1. Disable hysteresis (set to 0) in **Heating settings** and PID on **PID settings**.
2. Set the ***K*** and ***T*** coefficients to 0.
3. The first thing you need to do is to fit the curve (***N*** coefficient). If your home has low heat loss, then start with 0.5. Otherwise start at 0.7. When the temperature inside the house stops changing, increase or decrease the coefficient value in increments of 0.1 to select the optimal curve.<br>
Please note that passive heating (sun) will affect the house temperature during curve fitting. This process is not fast and will take you 1-2 days.
Important. During curve fitting, the temperature must be kept stable as the outside temperature changes.<br>
At this stage, it is important for you to stabilize the indoor temperature at exactly 20 (+- 0.5) degrees.<br>
For example. You fit curve 0.67; set temperature 20; the temperature in the house is 20.1 degrees while the outside temperature is -10 degrees and -5 degrees. This is good.
4. After fitting the curve, you must select the ***K*** coefficient. It influences the boiler temperature correction to maintain the set temperature.
For example. Set temperature: 23 degrees; temperature in the house: 20 degrees. Try setting it to 2 and see how the temperature in the house changes after stabilization. Select the value so that the temperature in the house is close to the set.
5. Now you can choose the ***T*** coefficient. Simply put, it affects the sharpness of the temperature change. If you want fast heating, then set a high value (6-10), but then the room may overheat. If you want smooth heating, set 1-5. Choose the optimal value for yourself.
6. Check to see if it works correctly at different set temperatures over several days.
7. Enable hysteresis and PID if you disabled them at step 1

Read more about the algorithm [here](https://wdn.su/blog/1154).

# PID mode
See [Wikipedia](https://en.wikipedia.org/wiki/PID_controller).
![PID example](https://upload.wikimedia.org/wikipedia/commons/3/33/PID_Compensation_Animated.gif)

In Google you can find instructions for tuning the PID controller.

# Logs and debug
* To display **all** debug messages, you need to change the ``Log level`` to ``VERBOSE`` in section **System settings** on the **Settings** page.
* You can see debug messages via:
  * Serial port over USB connection
  * Telnet (host: ESP IP, default port: ``23``)