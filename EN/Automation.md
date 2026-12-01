# Protections and additional automation

**English** · [Русский](https://github.com/Laxilef/OTGateway/wiki/Automation.RU)

## Protections and emergency mode

### Overheat protection

The protection temporarily blocks the heating or DHW request. Each circuit has its own settings.

#### Threshold settings

The settings are under **Overheating protection** in **Heating settings** and **DHW settings**.

| Setting | Effect |
| --- | --- |
| **High temperature threshold** | Blocks the circuit's heating request when reached |
| **Low temperature threshold** | Allows heating again after the circuit cools to this value |

A zero value for **Low temperature threshold** disables the protection. The temperature and overheat indicator are on the **Dashboard**.

#### Temperatures used

Each circuit uses the highest of the temperatures reported by the Slave device over OpenTherm.

**Heating:**

- **heating flow temperature**;
- **heating return temperature**;
- **heat exchanger temperature**.

**DHW:**

- **heating flow temperature**;
- **heating return temperature**;
- **heat exchanger temperature**;
- **DHW temperature**;
- **second DHW temperature**;
- **DHW return temperature**.

The protection triggers when OpenTherm is connected and the Slave device reports activity on the affected circuit. External sensor readings are not used for this protection.

The circuit's disabling method is set by [**Circuit disabling action**](https://github.com/Laxilef/OTGateway/wiki/Settings#disabling-a-circuit).

#### Example: Baxi Slim with an indirect water heater

An indirect water heater with a lower heating capacity than the Baxi Slim boiler may not absorb the supplied heat quickly enough. The heating fluid temperature can rise rapidly, potentially to boiling.

For **Baxi Slim 1.620 IN**, the [boiler table](https://github.com/Laxilef/OTGateway/wiki/Boilers#baxi) lists these values under **Overheating protection** in **DHW settings**:

- **High temperature threshold** — **80 °C**;
- **Low temperature threshold** — **75 °C**.

When the boiler reports DHW activity and the highest of the temperatures used reaches **80 °C**, OTGateway blocks the DHW request. Heating is permitted again when that value falls to **75 °C**.

> [!NOTE]
> 80 and 75 °C are thresholds for the monitored boiler temperatures, including the heating fluid, rather than the desired water temperature in the indirect water heater. These values are from the installation in the table; suitable thresholds depend on the boiler and system.

### Freeze protection

The thresholds are under **Freeze protection** in **Heating settings**.

The check uses:

- **indoor temperature**;
- **heating flow temperature**;
- **heating return temperature**.

OTGateway takes the lowest available value after [combining readings by purpose](https://github.com/Laxilef/OTGateway/wiki/Sensors#choose-a-purpose).

| Setting | Effect |
| --- | --- |
| **Low temperature threshold** | Activates freeze protection when reached |
| **High temperature threshold** | Clears the freeze condition after warming to this value |

> [!IMPORTANT]
> - The protection enables heating even if it was off on the **Dashboard**. Heating remains enabled after the freeze condition clears.
> - Hysteresis and the cascade input do not block the heating request. **Overheat protection still takes priority.**
> - With no available sensors from any of the listed groups, freezing cannot be detected.

#### Example: heating is off while the house cools

The sensors keep reporting readings. The return temperature falls to the low threshold and OTGateway enables heating. Once the lowest of the temperatures used reaches the high threshold, the freeze condition clears.

### Emergency mode

If a required temperature source remains unavailable for the configured delay, OTGateway uses a fallback setpoint.

| Control mode | Required source | What the emergency setpoint controls |
| --- | --- | --- |
| Equitherm, including Equitherm with PID | Outdoor temperature | Flow temperature |
| PID without Equitherm | Indoor temperature | Flow temperature |
| Native OTC | Indoor temperature | Indoor temperature |

#### Settings and delays

**Target temperature** under **Emergency mode settings** sets the fallback setpoint.

**State change delay (sec)** applies in both directions. The default is **120 seconds**:

- to enter emergency mode, a required source must remain unavailable throughout the delay;
- to leave it, the required sources must remain available throughout the delay.

If the condition changes again during the delay, the pending transition is cancelled.

#### Example: losing an indoor sensor

PID is running without Equitherm and the only indoor sensor is marked disconnected. If this lasts **120 seconds**, OTGateway uses the emergency flow setpoint. After readings resume, normal control also takes **120 seconds** to return.

**Checking operation.**

The **Dashboard** shows **Emergency mode**, **Heating setpoint temp** and **Heating current temp**. The **OpenTherm connection** and **Heating active** indicators show whether communication is available and the Slave device reports heating activity.

You can also use [MQTT](https://github.com/Laxilef/OTGateway/wiki/MQTT#follow-a-heating-request-over-opentherm) or the [REST API](https://github.com/Laxilef/OTGateway/wiki/REST#follow-a-heating-request-over-opentherm) to check the calculated setpoint, the Slave device's reply and the actual flow temperature.

## Cascade control

Under **Cascade control settings**, the input receives an external heating permission signal, while the output signals another OTGateway or controls a relay. They can be used independently.

Input and output have separate **State change delay (sec)** settings: 5–600 seconds, with a default of **60 seconds**. The delay applies to activation and deactivation. The new state must persist throughout the delay; shorter pulses are ignored.

### Input

An external device can use the input to allow or block heating. DHW and freeze protection are unaffected.

#### Input setup

1. Select **Enabled input** and enter the **GPIO** connected to the other controller's signal.
2. Choose the polarity with **Invert GPIO state**. Without inversion, a high level permits heating and a low level blocks it. With inversion, the levels are reversed.
3. Set **State change delay (sec)** and save the settings. If no external signal is used, the input can remain disabled.

#### Example: two OTGateway devices with a main and a backup boiler

Each OTGateway controls its own boiler. The first device's output connects to the second device's input, with their GND connections joined.

On the first device, the output is enabled with only **If the fault state is active** selected. On the second device, the input is enabled and **Heating** is enabled on the **Dashboard**. The polarity must make an active output on the first device produce an active input on the second.

When the main boiler reports a fault, the first OTGateway activates its output. After the output and input delays, the second controller permits heating on the backup boiler in its selected mode. Once the fault clears, the first device's output becomes inactive and the second blocks heating again, subject to the same delays.

#### Example: a thermostat with a dry contact

The thermostat's relay contact connects the input GPIO to GND. If the thermostat closes the contact when heat is needed, **Invert GPIO state** must be enabled:

- a **closed contact** permits heating;
- an **open contact** blocks heating.

Changes take effect after the configured input delay.

> [!NOTE]
> The internal input pull-up is not enabled. This circuit needs an external pull-up from the GPIO to 3.3 V.

### Output

The output can send heating permission to another OTGateway's input or control a relay module, for example to start a second boiler through a dry contact. Its settings are **Enabled output**, **GPIO** and **Invert GPIO state** for matching the connected device's polarity.

**Events** defines the conditions that activate the output. Any one of the selected events is sufficient.

| Event | When the output is active |
| --- | --- |
| **If the fault state is active** | The Slave device reports a fault |
| **If the connection via Opentherm is lost** | There is no connection to the main Slave device |
| **If heating is enabled** | Heating is enabled in settings and permitted by the cascade input. Actual burner activity is not considered |

#### Example: starting a backup boiler through a dry contact

1. The relay module's control input connects to the output GPIO. Its dry contacts connect to the backup boiler's designated control input according to its instructions.
2. **If the fault state is active** and **If the connection via Opentherm is lost** are selected under **Events**. **If heating is enabled** is off so the backup boiler does not start during normal operation of the main boiler.
3. With a 60-second delay, the relay activates if a fault or connection loss persists for 1 minute. Once both conditions clear, the relay deactivates after another 1 minute.

> [!NOTE]
> Fault and connection loss events activate the output even when heating is disabled in OTGateway. The temperature and operating mode are set on the backup boiler.

<a name="additional-circulation-pump"></a>

## External circulation pump

The pump starts when OTGateway permits heating. When that request ends, it continues for the configured post circulation time.

### Pump settings

Under **External pump settings**, **Use external pump** enables the pump and **Relay GPIO** selects its output. **Invert GPIO state** sets the control signal's polarity.

| Setting | Default |
| --- | ---: |
| **Post circulation time (min)** | 10 |
| **Anti stuck interval (days)** | 30 |
| **Anti stuck time (min)** | 5 |

### Protection against sticking

When the pump stays off for the anti stuck interval, OTGateway runs it for the specified time. The interval is counted from the last switch-off.

> [!NOTE]
> The timer starts again after a restart; if the pump is enabled and there is no heating request, an initial protective run can start immediately.

### Example: post circulation and a protective run

With the default settings, the pump continues for **10 minutes** after the heating request ends. If it then stays off for **30 days** without an OTGateway restart, protection against sticking runs it for **5 minutes**.
