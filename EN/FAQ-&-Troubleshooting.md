# FAQ and troubleshooting

**English** · [Русский](https://github.com/Laxilef/OTGateway/wiki/FAQ-%26-Troubleshooting.RU)

## Installation and connection

### Where do I open the portal after flashing or updating?

After the first flash, join the ESP32 access point and open `http://192.168.4.1`. Configure Wi-Fi. Once the ESP32 joins your home network, open the address assigned to it by your router. For a wired connection, follow the [Ethernet setup instructions](https://github.com/Laxilef/OTGateway/wiki/Network#ethernet).

If an update leaves pages loading only partly or controls behaving incorrectly, check the images. The firmware and filesystem must be for the same version and board. After uploading both images, reload the browser page.

### Which build do I need for my board?

Find your board in the [compatibility table](https://github.com/Laxilef/OTGateway/wiki/Boards). It lists the build name and GPIO map. For example, a Wemos S3 mini uses `s3_mini`. Download the firmware and filesystem with that name from the same release. The [first installation instructions](https://github.com/Laxilef/OTGateway/wiki/Installation-and-upgrade#first-installation) list the files and flash offsets.

### Why is Ethernet missing from Network settings?

Ethernet requires a supported build: `s3_mini` or `esp32_c6_ethernet`. The standard `esp32_c6` build has Bluetooth support instead. Check the [board table](https://github.com/Laxilef/OTGateway/wiki/Boards) and install matching firmware and filesystem images.

### Will Wi-Fi take over if I unplug the Ethernet cable?

No. Ethernet mode disables Wi-Fi and the ESP32 access point. Loss of the cable connection or IP address leaves Ethernet selected. Restore the cable connection and check DHCP or the static address.

OTGateway switches to Wi-Fi only when Ethernet cannot start, for example because its configuration is incomplete or driver initialization fails. See [switching and connection failures](https://github.com/Laxilef/OTGateway/wiki/Network#switching-and-connection-failures).

### Can I keep my original OpenTherm thermostat on the same bus?

One Master controls the Slave device on an OpenTherm bus. When you connect OTGateway, the ESP32 takes that role. Disconnect the original OpenTherm thermostat from the bus.

An on/off thermostat can signal demand through the **Cascade control input**. Check the input and wiring in the documentation for [your adapter](https://github.com/Laxilef/OTGateway/wiki/OT-adapters#connection).

### The portal opens, but OpenTherm is disconnected

1. On the Dashboard, check **OpenTherm connection**. Network and MQTT connections have separate indicators.
2. Make sure the Slave device supports OpenTherm and the adapter is connected to its OpenTherm terminals.
3. Compare the [adapter wiring](https://github.com/Laxilef/OTGateway/wiki/OT-adapters#connection) and [board GPIOs](https://github.com/Laxilef/OTGateway/wiki/Boards) with **In GPIO** and **Out GPIO** in OTGateway settings.

> [!IMPORTANT]
> On the project's adapter boards through revision 1.3, the printed input and output labels are reversed.

If the link works and only one reading is missing, continue with the [sensor checks](#why-are-pressure-flow-or-fault-codes-missing-on-a-connected-boiler).

## Heating and hot water

<a name="controller-in-monitorreadonly-mode-cannot-set-temperature-etc"></a>
<a name="the-boiler-does-not-respond-to-setting-the-heating-temperature"></a>

<a name="otgateway-reads-data-from-the-slave-but-the-boiler-does-not-respond-to-a-heating-request"></a>

### OTGateway reads data from the Slave device, but the boiler does not respond to a heating request

1. On the Dashboard, compare **Heating target temp**, **Heating setpoint temp** and **Heating enabled**. The [selected mode](https://github.com/Laxilef/OTGateway/wiki/Heating-and-OpenTherm#choose-what-the-heating-target-means) determines whether you set indoor or heating fluid temperature.
2. If OTGateway blocks heating, check hysteresis, overheat protection and the cascade control input.
3. Check **Heating active** and **Flame**, which the Slave device reports. The appliance may take some time to respond after a setting is accepted.
4. If [OTGateway requests heating](https://github.com/Laxilef/OTGateway/wiki/MQTT#follow-a-heating-request-over-opentherm) and the Slave device stays idle, check limits on its panel and the [settings for your model](https://github.com/Laxilef/OTGateway/wiki/Boilers). It may require a particular **Master member ID**, summer/winter mode or CH2 configuration.

<a name="my-boiler-display-does-not-update-with-the-new-setpoint"></a>

### Why does the target on the boiler display stay the same?

Some appliances continue to display their local panel setting during external control. Check the Slave device's response on the OTGateway Dashboard using heating activity and measured flow temperature.

### Why does my heating or hot-water target revert to a different value?

First check which temperature you are setting. With PID, Equitherm or the Slave device's native weather compensation, the heating target is indoor temperature. In direct control it is heating fluid temperature. DHW has its own target.

Then compare the value with the [circuit limits](https://github.com/Laxilef/OTGateway/wiki/Heating-and-OpenTherm#circuit-options-and-limits) on the Dashboard. If receiving minimum and maximum temperatures over OpenTherm is enabled, OTGateway updates the range using Slave device data. Some models, such as the [Ideal Heat2](https://github.com/Laxilef/OTGateway/issues/87), also enforce a limit set on the appliance's panel.

### Why does the indoor temperature stay below target or overshoot?

For **Equitherm**, compare indoor temperatures on mild and cold days at the same target. If the indoor temperature drops as the weather gets colder, check the slope. Follow the steps for [tuning the heating curve](https://github.com/Laxilef/OTGateway/wiki/Heating-and-OpenTherm#tune-the-curve).

For **PID**, turn off Equitherm and hysteresis while adjusting the gains. Check flow temperature limits and the deadband. With the default settings, the integral correction builds more slowly near the target. When [tuning PID](https://github.com/Laxilef/OTGateway/wiki/Heating-and-OpenTherm#tune-pid-using-indoor-temperature), watch both the flow setpoint and indoor temperature.

<a name="my-boiler-does-not-stop-heating-the-heat-carrier-even-if-i-turn-off-the-heating"></a>

### The boiler keeps heating after the circuit is switched off

On the Dashboard, check **Heating enabled**, **Heating active**, **DHW active** and **Flame**. The pump may be in overrun, and the burner may be supplying DHW. Freeze protection can re-enable heating.

If the Slave device is still providing central heating, open **OpenTherm settings → Circuit disabling action**. Choose the [disabling signal](https://github.com/Laxilef/OTGateway/wiki/Heating-and-OpenTherm#disabling-a-circuit) required by your model.

<a name="my-boiler-does-not-have-a-hot-water-heating-function-how-to-turn-it-off"></a>

### My boiler has no DHW circuit. How do I disable it in OTGateway?

Turn off DHW support in **OpenTherm settings**.

<a name="my-dhw-does-not-work-when-the-heating-is-turned-off"></a>

### DHW stops working when heating is switched off

Check DHW support in **OpenTherm settings**, the DHW enable switch, target temperature and overheat indicator.

If DHW works while heating is on, check the heating circuit's disabling action. Review the [settings for your Slave device model](https://github.com/Laxilef/OTGateway/wiki/Boilers), including DHW blocking and CH2.

### How can the flame be on at 0% modulation?

With the flame on, **0% relative modulation** means the burner is running at its minimum output. **Flame** shows the burner status reported by the Slave device.

**Max modulation level** sets the upper limit sent to the Slave device by OTGateway.

### How is power calculated? Can I use it to measure gas consumption?

The [**Power** sensor](https://github.com/Laxilef/OTGateway/wiki/MQTT#default-sensor-topics) shows estimated thermal output in kW. The calculation uses relative modulation and the configured minimum and maximum output. Set these limits using the appliance specifications.

Use gas meter readings to measure gas consumption.

### Why did emergency mode start after an indoor sensor or the network went offline?

Emergency mode depends on the [sensors required by your controller](https://github.com/Laxilef/OTGateway/wiki/Heating-and-OpenTherm#protections-and-emergency-mode). Equitherm needs outdoor temperature. PID without Equitherm and the Slave device's native weather compensation need indoor temperature.

1. Check the required sensor's connection. If its readings arrive over the network, check that feed too.
2. For a MANUAL sensor, find out when its last update arrived. The sensor goes offline after ten minutes without an update.
3. Restore the feed. OTGateway leaves emergency mode once the required sensors have been available for the configured delay.

Until recovery, OTGateway uses the temperature in **Emergency mode settings**.

## Sensors

### Why are pressure, flow or fault codes missing on a connected boiler?

An OpenTherm connection means that the Slave device answers status requests. Support for each reading depends on the [model and control board](https://github.com/Laxilef/OTGateway/wiki/Boilers).

For **pressure and DHW flow**, check that the sensor is enabled and connected. A working flow sensor can read zero with the tap closed.

For **faults and diagnostics**, the Dashboard has separate indicators. Look up the reported code in the Slave device manual.

### A temperature sensor is missing or has stopped updating

In the [sensor settings](https://github.com/Laxilef/OTGateway/wiki/Sensors), check that the sensor is enabled, then verify **Type/source** and **Purpose**.

- For a wired sensor, check the GPIO. For Dallas, check its address too.
- For a Bluetooth thermometer, check the address and advertising format.
- For MANUAL, check the last update time and the address receiving the reading — the [MQTT slug](https://github.com/Laxilef/OTGateway/wiki/MQTT#work-with-a-sensor-over-mqtt) or [REST ID](https://github.com/Laxilef/OTGateway/wiki/REST#sensors).

### Can two Dallas probes share a GPIO?

Yes, several probes can share a Dallas bus. [Configure each one separately](https://github.com/Laxilef/OTGateway/wiki/Sensors#connect-a-temperature-sensor). Use the same GPIO for all of them and each probe's own eight-byte address. Enable the sensors and check their readings.

> [!TIP]
> If you leave an address unset, OTGateway can assign the first unclaimed probe on the bus. Read back the saved addresses to identify the sensor in each location.

### Why is my Bluetooth thermometer visible to my phone but missing in the portal?

Check these three conditions.

1. The [board and build support BLE](https://github.com/Laxilef/OTGateway/wiki/Boards).
2. A Bluetooth sensor is enabled and the thermometer's address is set.
3. The thermometer advertises a supported format — ATC1441, PVVX or unencrypted BTHome v2.

Check the sensor's connection status after the next broadcast.

### Can sensors in several locations or in Home Assistant control heating?

Configure each sensor separately. Assign the [**Indoor temperature** purpose](https://github.com/Laxilef/OTGateway/wiki/Sensors#choose-a-purpose) to sensors used for regulation. Under **Heating settings**, choose the average, minimum or maximum reading. Assign **Temperature** to sensors used for display.

> [!NOTE]
> These readings feed one controller with a shared indoor target. Zones with separate schedules and valves require zone control.

You can [send a Zigbee sensor or weather reading from Home Assistant](https://github.com/Laxilef/OTGateway/wiki/Home-Assistant#report-a-temperature-sensor) to a MANUAL sensor. Refresh it within ten minutes, even if the value stays the same.

## MQTT and Home Assistant

### MQTT is connected. Where do I find the device or send a heating command?

For **Home Assistant**, connect OTGateway and the MQTT integration to the same broker. Enable **Home Assistant Discovery** in the device's MQTT settings. Continue with the [Home Assistant integration instructions](https://github.com/Laxilef/OTGateway/wiki/Home-Assistant).

For **your own MQTT client**, use the prefix configured on OTGateway.

- Read the heating target from `<prefix>/settings/heating/target`.
- Send a new temperature as a plain number to `<prefix>/settings/heating/target/set` with retain off.
- Check the accepted value in OTGateway's publication on `<prefix>/settings/heating/target`.
- Read actual heating activity from `<prefix>/state/slave/heating/active`.

See the example for [following a heating request](https://github.com/Laxilef/OTGateway/wiki/MQTT#follow-a-heating-request-over-opentherm).

### Why are many entities unavailable in Home Assistant after a firmware upgrade?

When you upgrade from an older OTGateway firmware to the latest release, Home Assistant may keep entities from the previous version. They appear as `unavailable` on the device page.

1. In Home Assistant, open **Settings → Devices & services → MQTT** and select the OTGateway device you upgraded.
2. Open the menu on that device's page, select **Delete** and confirm.
3. Restart the ESP32 running OTGateway. With **Home Assistant Discovery** enabled in the MQTT settings, OTGateway republishes the current entity configurations when it reconnects to the broker.
4. Reopen the device in Home Assistant and check its entities. If the ID of an entity you use has changed, select it again in your dashboards and automations.

<a name="how-can-i-activate-deactivated-sensors-and-settings-in-my-home-assistant"></a>

### An entity is disabled in Home Assistant

1. Open the [OTGateway device page in Home Assistant](https://github.com/Laxilef/OTGateway/wiki/Home-Assistant#existing-dashboards-and-automations).
2. Expand the hidden entities and select the sensor or setting.
3. Enable the entity in its settings.

Use its actual entity ID in automations.

<a name="how-do-i-enable-the-external-pump-via-my-home-assistant"></a>

### How can I use a heating signal for an external pump in Home Assistant?

In a Home Assistant automation, choose the entity that matches your purpose. **Heating enabled** shows whether OTGateway allows the circuit to run. **Heating active** shows actual activity reported by the Slave device.

For a pump wired to the ESP32 output, use **External pump settings**. OTGateway controls that output according to its own heating request. Post-circulation keeps the pump running for the configured time after heating stops. The anti-stuck cycle runs it after a long idle period.

## Logs and debug

### Did the device restart, or did it just lose its MQTT connection?

Check **Uptime** and **Last reset reason** on the Dashboard. The same information is available in `system.uptime` and `system.reset_reason` through `GET /api/info`.

- If uptime keeps increasing, check the Wi-Fi or Ethernet connection and the broker connection.
- If uptime started over, note the reset reason, firmware version and board.

After an exception or panic, save the available core dump and the ELF for that build for [analysis](https://github.com/Laxilef/OTGateway/wiki/Core-dump-analysis).

### How do I see what the device is doing?

Open the WebSerial log page in the web interface. If WebSerial is disabled, enable it in **System settings**. Select **Verbose** for a detailed trace and restore the usual level afterwards.

The page filter only changes which messages are displayed. To view logs over USB, enable serial output and use its configured baud rate.

<a name="how-do-i-convert-the-temperature-requestresponse-data-into-a-value-in-c"></a>

### How do I interpret an OpenTherm temperature value?

For an OpenTherm ID using signed f8.8 temperature, read the 16-bit field as a signed integer and divide by 256. For example, `0x1580` represents 21.5 °C and `0xFF80` represents −0.5 °C. Check the data type for the particular ID.

Temperatures in the web interface, MQTT and REST are already decoded and use the units selected in OTGateway.
