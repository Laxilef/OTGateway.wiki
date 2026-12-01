# Boilers

**English** · [Русский](https://github.com/Laxilef/OTGateway/wiki/Boilers.RU)

> [!IMPORTANT]
> If your boiler is not on this list, it does **not mean** the project will not work with it.<br>
> In most cases, the project is compatible with any boilers that support connecting devices via the OpenTherm protocol.

The tables collect user reports of boilers connected to OTGateway. The boiler is the OpenTherm Slave and the ESP32 is the Master.

> [!NOTE]
> OTGateway has not been tested with ventilation systems or heat pumps that support OpenTherm. Operation with these devices is not guaranteed.

For each model, they list the **Master member ID** to set on the ESP32, the tested [OpenTherm settings](https://github.com/Laxilef/OTGateway/wiki/Settings#opentherm) and any limitations. ✅ means a setting is enabled, ❌ means it is disabled.

The firmware version and control board matter when comparing your setup with a report. The manufacturer can confirm OpenTherm support for an unlisted model.

## Baxi

| Boiler | **Master member ID** | Required settings | Notes |
| --- | --- | --- | --- |
| Baxi ECO Nova | default | DHW flow rate correction factor = 0.1 | Not supported:<br>• Pressure sensor<br>• Exhaust temperature sensor |
| BAXI LUNA Duo-tec E 24 | default | ✅ **CH2 always enabled**<br><br>Only if `P67=02` in the boiler service menu:<br>✅ **Heating state as summer/winter mode** | - |
| Baxi AMPERA | 4 | ✅ **Ignore diag state** | Not supported:<br>• Pressure sensor<br>• Exhaust temperature sensor<br>• Heating return temperature sensor<br><br>DHW not tested<br>Diagnostic status is always on |
| [Baxi AMPERA Pro](https://t.me/otgateway/9333/10233) | 4 | ✅ **Ignore diag state** | - |
| [Baxi NUVOLA Duo-tec HT 16](https://github.com/Laxilef/OTGateway/issues/3#issuecomment-1751061488) | default | default | - |
| [Baxi LUNA-3](https://github.com/Laxilef/OTGateway/issues/3#issuecomment-1794187178) | default | default | - |
| [Baxi Duo-tec Compact 24](https://github.com/Laxilef/OTGateway/issues/3#issuecomment-1824420933) | default | default | - |
| [Baxi ECO Four 24 F](https://github.com/Laxilef/OTGateway/issues/8#issuecomment-1843187882)<br>[Telegram report](https://t.me/otgateway/9333/11021) | default | default | Not supported:<br>• Pressure sensor<br>• DHW flow rate sensor<br><br>Power and modulation sensors available only for DHW |
| [Baxi LUNA-3 COMFORT](https://github.com/Laxilef/OTGateway/issues/3#issuecomment-1918433808) | default | ✅ **Duplicate DHW to CH2** | - |
| [Baxi ECO Life 1.24 F](https://github.com/Laxilef/OTGateway/issues/3#issuecomment-1938172212)<br>[Telegram report](https://t.me/otgateway/9333/11022) | default | default | Not supported:<br>• Pressure sensor |
| [Baxi ECO-4s](https://github.com/Laxilef/OTGateway/issues/57#issuecomment-1992336251)<br>[report in issue #3](https://github.com/Laxilef/OTGateway/issues/3#issuecomment-2233700390) | default | default | Not supported:<br>• DHW flow rate sensor<br>• Set max modulation level |
| [Baxi Eco 5 Compact](https://github.com/Laxilef/OTGateway/issues/3#issuecomment-2074130130) | default | default | Not supported:<br>• Pressure sensor |
| Baxi Slim 1.620 IN | default | **Siemens** board: default settings.<br>**Bertelli** board:<br>✅ **Heating state as summer/winter mode**.<br><br>**Any board** with an indirect DHW cylinder:<br>❌ **DHW blocking**<br>✅ **DHW state as DHW blocking**<br>**DHW settings** → **Overheating protection** → **High temperature threshold** 80, **Low temperature threshold** 75.<br><br>**Any board** without an indirect DHW cylinder:<br>✅ **DHW blocking**<br>❌ **DHW state as DHW blocking** | Pressure and DHW flow are unavailable.<br><br>A user reports that the boiler hangs when its weekly anti-legionella cycle starts. Disabling that cycle was necessary for the reported installation. On some Bertelli boards from 2023–2024, it cannot be disabled. The report's author mentions the possibility of warranty replacement. |
| [Baxi Luna Duo-Tec 1.24](https://github.com/Laxilef/OTGateway/issues/3#issuecomment-2558542954) | default | ✅ **CH2 always enabled** | With `P67=0`, `P10=0` in the boiler service menu |

## Beretta

| Boiler | **Master member ID** | Required settings | Notes |
 --- | --- | --- | --- |
| Beretta MyNute X 20 R.S.I. | default | ❌ **Summer/winter mode** | Not supported:<br>• Fan speed sensor<br>• DHW flow rate sensor<br>• Exhaust CO2 sensor |
| Beretta MyNute X 30 R.S.I. | default | ❌ **Summer/winter mode** | Not supported:<br>• Fan speed sensor<br>• DHW flow rate sensor<br>• Exhaust CO2 sensor |
| Beretta MySmart 20 R.S.I. | default | default | Not supported:<br>• Pressure sensor<br>• Fan speed sensor<br>• DHW flow rate sensor<br>• Exhaust CO2 sensor |

## De Dietrich

| Boiler | **Master member ID** | Required settings | Notes |
| --- | --- | --- | --- |
| [De Dietrich PMC-M 24/28MI PLUS](https://github.com/Laxilef/OTGateway/issues/3#issuecomment-2117965798) | 11 | ✅ **Summer/winter mode**<br>❌ **CH2 always enabled** | Not supported:<br>• Pressure sensor<br>• DHW flow rate sensor<br>• Exhaust temperature sensor |
| [De Dietrich MS 24 FF](https://github.com/Laxilef/OTGateway/issues/3#issuecomment-2238776414) | default | default | Not supported:<br>• Fault code sensor<br><br>Diagnostic status is always on |

## Ferroli

| Boiler | **Master member ID** | Required settings | Notes |
| --- | --- | --- | --- |
| [Ferroli DOMIcompact C 24](https://github.com/Laxilef/OTGateway/issues/3#issuecomment-1765310058)<br><sub>Board: MF08FA</sub> | 211 | default | Not supported:<br>• Pressure sensor |
| [Ferroli Kalis 24C](https://github.com/Laxilef/OTGateway/issues/3#issuecomment-1852054417) | default | default | - |
| [Ferroli Atlas D Unit 30](https://github.com/Laxilef/OTGateway/issues/44) | default | default | - |
| [Ferroli Divatech D C24](https://github.com/Laxilef/OTGateway/issues/3#issuecomment-2013426592) | default | ✅ **Summer/winter mode** | Not supported:<br>• Modulation level sensor |
| Ferroli Bluehelix Hitech RRT [28C](https://github.com/Laxilef/OTGateway/issues/3#issuecomment-2395169957) / [24C](https://github.com/Laxilef/OTGateway/issues/114) | default | default | - |
| [Ferroli Fortuna F24](https://t.me/otgateway/9333/11878) | default | default | Not supported:<br>• Pressure sensor<br>• Heating return temperature sensor |
| [Ferroli Bluehelix 25K50](https://t.me/otgateway/9333/10519) | default | default | Not supported:<br>• Pressure sensor<br>• Exhaust temperature sensor |

## Ideal

| Boiler | **Master member ID** | Required settings | Notes |
| --- | --- | --- | --- |
| [Ideal Logic C30](https://github.com/Laxilef/OTGateway/issues/3#issuecomment-2325381377) | default | default | Not supported:<br>• Set max modulation level<br>• Exhaust temperature sensor<br>• Pressure sensor |
| [Ideal Vogue Max 32](https://community.home-assistant.io/t/opentherm-gateway-thermostat-with-full-integration-for-home-assistant/617228/86) | default | default | - |
| [Ideal Logic Heat2 H18](https://github.com/Laxilef/OTGateway/issues/87) | default | default | The device reports:<br>• Flame<br>• Fault and diagnostic states and codes<br>• Modulation<br>• Flow and return temperatures<br><br>The boiler's physical temperature control must be set no lower than the highest temperature you plan to request over OpenTherm. It acts as a hard limit on those requests. |

## Immergas

> [!NOTE]
> IMG-BUS from Immergas is an analogue of the OpenTherm protocol with minor changes.

| Boiler | **Master member ID** | Required settings | Notes |
| --- | --- | --- | --- |
| [Immergas Nike Mythos 24](https://t.me/otgateway/4912) | default | ✅ **Fix for Immergas boilers** | ? |
| [Immergas Victrix Zeus 25](https://github.com/Laxilef/OTGateway/issues/3#issuecomment-2453361792) | default | ✅ **Fix for Immergas boilers** | Not supported:<br>• DHW flow rate sensor |
| [Immergas Eolo Mythos 24 4 R](https://github.com/Laxilef/OTGateway/issues/3#issuecomment-2503912005) | default | ✅ **Fix for Immergas boilers**<br>✅ **CH2 always enabled** | - |

## Intergas

| Boiler | **Master member ID** | Required settings | Notes |
| --- | --- | --- | --- |
| [Intergas Kombi Kompakt](https://github.com/Laxilef/OTGateway/issues/3#issuecomment-1842225464) | default | default | - |
| [Intergas Xtreme 36](https://github.com/Laxilef/OTGateway/issues/3#issuecomment-2543886246) | 173 | default | - |

## Remeha

| Boiler | **Master member ID** | Required settings | Notes |
| --- | --- | --- | --- |
| [Remeha Calenta Ace 40C](https://github.com/Laxilef/OTGateway/issues/1#issuecomment-1726081554) | default | default | - |
| [Remeha Avanta Plus 28C](https://t.me/otgateway/9333/9753) | default | default | Not supported:<br>• Pressure sensor<br>• DHW flow rate sensor<br>• DHW temperature sensor<br>• Exhaust temperature sensor |

## Viessmann

| Boiler | **Master member ID** | Required settings | Notes |
| --- | --- | --- | --- |
| [Viessmann Vitodens 0-50w](https://github.com/Laxilef/OTGateway/issues/3#issuecomment-1819870142) | default | default | - |
| [Viessmann Vitodens 100-W B1HC042](https://github.com/Laxilef/OTGateway/issues/3#issuecomment-2477352621) | default | ✅ **Duplicate DHW to CH2** | - |
| [Viessmann Vitodens 100-W B1KC150](https://github.com/Laxilef/OTGateway/issues/3#issuecomment-2481340813) | default | ✅ **Summer/winter mode**<br>✅ **Duplicate heating to CH2** | - |

## Other

| Boiler | **Master member ID** | Required settings | Notes |
| --- | --- | --- | --- |
| [AEG GBA124](https://github.com/Laxilef/OTGateway/issues/3#issuecomment-1765857609) | default | default | Not supported:<br>• Pressure sensor |
| [Termet Ecocondens Silver 35kW](https://github.com/Laxilef/OTGateway/issues/3#issuecomment-1767026384) | default | default | Not supported:<br>• Pressure sensor |
| ITALTHERM TIME MAX 30F | default | ✅ **Summer/winter mode** | Not supported:<br>• Pressure sensor |
| [Radiant R2KA](https://github.com/Laxilef/OTGateway/issues/3#issuecomment-1829853623) | default | default | Not supported:<br>• Pressure sensor<br>• DHW flow rate sensor |
| [Baltur Tesis 24](https://github.com/Laxilef/OTGateway/issues/3#issuecomment-1848858819) | default | default | - |
| [Navien NCB700](https://github.com/Laxilef/OTGateway/issues/3#issuecomment-1919675152) | default | default | - |
| [Buderus Logamax U072](https://github.com/Laxilef/OTGateway/issues/3#issuecomment-1928855536)<br>[Telegram report](https://t.me/otgateway/9333/12341) | default | default | Not supported:<br>• Pressure sensor<br>• Exhaust temperature sensor |
| [Bosch GAZ 6000 W](https://github.com/Laxilef/OTGateway/issues/3#issuecomment-1971884155) | default | default | Not supported:<br>• Pressure sensor<br>• Heating return temperature sensor<br>• Exhaust temperature sensor |
| Mizudo [M24TH](https://github.com/Laxilef/OTGateway/issues/3#issuecomment-2016686283) / [M15TH](https://t.me/otgateway/9333/10919) | default | default | - |
| [Rinnai M060SN](https://community.home-assistant.io/t/opentherm-gateway-thermostat-with-full-integration-for-home-assistant/) | default | ❌ **Get min/max temp from boiler** | - |
| [Termet Gold Plus 2](https://github.com/Laxilef/OTGateway/issues/3#issuecomment-2171090818) | default | default | DHW switch off does not work |
| [Vaillant hrSOLIDE VHR NL 18-22C](https://t.me/otgateway/4690) | default | default | Not supported:<br>• Pressure sensor |
| [Nova Florida Delfis CTFS 24](https://github.com/Laxilef/OTGateway/issues/38#issuecomment-1927142454)<br>[report in issue #3](https://github.com/Laxilef/OTGateway/issues/3#issuecomment-2559053744) | default | default | Not supported:<br>• DHW flow rate sensor<br>• Heating return temperature sensor<br>• Pressure sensor |
| [ATAG E325EC](https://github.com/Laxilef/OTGateway/issues/3#issuecomment-2566564964) | 48 | ✅ **Summer/winter mode** | - |
| [Hoval Topgas Combi](https://github.com/Laxilef/OTGateway/issues/3#issuecomment-2578152119) | default | default | Not supported:<br>• Exhaust temperature sensor<br>• Heating return temperature sensor<br>• DHW flow rate sensor |
| [Warmhaus Enerwa Plus](https://github.com/Laxilef/OTGateway/issues/131) | default | ✅ **Heating state as summer/winter mode** | - |
| [EVAN EXPERT PLUS](https://github.com/Laxilef/OTGateway/issues/3#issuecomment-2726752852) | default | default | - |
| [RED by Termet](https://t.me/otgateway/9333/10725) | default | default | Not supported:<br>• Exhaust temperature sensor |
