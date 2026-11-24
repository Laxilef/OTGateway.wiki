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

In this [Master adapter circuit](http://ihormelnyk.com/Content/Pages/opentherm_adapter/opentherm_adapter_schematic_o.png), OT1 and OT2 connect to the Slave device, and IN and OUT connect to the ESP32 GPIOs.

[[https://raw.githubusercontent.com/wiki/Laxilef/OTGateway/assets/wiki/adapter_schematic_o.png|alt=Master adapter circuit showing OpenTherm terminals OT1 and OT2 and IN and OUT contacts for connecting the ESP32]]

## DIY

[<img src="https://raw.githubusercontent.com/wiki/Laxilef/OTGateway/assets/wiki/3D_PCB.png" alt="Assembled adapter PCB" width="27%" />](https://raw.githubusercontent.com/wiki/Laxilef/OTGateway/assets/wiki/3D_PCB.png) [<img src="https://raw.githubusercontent.com/wiki/Laxilef/OTGateway/assets/wiki/2D_PCB_top.png" alt="Top PCB layout" width="27%" />](https://raw.githubusercontent.com/wiki/Laxilef/OTGateway/assets/wiki/2D_PCB_top.png) [<img src="https://raw.githubusercontent.com/wiki/Laxilef/OTGateway/assets/wiki/2D_PCB_bottom.png" alt="Bottom PCB layout" width="27%" />](https://raw.githubusercontent.com/wiki/Laxilef/OTGateway/assets/wiki/2D_PCB_bottom.png)
[<img src="https://raw.githubusercontent.com/wiki/Laxilef/OTGateway/assets/wiki/adapter_enclosure_preview.jpg" alt="Assembled adapter in its enclosure" width="60%" />](https://raw.githubusercontent.com/wiki/Laxilef/OTGateway/assets/wiki/adapter_enclosure.jpg)

The DIY adapter has its own power supply and fits a two-module [D2MG DIN-rail enclosure](https://www.gainta.com/en/d2mg.html).

The upper and lower boards are manufactured as one panel. Separate them before assembly, and choose components from the schematic for your board revision.

> [!IMPORTANT]
> On DIY boards up to and including revision 1.3, the OpenTherm IN and OUT labels are reversed. Swap the two GPIO assignments in the OTGateway settings. For example, a documented IN of 4 and OUT of 5 becomes IN 5 and OUT 4 on those revisions.

### Files for production

- [Project on oshwlab](https://oshwlab.com/lazydev/otgateway)
- [Schematic](https://raw.githubusercontent.com/wiki/Laxilef/OTGateway/assets/Schematic.pdf)
- [BOM](https://raw.githubusercontent.com/wiki/Laxilef/OTGateway/assets/BOM.xlsx)
- [CPL](https://raw.githubusercontent.com/wiki/Laxilef/OTGateway/assets/CPL.csv)
- [Gerber](https://raw.githubusercontent.com/wiki/Laxilef/OTGateway/assets/gerber.zip)

### Connection

Connect the Slave device's OpenTherm terminals to `OT` using shielded twisted pair. Either polarity works on this adapter.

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
> Power the sensors from **3.3 V**. A **5 V** supply can damage the ESP32.

### LEDs on board

| LED | Signal | Meaning |
| --- | --- | --- |
| Power | Steady | The board has power |
| OT RX | Flashes | OTGateway received a reply from the Slave device |
| Status | Steady | No fault is active |
| Status | 2 flashes | Network connection lost |
| Status | 3 flashes | No OpenTherm response |
| Status | 4 flashes | The Slave device reports a fault |
| Status | 5 flashes | [Emergency mode](https://github.com/Laxilef/OTGateway/wiki/Heating-and-OpenTherm#protections-and-emergency-mode) is active. Check the temperature sensor required by the selected controller |
| Status | 10 fast flashes | End of the sequence |
