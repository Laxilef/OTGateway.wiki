# Network

**English** · [Русский](https://github.com/Laxilef/OTGateway/wiki/Network.RU)

OTGateway connects to your local network over Wi-Fi or through a W5500 SPI Ethernet module. Select the connection method under **Network settings**. The web interface, REST and MQTT use the selected connection.

## Wi-Fi

After the first installation, connect to the ESP32 access point and open `http://192.168.4.1`. Under **Network settings → Wi-Fi → WiFi settings**, select your home network from the scan results or enter its SSID and password. Leave **Channel** at `0` for automatic selection, then save.

Once connected, open the address assigned by your router. The Dashboard shows the active connection, IP address and, for Wi-Fi, SSID and signal strength.

### Access point and recovery

The ESP32 starts its access point when no Wi-Fi SSID is configured. If a configured Wi-Fi connection remains unavailable, the access point starts after about three minutes. Wi-Fi connection attempts continue while the access point is running.

Connect to this access point to correct the network settings at `http://192.168.4.1`. Its SSID, password and channel can be changed under **AP settings**. Changed access point parameters take effect the next time the access point starts.

After the home-network connection has been available for 15 seconds, OTGateway stops the access point once no clients remain connected to it. Saving Wi-Fi connection settings keeps a running access point available during reconnection.

> [!NOTE]
> Bluetooth scanning pauses while a client is connected to the ESP32 access point. It resumes automatically after the last client disconnects or the access point stops. Bluetooth sensor readings may therefore stop updating while you configure the device through its access point.

## Ethernet

### Choose a build

Ethernet is available in `s3_mini` and `esp32_c6_ethernet`. The C6 Ethernet build has no Bluetooth support; the standard `esp32_c6` build supports Bluetooth but has no Ethernet. See the [board table](https://github.com/Laxilef/OTGateway/wiki/Boards) when choosing images.

In builds without Ethernet support, the Ethernet settings and connection option are hidden.

### Wire and configure the module

Use a **W5500 SPI module**. Connect its power and ground according to the module and ESP32 board documentation, then connect all six signals below to suitable free GPIOs. The firmware has no default W5500 GPIO assignments. Avoid GPIOs already used by OpenTherm, sensors or other configured functions.

| W5500 signal | Network settings field | ESP32 direction |
| --- | --- | --- |
| SCK / CLK | SPI clock GPIO | Output |
| MOSI | SPI MOSI GPIO | Output |
| MISO | SPI MISO GPIO | Input |
| CS / SCS | SPI CS GPIO | Output |
| INT / IRQ | Interrupt GPIO | Input |
| RST / RESET | Reset GPIO | Output |

1. While still connected through Wi-Fi, open **Network settings → Ethernet**. Enter and save all six GPIOs matching your wiring. IRQ and reset are required too.
2. Connect the W5500 to your router or switch with an Ethernet cable.
3. Under **Network settings**, choose DHCP or enter the static address settings described below. Select **Connection method → Ethernet** and save.
4. Allow about five seconds for reconnection, then open the address assigned to the Ethernet interface. Check the router's client list if needed.
5. On the Dashboard, check that **Connection** is **Ethernet**. Wi-Fi SSID and signal rows are hidden in this mode.

### Switching and connection failures

Only one connection method is selected at a time. Ethernet mode turns off Wi-Fi, including the ESP32 access point, and disables Wi-Fi network scanning.

If Ethernet cannot start because the build lacks support, the GPIO configuration is incomplete or the driver fails to initialize, OTGateway switches to Wi-Fi using the saved Wi-Fi settings. Correct the wiring or GPIO assignments, then select Ethernet again to retry.

> [!IMPORTANT]
> **An unplugged cable, a router restart or a failure to obtain an IP address does not trigger a switch to Wi-Fi.** Ethernet remains selected and the access point stays off. Restore the wired connection and check DHCP or the static IP settings.

## DHCP and static address

**Use DHCP** is enabled by default. Turn it off to configure **IP**, **Gateway**, **Subnet** and **DNS** for your local network. These settings are shared by Wi-Fi and Ethernet; check them when switching between networks.

Saving changed network settings schedules reconnection after about five seconds. The old browser address can stop responding if the connection method or IP address changes. Open the new address after reconnection.

An access point provides local setup access; it does not count as a connection to your home network for MQTT or network-fed sensors. For network settings and status in your own application, see the [REST reference](https://github.com/Laxilef/OTGateway/wiki/REST#network).
