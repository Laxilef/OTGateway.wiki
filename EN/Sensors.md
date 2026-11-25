# Sensors

**English** · [Русский](https://github.com/Laxilef/OTGateway/wiki/Sensors.RU)

## Default sensors

The standard build supports 20 configured sensors. IDs 0–10 already have names and purposes, while IDs 11–19 are free.

REST counts from zero and the portal counts from one. For example, **Heating temp** has ID `2` and appears as **#3** in the portal.

| ID | Default name | Source | Enabled |
| ---: | --- | --- | --- |
| 0 | Outdoor temp | Outdoor temperature reported by the OpenTherm Slave device | No |
| 1 | Indoor temp | Dallas indoor temperature probe | No |
| 2 | Heating temp | OpenTherm heating flow temperature | Yes |
| 3 | Heating return temp | OpenTherm heating return temperature | Yes |
| 4 | Heating setpoint temp | Setpoint calculated by OTGateway | Yes |
| 5 | DHW temp | OpenTherm domestic hot water temperature | Yes |
| 6 | DHW flow rate | OpenTherm domestic hot water flow rate | Yes |
| 7 | Exhaust temp | OpenTherm flue gas temperature | Yes |
| 8 | Pressure | OpenTherm heating circuit pressure | Yes |
| 9 | Modulation level | Relative burner modulation | Yes |
| 10 | Power | Estimate from the Slave device's modulation and the configured power range | Yes |

The readings reported over OpenTherm depend on the Slave device. Check the sensor's connection status on the Dashboard, through [MQTT](https://github.com/Laxilef/OTGateway/wiki/MQTT#default-sensor-topics) or [REST](https://github.com/Laxilef/OTGateway/wiki/REST#default-sensor-ids).

## Temperature sensors

**Tested** refers to testing with OTGateway. Other Dallas models show their library support status.

The Xiaomi Bluetooth thermometers in the table were tested with [PVVX firmware](https://github.com/pvvx/ATC_MiThermometer). Install it before connecting these models to OTGateway.

| Sensor | Connection | Type | Sensor readings | Tested |
| --- | --- | --- | --- | --- |
| DS18B20 | Wired | Dallas | Temperature | Yes |
| DS18S20 | Wired | Dallas | Temperature | [No and is not recommended](https://github.com/milesburton/Arduino-Temperature-Control-Library#-supported-devices) |
| DS1822 | Wired | Dallas | Temperature | [No, but should work](https://github.com/milesburton/Arduino-Temperature-Control-Library#-supported-devices) |
| DS1820 | Wired | Dallas | Temperature | [No, but should work](https://github.com/milesburton/Arduino-Temperature-Control-Library#-supported-devices) |
| MAX31820 | Wired | Dallas | Temperature | [No, but should work](https://github.com/milesburton/Arduino-Temperature-Control-Library#-supported-devices) |
| MAX31850 | Wired | Dallas | Temperature | [No, but should work](https://github.com/milesburton/Arduino-Temperature-Control-Library#-supported-devices) |
| NTC 10k | Wired | Analog | Temperature | Yes |
| DHT11 | Wired | DHT11 | Temperature, relative humidity | Yes |
| DHT22 | Wired | DHT22 | Temperature, relative humidity | Yes |
| [Xiaomi Mijia (LYWSD03MMC)](https://www.mi.com/nl/product/mi-temperature-and-humidity-monitor-2/specs/) | Wireless | BLE | Temperature, relative humidity, battery level | Yes |
| [Xiaomi Mijia (MJWSD05MMC)](https://www.mi.com/global/product/xiaomi-smart-temperature-and-humidity-monitor-3/specs/) | Wireless | BLE | Temperature, relative humidity, battery level | Yes |

Once you have chosen a probe, [configure the sensor](#connect-a-temperature-sensor) on OTGateway.

> [!IMPORTANT]
> Bluetooth scanning pauses while a client is connected to the OTGateway access point. Disconnect from the access point after setup so BLE sensors can update again.

## Connect a temperature sensor

Tested models are listed in the [compatibility table](#temperature-sensors). For a wired sensor, choose a GPIO using the [map for your ESP32 board](https://github.com/Laxilef/OTGateway/wiki/Boards). If you use an adapter connector, check [its pinout](https://github.com/Laxilef/OTGateway/wiki/OT-adapters#connection).

1. Under **Sensors settings**, open **Indoor temp**, **Outdoor temp** or an unnamed entry for a new sensor.
2. Give the sensor a distinct name and enable it.
3. Choose its **Type/source** and enter the connection details from the table below.
4. Choose the [sensor's purpose](#choose-a-purpose) and save its settings.
5. Check the reading and connection status on the Dashboard. For a heating control input, also check the combined indoor or outdoor temperature that OTGateway uses.

> [!NOTE]
> Enabling or disabling a sensor, or changing its type, GPIO or address, clears its readings and filter history. The sensor then waits for new data from its source.

| Source | What to configure |
| --- | --- |
| OpenTherm | Select the measurement reported by the Slave device. For a probe wired to the Slave device's outdoor sensor input, select the OpenTherm outdoor temperature source. |
| Dallas (1-Wire) | Specify the GPIO to which the sensor is connected. Leave the address at its default for discovery, or specify the probe's address to identify it on a shared bus. |
| NTC 10 kΩ | Select the analog GPIO connected to the sensor circuit. |
| DHT11 / DHT22 | Select the matching model and data GPIO. The sensor reports temperature and relative humidity. |
| Bluetooth | Select **BLE sensor** and enter the sensor's address. Use a BLE-capable build and a supported advertising format. |
| **Manual via MQTT/API** | Supply readings through MQTT, REST or Home Assistant. |

> [!NOTE]
> Dallas and DHT sensors need a GPIO that supports both input and output. For NTC, use an analog input. Choose GPIOs that are not used by OpenTherm, Ethernet or relays.

## Choose a purpose

The purpose connects a sensor reading to a controller or circuit.

- **Indoor temperature** and **Outdoor temperature** are heating control inputs. If several sensors share a purpose, select their mean, lowest or highest reading under **Heating settings**.
- For heating and DHW flow and return, OTGateway uses the mean of the connected sensors assigned to each measurement.
- Choose **Temperature** for a sensor you only want to see on a chart or dashboard.

## Supply a reading from another system

Use this source when a reading is already available in home automation or another application.

1. In the sensor settings, choose an existing sensor with the purpose you need. For example, you can use **Indoor temp** for **Indoor temperature**. To add a separate source, open an unnamed entry and give it a name such as **Indoor probe**.
2. Select **Manual via MQTT/API** as the source, check the purpose, enable the sensor and save its settings.
3. Set up updates through [MQTT](https://github.com/Laxilef/OTGateway/wiki/MQTT#work-with-a-sensor-over-mqtt), the [REST API](https://github.com/Laxilef/OTGateway/wiki/REST#supply-a-reading-from-another-system) or the [Home Assistant blueprint](https://github.com/Laxilef/OTGateway/wiki/Home-Assistant#report-a-temperature-sensor).
4. After the first update, check the reading and connection status on the Dashboard.

Use the chosen sensor’s numeric ID for REST. MQTT uses the slug derived from the name, such as `indoor_temp` for **Indoor temp** or `indoor_probe` for **Indoor probe**. Renaming the sensor changes its MQTT address. Its numeric ID stays the same.

> [!IMPORTANT]
> Use the units configured on OTGateway. Keep the interval between readings under ten minutes, even if the value stays the same, so the sensor stays connected.
