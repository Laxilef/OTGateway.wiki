# Boards

**English** · [Русский](https://github.com/Laxilef/OTGateway/wiki/Boards.RU)

## ESP32

The build environment in the table determines which [firmware and filesystem images](https://github.com/Laxilef/OTGateway/wiki/Installation#first-installation) to download or build for the board.

The GPIO map shows the default assignments from the ESP32's point of view. **OpenTherm In** receives a signal from the adapter, and **OpenTherm Out** sends a signal to it. These assignments must match the wiring of your [adapter revision](https://github.com/Laxilef/OTGateway/wiki/Adapters#connection) or complete device.

| Board | Default GPIO map | Build environment | Bluetooth | Ethernet |
| --- | --- | --- | --- | --- |
| [Wemos S2 mini](https://www.wemos.cc/en/latest/s2/s2_mini.html) | <pre>Status LED:     11<br>OpenTherm In:   33<br>OpenTherm Out:  35<br>OT RX LED:      12<br>Outdoor sensor: 9<br>Indoor sensor:  7</pre> | `s2_mini` | No | W5500 |
| [Wemos S3 mini](https://www.wemos.cc/en/latest/s3/s3_mini.html) | <pre>Status LED:     11<br>OpenTherm In:   35<br>OpenTherm Out:  36<br>OT RX LED:      10<br>Outdoor sensor: 13<br>Indoor sensor:  12</pre> | `s3_mini` | Yes | W5500 |
| [Wemos C3 mini](https://www.wemos.cc/en/latest/c3/c3_mini.html) | <pre>Status LED:     4<br>OpenTherm In:   8<br>OpenTherm Out:  10<br>OT RX LED:      5<br>Outdoor sensor: 0<br>Indoor sensor:  1</pre> | `c3_mini` | Yes | No |
| ESP32-C6 DevKitC-1 | <pre>Status LED:     11<br>OpenTherm In:   15<br>OpenTherm Out:  23<br>OT RX LED:      10<br>Outdoor sensor: 0<br>Indoor sensor:  0</pre> | `esp32_c6` | Yes | No |
| ESP32-C6 DevKitC-1, Ethernet build | Same as `esp32_c6` | `esp32_c6_ethernet` | No | W5500 |
| [THRM ONE (ESP32-C6), BLE build](https://elvinhome.io/shop/thrm-one-60) | <pre>Status LED:     1<br>OpenTherm In:   6<br>OpenTherm Out:  7<br>OT RX LED:      Unassigned<br>Outdoor sensor: Unassigned<br>Indoor sensor:  4 (NTC 10 kΩ)</pre> | `elvinhome_thrm_one_ble` | Yes | No |
| THRM ONE (ESP32-C6), Ethernet build | Same as `elvinhome_thrm_one_ble` | `elvinhome_thrm_one_ethernet` | No | W5500 |
| Wemos D1 mini 32 | <pre>Status LED:     2<br>OpenTherm In:   21<br>OpenTherm Out:  22<br>OT RX LED:      19<br>Outdoor sensor: 12<br>Indoor sensor:  18</pre> | `d1_mini32` | Yes | W5500, LAN8720 |
| NodeMCU-32S | <pre>Status LED:     2<br>OpenTherm In:   16<br>OpenTherm Out:  4<br>OT RX LED:      19<br>Outdoor sensor: 15<br>Indoor sensor:  26</pre> | `nodemcu_32`<br>`nodemcu_32_160mhz` (160 MHz) | Yes | W5500, LAN8720 |
| WT32-ETH01 | <pre>Status LED:     15<br>OpenTherm In:   32<br>OpenTherm Out:  33<br>OT RX LED:      Unassigned<br>Outdoor sensor: Unassigned<br>Indoor sensor:  Unassigned</pre> | `wt32_eth01` | Yes | W5500, LAN8720 |
| [OT Thing (ESP32-C3)](https://www.seegel-systeme.de/2025/01/05/ot-thing-das-universelle-wifi-opentherm-interface/) | <pre>Status LED:     8<br>OpenTherm In:   3<br>OpenTherm Out:  1<br>OT RX LED:      2<br>Outdoor sensor: Unassigned<br>Indoor sensor:  Unassigned<br>Bypass relay:   20</pre> | `otthing` | Yes | No |

Connecting an Ethernet module to the ESP32 and setting up a wired network are covered under [Ethernet](https://github.com/Laxilef/OTGateway/wiki/Settings#ethernet).

Sensor wiring and configuration are covered on the [Sensors](https://github.com/Laxilef/OTGateway/wiki/Sensors) page.
