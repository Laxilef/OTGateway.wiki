# OTGateway

**English** · [Русский](https://github.com/Laxilef/OTGateway/wiki/Home.RU)

OTGateway is ESP32 firmware that lets you control an OpenTherm appliance from a browser, Home Assistant or your own application. The ESP32 connects to the appliance through an OpenTherm adapter and to your home network over [Wi-Fi or Ethernet](https://github.com/Laxilef/OTGateway/wiki/Network).

OpenTherm connects two devices. The **Master** selects operating modes, sends target temperatures and requests data. The **Slave** accepts commands and replies to requests. OTGateway on the ESP32 takes the Master role. Any device that supports the OpenTherm Slave role can be connected. Its capabilities determine which functions are available.

## Control and feedback

OTGateway communicates with the Slave device throughout normal operation. It sends heating and domestic hot water (DHW) requests, target temperatures (setpoints) and other control parameters over OpenTherm. Replies provide circuit status, sensor readings, fault information and limits reported by the Slave device.

You choose a temperature in the web interface or an application. With [direct control](https://github.com/Laxilef/OTGateway/wiki/Heating-and-OpenTherm#direct-control), OTGateway sends your chosen flow setpoint to the Slave device. [Weather compensation](https://github.com/Laxilef/OTGateway/wiki/Heating-and-OpenTherm#equitherm) calculates the setpoint using outdoor temperature, while the [PID controller](https://github.com/Laxilef/OTGateway/wiki/Heating-and-OpenTherm#pid) uses indoor temperature. You can also [combine the two](https://github.com/Laxilef/OTGateway/wiki/Heating-and-OpenTherm#using-equitherm-with-pid).

Setpoints and Slave device replies are stored in ESP32 memory. This lets OTGateway handle OpenTherm communication, regulation and network applications at the same time.

```mermaid
---
config:
  layout: dagre
  look: classic
  flowchart:
    diagramPadding: 8
    padding: 8
    minNodeWidth: 64
    wrappingWidth: 210
    nodeSpacing: 16
    rankSpacing: 20
    subGraphTitleMargin:
      top: 6
      bottom: 14
---
flowchart TB
    accTitle: OTGateway control and feedback
    accDescr: Apps read state and change settings over HTTP or through an MQTT broker. The ESP32 stores sensor readings and device replies in memory. It uses these readings and settings to calculate setpoints, apply protections and send commands through the OpenTherm adapter.

    apps["Browser and applications<br/>HTTP · MQTT through broker"]
    slave["OpenTherm Slave device"]

    subgraph esp["ESP32 with OTGateway"]
        exchange["Slave device communication"]
        data["Current state<br/>and readings in memory"]
        settings["Settings"]
        control["Regulation<br/>and protections"]

        exchange -->|Slave device replies| data
        data --> control
        settings --> control
        control -->|Setpoints and commands| exchange
    end

    slave <-->|OpenTherm through adapter| exchange
    sensors["ESP32 sensors"] --> data
    data -->|Read| apps
    apps -->|Change settings| settings
    classDef external fill:#87929f12,stroke:#808c99
    classDef internal fill:#388bfd16,stroke:#5989b7
    class apps,sensors,slave external
    class settings,data,control,exchange internal
    style esp fill:transparent,stroke:#808c99
```

## Background tasks

Slave device communication, sensor readings and networking need different update intervals. The firmware divides this work into small background tasks (`Task`), organised into four groups.

- **OpenTherm** handles bus communication. Its tasks send setpoints and circuit enables and read the Slave device's status, measurements and diagnostics.
- **Sensors** reads ESP32 sensors, processes measurements and checks that they are up to date. It combines readings by purpose to provide indoor, outdoor and circuit temperatures.
- **Core** calculates setpoints, checks protections, saves settings and publishes MQTT data.
- **System** maintains the network connection, monitors the ESP32 and performs maintenance, including device restarts.

Tasks within a group run in turn. Groups run independently and exchange results through shared data in memory. Each task uses the latest available values when it next runs.

A temperature reading can come from the Slave device, a [wired or Bluetooth sensor connected to the ESP32](https://github.com/Laxilef/OTGateway/wiki/Sensors), or [another system](https://github.com/Laxilef/OTGateway/wiki/Sensors#supply-a-reading-from-another-system). The sensor's purpose determines which calculations use its reading.

## Settings, state and readings

Your selected modes, target temperatures, controller parameters, sensor configuration and network connection details are saved in flash memory. After a restart, OTGateway loads these settings and resumes operation with them.

Current state is held in RAM. For OTGateway, this includes calculated setpoints, circuit enables, protections and emergency mode status. For the Slave device, it includes reported heating and DHW activity, flame status, modulation and faults. RAM also holds the latest sensor readings.

When troubleshooting, you can compare OTGateway's request with the Slave device's response. The heating enable shows that the firmware allows the circuit to operate. Actual heating activity is reported by the Slave device itself.

After a restart, OTGateway polls its data sources again, recalculates setpoints and checks protection conditions.

## Local network access

The built-in **web interface** is the main way to configure OTGateway. It opens in a browser at the ESP32's address. The **Dashboard** provides heating and DHW controls, status and readings.

Your applications can use two interfaces.

- **[REST](https://github.com/Laxilef/OTGateway/wiki/REST)** returns data in response to HTTP requests and accepts settings changes in JSON.
- **[MQTT](https://github.com/Laxilef/OTGateway/wiki/MQTT)** publishes data through the configured broker and accepts commands on control topics.
  - For **[Home Assistant](https://github.com/Laxilef/OTGateway/wiki/Home-Assistant)**, OTGateway automatically publishes entity configurations.
  - A Custom device template is available for **[HOMEd](https://github.com/Laxilef/OTGateway/wiki/HOMEd)**.
  - A wb-rules module creates virtual devices for **[WirenBoard](https://github.com/Laxilef/OTGateway/wiki/WirenBoard)**.

Background tasks poll the Slave device on their own schedule. REST returns the latest data held in memory, while MQTT sends it when publishing. Connection status shows whether a reading's source is available.

## Quick start

For a new board, we recommend starting [with the latest release](https://github.com/Laxilef/OTGateway/releases).

1. Choose a [supported ESP32 board](https://github.com/Laxilef/OTGateway/wiki/Boards) and an [OpenTherm adapter](https://github.com/Laxilef/OTGateway/wiki/OT-adapters). Connect the board's GPIOs to the adapter and its OpenTherm terminals to the Slave device.
2. [Upload the firmware and its matching filesystem image to the ESP32](https://github.com/Laxilef/OTGateway/wiki/Installation-and-upgrade#first-installation).
3. After the first boot, connect to the OTGateway access point and open `http://192.168.4.1`. Enter your Wi-Fi network under **Network settings**. Once connected, the web interface is available at the address your router assigns to the ESP32. A wired connection is covered in [Ethernet setup](https://github.com/Laxilef/OTGateway/wiki/Network#ethernet).
4. Under **OpenTherm settings**, check **In GPIO**, **Out GPIO** and any settings your Slave device requires. On the **Dashboard**, confirm that **OpenTherm connection** is active, then continue with [heating and DHW configuration](https://github.com/Laxilef/OTGateway/wiki/Heating-and-OpenTherm).
