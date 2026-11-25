# MQTT

[English](https://github.com/Laxilef/OTGateway/wiki/MQTT) · **Русский**

Через MQTT можно читать состояние OTGateway и датчиков, менять настройки и передавать команды. OTGateway получает команды через брокер, проверяет их и использует при управлении OpenTherm Slave устройством.

Префикс задаётся в **Настройках MQTT** и обозначается в таблицах как `<prefix>`. По умолчанию это `otgateway_` и ID чипа ESP32 в шестнадцатеричном виде.

## Настройки подключения

MQTT включается в разделе **Настройки → Настройки MQTT**, там же задаются адрес, порт и данные доступа к брокеру. Интервал публикации — от 3 до 60 секунд, по умолчанию 5 секунд.

Настройка **Home Assistant Discovery** включает обнаружение сущностей в Home Assistant. Его префикс по умолчанию — `homeassistant`; он задаётся отдельно от префикса устройства. См. [настройку Home Assistant](https://github.com/Laxilef/OTGateway/wiki/Home-Assistant.RU#префикс-discovery).

Префикс Discovery принимает строку длиной 1–32 байта без `+`, `#` и нулевого символа. Вложенные префиксы с `/` допустимы.

## Структура топиков и права доступа

| Топик | Доступ | Назначение |
| --- | --- | --- |
| `<prefix>/status` | RO | Связь ESP с брокером, `online` или `offline` |
| `<prefix>/state/master/<path>` | RO | Состояние контуров по данным OTGateway, рассчитанные уставки и сводные показания датчиков |
| `<prefix>/state/slave/<path>` | RO | Состояние связи по OpenTherm, данные и ограничения Slave устройства, диагностика |
| `<prefix>/settings/<path>` | RO | Текущее значение изменяемой настройки |
| `<prefix>/settings/<path>/set` | WO | Запрос на изменение настройки |
| `<prefix>/sensors/<slug>/<field>` | RO | Состояние связи или показание отдельного датчика |
| `<prefix>/sensors/<slug>/value/set` | WO | Передача значения во включённый датчик MANUAL |
| `<prefix>/actions/<action>/set` | WO | Запрос перезапуска, сброса ошибки или диагностики |

**RO** — топик для чтения по подписке. **WO** — топик для отправки команд. Обозначение **RW** означает, что значение можно читать и менять. Чтение и запись используют разные топики, как показано в таблице.

Команда передаётся обычным текстом. Логические значения записываются как `true` или `false`, числа — без кавычек и единиц, например `21.5`. Число должно быть конечным и соответствовать выбранным единицам OTGateway. Максимальная длина топика команды с префиксом — 128 байт, сообщения — 64 байта.

## Топики состояния

Все топики состояния доступны на **чтение (RO)** и обновляются с заданным интервалом MQTT — от 3 до 60 секунд, по умолчанию 5. Доступность OTGateway показывает `<prefix>/status` со значениями `online` и `offline`.

> [!NOTE]
> OTGateway публикует данные с QoS 0. При потере соединения брокер публикует завещание (Last Will) со значением `offline` и QoS 1. Свежие данные появляются не ранее чем через 30 секунд после переподключения ESP. Сохранённые брокером значения предыдущего соединения могут прийти раньше.

### Отопление и ГВС по данным OTGateway

| Топик состояния (RO) | Значение | Назначение |
| --- | --- | --- |
| `<prefix>/state/master/heating/enabled` | Логическое | OTGateway разрешил работу контура отопления |
| `<prefix>/state/master/heating/blocking` | Логическое | Гистерезис временно заблокировал отопление |
| `<prefix>/state/master/heating/smart_control` | Логическое | `true` — цель отопления задаёт температуру в помещении (ПИД, ПЗА или встроенная погодозависимая автоматика Slave устройства). `false` — цель задаёт температуру теплоносителя. |
| `<prefix>/state/master/heating/overheat` | Логическое | Активна защита отопления от перегрева |
| `<prefix>/state/master/heating/freezing` | Логическое | Активна защита от замерзания |
| `<prefix>/state/master/heating/target_temp` | Температура | Запрошенная целевая температура отопления |
| `<prefix>/state/master/heating/setpoint_temp` | Температура | Уставка, которую рассчитал OTGateway |
| `<prefix>/state/master/heating/current_temp` | Температура | Средняя температура подачи отопления |
| `<prefix>/state/master/heating/return_temp` | Температура | Средняя температура обратки отопления |
| `<prefix>/state/master/heating/indoor_temp` | Температура | Сводное показание датчиков в помещении |
| `<prefix>/state/master/heating/outdoor_temp` | Температура | Сводное показание наружных датчиков |
| `<prefix>/state/master/heating/min_temp` | Температура | Действующий нижний предел цели отопления |
| `<prefix>/state/master/heating/max_temp` | Температура | Действующий верхний предел цели отопления |
| `<prefix>/state/master/dhw/enabled` | Логическое | OTGateway разрешил работу контура ГВС |
| `<prefix>/state/master/dhw/overheat` | Логическое | Активна защита ГВС от перегрева |
| `<prefix>/state/master/dhw/target_temp` | Температура | Запрошенная целевая температура ГВС |
| `<prefix>/state/master/dhw/current_temp` | Температура | Средняя температура ГВС |
| `<prefix>/state/master/dhw/return_temp` | Температура | Средняя температура обратки ГВС |
| `<prefix>/state/master/dhw/min_temp` | Температура | Настроенный нижний предел цели ГВС |
| `<prefix>/state/master/dhw/max_temp` | Температура | Настроенный верхний предел цели ГВС |

### Подключения и выходы устройства

| Топик состояния (RO) | Значение | Назначение |
| --- | --- | --- |
| `<prefix>/state/master/network/connected` | Логическое | ESP32 подключена к сети по Wi-Fi или Ethernet |
| `<prefix>/state/master/network/connection_type` | Текст | `wifi`, `ethernet`, `wifi-ap` или `none` — текущий выбранный сетевой интерфейс |
| `<prefix>/state/master/network/rssi` | дБм | Уровень сигнала Wi-Fi; учитывайте только при `connection_type = wifi` |
| `<prefix>/state/master/emergency/state` | Логическое | Активен аварийный режим |
| `<prefix>/state/master/ext_pump/state` | Логическое | Включён дополнительный насос |
| `<prefix>/state/master/cascade_control/input` | Логическое | Состояние входа каскадного управления |
| `<prefix>/state/master/cascade_control/output` | Логическое | Состояние выхода каскадного управления |
| `<prefix>/state/master/uptime` | Секунды | Время с момента запуска ESP32 |

<a name="состояние-slave"></a>

### Состояние Slave устройства

| Топик состояния (RO) | Значение | Назначение |
| --- | --- | --- |
| `<prefix>/state/slave/connected` | Логическое | OTGateway получает ответы Slave устройства по OpenTherm |
| `<prefix>/state/slave/flame` | Логическое | Slave устройство сообщает о наличии пламени |
| `<prefix>/state/slave/heating/active` | Логическое | Slave устройство сообщает об активном отоплении |
| `<prefix>/state/slave/heating/min_temp` | Температура | Нижний предел температуры отопления по данным Slave устройства |
| `<prefix>/state/slave/heating/max_temp` | Температура | Верхний предел температуры отопления по данным Slave устройства |
| `<prefix>/state/slave/dhw/active` | Логическое | Slave устройство сообщает об активном ГВС |
| `<prefix>/state/slave/dhw/min_temp` | Температура | Нижний предел температуры ГВС по данным Slave устройства |
| `<prefix>/state/slave/dhw/max_temp` | Температура | Верхний предел температуры ГВС по данным Slave устройства |
| `<prefix>/state/slave/cooling/active` | Логическое | Slave устройство сообщает об активном охлаждении |
| `<prefix>/state/slave/cooling/setpoint` | % | Управляющий сигнал охлаждения, возвращённый Slave устройством |
| `<prefix>/state/slave/modulation/min` | % | Минимальная модуляция по данным Slave устройства |
| `<prefix>/state/slave/modulation/max` | % | Верхний предел модуляции из ответа Slave устройства на запись настройки |
| `<prefix>/state/slave/power/min` | кВт | Минимальная мощность по максимальной мощности и минимальной модуляции Slave устройства |
| `<prefix>/state/slave/power/max` | кВт | Максимальная мощность по данным Slave устройства |

<a name="идентификация-и-диагностика-slave"></a>

### Идентификация и диагностика Slave устройства

| Топик состояния (RO) | Значение | Назначение |
| --- | --- | --- |
| `<prefix>/state/slave/member_id` | Целое число | Идентификатор, который сообщило Slave устройство (Slave member ID) |
| `<prefix>/state/slave/flags` | Целое число | Байт флагов конфигурации Slave устройства |
| `<prefix>/state/slave/type` | Целое число | Байт типа Slave устройства |
| `<prefix>/state/slave/app_version` | Целое число | Версия приложения Slave устройства |
| `<prefix>/state/slave/protocol_version` | Число | Версия протокола OpenTherm |
| `<prefix>/state/slave/fault/active` | Логическое | Флаг ошибки |
| `<prefix>/state/slave/fault/code` | Целое число | Код ошибки производителя |
| `<prefix>/state/slave/fault/available` | Логическое | Есть связь по OpenTherm и активна ошибка |
| `<prefix>/state/slave/diag/active` | Логическое | Флаг диагностики |
| `<prefix>/state/slave/diag/code` | Целое число | Диагностический код производителя |
| `<prefix>/state/slave/diag/available` | Логическое | Установлен флаг диагностики либо есть связь по OpenTherm и активна ошибка |

## Настройки

Настройки доступны для чтения и записи (RW). В таблицах приведены топики чтения. Для записи используется тот же топик с суффиксом `/set`. Например, целевая температура ГВС читается из `<prefix>/settings/dhw/target`, а новая отправляется в `<prefix>/settings/dhw/target/set`.

OTGateway публикует принятые настройки в топиках чтения после изменения и каждые 10 интервалов MQTT.

Если цель отопления, ГВС или аварийного режима выходит за допустимый диапазон, OTGateway подставляет для этого режима значение по умолчанию и ограничивает его текущими пределами.

Сеть, шину OpenTherm и датчики можно настроить в веб-интерфейсе. Программное изменение этих параметров описано в [REST API](https://github.com/Laxilef/OTGateway/wiki/REST.RU#настройки).

### Отопление

| Топик для чтения (RO) | Значение | Чем управляет |
| --- | --- | --- |
| `<prefix>/settings/heating/enabled` | Логическое | Разрешить отопление |
| `<prefix>/settings/heating/target` | Температура | Целевая температура в помещении или теплоносителя в зависимости от режима |
| `<prefix>/settings/heating/min_temp` | Температура | Нижний предел температуры теплоносителя отопления |
| `<prefix>/settings/heating/max_temp` | Температура | Верхний предел температуры теплоносителя отопления |
| `<prefix>/settings/heating/max_modulation` | 1–100% | Верхний предел относительной модуляции при отоплении |
| `<prefix>/settings/heating/turbo` | Логическое | Включить «Турбо» для ПИД или ПЗА |
| `<prefix>/settings/heating/turbo_factor` | 1.5–10 | Сила поправки по температуре в помещении в режиме «Турбо» |
| `<prefix>/settings/heating/hysteresis/enabled` | Логическое | Использовать гистерезис отопления для приостановки и возобновления отопления |
| `<prefix>/settings/heating/hysteresis/value` | 0–15 | Отклонение в обе стороны от целевой температуры в помещении, при котором переключается отопление |
| `<prefix>/settings/heating/indoor_temp_avg_type` | 0 / 1 / 2 | Объединять показания датчиков в помещении по среднему / минимуму / максимуму |
| `<prefix>/settings/heating/outdoor_temp_avg_type` | 0 / 1 / 2 | Объединять наружные показания по среднему / минимуму / максимуму |
| `<prefix>/settings/heating/overheat_protection/high_temp` | Температура | Порог срабатывания защиты отопления от перегрева. При записи `0` верхний порог становится равен `low_temp`. |
| `<prefix>/settings/heating/overheat_protection/low_temp` | Температура | Порог снятия защиты отопления от перегрева. Значение `0` отключает эту защиту. |
| `<prefix>/settings/heating/freeze_protection/low_temp` | Температура | Нижний порог включения защиты от замерзания |
| `<prefix>/settings/heating/freeze_protection/high_temp` | Температура | Верхний порог снятия защиты от замерзания |

### Аварийный режим

| Топик для чтения (RO) | Значение | Чем управляет |
| --- | --- | --- |
| `<prefix>/settings/emergency/target` | Температура | Целевая температура в аварийном режиме |

### Горячее водоснабжение

| Топик для чтения (RO) | Значение | Чем управляет |
| --- | --- | --- |
| `<prefix>/settings/dhw/enabled` | Логическое | Разрешить нагрев воды ГВС |
| `<prefix>/settings/dhw/target` | Температура | Целевая температура ГВС |
| `<prefix>/settings/dhw/min_temp` | Температура | Нижний предел цели ГВС |
| `<prefix>/settings/dhw/max_temp` | Температура | Верхний предел цели ГВС |
| `<prefix>/settings/dhw/max_modulation` | 1–100% | Верхний предел относительной модуляции для ГВС |
| `<prefix>/settings/dhw/overheat_protection/high_temp` | Температура | Порог срабатывания защиты ГВС от перегрева. При записи `0` верхний порог становится равен `low_temp`. |
| `<prefix>/settings/dhw/overheat_protection/low_temp` | Температура | Порог снятия защиты ГВС от перегрева. Значение `0` отключает эту защиту. |

### ПИД-регулятор

| Топик для чтения (RO) | Значение | Чем управляет |
| --- | --- | --- |
| `<prefix>/settings/pid/enabled` | Логическое | Включить ПИД-регулятор |
| `<prefix>/settings/pid/p_factor` | 0 < значение ≤ 1000 | Пропорциональный коэффициент |
| `<prefix>/settings/pid/i_factor` | 0–100 | Интегральный коэффициент |
| `<prefix>/settings/pid/d_factor` | 0–100000 | Дифференциальный коэффициент |
| `<prefix>/settings/pid/dt` | 30–1800 с | Интервал расчёта ПИД в целых секундах |
| `<prefix>/settings/pid/min_temp` | Число | Нижний предел выхода ПИД |
| `<prefix>/settings/pid/max_temp` | Число | Верхний предел выхода ПИД |
| `<prefix>/settings/pid/deadband/enabled` | Логическое | Использовать отдельные множители коэффициентов вблизи целевой температуры в помещении |
| `<prefix>/settings/pid/deadband/threshold_high` | 0–5 | Ширина зоны нечувствительности выше цели |
| `<prefix>/settings/pid/deadband/threshold_low` | 0–5 | Ширина зоны нечувствительности ниже цели |
| `<prefix>/settings/pid/deadband/p_multiplier` | 0–1 | Множитель P в зоне нечувствительности |
| `<prefix>/settings/pid/deadband/i_multiplier` | 0–1 | Множитель I в зоне нечувствительности |
| `<prefix>/settings/pid/deadband/d_multiplier` | 0–1 | Множитель D в зоне нечувствительности |

### Погодозависимая автоматика (Equitherm)

| Топик для чтения (RO) | Значение | Чем управляет |
| --- | --- | --- |
| `<prefix>/settings/equitherm/enabled` | Логическое | Включить погодозависимую автоматику |
| `<prefix>/settings/equitherm/slope` | 0.001–10 | Наклон отопительной кривой |
| `<prefix>/settings/equitherm/exponent` | 0.01 < значение ≤ 2 | Экспонента, определяющая форму кривой |
| `<prefix>/settings/equitherm/shift` | от −15 до +15 | Смещение отопительной кривой |
| `<prefix>/settings/equitherm/target_diff_factor` | 0–10 | Сила поправки по разнице между целевой температурой в помещении и показанием датчика |

## Единицы измерения

В метрической системе температуры передаются в °C, расход ГВС — в л/мин, давление — в барах. В имперской системе это °F, американские галлоны в минуту и psi. Мощность всегда задаётся в кВт, модуляция — в процентах. При записи передаётся только число.

Гистерезис, зона нечувствительности ПИД и смещение ПЗА сохраняют численные значения при смене системы. Если ПИД работает один, его пределы задают температуру подачи. При работе с ПЗА они ограничивают поправку к кривой.

## Команды

Топики команд работают на **запись (WO)**. Сообщение `true` с выключенным retain запрашивает выполнение команды. Значение `false` не запускает команду. Результат можно проверить в соответствующем топике состояния после следующего обновления.

| Топик команды (WO) | Действие | Где проверить результат |
| --- | --- | --- |
| `<prefix>/actions/restart/set` | Запланировать перезапуск ESP32 через 15 секунд | После перезапуска отсчёт в `<prefix>/state/master/uptime` начнётся заново |
| `<prefix>/actions/reset_fault/set` | Поставить в очередь сброс ошибки. OTGateway отправит команду, когда Slave устройство будет готово и сообщит об активной ошибке | `<prefix>/state/slave/fault/active` и `<prefix>/state/slave/fault/code` |
| `<prefix>/actions/reset_diagnostic/set` | Поставить в очередь сброс диагностики. OTGateway отправит команду, когда Slave устройство будет готово и выставит флаг диагностики | `<prefix>/state/slave/diag/active` и `<prefix>/state/slave/diag/code` |

## Топики датчиков

В топике датчика используется **slug** — идентификатор, полученный из имени. Например, `Heating return temp` превращается в `heating_return_temp`. Актуальный slug возвращает [REST API датчиков](https://github.com/Laxilef/OTGateway/wiki/REST.RU#датчики). После переименования датчика в подписках и адресе отправки показаний используется новый slug.

Показания публикуются для включённых датчиков с заданными именем, типом и назначением.

| Топик | Доступ | Для каких датчиков | Значение |
| --- | --- | --- | --- |
| `<prefix>/sensors/<slug>/connected` | RO | Все публикуемые датчики | `true` или `false`. У отключённого датчика может сохраниться последнее показание |
| `<prefix>/sensors/<slug>/value` | RO | OpenTherm, уставка отопления OTGateway, Dallas, NTC, MANUAL | Основное показание в единицах датчика |
| `<prefix>/sensors/<slug>/temperature` | RO | Bluetooth, DHT11, DHT22 | °C или °F |
| `<prefix>/sensors/<slug>/humidity` | RO | Bluetooth, DHT11, DHT22 | Относительная влажность, % |
| `<prefix>/sensors/<slug>/battery` | RO | Bluetooth | Уровень заряда, % |
| `<prefix>/sensors/<slug>/rssi` | RO | Bluetooth | Уровень радиосигнала, дБм |
| `<prefix>/sensors/<slug>/signal_quality` | RO | Bluetooth, Dallas, DHT11, DHT22 | Качество сигнала, 0–100% |
| `<prefix>/sensors/<slug>/value/set` | WO | Только включённые датчики MANUAL | Показание в единицах назначения. Ноль допустим. Устройство сохраняет переданное число без калибровки и фильтрации |

Показания публикуются при изменении, а при постоянном значении — примерно раз в 5 минут.

### Топики датчиков по умолчанию

Стандартная сборка поддерживает до 20 датчиков. В таблице указаны имена и топики датчиков с ID 0–10 в конфигурации по умолчанию. ID 11–19 изначально свободны. Каждый датчик в таблице публикует `connected` наряду с `value`. Датчик Dallas в помещении при включении дополнительно публикует `<prefix>/sensors/indoor_temp/signal_quality`.

| ID | Имя по умолчанию | Топик показания (RO) | Единицы | Включён по умолчанию |
| ---: | --- | --- | --- | --- |
| 0 | Outdoor temp | `<prefix>/sensors/outdoor_temp/value` | °C или °F | Нет |
| 1 | Indoor temp | `<prefix>/sensors/indoor_temp/value` | °C или °F | Нет |
| 2 | Heating temp | `<prefix>/sensors/heating_temp/value` | °C или °F | Да |
| 3 | Heating return temp | `<prefix>/sensors/heating_return_temp/value` | °C или °F | Да |
| 4 | Heating setpoint temp | `<prefix>/sensors/heating_setpoint_temp/value` | °C или °F | Да |
| 5 | DHW temp | `<prefix>/sensors/dhw_temp/value` | °C или °F | Да |
| 6 | DHW flow rate | `<prefix>/sensors/dhw_flow_rate/value` | л/мин или амер. гал/мин | Да |
| 7 | Exhaust temp | `<prefix>/sensors/exhaust_temp/value` | °C или °F | Да |
| 8 | Pressure | `<prefix>/sensors/pressure/value` | бар или psi | Да |
| 9 | Modulation level | `<prefix>/sensors/modulation_level/value` | % | Да |
| 10 | Power | `<prefix>/sensors/power/value` | кВт | Да |

Уставку отопления рассчитывает OTGateway. Датчик **Power** оценивает мощность по заданному диапазону мощности и модуляции, которую сообщает Slave устройство. Остальные изначально включённые датчики зависят от поддержки со стороны Slave устройства. Состояние пламени показывает `<prefix>/state/slave/flame`. Нулевая модуляция при горящем пламени допустима.

## Примеры

В примерах `broker.domain` обозначает адрес брокера, а `otgateway_abcdef` — префикс устройства.

### Как проверить запрос отопления по OpenTherm

В этом примере задана температура теплоносителя 50 °C. По опубликованным данным можно проверить принятую настройку, рассчитанную уставку и фактическую работу Slave устройства.

```mermaid
flowchart TD
    client["Ваш MQTT-клиент"]
    device["OTGateway на ESP32"]
    slave["OpenTherm Slave устройство"]
    client -->|"Задать 50 °C"| device
    device -->|"Запросить подачу 50 °C"| slave
    slave -->|"Отопление активно, подача 46,5 °C"| device
    device -->|"Цель 50 °C, измеренная подача 46,5 °C"| client
```

**1. Проверьте оба соединения.** Запустите подписку в первом терминале. При подключении к брокеру OTGateway публикует `online` в `status`. Прежде чем использовать данные Slave устройства, дождитесь также `true` в `state/slave/connected`.

```sh
mosquitto_sub -h broker.domain -v \
  -t 'otgateway_abcdef/status' -t 'otgateway_abcdef/state/slave/connected' \
  -t 'otgateway_abcdef/settings/heating/target' \
  -t 'otgateway_abcdef/state/master/heating/+' \
  -t 'otgateway_abcdef/state/slave/heating/active' \
  -t 'otgateway_abcdef/state/slave/flame' -t 'otgateway_abcdef/sensors/heating_temp/+'
```

**2. Задайте температуру.** В первом терминале найдите `smart_control`, `min_temp` и `max_temp` в ветке `state/master/heating`. При `smart_control = true` задайте желаемую температуру в помещении. В примере `smart_control = false`, поэтому команда задаёт температуру подачи. Если выбраны метрические единицы и нужные вам 50 °C входят в указанный диапазон, отправьте команду из второго терминала.

```sh
mosquitto_pub -h broker.domain -t 'otgateway_abcdef/settings/heating/target/set' -m '50'
```

**3. Сравните запрос и результат в первом терминале.** Каждый топик обновляется отдельно.

| Что проверить | Топик | Значение в примере |
| --- | --- | --- |
| Какую цель принял OTGateway? | `<prefix>/settings/heating/target` | `50` °C |
| Какую уставку рассчитал OTGateway? | `<prefix>/state/master/heating/setpoint_temp` | `50` °C |
| Сообщает ли Slave устройство, что отопление активно? | `<prefix>/state/slave/heating/active` | `true` |
| Горит ли пламя по данным Slave устройства? | `<prefix>/state/slave/flame` | `true` |
| Какова измеренная температура подачи? | `<prefix>/sensors/heating_temp/value` | `46.5` °C |

Если цель изменилась, а горелка не включилась, можно сравнить разрешение отопления от OTGateway в `state/master/heating/enabled` с ответом Slave устройства в `state/slave/heating/active`. Дополнительные пояснения есть в разделе [режима отопления и ограничений контура](https://github.com/Laxilef/OTGateway/wiki/Heating-and-OpenTherm.RU#контуры-и-ограничения). Показание температуры подачи актуально при доступной связи с датчиком: `connected` должно быть `true`.

### Работа с датчиком через MQTT

#### Чтение физического датчика

Подпишитесь на `<prefix>/sensors/heating_temp/+`, чтобы видеть измерение и состояние связи с датчиком температуры подачи отопления. Его `value` — одно показание, а `<prefix>/state/master/heating/current_temp` — среднее по подключённым датчикам с назначением температуры подачи отопления. По `<prefix>/sensors/+/connected` видно состояние связи со всеми именованными датчиками.

```sh
mosquitto_sub -h broker.domain -v -t 'otgateway_abcdef/sensors/heating_temp/+'
```

#### Передача измерения из другой системы

Новый датчик можно настроить в [веб-интерфейсе](https://github.com/Laxilef/OTGateway/wiki/Sensors.RU#передача-показаний-из-другой-системы). Например, выберите **Вручную через MQTT/API**, укажите имя `Indoor probe`, включите датчик и выберите назначение. **Температура** подходит для просмотра, а **Внутренняя температура** включает показание в расчёт температуры в помещении.

Для программного создания датчика есть [пример REST API](https://github.com/Laxilef/OTGateway/wiki/REST.RU#передача-измерения-из-другой-системы).

Откройте подписку в первом терминале, чтобы получить принятое показание и состояние связи датчика.

```sh
mosquitto_sub -h broker.domain -v \
  -t 'otgateway_abcdef/sensors/indoor_probe/value' \
  -t 'otgateway_abcdef/sensors/indoor_probe/connected'
```

Отправьте показание из второго терминала. В метрической системе эта команда передаёт 21,5 °C.

```sh
mosquitto_pub -h broker.domain -t 'otgateway_abcdef/sensors/indoor_probe/value/set' -m '21.5'
```

После обработки команда обновит `value` до `21.5`, а `connected` — до `true`. Если показание не обновилось, проверьте, что датчик включён, выбран тип MANUAL и его slug равен `indoor_probe`.

> [!IMPORTANT]
> Обновляйте показание чаще одного раза в 10 минут. OTGateway считает датчик MANUAL подключённым, даже если вы повторяете прежнее значение.

Переход автоматизаций с прежней прошивки с общим JSON-сообщением описан в [инструкции по переходу на новые MQTT-топики](https://github.com/Laxilef/OTGateway/wiki/Installation-and-upgrade.RU#переход-на-новую-версию-mqtt-и-home-assistant).
