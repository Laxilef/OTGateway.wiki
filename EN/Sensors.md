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

<a name="temperature-sensors"></a>
<a name="connect-a-temperature-sensor"></a>
<a name="temperature-sensor-setup"></a>

## Sensor types

**Tested** refers to testing with OTGateway.

### Common setup

GPIOs for wired sensors are shown on the [map for your ESP32 board](https://github.com/Laxilef/OTGateway/wiki/Boards). Adapter connectors have their own [pinout](https://github.com/Laxilef/OTGateway/wiki/Adapters#connection).

1. Under **Sensors settings**, open **Indoor temp**, **Outdoor temp** or an unnamed entry for a new sensor.
2. Give the sensor a distinct name and enable it.
3. Choose its **Type/source** and enter the connection details from the table below.
4. Choose the [**Purpose**](#sensor-purpose) and save its settings.
5. Check the reading and connection status on the **Dashboard**. For a heating control input, also check the combined indoor or outdoor temperature that OTGateway uses.

The **Dashboard** shows only readings that have been received. A connection to a combined sensor does not mean that all readings are available: for example, it may have reported only humidity or battery level.

> [!NOTE]
> Enabling or disabling a sensor, or changing its type, GPIO or address, clears its readings and filter history. The sensor then waits for new data from its source.

| Source | What to configure |
| --- | --- |
| [OpenTherm](#opentherm) | The measurement to use. |
| [Dallas (1-Wire)](#dallas-1-wire) | The sensor's GPIO and address. |
| [NTC 10 kΩ](#ntc-10k) | The analog GPIO connected to the sensor circuit. |
| [DHT11 / DHT22](#dht11--dht22) | The sensor model and data GPIO. |
| [Bluetooth](#bluetooth) | **BLE sensor** and the sensor's address. |
| [**Manual via MQTT/API**](#manual) | Readings from an external system through MQTT or REST. |

---

### OpenTherm

These sources use data received from the Slave device over OpenTherm. The available readings depend on the device's capabilities; no separate sensor connection to an ESP32 GPIO is required.

**Type/source** selects the measurement. For an outdoor probe connected to the Slave device, the selection is **OpenTherm, outdoor temp**.

The sensor's connection status is available on the **Dashboard**, through [MQTT](https://github.com/Laxilef/OTGateway/wiki/MQTT#default-sensor-topics) or [REST](https://github.com/Laxilef/OTGateway/wiki/REST#default-sensor-ids).

| Reading | Meaning |
| --- | --- |
| **OpenTherm, outdoor temp** | Outdoor temperature reported by the Slave device. |
| **OpenTherm, heating, temp** | Heating fluid temperature on the flow side. |
| **OpenTherm, heating, return temp** | Heating fluid temperature returning from the heating circuit. |
| **OpenTherm, DHW, temperature** | Primary domestic hot water temperature reading. |
| **OpenTherm, DHW, temperature 2** | Additional domestic hot water temperature reading. |
| **OpenTherm, DHW, flow rate** | Volume of water flowing through the DHW circuit per unit of time. |
| **OpenTherm, channel 2, temp** | CH2 temperature; the channel's use depends on the device model. |
| **OpenTherm, exhaust temp** | Exhaust gas temperature. |
| **OpenTherm, heat exchanger temp** | Temperature of the device's heat exchanger. |
| **OpenTherm, pressure** | Heating circuit pressure. |
| **OpenTherm, modulation level** | Relative burner modulation, as a percentage. |
| **OpenTherm, current power** | Calculated heat output from modulation and the configured boiler power limits. |
| **OpenTherm, exhaust CO2** | CO₂ concentration in extracted air. |
| **OpenTherm, exhaust fan speed** | Extract fan speed. |
| **OpenTherm, supply fan speed** | Supply fan speed. |
| **OpenTherm, solar storage temp** | Temperature of the solar system's storage tank. |
| **OpenTherm, solar collector temp** | Solar collector temperature. |
| **OpenTherm, setpoint fan speed** | Requested fan speed. |
| **OpenTherm, current fan speed** | Actual fan speed. |
| **OpenTherm, number of burner starts** | Burner start counter. |
| **OpenTherm, number of burner starts (DHW)** | Burner starts for DHW heating. |
| **OpenTherm, number of pump starts (heating)** | Starts of the Slave device's heating pump. |
| **OpenTherm, number of pump starts (DHW)** | Starts of the Slave device's DHW pump. |
| **OpenTherm, number of burner operating hours** | Accumulated burner operating time, in hours. |
| **OpenTherm, number of burner operating hours (DHW)** | Burner operating hours in DHW mode. |
| **OpenTherm, number of pump operating hours (heating)** | Operating hours of the Slave device's heating pump. |
| **OpenTherm, number of pump operating hours (DHW)** | Operating hours of the Slave device's DHW pump. |
| **OpenTherm, number of cooling hours** | Device operating hours in cooling mode. |

---

### Dallas (1-Wire)

Wired Dallas sensors measure temperature only.

| Model | Tested |
| --- | --- |
| DS18B20 | Yes |
| DS18S20 | [No; not recommended](https://github.com/milesburton/Arduino-Temperature-Control-Library#-supported-devices) |
| DS1822 | [No; listed as supported](https://github.com/milesburton/Arduino-Temperature-Control-Library#-supported-devices) |
| DS1820 | [No; listed as supported](https://github.com/milesburton/Arduino-Temperature-Control-Library#-supported-devices) |
| MAX31820 | [No; listed as supported](https://github.com/milesburton/Arduino-Temperature-Control-Library#-supported-devices) |
| MAX31850 | [No; listed as supported](https://github.com/milesburton/Arduino-Temperature-Control-Library#-supported-devices) |

> [!IMPORTANT]
> The data GPIO must support input and output and must not be used by other functions.

<a href="https://raw.githubusercontent.com/wiki/Laxilef/OTGateway/assets/wiki/dallas-wiring.svg"><img src="https://raw.githubusercontent.com/wiki/Laxilef/OTGateway/assets/wiki/dallas-wiring.svg" alt="DS18B20 connected to ESP32" width="500" /></a>

On the diagram, `3V3` is the **3.3 V** supply, `VDD` the sensor's power pin, `DQ` the data line and `GND` ground. A **4.7 kΩ** resistor is needed between `DQ` and `3V3`; a ready-made module may already have it. Connect the pins according to the markings on your sensor or module.

In the sensor settings, select **DALLAS sensor** under **Type/source** and specify the connected pin in **GPIO**.

With the sensor enabled, an empty **Sensor address** or `00:00:00:00:00:00:00:00` lets automatic discovery choose and save the first free address on the bus. Discovery runs in the background after the settings are saved, so the address may not appear immediately. Reloading the page shows the found address in the sensor settings.

Each probe on the shared bus needs a separate sensor configuration:

- **GPIO** — the same pin for all sensors on this bus.
- **Sensor address** — the corresponding probe's own 8-byte address.

> [!TIP]
> To link addresses to rooms, new probes can be connected and configured one at a time, using clear names from the start.

---

<a name="ntc-10k"></a>

### NTC 10 kΩ

An analog NTC rated **10 kΩ at 25 °C**, with a **B3950** characteristic, has been tested for temperature measurement. The connection also needs a standard **10 kΩ** resistor.

For NTC, use an **analog** input that is not used by other functions.

<a href="https://raw.githubusercontent.com/wiki/Laxilef/OTGateway/assets/wiki/ntc-wiring-en.svg"><img src="https://raw.githubusercontent.com/wiki/Laxilef/OTGateway/assets/wiki/ntc-wiring-en.svg" alt="NTC 10 kΩ connected to an ESP32 analog input" width="500" /></a>

The GPIO connects to the junction between the resistor and NTC. In the sensor settings, select **NTC sensor** under **Type/source** and specify the analog pin number in **GPIO**.

---

### DHT11 / DHT22

| Model | Readings | Tested |
| --- | --- | --- |
| DHT11 | Temperature and relative humidity | Yes |
| DHT22 | Temperature and relative humidity | Yes |

In the sensor settings, select **DHT11 sensor** or **DHT22 sensor** under **Type/source** and specify the data pin in **GPIO**.

> [!IMPORTANT]
> The data GPIO must support input and output and must not be used by other functions.

<a href="https://raw.githubusercontent.com/wiki/Laxilef/OTGateway/assets/wiki/dht-wiring.svg"><img src="https://raw.githubusercontent.com/wiki/Laxilef/OTGateway/assets/wiki/dht-wiring.svg" alt="DHT11 and DHT22 connected to ESP32" width="500" /></a>

On the diagram, `3V3` is the **3.3 V** supply, `VCC` the sensor's power pin, `DATA` the data line and `GND` ground. A **4.7 kΩ** resistor is needed between `DATA` and `3V3`; a ready-made module may already have it. Connect the pins according to the markings on your sensor or module.

---

### Bluetooth

> [!CAUTION]
> The sensors in the table were tested with [PVVX firmware](https://github.com/pvvx/ATC_MiThermometer). Operation with other firmware is not guaranteed.

| Model | Readings | Tested |
| --- | --- | --- |
| [Xiaomi Mijia (LYWSD03MMC)](https://www.mi.com/nl/product/mi-temperature-and-humidity-monitor-2/specs/) | Temperature, relative humidity, battery level | Yes |
| [Xiaomi Mijia (MJWSD05MMC)](https://www.mi.com/global/product/xiaomi-smart-temperature-and-humidity-monitor-3/specs/) | Temperature, relative humidity, battery level | Yes |

A Bluetooth-capable build is required. The sensor must send readings in one of these formats:

- ATC1441;
- PVVX;
- BTHome v2 without encryption.

In the sensor settings, select **BLE sensor** under **Type/source** and enter the thermometer's MAC address in **Sensor address**.

> [!IMPORTANT]
> Bluetooth scanning pauses while a client is connected to the OTGateway access point. BLE updates resume after all clients disconnect from the access point.

---

### MANUAL

Readings from an external system use **Manual via MQTT/API** under **Type/source**. Updates are described in the [MQTT](https://github.com/Laxilef/OTGateway/wiki/MQTT#work-with-a-sensor-over-mqtt) and [REST](https://github.com/Laxilef/OTGateway/wiki/REST#supply-a-reading-from-another-system) guides.

<a name="choose-a-purpose"></a>

## Sensor purpose

The purpose connects a sensor reading to a controller or circuit.

- **Indoor temperature** and **Outdoor temperature** are heating control inputs. If several sensors share a purpose, the result depends on the [temperature averaging method](https://github.com/Laxilef/OTGateway/wiki/Heating#temperature-averaging).
- For heating and DHW flow and return, OTGateway uses the mean of the connected sensors assigned to each measurement.
- **Temperature** is for a sensor used only on a chart or the **Dashboard**.

## Reading correction and filtering

Each sensor's correction and filtering parameters are available under **Sensors settings**.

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

When connection is lost, readings are cleared; the first reading after reconnection is used without smoothing.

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
