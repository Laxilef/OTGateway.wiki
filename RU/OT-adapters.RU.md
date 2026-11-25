# Адаптеры OpenTherm

[English](https://github.com/Laxilef/OTGateway/wiki/OT-adapters) · **Русский**

## Готовые адаптеры

- [DIYLESS Master OpenTherm Shield](https://diyless.com/product/master-opentherm-shield), [DIYLESS OpenTherm Thermostat](https://diyless.com/product/opentherm-thermostat) с ESP32 D1 mini32 и BLE-датчиком
- [elvinhome THRM ONE OpenTherm Master with Ethernet](https://elvinhome.io/shop/thrm-one-60)
- [Ihor Melnyk OpenTherm Adapter](http://ihormelnyk.com/opentherm_adapter)
- [OT Thing](https://www.seegel-systeme.de/produkt/ot-thing/)
- [SmartKot на Ozon](https://www.ozon.ru/product/komplekt-shield-adapter-opentherm-dlya-esp32-wemos-d1-mini-wi-fi-1770646239/) (Россия)
- [Smart Therm](https://www.umkikit.ru/index.php?route=product/product&product_id=103) (Россия), также продаётся [на Ozon](https://www.ozon.ru/product/kontroller-kotla-otopleniya-smarttherm-bez-datchikov-temperatury-1838491362/)
- [Адаптер Xyzroe OpenTherm-TTL](https://xyzroe.cc/OpenTherm-TTL-adapter/)
- И другие адаптеры, соответствующие этой [схеме](https://raw.githubusercontent.com/wiki/Laxilef/OTGateway/assets/wiki/adapter_schematic_o.png).

## DIY

<p align="center">
  <a href="https://raw.githubusercontent.com/wiki/Laxilef/OTGateway/assets/wiki/3D_PCB.png"><img src="https://raw.githubusercontent.com/wiki/Laxilef/OTGateway/assets/wiki/3D_PCB.png" alt="Плата адаптера в сборе" width="27%" /></a>
  <a href="https://raw.githubusercontent.com/wiki/Laxilef/OTGateway/assets/wiki/2D_PCB_top.png"><img src="https://raw.githubusercontent.com/wiki/Laxilef/OTGateway/assets/wiki/2D_PCB_top.png" alt="Верхняя плата" width="27%" /></a>
  <a href="https://raw.githubusercontent.com/wiki/Laxilef/OTGateway/assets/wiki/2D_PCB_bottom.png"><img src="https://raw.githubusercontent.com/wiki/Laxilef/OTGateway/assets/wiki/2D_PCB_bottom.png" alt="Нижняя плата" width="27%" /></a>
</p>

<p align="center">
  <a href="https://raw.githubusercontent.com/wiki/Laxilef/OTGateway/assets/wiki/adapter_enclosure.jpg"><img src="https://raw.githubusercontent.com/wiki/Laxilef/OTGateway/assets/wiki/adapter_enclosure_preview.jpg" alt="Адаптер в корпусе" width="60%" /></a>
</p>

У DIY-адаптера есть собственный блок питания. Плата помещается в 2-модульный [корпус D2MG для DIN-рейки](https://www.gainta.com/en/d2mg.html).

При изготовлении верхняя и нижняя платы объединены в одну заготовку. Перед сборкой их разделяют. Компоненты подбираются по схеме выбранной ревизии.

> [!IMPORTANT]
> На платах проекта до ревизии 1.3 включительно перепутаны подписи OpenTherm IN и OUT. Для этих ревизий требуется поменять местами назначения GPIO в настройках OTGateway. Например, указанным IN 4 и OUT 5 соответствуют IN 5 и OUT 4 в настройках.

### Файлы для изготовления

- [Проект на OSHWLab](https://oshwlab.com/lazydev/otgateway)
- [Принципиальная схема](https://raw.githubusercontent.com/wiki/Laxilef/OTGateway/assets/Schematic.pdf)
- [Перечень компонентов (BOM)](https://raw.githubusercontent.com/wiki/Laxilef/OTGateway/assets/BOM.xlsx)
- [Координаты установки компонентов (CPL)](https://raw.githubusercontent.com/wiki/Laxilef/OTGateway/assets/CPL.csv)
- [Файлы Gerber](https://raw.githubusercontent.com/wiki/Laxilef/OTGateway/assets/gerber.zip)

### Подключение

Клеммы OpenTherm Slave устройства подключаются к разъёму `OT` экранированной витой парой. Для этого адаптера подходит любая полярность.

Остальные разъёмы используются следующим образом.

| Разъём | Назначение |
| --- | --- |
| `CC_IN` | Вход каскадного управления |
| `CC_OUT` | Выход каскадного управления |
| `TEMP1` | Наружные датчики температуры по умолчанию |
| `TEMP2` | Датчики температуры в помещении по умолчанию |
| `3.3V` и `GND` | Питание датчиков |

Несколько датчиков Dallas могут работать на общей шине и использовать один разъём.

> [!CAUTION]
> Питание датчиков от **5 В** может повредить ESP. Для питания датчиков рекомендуется использовать выход 3,3 В.

### Светодиоды на плате

| Индикатор | Сигнал | Что означает |
| --- | --- | --- |
| Power | Горит постоянно | На плату подано питание |
| OT RX | Мигает | OTGateway получил ответ Slave устройства |
| Status | Горит постоянно | Ошибок нет |
| Status | 2 вспышки | Потеряна связь с сетью |
| Status | 3 вспышки | Нет ответа по OpenTherm |
| Status | 4 вспышки | Slave устройство сообщило об ошибке |
| Status | 5 вспышек | Включён [аварийный режим](https://github.com/Laxilef/OTGateway/wiki/Heating-and-OpenTherm.RU#защиты-и-аварийный-режим). Требуется проверить датчик температуры, требуемый выбранным регулятором |
| Status | 10 быстрых вспышек | Конец последовательности |
