# OT adapters

**English** · [Русский](https://github.com/Laxilef/OTGateway/wiki/OT-adapters.RU)

## Adapters on sale

- [DIYLESS Master OpenTherm Shield](https://diyless.com/product/master-opentherm-shield), [DIYLESS OpenTherm Thermostat](https://diyless.com/product/opentherm-thermostat) with an ESP32 D1 mini32 and BLE sensor
- [elvinhome THRM ONE OpenTherm Master with Ethernet](https://elvinhome.io/shop/thrm-one-60)
- [Ihor Melnyk OpenTherm Adapter](http://ihormelnyk.com/opentherm_adapter)
- [OT Thing](https://www.seegel-systeme.de/produkt/ot-thing/)
- [SmartKot on Ozon](https://www.ozon.ru/product/komplekt-shield-adapter-opentherm-dlya-esp32-wemos-d1-mini-wi-fi-1770646239/) (Russia)
- [Smart Therm](https://www.umkikit.ru/index.php?route=product/product&product_id=103) (Russia), also available [on Ozon](https://www.ozon.ru/product/kontroller-kotla-otopleniya-smarttherm-bez-datchikov-temperatury-1838491362/)
- [Xyzroe OpenTherm-TTL adapter](https://xyzroe.cc/OpenTherm-TTL-adapter/)
- Other adapters built according to this [schematic](https://raw.githubusercontent.com/wiki/Laxilef/OTGateway/assets/wiki/adapter_schematic_o.png).

## DIY

<p align="center">
  <a href="https://raw.githubusercontent.com/wiki/Laxilef/OTGateway/assets/wiki/3D_PCB.png"><img src="https://raw.githubusercontent.com/wiki/Laxilef/OTGateway/assets/wiki/3D_PCB.png" alt="Assembled adapter PCB" width="27%" /></a>
  <a href="https://raw.githubusercontent.com/wiki/Laxilef/OTGateway/assets/wiki/2D_PCB_top.png"><img src="https://raw.githubusercontent.com/wiki/Laxilef/OTGateway/assets/wiki/2D_PCB_top.png" alt="Top PCB layout" width="27%" /></a>
  <a href="https://raw.githubusercontent.com/wiki/Laxilef/OTGateway/assets/wiki/2D_PCB_bottom.png"><img src="https://raw.githubusercontent.com/wiki/Laxilef/OTGateway/assets/wiki/2D_PCB_bottom.png" alt="Bottom PCB layout" width="27%" /></a>
</p>

<p align="center">
  <a href="https://raw.githubusercontent.com/wiki/Laxilef/OTGateway/assets/wiki/adapter_enclosure.jpg"><img src="https://raw.githubusercontent.com/wiki/Laxilef/OTGateway/assets/wiki/adapter_enclosure_preview.jpg" alt="Assembled adapter in its enclosure" width="60%" /></a>
</p>

The DIY adapter fits a [D2MG DIN-rail enclosure](https://www.gainta.com/en/d2mg.html) occupying 2 DIN modules. The board already includes 220 V → 5 V and 5 V → 3.3 V converters, so no additional power supply is needed.

To reduce manufacturing costs, the adapter's upper and lower levels are ordered as a single PCB. After manufacturing, it is separated into 2 parts: the upper and lower boards.

The PCBs can be manufactured inexpensively at [JLCPCB](https://jlcpcb.com/help/article/how-do-i-place-an-order), with prices starting at $2 for 5 boards. Use **Remove Order Number → Specify a location** when placing the order.

Some components can be replaced with suitable equivalents, such as a fuse and LED with leads. Some SMD components, such as optocouplers, can be replaced with equivalents in SOT packages. Component selection follows the schematic for the chosen board revision.

Most components can be purchased inexpensively on AliExpress, with the rest available from local stores.

> [!IMPORTANT]
> On DIY boards **up to and including revision 1.3**, the OpenTherm IN and OUT labels are reversed. These revisions require the 2 GPIO assignments to be swapped in the OTGateway settings. For example, a documented IN of 4 and OUT of 5 becomes IN 5 and OUT 4 on those revisions.

### Files for production

- [Project on oshwlab](https://oshwlab.com/lazydev/otgateway)
- [Schematic](https://raw.githubusercontent.com/wiki/Laxilef/OTGateway/assets/Schematic.pdf)
- [BOM](https://raw.githubusercontent.com/wiki/Laxilef/OTGateway/assets/BOM.xlsx)
- [CPL](https://raw.githubusercontent.com/wiki/Laxilef/OTGateway/assets/CPL.csv)
- [Gerber](https://raw.githubusercontent.com/wiki/Laxilef/OTGateway/assets/gerber.zip)

### Connection

The Slave device's OpenTherm terminals connect to `OT` using shielded twisted pair. Either polarity works on this adapter.

The other connectors have the following uses.

| Connector | Purpose |
| --- | --- |
| `CC_IN` | Cascade control input |
| `CC_OUT` | Cascade control output |
| `TEMP1` | Default outdoor temperature sensors |
| `TEMP2` | Default indoor temperature sensors |
| `3.3V` and `GND` | Sensor power |

Several Dallas probes can share a bus and use the same connector.

> [!CAUTION]
> A **3.3 V** supply is recommended for the sensors. A **5 V** supply can damage the ESP32.

### LEDs on board

| LED | Signal | Meaning |
| --- | --- | --- |
| Power | Steady | The board has power |
| OT RX | Flashes | OTGateway received a reply from the Slave device |
| Status | Steady | No fault is active |
| Status | 2 flashes | Network connection lost |
| Status | 3 flashes | No OpenTherm response |
| Status | 4 flashes | The Slave device reports a fault |
| Status | 5 flashes | [Emergency mode](https://github.com/Laxilef/OTGateway/wiki/Heating-and-OpenTherm#protections-and-emergency-mode) is active. The temperature sensor required by the selected controller needs to be checked |
| Status | 10 fast flashes | End of the sequence |
