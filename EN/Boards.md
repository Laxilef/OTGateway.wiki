# Boards

**English** · [Русский](https://github.com/Laxilef/OTGateway/wiki/Boards.RU)

## ESP32

The build environment in the table determines which [firmware and filesystem images](https://github.com/Laxilef/OTGateway/wiki/Installation-and-upgrade#first-installation) to download or build for the board.

The GPIO map shows the default assignments from the ESP32's point of view. **OpenTherm In** receives a signal from the adapter, and **OpenTherm Out** sends a signal to it. These assignments must match [your adapter revision's wiring](https://github.com/Laxilef/OTGateway/wiki/OT-adapters#connection).

| Board | Default GPIO map | Build environment | BLE | Ethernet |
| --- | --- | --- | --- | --- |
| [Wemos S2 mini](https://www.wemos.cc/en/latest/s2/s2_mini.html) | <pre>Status LED:     11<br>OpenTherm In:   33<br>OpenTherm Out:  35<br>OT RX LED:      12<br>Outdoor sensor: 9<br>Indoor sensor:  7</pre> | `s2_mini` | No | No |
| [Wemos S3 mini](https://www.wemos.cc/en/latest/s3/s3_mini.html) | <pre>Status LED:     11<br>OpenTherm In:   35<br>OpenTherm Out:  36<br>OT RX LED:      10<br>Outdoor sensor: 13<br>Indoor sensor:  12</pre> | `s3_mini` | Yes | Yes |
| [Wemos C3 mini](https://www.wemos.cc/en/latest/c3/c3_mini.html) | <pre>Status LED:     4<br>OpenTherm In:   8<br>OpenTherm Out:  10<br>OT RX LED:      5<br>Outdoor sensor: 0<br>Indoor sensor:  1</pre> | `c3_mini` | Yes | No |
| ESP32-C6 DevKitC-1 | <pre>Status LED:     11<br>OpenTherm In:   15<br>OpenTherm Out:  23<br>OT RX LED:      10<br>Outdoor sensor: 0<br>Indoor sensor:  0</pre> | `esp32_c6` | Yes | No |
| ESP32-C6 DevKitC-1, Ethernet build | Same as `esp32_c6` | `esp32_c6_ethernet` | No | Yes |
| Wemos D1 mini 32 | <pre>Status LED:     2<br>OpenTherm In:   21<br>OpenTherm Out:  22<br>OT RX LED:      19<br>Outdoor sensor: 12<br>Indoor sensor:  18</pre> | `d1_mini32` | Yes | No |
| NodeMCU-32S | <pre>Status LED:     2<br>OpenTherm In:   16<br>OpenTherm Out:  4<br>OT RX LED:      19<br>Outdoor sensor: 15<br>Indoor sensor:  26</pre> | `nodemcu_32`<br>`nodemcu_32_160mhz` (160 MHz) | Yes | No |
| OT Thing (ESP32-C3) | <pre>Status LED:     8<br>OpenTherm In:   3<br>OpenTherm Out:  1<br>OT RX LED:      2<br>Outdoor sensor: Unassigned<br>Indoor sensor:  Unassigned<br>Bypass relay:   20</pre> | `otthing` | Yes | No |

Connection instructions are available under [Ethernet setup](https://github.com/Laxilef/OTGateway/wiki/Network#ethernet). The `esp32_c6_ethernet` build has no Bluetooth support. Wi-Fi is available in all listed builds.

The outdoor and indoor temperature sensors are disabled by default. The default source for outdoor temperature is the OpenTherm Slave device. A [wired outdoor probe](https://github.com/Laxilef/OTGateway/wiki/Sensors#connect-a-temperature-sensor) requires its physical type and connected GPIO to be set in **Sensors settings**.

> [!NOTE]
> On the ESP32-C6 both sensors default to GPIO 0. Dallas probes can share a bus if you configure each sensor with its own probe address.
