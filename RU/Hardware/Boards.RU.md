# Платы

[English](https://github.com/Laxilef/OTGateway/wiki/Boards) · **Русский**

## ESP32

Имя окружения в таблице определяет, какие [образы прошивки и файловой системы](https://github.com/Laxilef/OTGateway/wiki/Installation.RU#первая-установка) скачивать или собирать для платы.

Карта GPIO показывает назначения по умолчанию со стороны ESP32. **Вход OpenTherm** принимает сигнал с адаптера, **Выход OpenTherm** передаёт сигнал на адаптер. Назначения должны соответствовать схеме подключения используемой ревизии [адаптера](https://github.com/Laxilef/OTGateway/wiki/Adapters.RU#подключение) или готового устройства.

| Плата | Карта GPIO по умолчанию | Окружение сборки | Bluetooth | Ethernet |
| --- | --- | --- | --- | --- |
| [Wemos S2 mini](https://www.wemos.cc/en/latest/s2/s2_mini.html) | <pre>Индикатор статуса:  11<br>Вход OpenTherm:     33<br>Выход OpenTherm:    35<br>Индикатор OT RX:    12<br>Наружный датчик:    9<br>Датчик в помещении: 7</pre> | `s2_mini` | Нет | W5500 |
| [Wemos S3 mini](https://www.wemos.cc/en/latest/s3/s3_mini.html) | <pre>Индикатор статуса:  11<br>Вход OpenTherm:     35<br>Выход OpenTherm:    36<br>Индикатор OT RX:    10<br>Наружный датчик:    13<br>Датчик в помещении: 12</pre> | `s3_mini` | Да | W5500 |
| [Wemos C3 mini](https://www.wemos.cc/en/latest/c3/c3_mini.html) | <pre>Индикатор статуса:  4<br>Вход OpenTherm:     8<br>Выход OpenTherm:    10<br>Индикатор OT RX:    5<br>Наружный датчик:    0<br>Датчик в помещении: 1</pre> | `c3_mini` | Да | Нет |
| ESP32-C6 DevKitC-1 | <pre>Индикатор статуса:  11<br>Вход OpenTherm:     15<br>Выход OpenTherm:    23<br>Индикатор OT RX:    10<br>Наружный датчик:    0<br>Датчик в помещении: 0</pre> | `esp32_c6` | Да | Нет |
| ESP32-C6 DevKitC-1, сборка Ethernet | Как у `esp32_c6` | `esp32_c6_ethernet` | Нет | W5500 |
| [THRM ONE (ESP32-C6), сборка BLE](https://elvinhome.io/shop/thrm-one-60) | <pre>Индикатор статуса:  1<br>Вход OpenTherm:     6<br>Выход OpenTherm:    7<br>Индикатор OT RX:    не назначен<br>Наружный датчик:    не назначен<br>Датчик в помещении: 4 (NTC 10 кОм)</pre> | `elvinhome_thrm_one_ble` | Да | Нет |
| THRM ONE (ESP32-C6), сборка Ethernet | Как у `elvinhome_thrm_one_ble` | `elvinhome_thrm_one_ethernet` | Нет | W5500 |
| Wemos D1 mini 32 | <pre>Индикатор статуса:  2<br>Вход OpenTherm:     21<br>Выход OpenTherm:    22<br>Индикатор OT RX:    19<br>Наружный датчик:    12<br>Датчик в помещении: 18</pre> | `d1_mini32` | Да | W5500, LAN8720 |
| NodeMCU-32S | <pre>Индикатор статуса:  2<br>Вход OpenTherm:     16<br>Выход OpenTherm:    4<br>Индикатор OT RX:    19<br>Наружный датчик:    15<br>Датчик в помещении: 26</pre> | `nodemcu_32`<br>`nodemcu_32_160mhz` (160 МГц) | Да | W5500, LAN8720 |
| WT32-ETH01 | <pre>Индикатор статуса:  15<br>Вход OpenTherm:     32<br>Выход OpenTherm:    33<br>Индикатор OT RX:    не назначен<br>Наружный датчик:    не назначен<br>Датчик в помещении: не назначен</pre> | `wt32_eth01` | Да | W5500, LAN8720 |
| [OT Thing (ESP32-C3)](https://www.seegel-systeme.de/2025/01/05/ot-thing-das-universelle-wifi-opentherm-interface/) | <pre>Индикатор статуса:  8<br>Вход OpenTherm:     3<br>Выход OpenTherm:    1<br>Индикатор OT RX:    2<br>Наружный датчик:    не назначен<br>Датчик в помещении: не назначен<br>Реле обхода:        20</pre> | `otthing` | Да | Нет |

Подключение модуля Ethernet к ESP32 и настройка проводной сети описаны в [разделе «Ethernet»](https://github.com/Laxilef/OTGateway/wiki/Settings.RU#ethernet).

Подключение и настройка датчиков описаны на странице [«Датчики»](https://github.com/Laxilef/OTGateway/wiki/Sensors.RU).
