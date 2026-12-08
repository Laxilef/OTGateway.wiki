# Home Assistant

[English](https://github.com/Laxilef/OTGateway/wiki/HomeAssistant) · **Русский**

OTGateway передаёт показания и принимает команды Home Assistant через MQTT. После включения Discovery в Home Assistant появятся устройство OTGateway и его сущности.

## Подключение

1. Подключите OTGateway и [интеграцию MQTT в Home Assistant](https://www.home-assistant.io/integrations/mqtt/) к одному брокеру.
2. В OTGateway откройте **Настройки → Настройки MQTT**, включите MQTT и **HomeAssistant Discovery** и сохраните настройки.
3. В Home Assistant откройте **Настройки → Устройства и службы → MQTT** и выберите своё устройство OTGateway. Проверьте, что доступны управление отоплением и ГВС, состояния и показания датчиков.

> [!NOTE]
> При подключении по Ethernet сущность уровня сигнала Wi-Fi RSSI недоступна.

## Префикс Discovery

По умолчанию префикс Discovery — `homeassistant`. Значение поля **HomeAssistant Discovery префикс** в разделе **Настройки MQTT** OTGateway должно совпадать с префиксом в [настройках MQTT Discovery в Home Assistant](https://www.home-assistant.io/integrations/mqtt/#discovery-options).

Для обновления Discovery после перезапуска Home Assistant его [Birth-сообщение](https://www.home-assistant.io/integrations/mqtt/#birth-and-last-will-messages) должно использовать топик `<discovery_prefix>/status` и сообщение `online`.

> [!NOTE]
> При отключении **HomeAssistant Discovery** созданное устройство необходимо удалить вручную в Home Assistant: **Настройки → Устройства и службы → Устройства** → _ваше устройство OTGateway_ → **⋮ → Удалить устройство → Удалить**. Меню **⋮** находится в блоке информации об устройстве.

После смены префикса старые retained-сообщения `config` этого OTGateway удаляются из брокера вручную.

## Передача температуры из Home Assistant в OTGateway

Этот способ подходит, если датчик в помещении или на улице уже подключён к Home Assistant, например через Zigbee.

1. В [разделе **Настройки сенсоров** OTGateway](https://github.com/Laxilef/OTGateway/wiki/Sensors.RU#передача-показаний-из-другой-системы) выберите существующий датчик. По умолчанию для температуры в помещении это **Indoor temp**, для наружной — **Outdoor temp**. Если нужен отдельный датчик, откройте строку без имени и задайте ему имя.
2. Выберите тип **Вручную через MQTT/API** и назначение **Внутренняя температура** или **Внешняя температура**. Включите датчик и сохраните настройки.
3. Импортируйте шаблон датчика температуры в Home Assistant и создайте по нему автоматизацию.

   [![Импортировать шаблон датчика температуры](https://raw.githubusercontent.com/wiki/Laxilef/OTGateway/assets/wiki/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https://raw.githubusercontent.com/wiki/Laxilef/OTGateway/assets/ha/report_temp_to_otgateway.yaml)

4. В поле **Source entity** выберите сущность **sensor** датчика в помещении или на улице.
5. В поле **Target entity** выберите сущность **number**, которую OTGateway создал для датчика из первого шага.
6. Проверьте, что у источника и получателя совпадают единицы температуры, и сохраните автоматизацию.
7. На странице **Дашборд** OTGateway убедитесь, что датчик подключён и его показание соответствует температуре источника.

> [!NOTE]
> Шаблон проверяет значение каждые 30 секунд и периодически отправляет его повторно, чтобы датчик оставался подключённым и при постоянной температуре.

## Наружная температура из погодной интеграции

1. В разделе **Настройки сенсоров** OTGateway откройте **Outdoor temp** или выберите другой датчик для наружной температуры. Укажите тип **Вручную через MQTT/API** и назначение **Внешняя температура**. Включите датчик и сохраните настройки.

   [[https://raw.githubusercontent.com/wiki/Laxilef/OTGateway/assets/wiki/manual-outdoor-ru.png|alt=Датчик Outdoor temp с типом «Вручную через MQTT/API» и назначением «Внешняя температура»]]

2. Импортируйте погодный шаблон в Home Assistant и создайте по нему автоматизацию.

   [![Импортировать шаблон наружной температуры из погодной интеграции](https://raw.githubusercontent.com/wiki/Laxilef/OTGateway/assets/wiki/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https://raw.githubusercontent.com/wiki/Laxilef/OTGateway/assets/ha/report_temp_to_otgateway_from_weather.yaml)

3. В поле **Source entity** выберите сущность **weather** для своей местности. Шаблон берёт текущую температуру из её атрибута `temperature`.
4. В поле **Target entity** выберите сущность **number**, которую OTGateway создал для датчика из первого шага.
5. Проверьте, что у источника и получателя совпадают единицы температуры, и сохраните автоматизацию.
6. На странице **Дашборд** OTGateway проверьте, что датчик подключён и показывает ту же температуру, что и погодная интеграция. После этого его показание можно использовать в ПЗА.

## Счётчик горячей воды

Датчик **DHW flow rate** показывает мгновенный расход горячей воды. Пакет счётчика ГВС суммирует этот расход за время пользования водой и создаёт датчик израсходованного объёма.

1. Убедитесь, что Slave устройство передаёт показание **DHW flow rate** и при открытии крана оно растёт. Если соответствующая сущность отключена в Home Assistant, включите её на странице устройства.
2. Скачайте [пакет счётчика ГВС](https://raw.githubusercontent.com/wiki/Laxilef/OTGateway/assets/ha/dhw_meter.yaml) и в поле `source:` укажите ID своей сущности расхода. В примере расход задан в единицах объёма в минуту.
3. Подключите каталог с [пакетами Home Assistant](https://www.home-assistant.io/docs/configuration/packages/). Например, в разделе `homeassistant` файла `configuration.yaml` укажите такой путь.

   ```yaml
   homeassistant:
     packages: !include_dir_merge_named packages/dhw_meters
   ```

4. Сохраните скачанный файл как `packages/dhw_meters/dhw_meter.yaml` относительно каталога конфигурации Home Assistant. В файле уже есть ключ пакета `dhw_meter:`.
5. Проверьте конфигурацию, перезапустите Home Assistant и убедитесь, что при открытом кране счётчик увеличивается.
6. На панели «**Энергия**» выберите получившийся датчик объёма для [учёта расхода воды](https://www.home-assistant.io/docs/energy/water/).

[[https://raw.githubusercontent.com/wiki/Laxilef/OTGateway/assets/wiki/dhw_meter.png|alt=Расход горячей воды в литрах по времени суток на панели Home Assistant]]

## Существующие панели и автоматизации

Если после [обновления OTGateway](https://github.com/Laxilef/OTGateway/wiki/Installation.RU#переход-на-новую-версию-mqtt-и-home-assistant) панель или автоматизация перестала получать данные, проверьте используемые ею сущности.

1. На странице устройства найдите нужную сущность. Если она отключена, включите её в настройках сущности.
2. Выберите её текущий ID в панели, автоматизации или настройках счётчика ГВС.
