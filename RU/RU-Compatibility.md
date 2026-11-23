# Совместимость

[English](https://github.com/Laxilef/OTGateway/wiki/Compatibility) · **Русский**

## Котлы

> [!IMPORTANT]
> Если вашего котла нет в списке, это **не означает**, что он несовместим с OTGateway.<br>
> В большинстве случаев OTGateway работает с котлами, которые поддерживают подключение устройств по протоколу OpenTherm.

В таблицах собраны пользовательские отчёты о подключении котлов к OTGateway. В этой паре котёл работает как OpenTherm Slave, ESP32 — как Master.

Для каждой модели указаны **Master member ID** для настройки ESP32, проверенные [параметры OpenTherm](https://github.com/Laxilef/OTGateway/wiki/RU-Heating-and-OpenTherm#контуры-и-ограничения) и ограничения. ✅ означает включённую настройку, ❌ — отключённую.

Учитывайте версию прошивки и плату управления из отчёта. Для модели, которой нет в таблице, уточните поддержку OpenTherm у производителя.

### Baxi

| Котёл | Master member ID | Необходимые настройки | Примечания |
| --- | --- | --- | --- |
| Baxi ECO Nova | по умолчанию | Коэффициент коррекции расхода ГВС = 0,1 | Недоступные функции и показания<br>• Датчик давления<br>• Температура дымовых газов |
| BAXI LUNA Duo-tec E 24 | по умолчанию | ✅ Канал 2 всегда вкл.<br><br>Только при `P67=02` в сервисном меню котла<br>✅ Летний/зимний режим в качестве состояния отопления | - |
| Baxi AMPERA | 4 | ✅ Игнорировать состояние диагностики | Недоступные функции и показания<br>• Датчик давления<br>• Температура дымовых газов<br>• Температура обратки отопления<br><br>ГВС не проверяли<br>Индикатор диагностики постоянно активен |
| [Baxi AMPERA Pro](https://t.me/otgateway/9333/10233) | 4 | ✅ Игнорировать состояние диагностики | - |
| [Baxi NUVOLA Duo-tec HT 16](https://github.com/Laxilef/OTGateway/issues/3#issuecomment-1751061488) | по умолчанию | по умолчанию | - |
| [Baxi LUNA-3](https://github.com/Laxilef/OTGateway/issues/3#issuecomment-1794187178) | по умолчанию | по умолчанию | - |
| [Baxi Duo-tec Compact 24](https://github.com/Laxilef/OTGateway/issues/3#issuecomment-1824420933) | по умолчанию | по умолчанию | - |
| [Baxi ECO Four 24 F](https://github.com/Laxilef/OTGateway/issues/8#issuecomment-1843187882)<br>[отчёт в Telegram](https://t.me/otgateway/9333/11021) | по умолчанию | по умолчанию | Недоступные функции и показания<br>• Датчик давления<br>• Расход ГВС<br><br>Мощность и модуляция доступны только для ГВС |
| [Baxi LUNA-3 COMFORT](https://github.com/Laxilef/OTGateway/issues/3#issuecomment-1918433808) | по умолчанию | ✅ Дублировать параметры ГВС в канал 2 | - |
| [Baxi ECO Life 1.24 F](https://github.com/Laxilef/OTGateway/issues/3#issuecomment-1938172212)<br>[отчёт в Telegram](https://t.me/otgateway/9333/11022) | по умолчанию | по умолчанию | Недоступные функции и показания<br>• Датчик давления |
| [Baxi ECO-4s](https://github.com/Laxilef/OTGateway/issues/57#issuecomment-1992336251)<br>[отчёт в обсуждении №3](https://github.com/Laxilef/OTGateway/issues/3#issuecomment-2233700390) | по умолчанию | по умолчанию | Недоступные функции и показания<br>• Расход ГВС<br>• Установка максимальной модуляции |
| [Baxi Eco 5 Compact](https://github.com/Laxilef/OTGateway/issues/3#issuecomment-2074130130) | по умолчанию | по умолчанию | Недоступные функции и показания<br>• Датчик давления |
| Baxi Slim 1.620 IN | по умолчанию | Плата **Siemens** — настройки по умолчанию.<br>Плата **Bertelli**:<br>✅ Летний/зимний режим в качестве состояния отопления.<br><br>**Любая плата** с бойлером косвенного нагрева:<br>❌ DHW blocking<br>✅ DHW blocking в качестве состояния ГВС<br>Настройки ГВС → Защита от перегрева → верхний порог 80, нижний 75.<br><br>**Любая плата** без бойлера косвенного нагрева:<br>✅ DHW blocking<br>❌ DHW blocking в качестве состояния ГВС | Недоступны давление и расход ГВС.<br><br>По отчёту пользователя, котёл зависает при запуске еженедельного цикла защиты от легионеллы. Для описанной установки потребовалось отключить этот цикл. На некоторых платах Bertelli 2023–2024 годов отключение невозможно. Автор отчёта указывает на возможность гарантийной замены. |
| [Baxi Luna Duo-Tec 1.24](https://github.com/Laxilef/OTGateway/issues/3#issuecomment-2558542954) | по умолчанию | ✅ Канал 2 всегда вкл. | При `P67=0` и `P10=0` в сервисном меню котла |

### Beretta

| Котёл | Master member ID | Необходимые настройки | Примечания |
| --- | --- | --- | --- |
| Beretta MyNute X 20 R.S.I. | по умолчанию | ❌ Летний/зимний режим | Недоступные функции и показания<br>• Частота вращения вентилятора<br>• Расход ГВС<br>• Датчик CO₂ вытяжного воздуха |
| Beretta MyNute X 30 R.S.I. | по умолчанию | ❌ Летний/зимний режим | Недоступные функции и показания<br>• Частота вращения вентилятора<br>• Расход ГВС<br>• Датчик CO₂ вытяжного воздуха |
| Beretta MySmart 20 R.S.I. | по умолчанию | по умолчанию | Недоступные функции и показания<br>• Датчик давления<br>• Частота вращения вентилятора<br>• Расход ГВС<br>• Датчик CO₂ вытяжного воздуха |

### De Dietrich

| Котёл | Master member ID | Необходимые настройки | Примечания |
| --- | --- | --- | --- |
| [De Dietrich PMC-M 24/28MI PLUS](https://github.com/Laxilef/OTGateway/issues/3#issuecomment-2117965798) | 11 | ✅ Летний/зимний режим<br>❌ Канал 2 всегда вкл. | Недоступные функции и показания<br>• Датчик давления<br>• Расход ГВС<br>• Температура дымовых газов |
| [De Dietrich MS 24 FF](https://github.com/Laxilef/OTGateway/issues/3#issuecomment-2238776414) | по умолчанию | по умолчанию | Недоступные функции и показания<br>• Код ошибки<br><br>Индикатор диагностики постоянно активен |

### Ferroli

| Котёл | Master member ID | Необходимые настройки | Примечания |
| --- | --- | --- | --- |
| [Ferroli DOMIcompact C 24](https://github.com/Laxilef/OTGateway/issues/3#issuecomment-1765310058)<br><sub>Плата MF08FA</sub> | 211 | по умолчанию | Недоступные функции и показания<br>• Датчик давления |
| [Ferroli Kalis 24C](https://github.com/Laxilef/OTGateway/issues/3#issuecomment-1852054417) | по умолчанию | по умолчанию | - |
| [Ferroli Atlas D Unit 30](https://github.com/Laxilef/OTGateway/issues/44) | по умолчанию | по умолчанию | - |
| [Ferroli Divatech D C24](https://github.com/Laxilef/OTGateway/issues/3#issuecomment-2013426592) | по умолчанию | ✅ Летний/зимний режим | Недоступные функции и показания<br>• Уровень модуляции |
| Ferroli Bluehelix Hitech RRT [28C](https://github.com/Laxilef/OTGateway/issues/3#issuecomment-2395169957) / [24C](https://github.com/Laxilef/OTGateway/issues/114) | по умолчанию | по умолчанию | - |
| [Ferroli Fortuna F24](https://t.me/otgateway/9333/11878) | по умолчанию | по умолчанию | Недоступные функции и показания<br>• Датчик давления<br>• Температура обратки отопления |
| [Ferroli Bluehelix 25K50](https://t.me/otgateway/9333/10519) | по умолчанию | по умолчанию | Недоступные функции и показания<br>• Датчик давления<br>• Температура дымовых газов |

### Ideal

| Котёл | Master member ID | Необходимые настройки | Примечания |
| --- | --- | --- | --- |
| [Ideal Logic C30](https://github.com/Laxilef/OTGateway/issues/3#issuecomment-2325381377) | по умолчанию | по умолчанию | Недоступные функции и показания<br>• Установка максимальной модуляции<br>• Температура дымовых газов<br>• Датчик давления |
| [Ideal Vogue Max 32](https://community.home-assistant.io/t/opentherm-gateway-thermostat-with-full-integration-for-home-assistant/617228/86) | по умолчанию | по умолчанию | - |
| [Ideal Logic Heat2 H18](https://github.com/Laxilef/OTGateway/issues/87) | по умолчанию | по умолчанию | Прибор передаёт пламя, состояния ошибки и диагностики с кодами, модуляцию и температуры подачи и обратки. Регулятор температуры на панели котла задаёт жёсткий верхний предел для команд OpenTherm. Выставите на панели значение не ниже наибольшей температуры, которую планируете запрашивать. |

### Immergas

> [!NOTE]
> Шина IMG-BUS у Immergas основана на OpenTherm с небольшими изменениями протокола.

| Котёл | Master member ID | Необходимые настройки | Примечания |
| --- | --- | --- | --- |
| [Immergas Nike Mythos 24](https://t.me/otgateway/4912) | по умолчанию | ✅ Фикс для котлов Immergas | ? |
| [Immergas Victrix Zeus 25](https://github.com/Laxilef/OTGateway/issues/3#issuecomment-2453361792) | по умолчанию | ✅ Фикс для котлов Immergas | Недоступные функции и показания<br>• Расход ГВС |
| [Immergas Eolo Mythos 24 4 R](https://github.com/Laxilef/OTGateway/issues/3#issuecomment-2503912005) | по умолчанию | ✅ Фикс для котлов Immergas<br>✅ Канал 2 всегда вкл. | - |

### Intergas

| Котёл | Master member ID | Необходимые настройки | Примечания |
| --- | --- | --- | --- |
| [Intergas Kombi Kompakt](https://github.com/Laxilef/OTGateway/issues/3#issuecomment-1842225464) | по умолчанию | по умолчанию | - |
| [Intergas Xtreme 36](https://github.com/Laxilef/OTGateway/issues/3#issuecomment-2543886246) | 173 | по умолчанию | - |

### Remeha

| Котёл | Master member ID | Необходимые настройки | Примечания |
| --- | --- | --- | --- |
| [Remeha Calenta Ace 40C](https://github.com/Laxilef/OTGateway/issues/1#issuecomment-1726081554) | по умолчанию | по умолчанию | - |
| [Remeha Avanta Plus 28C](https://t.me/otgateway/9333/9753) | по умолчанию | по умолчанию | Недоступные функции и показания<br>• Датчик давления<br>• Расход ГВС<br>• Температура ГВС<br>• Температура дымовых газов |

### Viessmann

| Котёл | Master member ID | Необходимые настройки | Примечания |
| --- | --- | --- | --- |
| [Viessmann Vitodens 0-50w](https://github.com/Laxilef/OTGateway/issues/3#issuecomment-1819870142) | по умолчанию | по умолчанию | - |
| [Viessmann Vitodens 100-W B1HC042](https://github.com/Laxilef/OTGateway/issues/3#issuecomment-2477352621) | по умолчанию | ✅ Дублировать параметры ГВС в канал 2 | - |
| [Viessmann Vitodens 100-W B1KC150](https://github.com/Laxilef/OTGateway/issues/3#issuecomment-2481340813) | по умолчанию | ✅ Летний/зимний режим<br>✅ Дублировать параметры отопления в канал 2 | - |

### Другие производители

| Котёл | Master member ID | Необходимые настройки | Примечания |
| --- | --- | --- | --- |
| [AEG GBA124](https://github.com/Laxilef/OTGateway/issues/3#issuecomment-1765857609) | по умолчанию | по умолчанию | Недоступные функции и показания<br>• Датчик давления |
| [Termet Ecocondens Silver 35kW](https://github.com/Laxilef/OTGateway/issues/3#issuecomment-1767026384) | по умолчанию | по умолчанию | Недоступные функции и показания<br>• Датчик давления |
| ITALTHERM TIME MAX 30F | по умолчанию | ✅ Летний/зимний режим | Недоступные функции и показания<br>• Датчик давления |
| [Radiant R2KA](https://github.com/Laxilef/OTGateway/issues/3#issuecomment-1829853623) | по умолчанию | по умолчанию | Недоступные функции и показания<br>• Датчик давления<br>• Расход ГВС |
| [Baltur Tesis 24](https://github.com/Laxilef/OTGateway/issues/3#issuecomment-1848858819) | по умолчанию | по умолчанию | - |
| [Navien NCB700](https://github.com/Laxilef/OTGateway/issues/3#issuecomment-1919675152) | по умолчанию | по умолчанию | - |
| [Buderus Logamax U072](https://github.com/Laxilef/OTGateway/issues/3#issuecomment-1928855536)<br>[отчёт в Telegram](https://t.me/otgateway/9333/12341) | по умолчанию | по умолчанию | Недоступные функции и показания<br>• Датчик давления<br>• Температура дымовых газов |
| [Bosch GAZ 6000 W](https://github.com/Laxilef/OTGateway/issues/3#issuecomment-1971884155) | по умолчанию | по умолчанию | Недоступные функции и показания<br>• Датчик давления<br>• Температура обратки отопления<br>• Температура дымовых газов |
| Mizudo [M24TH](https://github.com/Laxilef/OTGateway/issues/3#issuecomment-2016686283) / [M15TH](https://t.me/otgateway/9333/10919) | по умолчанию | по умолчанию | - |
| [Rinnai M060SN](https://community.home-assistant.io/t/opentherm-gateway-thermostat-with-full-integration-for-home-assistant/) | по умолчанию | ❌ Получать мин. и макс. температуру от котла | - |
| [Termet Gold Plus 2](https://github.com/Laxilef/OTGateway/issues/3#issuecomment-2171090818) | по умолчанию | по умолчанию | Отключение ГВС не работает |
| [Vaillant hrSOLIDE VHR NL 18-22C](https://t.me/otgateway/4690) | по умолчанию | по умолчанию | Недоступные функции и показания<br>• Датчик давления |
| [Nova Florida Delfis CTFS 24](https://github.com/Laxilef/OTGateway/issues/38#issuecomment-1927142454)<br>[отчёт в обсуждении №3](https://github.com/Laxilef/OTGateway/issues/3#issuecomment-2559053744) | по умолчанию | по умолчанию | Недоступные функции и показания<br>• Расход ГВС<br>• Температура обратки отопления<br>• Датчик давления |
| [ATAG E325EC](https://github.com/Laxilef/OTGateway/issues/3#issuecomment-2566564964) | 48 | ✅ Летний/зимний режим | - |
| [Hoval Topgas Combi](https://github.com/Laxilef/OTGateway/issues/3#issuecomment-2578152119) | по умолчанию | по умолчанию | Недоступные функции и показания<br>• Температура дымовых газов<br>• Температура обратки отопления<br>• Расход ГВС |
| [Warmhaus Enerwa Plus](https://github.com/Laxilef/OTGateway/issues/131) | по умолчанию | ✅ Летний/зимний режим в качестве состояния отопления | - |
| [EVAN EXPERT PLUS](https://github.com/Laxilef/OTGateway/issues/3#issuecomment-2726752852) | по умолчанию | по умолчанию | - |
| [RED by Termet](https://t.me/otgateway/9333/10725) | по умолчанию | по умолчанию | Недоступные функции и показания<br>• Температура дымовых газов |

## Платы

### ESP32

Имя окружения в таблице определяет, какие [образы прошивки и файловой системы](https://github.com/Laxilef/OTGateway/wiki/RU-Installation-and-upgrade#первая-установка) скачивать или собирать для платы.

Карта GPIO показывает назначения по умолчанию со стороны ESP32. **Вход OpenTherm** принимает сигнал с адаптера, **Выход OpenTherm** передаёт сигнал на адаптер. Сверьте их со [схемой подключения своей ревизии адаптера](https://github.com/Laxilef/OTGateway/wiki/RU-OT-adapters#подключение).

| Плата | Карта GPIO по умолчанию | Окружение сборки | BLE |
| --- | --- | --- | --- |
| [Wemos S2 mini](https://www.wemos.cc/en/latest/s2/s2_mini.html) | <pre>Индикатор статуса:  11<br>Вход OpenTherm:     33<br>Выход OpenTherm:    35<br>Индикатор OT RX:    12<br>Наружный датчик:    9<br>Датчик в помещении: 7</pre> | `s2_mini` | Нет |
| [Wemos S3 mini](https://www.wemos.cc/en/latest/s3/s3_mini.html) | <pre>Индикатор статуса:  11<br>Вход OpenTherm:     35<br>Выход OpenTherm:    36<br>Индикатор OT RX:    10<br>Наружный датчик:    13<br>Датчик в помещении: 12</pre> | `s3_mini` | Да |
| [Wemos C3 mini](https://www.wemos.cc/en/latest/c3/c3_mini.html) | <pre>Индикатор статуса:  4<br>Вход OpenTherm:     8<br>Выход OpenTherm:    10<br>Индикатор OT RX:    5<br>Наружный датчик:    0<br>Датчик в помещении: 1</pre> | `c3_mini` | Да |
| ESP32-C6 DevKitC-1 | <pre>Индикатор статуса:  11<br>Вход OpenTherm:     15<br>Выход OpenTherm:    23<br>Индикатор OT RX:    10<br>Наружный датчик:    0<br>Датчик в помещении: 0</pre> | `esp32_c6` | Да |
| Wemos D1 mini 32 | <pre>Индикатор статуса:  2<br>Вход OpenTherm:     21<br>Выход OpenTherm:    22<br>Индикатор OT RX:    19<br>Наружный датчик:    12<br>Датчик в помещении: 18</pre> | `d1_mini32` | Да |
| NodeMCU-32S | <pre>Индикатор статуса:  2<br>Вход OpenTherm:     16<br>Выход OpenTherm:    4<br>Индикатор OT RX:    19<br>Наружный датчик:    15<br>Датчик в помещении: 26</pre> | `nodemcu_32`<br>`nodemcu_32_160mhz` (160 МГц) | Да |
| OT Thing (ESP32-C3) | <pre>Индикатор статуса:  8<br>Вход OpenTherm:     3<br>Выход OpenTherm:    1<br>Индикатор OT RX:    2<br>Наружный датчик:    не назначен<br>Датчик в помещении: не назначен<br>Реле обхода:        20</pre> | `otthing` | Да |

По умолчанию датчики температуры на улице и в помещении отключены. Источником наружной температуры выбрано Slave устройство по OpenTherm. При [подключении проводного уличного датчика](https://github.com/Laxilef/OTGateway/wiki/RU-Sensors#подключение-датчика-температуры) выберите его тип и фактически подключённый GPIO.

> [!NOTE]
> На ESP32-C6 у обоих датчиков по умолчанию указан GPIO 0. Несколько датчиков Dallas могут работать на общей шине, если в настройках каждого датчика задан его адрес.

## Датчики температуры

Отметка **Протестирован** означает проверку с OTGateway. Для остальных моделей Dallas приведены сведения о поддержке библиотекой.

Bluetooth-термометры Xiaomi из таблицы проверены с [прошивкой PVVX](https://github.com/pvvx/ATC_MiThermometer). Установите её перед подключением этих моделей к OTGateway.

| Датчик | Подключение | Тип | Показания | Протестирован |
| --- | --- | --- | --- | --- |
| DS18B20 | Проводное | Dallas | Температура | Да |
| DS18S20 | Проводное | Dallas | Температура | [Нет, модель не рекомендуется](https://github.com/milesburton/Arduino-Temperature-Control-Library#-supported-devices) |
| DS1822 | Проводное | Dallas | Температура | [Нет, ожидается совместимость](https://github.com/milesburton/Arduino-Temperature-Control-Library#-supported-devices) |
| DS1820 | Проводное | Dallas | Температура | [Нет, ожидается совместимость](https://github.com/milesburton/Arduino-Temperature-Control-Library#-supported-devices) |
| MAX31820 | Проводное | Dallas | Температура | [Нет, ожидается совместимость](https://github.com/milesburton/Arduino-Temperature-Control-Library#-supported-devices) |
| MAX31850 | Проводное | Dallas | Температура | [Нет, ожидается совместимость](https://github.com/milesburton/Arduino-Temperature-Control-Library#-supported-devices) |
| NTC 10 кОм | Проводное | Аналоговый | Температура | Да |
| DHT11 | Проводное | DHT11 | Температура и относительная влажность | Да |
| DHT22 | Проводное | DHT22 | Температура и относительная влажность | Да |
| [Xiaomi Mijia (LYWSD03MMC)](https://www.mi.com/nl/product/mi-temperature-and-humidity-monitor-2/specs/) | Беспроводное | BLE | Температура, относительная влажность и заряд батареи | Да |
| [Xiaomi Mijia (MJWSD05MMC)](https://www.mi.com/global/product/xiaomi-smart-temperature-and-humidity-monitor-3/specs/) | Беспроводное | BLE | Температура, относительная влажность и заряд батареи | Да |

Выберите модель в таблице и [настройте датчик](https://github.com/Laxilef/OTGateway/wiki/RU-Sensors#подключение-датчика-температуры) в OTGateway.
