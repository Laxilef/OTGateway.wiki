# HOMEd

**English** · [Русский](https://github.com/Laxilef/OTGateway/wiki/HOMEd.RU)

OTGateway connects to [HOMEd](https://wiki.homed.dev/) through MQTT and the **[HOMEd Custom](https://wiki.homed.dev/custom/)** service. The device template adds heating and DHW controls, controller settings, states and sensor readings.

The template supports current OTGateway firmware with separate [MQTT topics](https://github.com/Laxilef/OTGateway/wiki/MQTT) for each value. It uses metric units: °C, L/min, bar and kW.

## Connect

1. Connect HOMEd Custom and OTGateway to the same MQTT broker. In OTGateway, open **Settings → MQTT settings**, enable MQTT and save.
2. The [template ZIP archive](https://raw.githubusercontent.com/wiki/Laxilef/OTGateway/assets/homed/otgateway.zip) contains `otgateway.json` ([view JSON source](https://raw.githubusercontent.com/wiki/Laxilef/OTGateway/assets/homed/otgateway.json)). After extracting the archive, use `otgateway.json` for editing and import.
3. In the file, replace **every** occurrence of `<prefix>` with the **Device prefix** value from your OTGateway **MQTT settings**, including `availabilityTopic`. Each device needs unique `id` and `name` values.
4. Open HOMEd Web in a desktop browser, select the appropriate **Custom** service, click **Import** and select the edited file. Import adds the device immediately. Keep `real: true` to enable bindings.
5. Wait at least 30 seconds after OTGateway connects to the broker, then check the states and readings in HOMEd.

The downloaded file describes **one device**. To edit the [HOMEd Custom database](https://wiki.homed.dev/custom/database/) manually, stop the service and back up its database. Add the full template object to the existing `devices` array, save the file and start the service. The default database path is `/opt/homed-custom/database.json`; the service configuration may specify another path. Preserve the other devices in the array.

## Available functions

| Group | Controls and readings |
| --- | --- |
| Heating | Enable, target, flow temperature limits, Turbo and hysteresis |
| DHW | Enable, target and temperature limits |
| PID | Enable, gains, calculation interval, output limits and deadband |
| Weather compensation | Enable, heating curve slope, exponent, shift and indoor temperature correction |
| State | OpenTherm connection, circuit and cooling activity, flame, heating blocking, protections, emergency mode, pump and cascade control |
| Diagnostics | Fault and diagnostic flags, codes and reset buttons, ESP32 uptime and restart |
| Readings | All 11 default sensors, indoor and outdoor temperatures used for heating control |

Device availability uses `<prefix>/status`: `online` means the ESP32 is connected to the broker. The separate `openthermConnectionState` indicator shows the connection to the Slave device. Sensor and circuit functions also depend on support from the Slave device.

`heatingEnabled` shows the saved setting, `heatingRequested` shows the circuit permission calculated by OTGateway, and `heatingActive` shows the activity reported by the Slave device. The corresponding DHW properties are `dhwEnabled`, `dhwRequested` and `dhwActive`.

## Heating and DHW control

| HOMEd property | Purpose |
| --- | --- |
| `heatingEnabled` | Enable the heating circuit |
| `heatingTargetTemperature` | Indoor target with PID, weather compensation or the Slave device's native weather compensation; otherwise the flow temperature target |
| `heatingMinTemperature` | Lower heating flow temperature limit |
| `heatingMaxTemperature` | Upper heating flow temperature limit |
| `heatingSetpointTemperature` | Calculated flow temperature setpoint; with native OTC, the indoor target temperature. Read only |
| `heatingTurbo` | Enable Turbo for PID or weather compensation |
| `heatingHysteresisEnabled` | Enable heating hysteresis |
| `heatingHysteresis` | Indoor temperature deviation used to pause and resume heating |
| `dhwEnabled` | Enable the DHW circuit |
| `dhwTargetTemperature` | DHW target temperature |
| `dhwMinTemperature` | Lower DHW target limit |
| `dhwMaxTemperature` | Upper DHW target limit |
| `pidEnabled` | Enable PID |
| `pidPFactor` | Proportional gain |
| `pidIFactor` | Integral gain |
| `pidDFactor` | Derivative gain |
| `pidDt` | PID calculation interval, seconds |
| `pidMinTemperature` | Lower PID output limit |
| `pidMaxTemperature` | Upper PID output limit |
| `pidDeadbandEnabled` | Enable separate gain multipliers near the indoor target |
| `pidDeadbandPMultiplier` | Proportional gain multiplier inside the deadband |
| `pidDeadbandIMultiplier` | Integral gain multiplier inside the deadband |
| `pidDeadbandDMultiplier` | Derivative gain multiplier inside the deadband |
| `pidDeadbandThresholdHigh` | Deadband width above the indoor target |
| `pidDeadbandThresholdLow` | Deadband width below the indoor target |
| `equithermEnabled` | Enable weather compensation |
| `equithermSlope` | Heating curve slope |
| `equithermExponent` | Heating curve exponent |
| `equithermShift` | Heating curve temperature offset |
| `equithermTargetDiffFactor` | Correction factor for the difference between the indoor target and measured temperature |

OTGateway checks requested values against the current control mode and the Slave device's limits.

`pidMinTemperature` and `pidMaxTemperature` use whole numbers. With PID alone, they limit the flow temperature; with weather compensation, they limit the correction to the heating curve. A negative lower limit applies only with weather compensation.

Controller settings are described in the [heating documentation](https://github.com/Laxilef/OTGateway/wiki/Heating). Protection thresholds, modulation caps, the emergency target and sensor aggregation are configured in the OTGateway web interface.

> [!IMPORTANT]
> If you switch OTGateway to imperial units, adapt the template's units, numeric ranges and steps. Changing a `°C` label to `°F` alone is insufficient.

## Sensors

### Readings and sensor connections

The template includes all [default OTGateway sensors](https://github.com/Laxilef/OTGateway/wiki/Sensors#default-sensors), including those disabled by default. Named readings expect the standard sensor names.

| OTGateway sensor | HOMEd reading | Enabled by default |
| --- | --- | --- |
| Outdoor temp | `outdoorTemperature` | No |
| Indoor temp | `indoorTemperature` | No |
| Heating temp | `heatingCurrentTemperature` | Yes |
| Heating return temp | `heatingReturnTemperature` | Yes |
| Heating setpoint temp | `heatingSetpointTemperature` | Yes |
| DHW temp | `dhwCurrentTemperature` | Yes |
| DHW flow rate | `dhwFlowRate` | Yes |
| Exhaust temp | `exhaustTemperature` | Yes |
| Pressure | `pressure` | Yes |
| Modulation level | `modulationLevel` | Yes |
| Power | `power` | Yes |

`openthermConnectionState` shows the connection to the Slave device. Individual readings and their availability can be checked on the OTGateway **Dashboard** page: an OpenTherm connection does not mean the Slave device provides every measurement. HOMEd may retain the last number when a source disconnects.

For example, `heatingCurrentTemperature = 46.5` shows a flow temperature of 46.5 °C. `heatingSetpointTemperature` reads OTGateway's state directly and remains available regardless of the name or enabled state of the corresponding sensor.

**Indoor temp** and **Outdoor temp** are disabled by default. In the [**Sensors settings**](https://github.com/Laxilef/OTGateway/wiki/Sensors#connect-a-temperature-sensor), enable the sensor and select its source and purpose. For example, for a room DS18B20, select **DALLAS sensor**, specify **GPIO** and choose **Indoor temperature**. After saving, check its reading and connection on the OTGateway **Dashboard** and in HOMEd.

The indoor sensor has a separate `indoorTemperatureConnected` flag. When it is `false`, the last reading should not be treated as current.

### Temperatures used for control

When several sensors share a purpose, OTGateway combines their readings. The template shows the indoor and outdoor temperatures used for heating control separately from individual sensor readings.

| HOMEd property | Reading |
| --- | --- |
| `heatingIndoorTemperature` | Indoor temperature used for heating control |
| `heatingOutdoorTemperature` | Outdoor temperature used for heating control |

The aggregation method is selected in the **Heating settings** section of the OTGateway web interface; see [temperature averaging](https://github.com/Laxilef/OTGateway/wiki/Heating#temperature-averaging).

The outdoor temperature aggregation method is set separately in the same settings. With only 1 source, the combined temperature equals its reading.

Only connected sensors contribute to the calculation. If no sources with the required purpose remain, the combined temperature becomes `0`. The participating sensors' connection states can be checked on the OTGateway **Dashboard** page. The number `0` alone cannot distinguish a missing source from an actual reading.

### Rename a sensor or change its type

A sensor's MQTT address depends on its name. For example, renaming **Indoor temp** to **Living room** changes its slug from `indoor_temp` to `living_room`. Update 2 fields in the HOMEd device definition's `bindings` object:

| Property | New `inTopic` value |
| --- | --- |
| `indoorTemperature` | `<prefix>/sensors/living_room/value` |
| `indoorTemperatureConnected` | `<prefix>/sensors/living_room/connected` |

You can keep the HOMEd property names so existing automations continue to use `indoorTemperature`. OTGateway reports the current slug in its [sensor REST API](https://github.com/Laxilef/OTGateway/wiki/REST#sensors).

Dallas, NTC, OpenTherm and MANUAL sensors publish temperature at `/value`. Bluetooth, DHT11 and DHT22 sensors use `/temperature`. If **Living room** uses Bluetooth, set `indoorTemperature` to read `<prefix>/sensors/living_room/temperature`. The connection topic stays `<prefix>/sensors/living_room/connected`.

Save the updated definition in HOMEd and compare the reading with the OTGateway **Dashboard**. The combined `heatingIndoorTemperature` property continues to work after a source is renamed because it depends on the sensor's purpose.

### Humidity from a Bluetooth or DHT sensor

Bluetooth, DHT11 and DHT22 sensors also provide humidity. For example, to add humidity from **Living room** to the HOMEd device definition, append `indoorHumidity` to the existing `exposes` array and add entries with the same name to `options` and `bindings`. Only the new entries are shown below:

```json
{
  "exposes": ["indoorHumidity"],
  "options": {
    "indoorHumidity": {
      "type": "sensor",
      "class": "humidity",
      "state": "measurement",
      "unit": "%",
      "round": 1
    }
  },
  "bindings": {
    "indoorHumidity": {
      "inTopic": "<prefix>/sensors/living_room/humidity",
      "inPattern": "{{ value if value is number else _NULL_ }}"
    }
  }
}
```

Preserve the device's other properties. The same `indoorTemperatureConnected` indicator shows the connection to the humidity source.

### Supply a temperature from HOMEd to OTGateway

This method applies when the indoor or outdoor sensor is already connected to HOMEd, for example through Zigbee. This example uses the default **Indoor temp** name; a renamed sensor uses its new slug.

1. In the OTGateway **Sensors settings**, select **Indoor temp**.
2. Select **Manual via MQTT/API**, choose the **Indoor temperature** purpose, enable the sensor and save. The **Temperature** purpose displays a number but does not include it in heating control.
3. Configure HOMEd to send the source temperature to `<prefix>/sensors/indoor_temp/value/set`. Send only a number in OTGateway's units, such as `21.5`, with retain disabled.
4. Repeat the transmission every 1–5 minutes, including while the temperature is unchanged. After 10 minutes without updates, OTGateway considers a MANUAL sensor disconnected.
5. After transmission, check `indoorTemperature = 21.5`, `indoorTemperatureConnected = true` and the combined `heatingIndoorTemperature`. If there is only one indoor source, the combined temperature should match it.

For example, a Zigbee sensor in HOMEd has the address `zigbee/roomThermometer` and the `temperature` property. The following automation sends its temperature whenever the reading changes and at 1-minute intervals. It checks service and sensor availability, a numeric temperature and the time of the sensor's last message.

This requires the [HOMEd Automation](https://wiki.homed.dev/automation/) service. In this example, the source and OTGateway use °C; different units require temperature conversion.

<details>
<summary>Example automation to supply a temperature from HOMEd to OTGateway</summary>

```json
{
  "active": true,
  "mode": "single",
  "name": "Room temperature to OTGateway",
  "triggers": [
    {
      "type": "property",
      "endpoint": "zigbee/roomThermometer",
      "property": "temperature",
      "updates": true
    },
    {
      "type": "interval",
      "interval": 1
    }
  ],
  "conditions": [
    {
      "type": "mqtt",
      "topic": "homed/service/zigbee",
      "property": "status",
      "equals": "online"
    },
    {
      "type": "mqtt",
      "topic": "homed/device/zigbee/roomThermometer",
      "property": "status",
      "equals": "online"
    },
    {
      "type": "pattern",
      "pattern": "{{ true if {{ property | zigbee/roomThermometer | temperature }} is number else false }}",
      "equals": true
    },
    {
      "type": "pattern",
      "pattern": "{{ true if {{ mqtt | homed/device/zigbee/roomThermometer | lastSeen }} is number else false }}",
      "equals": true
    },
    {
      "type": "pattern",
      "pattern": "[[ {{ timestamp }} - {{ mqtt | homed/device/zigbee/roomThermometer | lastSeen }} ]]",
      "between": [0, 300]
    }
  ],
  "actions": [
    {
      "type": "mqtt",
      "topic": "<prefix>/sensors/indoor_temp/value/set",
      "message": "{{ property | zigbee/roomThermometer | temperature }}",
      "retain": false
    }
  ]
}
```

</details>

Replace `<prefix>` with the OTGateway prefix and every source address with your sensor's address. The example uses the default HOMEd prefix `homed` and the `zigbee` service without an instance name. The device state topic must match your [HOMEd MQTT topic structure](https://wiki.homed.dev/common/topics/#device), including the use of device IDs or names.

Save the example as a JSON file. In HOMEd Web, select **Automation → Import**, open the file and save the automation.

The `300` threshold means 5 minutes since the source's last message. Its value depends on the sensor's update interval. `lastSeen` reflects communication with the device, so the example assumes a source that regularly sends current temperature readings. If the source becomes unavailable or stops reporting, forwarding stops; 10 minutes after the last transmission, OTGateway marks the MANUAL sensor as disconnected. The automation fields are described in the [HOMEd documentation](https://wiki.homed.dev/automation/database/).

Outdoor temperature uses **Outdoor temp**, the **Outdoor temperature** purpose and the `<prefix>/sensors/outdoor_temp/value/set` topic. Several HOMEd sources require a separate OTGateway MANUAL sensor for each source: sending different readings to one slot preserves only the last one.

## Diagnostics

Codes supplement the `faultState` and `diagState` flags. Code `0` alone does not determine whether a fault is present.

The `faultReset` and `diagReset` buttons request a fault or diagnostic reset. OTGateway processes the request when the Slave device is in a suitable state; the result appears in the flag and code after the next update. The `restart` button schedules an ESP32 restart in 15 seconds.

## Migrate an existing integration

We recommend deleting the old template completely and adding the new one. Keeping the existing device's `id` and `name` is recommended but optional.
