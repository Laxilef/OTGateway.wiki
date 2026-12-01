# OTGateway

[English](https://github.com/Laxilef/OTGateway/wiki) · **Русский**

OTGateway — прошивка для ESP32, с которой можно управлять OpenTherm-устройством из браузера, Home Assistant или собственного приложения. ESP32 подключается к нему через адаптер OpenTherm и к домашней сети по [Wi-Fi или Ethernet](https://github.com/Laxilef/OTGateway/wiki/Settings.RU#сеть).

Протокол OpenTherm связывает два устройства. **Master** (ведущее устройство) задаёт режимы, передаёт целевые температуры и запрашивает данные. **Slave** (ведомое устройство) принимает команды и отвечает на запросы. В этой паре OTGateway на ESP32 выполняет роль Master. В роли Slave может работать любое устройство с поддержкой OpenTherm. Набор доступных функций зависит от его возможностей.

## Быстрый старт

Для новой платы рекомендуется использовать [последний релиз](https://github.com/Laxilef/OTGateway/releases).

1. Выберите [поддерживаемую плату ESP32](https://github.com/Laxilef/OTGateway/wiki/Boards.RU) и [адаптер OpenTherm](https://github.com/Laxilef/OTGateway/wiki/Adapters.RU). Соедините GPIO платы с адаптером, а его клеммы OpenTherm — со Slave устройством.
2. [Загрузите на свою ESP32 прошивку и соответствующий ей образ файловой системы](https://github.com/Laxilef/OTGateway/wiki/Installation.RU#первая-установка).
3. В [основных настройках](https://github.com/Laxilef/OTGateway/wiki/Settings.RU#первое-подключение) описаны подключение к сети и доступ к веб-интерфейсу.
4. После [проверки связи по OpenTherm](https://github.com/Laxilef/OTGateway/wiki/Settings.RU#opentherm) можно перейти к [настройке датчиков](https://github.com/Laxilef/OTGateway/wiki/Sensors.RU#подключение-датчика-температуры) и [отопления и ГВС](https://github.com/Laxilef/OTGateway/wiki/Heating.RU).

## Управление и обратная связь

OTGateway ведёт обмен со Slave устройством всё время, пока устройство работает. По OpenTherm он передаёт запросы отопления и горячего водоснабжения (ГВС), целевые температуры — уставки — и другие параметры управления. В ответах получает состояние контуров, показания датчиков, сведения об ошибках и ограничения, которые сообщает Slave устройство.

Вы задаёте температуру в веб-интерфейсе или приложении. При [прямом управлении](https://github.com/Laxilef/OTGateway/wiki/Heating.RU#прямое-управление) контроллер передаёт Slave устройству установленную вами уставку теплоносителя. [Погодозависимая автоматика](https://github.com/Laxilef/OTGateway/wiki/Heating.RU#погодозависимая-автоматика-equitherm) рассчитывает уставку с учётом погоды, а [ПИД-регулятор](https://github.com/Laxilef/OTGateway/wiki/Heating.RU#пид-регулятор) использует температуру в помещении. Их можно применять [совместно](https://github.com/Laxilef/OTGateway/wiki/Heating.RU#совместная-работа-пза-и-пид).

Уставки и ответы Slave устройства хранятся в памяти ESP32. Это позволяет одновременно обслуживать обмен по OpenTherm, регулирование и сетевые приложения.

```mermaid
---
config:
  layout: dagre
  look: classic
  flowchart:
    diagramPadding: 8
    padding: 8
    minNodeWidth: 64
    wrappingWidth: 210
    nodeSpacing: 16
    rankSpacing: 20
    subGraphTitleMargin:
      top: 6
      bottom: 14
---
flowchart TB
    accTitle: Управление и обратная связь в OTGateway
    accDescr: Приложения читают состояние и меняют настройки по HTTP или через брокер MQTT. ESP32 хранит в памяти показания датчиков и ответы устройства. По этим данным и настройкам он рассчитывает уставки, применяет защиты и отправляет команды через адаптер OpenTherm.

    apps["Браузер и приложения<br/>HTTP · MQTT через брокер"]
    slave["OpenTherm Slave устройство"]

    subgraph esp["ESP32 с OTGateway"]
        exchange["Обмен со Slave устройством"]
        data["Текущее состояние<br/>и показания в памяти"]
        settings["Настройки"]
        control["Регулирование<br/>и защиты"]

        exchange -->|Ответы Slave устройства| data
        data --> control
        settings --> control
        control -->|Уставки и команды| exchange
    end

    slave <-->|OpenTherm через адаптер| exchange
    sensors["Датчики ESP32"] --> data
    data -->|Чтение| apps
    apps -->|Изменение настроек| settings
    classDef external fill:#87929f12,stroke:#808c99
    classDef internal fill:#388bfd16,stroke:#5989b7
    class apps,sensors,slave external
    class settings,data,control,exchange internal
    style esp fill:transparent,stroke:#808c99
```

## Фоновые задачи

Связь со Slave устройством, чтение датчиков и работа с сетью требуют разной периодичности. Поэтому прошивка распределяет работу между небольшими фоновыми задачами (`Task`), объединёнными в четыре группы.

- **OpenTherm** ведёт обмен по шине. Задачи этой группы передают уставки и разрешения контуров, читают состояние, показания и диагностические данные Slave устройства.
- **Sensors** опрашивает датчики ESP32, обрабатывает измерения и проверяет их актуальность. По назначению датчиков формирует значения внутренней, внешней температуры и температур контуров.
- **App** рассчитывает уставки, выполняет проверки защит, сохраняет настройки и публикует данные MQTT.
- **System** поддерживает сетевое соединение, следит за состоянием ESP32 и выполняет служебные действия, в том числе перезапуск.

Внутри группы задачи выполняются по очереди. Группы работают независимо и обмениваются результатами через общие данные в памяти. Каждая задача использует последние доступные значения при своём очередном запуске.

Источником температуры может служить само Slave устройство, [проводной или Bluetooth-датчик ESP32](https://github.com/Laxilef/OTGateway/wiki/Sensors.RU), а также [другая система](https://github.com/Laxilef/OTGateway/wiki/Sensors.RU#передача-показаний-из-другой-системы). Назначение датчика определяет, в каких расчётах используется его показание.

## Настройки, состояние и показания

Во флеш-памяти сохраняются выбранные вами режимы, целевые температуры, параметры регуляторов, датчиков и сетевых подключений. После перезапуска OTGateway загружает эти настройки и продолжает работу с ними.

В оперативной памяти хранится текущее состояние. У OTGateway это рассчитанные уставки, разрешения контуров, состояние защит и аварийного режима. У Slave устройства — полученные от него данные об активности отопления и ГВС, пламени, модуляции и ошибках. Здесь же находятся последние показания датчиков.

При диагностике можно сравнить запрос OTGateway с ответом Slave устройства. Разрешение отопления показывает, что прошивка позволяет работу контура. Фактическую активность отопления сообщает само Slave устройство.

После перезапуска OTGateway заново опрашивает источники данных, рассчитывает уставки и проверяет условия защит.

## Доступ из локальной сети

Встроенный **веб-интерфейс** — основной способ настройки OTGateway. Он открывается в браузере по адресу ESP32. На странице **Дашборд** можно управлять отоплением и ГВС, проверять состояние и показания.

Для собственных приложений доступны два интерфейса.

- **[REST](https://github.com/Laxilef/OTGateway/wiki/REST.RU)** возвращает данные по HTTP-запросу и принимает изменения настроек в JSON.
- **[MQTT](https://github.com/Laxilef/OTGateway/wiki/MQTT.RU)** публикует данные через настроенный брокер и принимает команды в топиках управления.
  - Для **[Home Assistant](https://github.com/Laxilef/OTGateway/wiki/HomeAssistant.RU)** OTGateway **автоматически публикует конфигурации сущностей** через **[MQTT Discovery](https://www.home-assistant.io/integrations/mqtt/#mqtt-discovery)**.
  - Для **[HOMEd](https://github.com/Laxilef/OTGateway/wiki/HOMEd.RU)** доступно готовое описание устройства Custom.
  - Для **[WirenBoard](https://github.com/Laxilef/OTGateway/wiki/WirenBoard.RU)** доступен модуль wb-rules, который создаёт виртуальные устройства.

Опрос Slave устройства идёт по расписанию фоновых задач. REST возвращает последние полученные данные из памяти, MQTT отправляет их при публикации. Состояние подключения показывает, доступен ли источник показания.

## Автономная работа и интеграции

**OTGateway — самодостаточная система управления отоплением.** В одном устройстве уже есть всё необходимое для автономной работы: регуляторы для поддержания комфортной температуры и защиты от перегрева и замерзания.

**Вся логика работает на ESP32.** С датчиками, подключёнными к ESP32 или котлу, устройство самостоятельно управляет отоплением — Home Assistant, MQTT-брокер и другие внешние контроллеры не обязательны. Если Home Assistant недоступен, управление отоплением продолжается. **У вас всегда остаётся доступным локальное управление через веб-интерфейс контроллера!**

Например, [компонент OpenTherm в ESPHome](https://esphome.io/components/opentherm/) даёт основу для собственной конфигурации управления котлом. В OTGateway регуляторы и защиты уже встроены в прошивку: достаточно выбрать нужные функции и задать параметры в веб-интерфейсе.

Интеграция с умным домом и другими системами автоматизации расширяет эти возможности: можно использовать показания из других систем, а на их стороне создавать расписания и сценарии отопления. Например, снижать температуру на время отсутствия, прогревать помещения к началу рабочего дня и согласовывать отопление с работой других устройств. Регулирование и защиты при этом продолжают работать автономно.

## Документация

| Раздел | Страницы |
| --- | --- |
| Установка | [Установка и обновление](https://github.com/Laxilef/OTGateway/wiki/Installation.RU) |
| Оборудование | [Платы ESP32](https://github.com/Laxilef/OTGateway/wiki/Boards.RU), [котлы](https://github.com/Laxilef/OTGateway/wiki/Boilers.RU), [адаптеры OpenTherm](https://github.com/Laxilef/OTGateway/wiki/Adapters.RU) |
| Настройка | [Основные настройки](https://github.com/Laxilef/OTGateway/wiki/Settings.RU), [датчики](https://github.com/Laxilef/OTGateway/wiki/Sensors.RU), [отопление, ГВС и регуляторы](https://github.com/Laxilef/OTGateway/wiki/Heating.RU), [защиты и дополнительная автоматика](https://github.com/Laxilef/OTGateway/wiki/Automation.RU) |
| Интеграции | [MQTT](https://github.com/Laxilef/OTGateway/wiki/MQTT.RU), [REST API](https://github.com/Laxilef/OTGateway/wiki/REST.RU), [Home Assistant](https://github.com/Laxilef/OTGateway/wiki/HomeAssistant.RU), [HOMEd](https://github.com/Laxilef/OTGateway/wiki/HOMEd.RU), [WirenBoard](https://github.com/Laxilef/OTGateway/wiki/WirenBoard.RU) |
| Диагностика | [Частые вопросы](https://github.com/Laxilef/OTGateway/wiki/FAQ.RU), [анализ дампа памяти](https://github.com/Laxilef/OTGateway/wiki/Coredump.RU) |
