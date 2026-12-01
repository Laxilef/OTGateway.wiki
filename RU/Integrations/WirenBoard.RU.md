# WirenBoard

[English](https://github.com/Laxilef/OTGateway/wiki/WirenBoard) · **Русский**

OTGateway подключается к [WirenBoard](https://wirenboard.com/) через MQTT. Готовый модуль для [wb-rules](https://github.com/wirenboard/wb-rules#модули) создаёт виртуальное устройство с управлением отоплением и ГВС, настройками регуляторов, состояниями и показаниями датчиков. Один сценарий может подключать несколько OTGateway.

## Подключение

1. Для интеграции OTGateway и WirenBoard нужен общий MQTT-брокер. В разделе **Настройки → Настройки MQTT** веб-интерфейса OTGateway можно включить MQTT и указать адрес, порт и данные доступа к брокеру. Если брокер работает на WirenBoard, используется сетевой адрес контроллера. После сохранения настроек значение поля **Префикс устройства** понадобится в сценарии подключения.
2. [ZIP-архив модуля](https://raw.githubusercontent.com/wiki/Laxilef/OTGateway/assets/wirenboard/otgateway.zip) содержит `otgateway.js` ([просмотр исходного JS](https://raw.githubusercontent.com/wiki/Laxilef/OTGateway/assets/wirenboard/otgateway.js)). После распаковки файл `otgateway.js` необходимо сохранить на WirenBoard в директорию `/etc/wb-rules-modules/`. Пример прямой загрузки файла через SSH:

   ```bash
   wget -O /etc/wb-rules-modules/otgateway.js https://raw.githubusercontent.com/wiki/Laxilef/OTGateway/assets/wirenboard/otgateway.js
   ```

3. Сценарий `otgateway.js` можно создать в разделе [**Правила**](https://wiki.wirenboard.com/wiki/Wb-rules#Как_создавать_и_редактировать_правила) веб-интерфейса WirenBoard. Его файл будет находиться в `/etc/wb-rules/otgateway.js`. Ниже приведён пример для одного устройства; вместо `otgateway_prefix` указывается значение поля **Префикс устройства** из раздела **Настройки MQTT** вашего OTGateway:

   ```javascript
   var otgw = require("otgateway");

   otgw.createDevice({
     id: "boiler",
     name: "Котёл",
     prefix: "otgateway_prefix",
     sensors: otgw.defaultSensors
   });
   ```

4. После сохранения сценария wb-rules загрузит его автоматически; виртуальное устройство появится в разделе **Устройства** WirenBoard. После подключения OTGateway к брокеру свежие данные начинают поступать через 30 секунд.

> [!IMPORTANT]
> Модуль рассчитан на метрические единицы OTGateway: °C, л/мин, бар и кВт. При использовании имперских единиц требуется адаптация единиц, диапазонов и шагов числовых элементов модуля.

<details>
<summary>Пример карточки устройства в веб-интерфейсе WirenBoard</summary>

<a href="https://raw.githubusercontent.com/wiki/Laxilef/OTGateway/assets/wiki/wirenboard.png"><img src="https://raw.githubusercontent.com/wiki/Laxilef/OTGateway/assets/wiki/wirenboard.png" alt="Карточка Baxi Slim в веб-интерфейсе WirenBoard" width="500" /></a>

</details>

## Что доступно

В таблицах указаны ID элементов для правил wb-rules. **RW** — настройку можно читать и менять, **RO** — доступно только чтение состояния или показания.

Набор показаний и поддержка команд зависят от Slave устройства. Например, ограничение максимальной модуляции поддерживают не все котлы. Режимы управления и защиты можно настроить в веб-интерфейсе OTGateway; подробности — в разделе [Отопление и OpenTherm](https://github.com/Laxilef/OTGateway/wiki/Heating.RU).

### Отопление и ГВС

| Элемент | Доступ | Описание |
| --- | --- | --- |
| `heating_enabled` | RW | Включение или отключение отопления в настройках OTGateway |
| `heating_target_temp` | RW | Целевая температура, °C. При прямом управлении — температура теплоносителя; при ПИД, ПЗА или встроенной ПЗА Slave устройства (native OTC) — температура в помещении |
| `heating_turbo` | RW | Режим «Турбо» для ускоренного прогрева при ПИД или ПЗА |
| `heating_hysteresis_enabled` | RW | Включение гистерезиса отопления по температуре в помещении |
| `heating_hysteresis_value` | RW | Отклонение от комнатной цели для приостановки и возобновления отопления, °C |
| `heating_max_modulation` | RW | Ограничение максимальной модуляции при отоплении, % |
| `dhw_enabled` | RW | Включение или отключение ГВС в настройках OTGateway |
| `dhw_target_temp` | RW | Целевая температура ГВС, °C |
| `dhw_max_modulation` | RW | Ограничение максимальной модуляции при работе ГВС, % |

Диапазоны целевых температур в WirenBoard обновляются по действующим ограничениям OTGateway.

### ПИД-регулятор

| Элемент | Доступ | Описание |
| --- | --- | --- |
| `pid_enabled` | RW | Включение ПИД-регулятора |
| `pid_p_factor` | RW | Коэффициент P: реакция на текущее отклонение температуры в помещении от цели |
| `pid_i_factor` | RW | Коэффициент I: накопление поправки для устранения устойчивого отклонения от цели |
| `pid_d_factor` | RW | Коэффициент D: реакция на скорость изменения разницы между целью и измеренной температурой |
| `pid_dt` | RW | Интервал пересчёта ПИД, секунды |
| `pid_min_temp` | RW | Нижний предел выхода ПИД, °C |
| `pid_max_temp` | RW | Верхний предел выхода ПИД, °C |
| `pid_deadband_enabled` | RW | Применение отдельных множителей P, I и D в зоне нечувствительности рядом с комнатной целью |
| `pid_deadband_p_multiplier` | RW | Множитель коэффициента P в зоне нечувствительности |
| `pid_deadband_i_multiplier` | RW | Множитель коэффициента I в зоне нечувствительности |
| `pid_deadband_d_multiplier` | RW | Множитель коэффициента D в зоне нечувствительности |
| `pid_deadband_threshold_high` | RW | Ширина зоны нечувствительности выше целевой температуры в помещении, °C |
| `pid_deadband_threshold_low` | RW | Ширина зоны нечувствительности ниже целевой температуры в помещении, °C |

Без ПЗА пределы выхода ПИД задают температуру теплоносителя, а при совместной работе с ПЗА — поправку к отопительной кривой. Значения задаются целыми градусами; отрицательный нижний предел применяется только с ПЗА.

### Погодозависимая автоматика

| Элемент | Доступ | Описание |
| --- | --- | --- |
| `equitherm_enabled` | RW | Включение ПЗА |
| `equitherm_slope` | RW | Наклон отопительной кривой: насколько растёт температура подачи при похолодании |
| `equitherm_exponent` | RW | Кривизна отопительной кривой |
| `equitherm_shift` | RW | Смещение рассчитанной температуры теплоносителя, °C |
| `equitherm_target_diff_factor` | RW | Коэффициент поправки по отклонению температуры в помещении от цели. Используется при выключенных ПИД и «Турбо» |

### Температуры

| Элемент | Доступ | Описание |
| --- | --- | --- |
| `heating_current_temp` | RO | Средняя температура подачи отопления, °C |
| `heating_return_temp` | RO | Средняя температура обратки отопления, °C |
| `dhw_current_temp` | RO | Средняя температура ГВС, °C |
| `dhw_return_temp` | RO | Средняя температура обратки ГВС, °C |
| `heating_setpoint_temp` | RO | Рассчитанная уставка отопления, °C. При native OTC — целевая температура в помещении |
| `heating_indoor_temp` | RO | Сводная температура датчиков с назначением **Внутренняя температура**, °C |
| `heating_outdoor_temp` | RO | Сводная температура датчиков с назначением **Внешняя температура**, °C |

Это значения, которые OTGateway использует при управлении. Отдельные показания добавляются через `sensors` как элементы `sensor_<имя>`; их настройка описана в [разделе о датчиках](#датчики).

### Состояние и диагностика

| Элемент | Доступ | Описание |
| --- | --- | --- |
| `heating_allowed` | RO | OTGateway разрешил работу контура отопления с учётом текущего режима, гистерезиса, защит и каскадного входа |
| `dhw_allowed` | RO | OTGateway разрешил работу контура ГВС |
| `heating_active` | RO | Slave устройство сообщает об активном отоплении |
| `dhw_active` | RO | Slave устройство сообщает об активном ГВС |
| `heating_blocking` | RO | Отопление временно заблокировано гистерезисом |
| `heating_smart_control` | RO | `true` — цель отопления задаёт температуру в помещении; `false` — температуру теплоносителя |
| `bus_state` | RO | Связь OTGateway со Slave устройством по OpenTherm |
| `flame` | RO | Slave устройство сообщает о наличии пламени |
| `fault_active` | RO | Slave устройство сообщает об ошибке |
| `fault_code` | RO | Код ошибки Slave устройства; используется вместе с `fault_active` |
| `diag_active` | RO | Slave устройство сообщает о диагностическом событии |
| `diag_code` | RO | Диагностический код Slave устройства; используется вместе с `diag_active` |
| `uptime` | RO | Время с момента запуска ESP32, секунды |

`heating_enabled`, `heating_allowed` и `heating_active` показывают настройку, разрешение OTGateway и активность Slave устройства соответственно. Например, отопление может быть включено в настройках, но временно заблокировано гистерезисом. Для ГВС используются `dhw_enabled`, `dhw_allowed` и `dhw_active`.

### Защиты, насос и каскад

| Элемент | Доступ | Описание |
| --- | --- | --- |
| `heating_overheat` | RO | Сработала защита отопления от перегрева |
| `heating_freezing` | RO | Сработала защита от замерзания |
| `dhw_overheat` | RO | Сработала защита ГВС от перегрева |
| `emergency_active` | RO | Активен аварийный режим с резервной уставкой из-за отсутствия необходимого источника температуры |
| `ext_pump_active` | RO | OTGateway подал команду на включение дополнительного циркуляционного насоса |
| `cascade_input` | RO | Активен вход каскадного управления |
| `cascade_output` | RO | Активен выход каскадного управления |

Эти индикаторы показывают текущее состояние. Пороги защит, параметры аварийного режима, насоса и каскадного управления можно настроить в веб-интерфейсе OTGateway.

## Параметры устройства

`otgw.createDevice(config)` создаёт одно виртуальное устройство и возвращает его объект wb-rules.

| Параметр | Назначение |
| --- | --- |
| `id` | Обязательный уникальный ID виртуального устройства WirenBoard. Используется в правилах и MQTT-топиках `/devices/<id>/...` |
| `name` | Обязательное отображаемое имя устройства |
| `prefix` | Обязательный MQTT-префикс OTGateway, совпадающий со значением поля **Префикс устройства** в разделе **Настройки MQTT** этого OTGateway |
| `sensors` | Необязательный объект описаний датчиков. `otgw.defaultSensors` добавляет штатный набор; без этого параметра отдельные датчики не добавляются |
| `disabledDefinitions` | Необязательный массив имён исключаемых элементов. По умолчанию элементы управления и состояния добавляются полностью |

`id` и `prefix` могут различаться. Например, устройство с `id: "boiler"` может получать данные от OTGateway с `prefix: "otgateway_a1b2c3"`.

### Исключение ненужных элементов

Для типовых конфигураций в `otgw.definitionPresets` есть готовые наборы исключений:

| Набор | Какие элементы исключает |
| --- | --- |
| `no_dhw` | Управление и состояния ГВС, датчики температуры и расхода ГВС |
| `no_pid` | Настройки ПИД, включая зону нечувствительности |
| `no_equitherm` | Настройки ПЗА |
| `no_hysteresis` | Настройки гистерезиса |
| `no_extpump` | Состояние дополнительного насоса |
| `no_cascade` | Состояния каскадного входа и выхода |
| `no_internal_state` | Сводные температуры и внутренние состояния управления OTGateway, время работы ESP32 |
| `direct_control` | Элементы из `no_internal_state`, `no_pid`, `no_equitherm`, `no_hysteresis`, а также «Турбо», аварийный режим и штатный датчик рассчитанной уставки |
| `native_otc` | Элементы из `no_internal_state`, `no_pid`, `no_equitherm`, а также «Турбо» и штатный датчик рассчитанной уставки. Гистерезис и аварийный режим остаются |

Несколько наборов можно объединить через `[].concat(...)`. Отдельные элементы исключаются по имени, например:

```javascript
disabledDefinitions: [].concat(
  otgw.definitionPresets.no_extpump,
  otgw.definitionPresets.no_cascade,
  ["sensor_exhaust_temp"]
)
```

> [!NOTE]
> Наборы исключений меняют только состав виртуального устройства WirenBoard. Например, `direct_control` не включает прямое управление в OTGateway, а `no_dhw` не отключает ГВС. Режим и параметры отопления можно настроить в веб-интерфейсе OTGateway.

### Несколько устройств

Для каждого OTGateway нужен отдельный вызов `createDevice()` со своим `id` и MQTT-префиксом. Например, 2 устройства с прямым управлением, без дополнительного насоса и каскада; у второго также отсутствует ГВС:

```javascript
var otgw = require("otgateway");

otgw.createDevice({
  id: "baxi_slim",
  name: "Baxi Slim",
  prefix: "baxi_slim",
  disabledDefinitions: [].concat(
    otgw.definitionPresets.direct_control,
    otgw.definitionPresets.no_extpump,
    otgw.definitionPresets.no_cascade
  ),
  sensors: otgw.defaultSensors
});

otgw.createDevice({
  id: "geffen",
  name: "Geffen",
  prefix: "geffen",
  disabledDefinitions: [].concat(
    otgw.definitionPresets.direct_control,
    otgw.definitionPresets.no_dhw,
    otgw.definitionPresets.no_extpump,
    otgw.definitionPresets.no_cascade
  ),
  sensors: otgw.defaultSensors
});
```

Префиксы `baxi_slim` и `geffen` в примере должны совпадать с настройками соответствующих OTGateway. Состав `disabledDefinitions` зависит от используемых функций.

> [!NOTE]
> Для **Geffen** в примере добавлен `otgw.definitionPresets.no_dhw`, потому что у этого котла контур ГВС отключён в сервисных настройках, а сам котёл физически не подключён к контуру ГВС.

## Датчики

### Штатные датчики

`otgw.defaultSensors` содержит все 11 [штатных датчиков OTGateway](https://github.com/Laxilef/OTGateway/wiki/Sensors.RU#датчики-по-умолчанию). Например, `indoor_temp` создаёт элемент `sensor_indoor_temp`, который получает показание и состояние связи из [MQTT-топиков датчика](https://github.com/Laxilef/OTGateway/wiki/MQTT.RU#топики-датчиков-по-умолчанию). Если датчик не используется, его элемент можно исключить через `disabledDefinitions`, например `"sensor_indoor_temp"`.

> [!CAUTION]
> **Indoor temp** и **Outdoor temp** по умолчанию отключены. Нужный датчик можно включить и настроить в разделе **Настройки сенсоров** OTGateway, затем проверить его показание на странице **Дашборд**.

### Свои имена и типы датчиков

В `topic` и `attributes.available` указываются [MQTT-топики датчика](https://github.com/Laxilef/OTGateway/wiki/MQTT.RU#топики-датчиков).

Ключ в `sensors` задаёт ID элемента WirenBoard `sensor_<ключ>` и не обязан совпадать со slug датчика OTGateway. Все топики в описании задаются относительно `prefix`.

Вместо `otgw.defaultSensors` можно передать свой объект. Например, для Bluetooth-датчика с именем **Living room**:

```javascript
var otgw = require("otgateway");

otgw.createDevice({
  id: "boiler",
  name: "Котёл",
  prefix: "otgateway_prefix",
  sensors: {
    indoor_temp: {
      cell: {
        title: "Температура в гостиной",
        type: "value",
        value: 0,
        units: "deg C"
      },
      topic: "sensors/living_room/temperature",
      attributes: {
        available: "sensors/living_room/connected"
      }
    },
    indoor_humidity: {
      cell: {
        title: "Влажность в гостиной",
        type: "value",
        value: 0,
        units: "%"
      },
      topic: "sensors/living_room/humidity",
      attributes: {
        available: "sensors/living_room/connected"
      }
    }
  }
});
```

Этот вариант добавляет 2 датчика вместо штатного набора. Их элементы в WirenBoard — `sensor_indoor_temp` и `sensor_indoor_humidity`.

### Расширение штатного набора

Штатный набор можно дополнить своими датчиками. В этом примере к копии `otgw.defaultSensors` добавлено показание влажности датчика **Living room**:

```javascript
var otgw = require("otgateway");
var sensors = {};

Object.keys(otgw.defaultSensors).forEach(function(sensorId) {
  sensors[sensorId] = otgw.defaultSensors[sensorId];
});

sensors.living_room_humidity = {
  cell: {
    title: "Влажность в гостиной",
    type: "value",
    value: 0,
    units: "%"
  },
  topic: "sensors/living_room/humidity",
  attributes: {
    available: "sensors/living_room/connected"
  }
};

otgw.createDevice({
  id: "boiler",
  name: "Котёл",
  prefix: "otgateway_prefix",
  sensors: sensors
});
```

В WirenBoard останутся все штатные датчики и появится дополнительный элемент `sensor_living_room_humidity`.

### Передача температуры из WirenBoard

Если датчик уже подключён к WirenBoard, его температуру можно передавать в OTGateway. Для этого в разделе **Настройки сенсоров** OTGateway можно включить **Indoor temp**, выбрать тип **Вручную через MQTT/API** и назначение **Внутренняя температура**. Изменения применяются после сохранения настроек.

В сценарии wb-rules отправка одного показания выглядит так:

```javascript
publish("otgateway_prefix/sensors/indoor_temp/value/set", "21.5", 0, false);
```

Вместо `21.5` правило передаёт актуальную температуру вашего датчика, а вместо `otgateway_prefix` используется префикс OTGateway. Отправку можно выполнять при изменении температуры и периодически, например раз в 1 минуту, пока источник доступен и его показание актуально. Для наружной температуры используются **Outdoor temp**, назначение **Внешняя температура** и топик `sensors/outdoor_temp/value/set`.

> [!IMPORTANT]
> Между отправками должно проходить меньше 10 минут, даже если температура не меняется. Иначе MANUAL-датчик OTGateway станет отключённым. Отправка выполняется без retain; недоступный источник не должен продолжать передавать последнее показание.

## Диагностика

- Если устройство не появилось, можно проверить сценарий в разделе **Правила** и сообщения wb-rules в **Настройки → Системный журнал** WirenBoard. Модуль должен находиться в `/etc/wb-rules-modules`, а сценарий — в `/etc/wb-rules`.
- При ошибке чтения значение в разделе **Устройства** веб-интерфейса WirenBoard выделяется красным. Это означает, что OTGateway недоступен по MQTT, значение ещё не получено, некорректно или датчик не подключён. При этом может отображаться последнее полученное значение. Состояние MQTT можно проверить в веб-интерфейсе OTGateway, а топики — в **Настройки → MQTT-каналы** WirenBoard.
- `bus_state` показывает связь по OpenTherm. Доступность по MQTT сама по себе не означает, что OTGateway связан со Slave устройством.
- Если показания датчика не обновляются, в веб-интерфейсе OTGateway можно проверить, включён ли он, и уточнить его имя и тип. Значения `topic` и `attributes.available` в сценарии должны соответствовать [MQTT-топикам этого датчика](https://github.com/Laxilef/OTGateway/wiki/MQTT.RU#топики-датчиков).
- После обновления модуля нужно заново сохранить сценарий, в котором он подключён.
