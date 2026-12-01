# Котлы

[English](https://github.com/Laxilef/OTGateway/wiki/Boilers) · **Русский**

> [!IMPORTANT]
> Если вашего котла нет в списке, это **не означает**, что он несовместим с OTGateway.<br>
> В большинстве случаев OTGateway работает с котлами, которые поддерживают подключение устройств по протоколу OpenTherm.

В таблицах собраны пользовательские отчёты о подключении котлов к OTGateway. В этой паре котёл работает как OpenTherm Slave, ESP32 — как Master.

> [!NOTE]
> OTGateway не тестировался с системами вентиляции и тепловыми насосами, поддерживающими OpenTherm. Работа с такими устройствами не гарантируется.

Для каждой модели указаны **Master member ID** для настройки ESP32, проверенные [параметры OpenTherm](https://github.com/Laxilef/OTGateway/wiki/Settings.RU#opentherm) и ограничения. ✅ означает включённую настройку, ❌ — отключённую.

При сравнении с отчётом важны версия прошивки и плата управления. Поддержку OpenTherm для модели, которой нет в таблице, можно уточнить у производителя.

## Baxi

| Котёл | **Master member ID** | Необходимые настройки | Примечания |
| --- | --- | --- | --- |
| Baxi ECO Nova | по умолчанию | Коэффициент коррекции расхода ГВС = 0,1 | Недоступные функции и показания<br>• Датчик давления<br>• Температура дымовых газов |
| BAXI LUNA Duo-tec E 24 | по умолчанию | ✅ **Канал 2 всегда вкл.**<br><br>Только при `P67=02` в сервисном меню котла<br>✅ **Летний/зимний режим в качестве состояния отопления** | - |
| Baxi AMPERA | 4 | ✅ **Игнорировать состояние диагностики** | Недоступные функции и показания<br>• Датчик давления<br>• Температура дымовых газов<br>• Температура обратки отопления<br><br>ГВС не проверяли<br>Индикатор диагностики постоянно активен |
| [Baxi AMPERA Pro](https://t.me/otgateway/9333/10233) | 4 | ✅ **Игнорировать состояние диагностики** | - |
| [Baxi NUVOLA Duo-tec HT 16](https://github.com/Laxilef/OTGateway/issues/3#issuecomment-1751061488) | по умолчанию | по умолчанию | - |
| [Baxi LUNA-3](https://github.com/Laxilef/OTGateway/issues/3#issuecomment-1794187178) | по умолчанию | по умолчанию | - |
| [Baxi Duo-tec Compact 24](https://github.com/Laxilef/OTGateway/issues/3#issuecomment-1824420933) | по умолчанию | по умолчанию | - |
| [Baxi ECO Four 24 F](https://github.com/Laxilef/OTGateway/issues/8#issuecomment-1843187882)<br>[отчёт в Telegram](https://t.me/otgateway/9333/11021) | по умолчанию | по умолчанию | Недоступные функции и показания<br>• Датчик давления<br>• Расход ГВС<br><br>Мощность и модуляция доступны только для ГВС |
| [Baxi LUNA-3 COMFORT](https://github.com/Laxilef/OTGateway/issues/3#issuecomment-1918433808) | по умолчанию | ✅ **Дублировать параметры ГВС в канал 2** | - |
| [Baxi ECO Life 1.24 F](https://github.com/Laxilef/OTGateway/issues/3#issuecomment-1938172212)<br>[отчёт в Telegram](https://t.me/otgateway/9333/11022) | по умолчанию | по умолчанию | Недоступные функции и показания<br>• Датчик давления |
| [Baxi ECO-4s](https://github.com/Laxilef/OTGateway/issues/57#issuecomment-1992336251)<br>[отчёт в обсуждении №3](https://github.com/Laxilef/OTGateway/issues/3#issuecomment-2233700390) | по умолчанию | по умолчанию | Недоступные функции и показания<br>• Расход ГВС<br>• Установка максимальной модуляции |
| [Baxi Eco 5 Compact](https://github.com/Laxilef/OTGateway/issues/3#issuecomment-2074130130) | по умолчанию | по умолчанию | Недоступные функции и показания<br>• Датчик давления |
| Baxi Slim 1.620 IN | по умолчанию | Плата **Siemens** — настройки по умолчанию.<br>Плата **Bertelli**:<br>✅ **Летний/зимний режим в качестве состояния отопления**.<br><br>**Любая плата** с бойлером косвенного нагрева:<br>❌ **DHW blocking**<br>✅ **DHW blocking в качестве состояния ГВС**<br>**Настройки ГВС** → **Защита от перегрева** → **Верхний порог температуры** 80, **Нижний порог температуры** 75.<br><br>**Любая плата** без бойлера косвенного нагрева:<br>✅ **DHW blocking**<br>❌ **DHW blocking в качестве состояния ГВС** | Недоступны давление и расход ГВС.<br><br>По отчёту пользователя, котёл зависает при запуске еженедельного цикла защиты от легионеллы. Для описанной установки потребовалось отключить этот цикл. На некоторых платах Bertelli 2023–2024 годов отключение невозможно. Автор отчёта указывает на возможность гарантийной замены. |
| [Baxi Luna Duo-Tec 1.24](https://github.com/Laxilef/OTGateway/issues/3#issuecomment-2558542954) | по умолчанию | ✅ **Канал 2 всегда вкл.** | При `P67=0` и `P10=0` в сервисном меню котла |

## Beretta

| Котёл | **Master member ID** | Необходимые настройки | Примечания |
| --- | --- | --- | --- |
| Beretta MyNute X 20 R.S.I. | по умолчанию | ❌ **Летний/зимний режим** | Недоступные функции и показания<br>• Частота вращения вентилятора<br>• Расход ГВС<br>• Датчик CO₂ вытяжного воздуха |
| Beretta MyNute X 30 R.S.I. | по умолчанию | ❌ **Летний/зимний режим** | Недоступные функции и показания<br>• Частота вращения вентилятора<br>• Расход ГВС<br>• Датчик CO₂ вытяжного воздуха |
| Beretta MySmart 20 R.S.I. | по умолчанию | по умолчанию | Недоступные функции и показания<br>• Датчик давления<br>• Частота вращения вентилятора<br>• Расход ГВС<br>• Датчик CO₂ вытяжного воздуха |

## De Dietrich

| Котёл | **Master member ID** | Необходимые настройки | Примечания |
| --- | --- | --- | --- |
| [De Dietrich PMC-M 24/28MI PLUS](https://github.com/Laxilef/OTGateway/issues/3#issuecomment-2117965798) | 11 | ✅ **Летний/зимний режим**<br>❌ **Канал 2 всегда вкл.** | Недоступные функции и показания<br>• Датчик давления<br>• Расход ГВС<br>• Температура дымовых газов |
| [De Dietrich MS 24 FF](https://github.com/Laxilef/OTGateway/issues/3#issuecomment-2238776414) | по умолчанию | по умолчанию | Недоступные функции и показания<br>• Код ошибки<br><br>Индикатор диагностики постоянно активен |

## Ferroli

| Котёл | **Master member ID** | Необходимые настройки | Примечания |
| --- | --- | --- | --- |
| [Ferroli DOMIcompact C 24](https://github.com/Laxilef/OTGateway/issues/3#issuecomment-1765310058)<br><sub>Плата MF08FA</sub> | 211 | по умолчанию | Недоступные функции и показания<br>• Датчик давления |
| [Ferroli Kalis 24C](https://github.com/Laxilef/OTGateway/issues/3#issuecomment-1852054417) | по умолчанию | по умолчанию | - |
| [Ferroli Atlas D Unit 30](https://github.com/Laxilef/OTGateway/issues/44) | по умолчанию | по умолчанию | - |
| [Ferroli Divatech D C24](https://github.com/Laxilef/OTGateway/issues/3#issuecomment-2013426592) | по умолчанию | ✅ **Летний/зимний режим** | Недоступные функции и показания<br>• Уровень модуляции |
| Ferroli Bluehelix Hitech RRT [28C](https://github.com/Laxilef/OTGateway/issues/3#issuecomment-2395169957) / [24C](https://github.com/Laxilef/OTGateway/issues/114) | по умолчанию | по умолчанию | - |
| [Ferroli Fortuna F24](https://t.me/otgateway/9333/11878) | по умолчанию | по умолчанию | Недоступные функции и показания<br>• Датчик давления<br>• Температура обратки отопления |
| [Ferroli Bluehelix 25K50](https://t.me/otgateway/9333/10519) | по умолчанию | по умолчанию | Недоступные функции и показания<br>• Датчик давления<br>• Температура дымовых газов |

## Ideal

| Котёл | **Master member ID** | Необходимые настройки | Примечания |
| --- | --- | --- | --- |
| [Ideal Logic C30](https://github.com/Laxilef/OTGateway/issues/3#issuecomment-2325381377) | по умолчанию | по умолчанию | Недоступные функции и показания<br>• Установка максимальной модуляции<br>• Температура дымовых газов<br>• Датчик давления |
| [Ideal Vogue Max 32](https://community.home-assistant.io/t/opentherm-gateway-thermostat-with-full-integration-for-home-assistant/617228/86) | по умолчанию | по умолчанию | - |
| [Ideal Logic Heat2 H18](https://github.com/Laxilef/OTGateway/issues/87) | по умолчанию | по умолчанию | Прибор передаёт пламя, состояния ошибки и диагностики с кодами, модуляцию и температуры подачи и обратки. Регулятор температуры на панели котла задаёт жёсткий верхний предел для команд OpenTherm. Значение на панели должно быть не ниже наибольшей температуры, которую планируется запрашивать. |

## Immergas

> [!NOTE]
> Шина IMG-BUS у Immergas основана на OpenTherm с небольшими изменениями протокола.

| Котёл | **Master member ID** | Необходимые настройки | Примечания |
| --- | --- | --- | --- |
| [Immergas Nike Mythos 24](https://t.me/otgateway/4912) | по умолчанию | ✅ **Фикс для котлов Immergas** | ? |
| [Immergas Victrix Zeus 25](https://github.com/Laxilef/OTGateway/issues/3#issuecomment-2453361792) | по умолчанию | ✅ **Фикс для котлов Immergas** | Недоступные функции и показания<br>• Расход ГВС |
| [Immergas Eolo Mythos 24 4 R](https://github.com/Laxilef/OTGateway/issues/3#issuecomment-2503912005) | по умолчанию | ✅ **Фикс для котлов Immergas**<br>✅ **Канал 2 всегда вкл.** | - |

## Intergas

| Котёл | **Master member ID** | Необходимые настройки | Примечания |
| --- | --- | --- | --- |
| [Intergas Kombi Kompakt](https://github.com/Laxilef/OTGateway/issues/3#issuecomment-1842225464) | по умолчанию | по умолчанию | - |
| [Intergas Xtreme 36](https://github.com/Laxilef/OTGateway/issues/3#issuecomment-2543886246) | 173 | по умолчанию | - |

## Remeha

| Котёл | **Master member ID** | Необходимые настройки | Примечания |
| --- | --- | --- | --- |
| [Remeha Calenta Ace 40C](https://github.com/Laxilef/OTGateway/issues/1#issuecomment-1726081554) | по умолчанию | по умолчанию | - |
| [Remeha Avanta Plus 28C](https://t.me/otgateway/9333/9753) | по умолчанию | по умолчанию | Недоступные функции и показания<br>• Датчик давления<br>• Расход ГВС<br>• Температура ГВС<br>• Температура дымовых газов |

## Viessmann

| Котёл | **Master member ID** | Необходимые настройки | Примечания |
| --- | --- | --- | --- |
| [Viessmann Vitodens 0-50w](https://github.com/Laxilef/OTGateway/issues/3#issuecomment-1819870142) | по умолчанию | по умолчанию | - |
| [Viessmann Vitodens 100-W B1HC042](https://github.com/Laxilef/OTGateway/issues/3#issuecomment-2477352621) | по умолчанию | ✅ **Дублировать параметры ГВС в канал 2** | - |
| [Viessmann Vitodens 100-W B1KC150](https://github.com/Laxilef/OTGateway/issues/3#issuecomment-2481340813) | по умолчанию | ✅ **Летний/зимний режим**<br>✅ **Дублировать параметры отопления в канал 2** | - |

## Другие производители

| Котёл | **Master member ID** | Необходимые настройки | Примечания |
| --- | --- | --- | --- |
| [AEG GBA124](https://github.com/Laxilef/OTGateway/issues/3#issuecomment-1765857609) | по умолчанию | по умолчанию | Недоступные функции и показания<br>• Датчик давления |
| [Termet Ecocondens Silver 35kW](https://github.com/Laxilef/OTGateway/issues/3#issuecomment-1767026384) | по умолчанию | по умолчанию | Недоступные функции и показания<br>• Датчик давления |
| ITALTHERM TIME MAX 30F | по умолчанию | ✅ **Летний/зимний режим** | Недоступные функции и показания<br>• Датчик давления |
| [Radiant R2KA](https://github.com/Laxilef/OTGateway/issues/3#issuecomment-1829853623) | по умолчанию | по умолчанию | Недоступные функции и показания<br>• Датчик давления<br>• Расход ГВС |
| [Baltur Tesis 24](https://github.com/Laxilef/OTGateway/issues/3#issuecomment-1848858819) | по умолчанию | по умолчанию | - |
| [Navien NCB700](https://github.com/Laxilef/OTGateway/issues/3#issuecomment-1919675152) | по умолчанию | по умолчанию | - |
| [Buderus Logamax U072](https://github.com/Laxilef/OTGateway/issues/3#issuecomment-1928855536)<br>[отчёт в Telegram](https://t.me/otgateway/9333/12341) | по умолчанию | по умолчанию | Недоступные функции и показания<br>• Датчик давления<br>• Температура дымовых газов |
| [Bosch GAZ 6000 W](https://github.com/Laxilef/OTGateway/issues/3#issuecomment-1971884155) | по умолчанию | по умолчанию | Недоступные функции и показания<br>• Датчик давления<br>• Температура обратки отопления<br>• Температура дымовых газов |
| Mizudo [M24TH](https://github.com/Laxilef/OTGateway/issues/3#issuecomment-2016686283) / [M15TH](https://t.me/otgateway/9333/10919) | по умолчанию | по умолчанию | - |
| [Rinnai M060SN](https://community.home-assistant.io/t/opentherm-gateway-thermostat-with-full-integration-for-home-assistant/) | по умолчанию | ❌ **Получать мин. и макс. температуру от котла** | - |
| [Termet Gold Plus 2](https://github.com/Laxilef/OTGateway/issues/3#issuecomment-2171090818) | по умолчанию | по умолчанию | Отключение ГВС не работает |
| [Vaillant hrSOLIDE VHR NL 18-22C](https://t.me/otgateway/4690) | по умолчанию | по умолчанию | Недоступные функции и показания<br>• Датчик давления |
| [Nova Florida Delfis CTFS 24](https://github.com/Laxilef/OTGateway/issues/38#issuecomment-1927142454)<br>[отчёт в обсуждении №3](https://github.com/Laxilef/OTGateway/issues/3#issuecomment-2559053744) | по умолчанию | по умолчанию | Недоступные функции и показания<br>• Расход ГВС<br>• Температура обратки отопления<br>• Датчик давления |
| [ATAG E325EC](https://github.com/Laxilef/OTGateway/issues/3#issuecomment-2566564964) | 48 | ✅ **Летний/зимний режим** | - |
| [Hoval Topgas Combi](https://github.com/Laxilef/OTGateway/issues/3#issuecomment-2578152119) | по умолчанию | по умолчанию | Недоступные функции и показания<br>• Температура дымовых газов<br>• Температура обратки отопления<br>• Расход ГВС |
| [Warmhaus Enerwa Plus](https://github.com/Laxilef/OTGateway/issues/131) | по умолчанию | ✅ **Летний/зимний режим в качестве состояния отопления** | - |
| [EVAN EXPERT PLUS](https://github.com/Laxilef/OTGateway/issues/3#issuecomment-2726752852) | по умолчанию | по умолчанию | - |
| [RED by Termet](https://t.me/otgateway/9333/10725) | по умолчанию | по умолчанию | Недоступные функции и показания<br>• Температура дымовых газов |
