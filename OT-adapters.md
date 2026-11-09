# Adapters on sale

- [DIYLESS Master OpenTherm Shield](https://diyless.com/product/master-opentherm-shield), [DIYLESS OpenTherm Thermostat](https://diyless.com/product/opentherm-thermostat) (with esp32 d1 mini32 and BLE sensor)
- [elvinhome THRM ONE OpenTherm Master with Ethernet](https://elvinhome.io/shop/thrm-one-60)
- [Ihor Melnyk OpenTherm Adapter](http://ihormelnyk.com/opentherm_adapter)
- [OT Thing](https://www.seegel-systeme.de/produkt/ot-thing/)
- SmartKot (RU): [ozon](https://www.ozon.ru/product/komplekt-shield-adapter-opentherm-dlya-esp32-wemos-d1-mini-wi-fi-1770646239/)
- Smart Therm (RU): [official site](https://www.umkikit.ru/index.php?route=product/product&product_id=103), [ozon](https://www.ozon.ru/product/kontroller-kotla-otopleniya-smarttherm-bez-datchikov-temperatury-1838491362/)
- [Xyzroe OpenTherm-TTL adapter](https://xyzroe.cc/OpenTherm-TTL-adapter/)
- And others. It's just that the adapter must implement [the schema](http://ihormelnyk.com/Content/Pages/opentherm_adapter/opentherm_adapter_schematic_o.png)

# DIY
[<img src="/Laxilef/OTGateway/blob/master/assets/3D_PCB.png" width="27%" />](/Laxilef/OTGateway/blob/master/assets/3D_PCB.png) [<img src="/Laxilef/OTGateway/blob/master/assets/2D_PCB_top.png" width="27%" />](/Laxilef/OTGateway/blob/master/assets/2D_PCB_top.png) [<img src="/Laxilef/OTGateway/blob/master/assets/2D_PCB_bottom.png" width="27%" />](/Laxilef/OTGateway/blob/master/assets/2D_PCB_bottom.png)
[<img src="https://github.com/user-attachments/assets/5e702485-0eee-4cf1-a420-b26988561a75" width="60%" />](https://github.com/user-attachments/assets/493ae6db-6399-475a-861b-e4aa20dd7d90)


Box for installation on DIN rail - [**D2MG**](https://www.gainta.com/en/d2mg.html), 2 DIN modules.<br>
The 220V > 5V power supply is already on the board, so additional power supplies are not needed.<br>
To save money, 2 levels are ordered as one board. After manufacturing, the boards need to be divided into 2 parts - upper and lower. The boards are inexpensively (5pcs for $2) manufactured at JLCPCB (Remove Order Number = Specify a location).<br><br>
Some components can be replaced with similar ones (for example use a fuse and led with legs). Some SMD components (for example optocouplers) can be replaced with similar SOT components.<br>Most of the components can be purchased inexpensively on Aliexpress, the rest in your local stores.

> [!IMPORTANT]
> On boards version 1.3 and lower, the GPIO opentherm IN and OUT are mixed up. In the settings they need to be swapped.
> For example, if the documentation says that IN=4 and OUT=5, then you need to set IN=5 and OUT=4

## Files for production
- [Project on oshwlab](https://oshwlab.com/lazydev/otgateway)
- [Schematic](/Laxilef/OTGateway/blob/master/assets/Schematic.pdf)
- [BOM](/Laxilef/OTGateway/blob/master/assets/BOM.xlsx)
- [CPL](/Laxilef/OTGateway/blob/master/assets/CPL.csv)
- [Gerber](/Laxilef/OTGateway/blob/master/assets/gerber.zip)

## Connection
* Wire from the OpenTherm interface from the boiler сonnect to the ``OT`` connector, polarity does not matter. The wire must be shielded twisted pair.
* The ``CC_IN`` and ``CC_OUT`` connectors are responsible for the input and output of the cascade control.
* The outdoor temperature sensors must be connected to the ``TEMP1`` connector, the indoor temperature sensors must be connected to the ``TEMP2`` connector. But you can connect more than one sensor per connector.<br>The power supply for the sensors must be connected to the ``3.3V`` connector, GND to ``GND``.


> [!CAUTION]
> Do not connect the sensor power to **5V**, this may damage the ESP board.

## Leds on board
| LED | States |
| --- | --- |
| OT RX | Flashes when a response to the request is received from the boiler |
| Status | Controller status.<br>On, not blinking - no errors;<br>2 flashes - no connection to Wifi;<br>3 flashes - no connection to boiler;<br>4 flashes - boiler is fault;<br>5 flashes - emergency mode (no connection to Wifi or to the MQTT server);<br>10 fast flashes - end of the list of errors |
| Power | Always on when power is on |

