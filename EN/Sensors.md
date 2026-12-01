# Sensors

**English** · [Русский](https://github.com/Laxilef/OTGateway/wiki/Sensors.RU)

## Default sensors

The standard build supports 20 configured sensors. IDs 0–10 already have names and purposes, while IDs 11–19 are free.

REST counts from 0 and the web interface counts from 1. For example, **Heating temp** has ID `2` and appears as **#3** in the web interface.

| ID | Default name | Source | Enabled |
| ---: | --- | --- | --- |
| 0 | Outdoor temp | Outdoor temperature reported by the OpenTherm Slave device | No |
| 1 | Indoor temp | Indoor probe; its type depends on the board profile | No |
| 2 | Heating temp | OpenTherm heating flow temperature | Yes |
| 3 | Heating return temp | OpenTherm heating return temperature | Yes |
| 4 | Heating setpoint temp | Setpoint calculated by OTGateway | Yes |
| 5 | DHW temp | OpenTherm domestic hot water temperature | Yes |
| 6 | DHW flow rate | OpenTherm domestic hot water flow rate | Yes |
| 7 | Exhaust temp | OpenTherm flue gas temperature | Yes |
| 8 | Pressure | OpenTherm heating circuit pressure | Yes |
| 9 | Modulation level | Relative burner modulation | Yes |
| 10 | Power | Estimate from the Slave device's modulation and the configured power range | Yes |

The readings reported over OpenTherm depend on the Slave device. The sensor's connection status is available on the **Dashboard**, through [MQTT](https://github.com/Laxilef/OTGateway/wiki/MQTT#default-sensor-topics) or [REST](https://github.com/Laxilef/OTGateway/wiki/REST#default-sensor-ids).

<a name="temperature-sensors"></a>

## Sensor types

**Tested** refers to testing with OTGateway. Other Dallas models show their library support status.

| Sensor | Connection | Type | Sensor readings | Tested |
| --- | --- | --- | --- | --- |
| DS18B20 | Wired | Dallas | Temperature | Yes |
| DS18S20 | Wired | Dallas | Temperature | [No; not recommended](https://github.com/milesburton/Arduino-Temperature-Control-Library#-supported-devices) |
| DS1822 | Wired | Dallas | Temperature | [No; compatibility expected](https://github.com/milesburton/Arduino-Temperature-Control-Library#-supported-devices) |
| DS1820 | Wired | Dallas | Temperature | [No; compatibility expected](https://github.com/milesburton/Arduino-Temperature-Control-Library#-supported-devices) |
| MAX31820 | Wired | Dallas | Temperature | [No; compatibility expected](https://github.com/milesburton/Arduino-Temperature-Control-Library#-supported-devices) |
| MAX31850 | Wired | Dallas | Temperature | [No; compatibility expected](https://github.com/milesburton/Arduino-Temperature-Control-Library#-supported-devices) |
| NTC 10 kΩ | Wired | Analog | Temperature | Yes |
| DHT11 | Wired | DHT11 | Temperature, relative humidity | Yes |
| DHT22 | Wired | DHT22 | Temperature, relative humidity | Yes |
| [Xiaomi Mijia (LYWSD03MMC)](https://www.mi.com/nl/product/mi-temperature-and-humidity-monitor-2/specs/) | Wireless | BLE | Temperature, relative humidity, battery level | Yes |
| [Xiaomi Mijia (MJWSD05MMC)](https://www.mi.com/global/product/xiaomi-smart-temperature-and-humidity-monitor-3/specs/) | Wireless | BLE | Temperature, relative humidity, battery level | Yes |

The [sensor setup instructions](#temperature-sensor-setup) are below.

<a name="connect-a-temperature-sensor"></a>

## Temperature sensor setup

Tested models are listed in the [compatibility table](#sensor-types). GPIOs for wired sensors are shown on the [map for your ESP32 board](https://github.com/Laxilef/OTGateway/wiki/Boards). Adapter connectors have their own [pinout](https://github.com/Laxilef/OTGateway/wiki/Adapters#connection).

1. Under **Sensors settings**, open **Indoor temp**, **Outdoor temp** or an unnamed entry for a new sensor.
2. Give the sensor a distinct name and enable it.
3. Choose its **Type/source** and enter the connection details from the table below.
4. Choose the [**Purpose**](#sensor-purpose) and save its settings.
5. Check the reading and connection status on the **Dashboard**. For a heating control input, also check the combined indoor or outdoor temperature that OTGateway uses.

> [!NOTE]
> Enabling or disabling a sensor, or changing its type, GPIO or address, clears its readings and filter history. The sensor then waits for new data from its source.

| Source | What to configure |
| --- | --- |
| OpenTherm | The measurement reported by the Slave device. A probe wired to its outdoor sensor input uses **OpenTherm, outdoor temp**. |
| [Dallas (1-Wire)](#dallas-1-wire) | The sensor's GPIO and address. |
| [NTC 10 kΩ](#ntc-10k) | The analog GPIO connected to the sensor circuit. |
| [DHT11 / DHT22](#dht11--dht22) | The sensor model and data GPIO. |
| [Bluetooth](#bluetooth) | **BLE sensor** and the sensor's address. |
| **Manual via MQTT/API** | Readings supplied through MQTT, REST or Home Assistant. |

> [!NOTE]
> Dallas and DHT sensors need a GPIO that supports both input and output. For NTC, use an analog input. The GPIOs must not be used by OpenTherm, Ethernet or relays.

### Dallas (1-Wire)

In the sensor's card, **Type/source** is set to **DALLAS sensor** and **GPIO** to the connected pin. The default **Sensor address** enables discovery; a specific address identifies a probe on a shared bus.

Several Dallas sensors can share one bus. Each needs its own entry with the same **GPIO** and its own 8-byte **Sensor address**.

<a name="ntc-10k"></a>

### NTC 10 kΩ

This connection needs an NTC rated **10 kΩ at 25 °C**, with a **B3950** characteristic, and a standard **10 kΩ** resistor.

![NTC 10 kΩ connected to an ESP32 analog input](https://raw.githubusercontent.com/wiki/Laxilef/OTGateway/assets/wiki/ntc-wiring-en.svg)

The GPIO connects to the junction between the resistor and NTC. In the sensor's card, **Type/source** is set to **NTC sensor**, with the analog pin number in **GPIO**.

### DHT11 / DHT22

In the sensor's card, **Type/source** is set to **DHT11 sensor** or **DHT22 sensor**, and **GPIO** to the data pin. Each sensor provides temperature and relative humidity.

### Bluetooth

In the sensor's card, **Type/source** is set to **BLE sensor**, with the thermometer's MAC address in **Sensor address**. A BLE-capable build is required, and the sensor must use a supported advertising format: ATC1441, PVVX or unencrypted BTHome v2.

The Xiaomi Bluetooth thermometers in the table were tested with [PVVX firmware](https://github.com/pvvx/ATC_MiThermometer). Operation with other firmware is not guaranteed.

> [!IMPORTANT]
> Bluetooth scanning pauses while a client is connected to the OTGateway access point. BLE updates resume after all clients disconnect from the access point.

<a name="choose-a-purpose"></a>

## Sensor purpose

The purpose connects a sensor reading to a controller or circuit.

- **Indoor temperature** and **Outdoor temperature** are heating control inputs. If several sensors share a purpose, the result depends on the [temperature averaging method](https://github.com/Laxilef/OTGateway/wiki/Heating#temperature-averaging).
- For heating and DHW flow and return, OTGateway uses the mean of the connected sensors assigned to each measurement.
- **Temperature** is for a sensor used only on a chart or the **Dashboard**.

## Reading correction and filtering

These settings are in each sensor's card under **Sensors settings**.

### Correction of values

Correction can remove a consistent error in the primary reading.

- **Multiplier** multiplies the original reading. **1** leaves it unchanged.
- **Compensation (offset)** is added after multiplication. A positive value raises the reading; a negative value lowers it.

For example, the sensor consistently reads **21.4 °C**, while a reference thermometer beside it reads **21 °C**. With **Multiplier** set to **1** and **Compensation (offset)** to **−0.4 °C**, OTGateway shows **21 °C**.

The multiplier is useful when the error increases with the reading. For example, with a multiplier of **1.05** and zero offset, **20 °C** becomes **21 °C**, and **40 °C** becomes **42 °C**.

> [!NOTE]
> For a combined sensor, correcting temperature does not change humidity or battery readings.

### Filtering values

**Enabled filtering** applies exponential smoothing (EMA) to already corrected readings. It reduces sharp jumps. **Filtration factor** ranges from **0.01 to 1**: a lower value changes the reading more smoothly but takes longer to approach a new measurement. At **1**, a new measurement is displayed immediately, without smoothing.

$$
\mathrm{filtered} = \mathrm{previous} + \mathrm{factor} \times (\mathrm{measured} - \mathrm{previous})
$$

Here:

- $\mathrm{filtered}$ is the new filtered value;
- $\mathrm{previous}$ is the previous filtered value;
- $\mathrm{measured}$ is the new corrected measurement;
- $\mathrm{factor}$ is **Filtration factor**.

For example, the reading was **20 °C** and the next measurement is **22 °C**. With a factor of **0.1**, the first update gives **20.2 °C**; with **1**, it immediately gives **22 °C**. If new measurements stay at **22 °C**, the filter gradually brings the reading towards them.

> [!NOTE]
> Correction and filtering do not apply to **Manual via MQTT/API** or **Heating, setpoint temp**.

<a name="supply-a-reading-from-another-system"></a>

## Readings from another system

This source is for readings already available in home automation or another application.

1. Under **Sensors settings**, choose an existing sensor with the purpose you need. **Indoor temp** has the **Indoor temperature** purpose by default. To add a separate source, open an unnamed entry and give it a name such as **Indoor probe**.
2. Select **Manual via MQTT/API** as the source, check the purpose, enable the sensor and save its settings.
3. Set up updates through [MQTT](https://github.com/Laxilef/OTGateway/wiki/MQTT#work-with-a-sensor-over-mqtt), the [REST API](https://github.com/Laxilef/OTGateway/wiki/REST#supply-a-reading-from-another-system) or the [Home Assistant blueprint](https://github.com/Laxilef/OTGateway/wiki/HomeAssistant#report-a-temperature-sensor).
4. After the first update, check the reading and connection status on the **Dashboard**.

REST uses the chosen sensor’s numeric ID. MQTT uses the slug derived from the name, such as `indoor_temp` for **Indoor temp** or `indoor_probe` for **Indoor probe**. Renaming the sensor changes its MQTT address. Its numeric ID stays the same.

> [!IMPORTANT]
> Readings must use the units configured on OTGateway. To stay connected, the sensor needs a reading less than 10 minutes after the previous one, even if the value stays the same.
