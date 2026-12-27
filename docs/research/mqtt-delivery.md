# Что подтверждает MQTT при передаче события сканера

**Сканер ESP32-S3 → брокер → MQTT-клиент ИС → учёт события**

Брокер может подтвердить публикацию сканеру до доставки в ИС. **Даже QoS 2 не подтверждает учёт события.** [3.1.1 §4.3](https://docs.oasis-open.org/mqtt/mqtt/v3.1.1/errata01/os/mqtt-v3.1.1-errata01-os-complete.pdf#page=52), [5.0 §4.3](https://docs.oasis-open.org/mqtt/mqtt/v5.0/os/mqtt-v5.0-os.pdf#page=93).

## Два участка доставки

На каждом участке QoS 0 означает «не более одного раза» без подтверждения, QoS 1 — «хотя бы один раз» с `PUBACK`, QoS 2 — «ровно один раз» для одной публикации с обменом `PUBREC → PUBREL → PUBCOMP`. [3.1.1 §4.3.1–4.3.3](https://docs.oasis-open.org/mqtt/mqtt/v3.1.1/errata01/os/mqtt-v3.1.1-errata01-os-complete.pdf#page=52), [5.0 §4.3.1–4.3.3](https://docs.oasis-open.org/mqtt/mqtt/v5.0/os/mqtt-v5.0-os.pdf#page=94).

При одной обычной подписке брокер выбирает меньший из QoS публикации и уровня, предоставленного ИС в `SUBACK`. Например, при 2 и 0 доставка в ИС идёт с QoS 0. [3.1.1 §3.8.4](https://docs.oasis-open.org/mqtt/mqtt/v3.1.1/errata01/os/mqtt-v3.1.1-errata01-os-complete.pdf#page=43), [5.0 §3.8.4](https://docs.oasis-open.org/mqtt/mqtt/v5.0/os/mqtt-v5.0-os.pdf#page=75).

- В **3.1.1** брокер может положительно подтвердить даже запрещённую публикацию. Другой вариант — закрыть соединение. [3.1.1 §3.3.5](https://docs.oasis-open.org/mqtt/mqtt/v3.1.1/errata01/os/mqtt-v3.1.1-errata01-os-complete.pdf#page=37).
- В **5.0** код ≥ `0x80` в `PUBACK` или `PUBREC` означает ошибку. При отсутствии подписчиков брокер может ответить `0x10` или обычным успехом `0x00`. [5.0 §3.4.2.1](https://docs.oasis-open.org/mqtt/mqtt/v5.0/os/mqtt-v5.0-os.pdf#page=63), [5.0 §3.5.2.1](https://docs.oasis-open.org/mqtt/mqtt/v5.0/os/mqtt-v5.0-os.pdf#page=66).

## Если сканер отправил A и B в одну тему

| Условия | Что получит ИС после подключения |
| --- | --- |
| До первой подписки, `RETAIN=0` | Новая подписка не восстановит A и B. [3.1.1 §4.5](https://docs.oasis-open.org/mqtt/mqtt/v3.1.1/errata01/os/mqtt-v3.1.1-errata01-os-complete.pdf#page=56), [5.0 §4.5](https://docs.oasis-open.org/mqtt/mqtt/v5.0/os/mqtt-v5.0-os.pdf#page=97). |
| ИС отключена, сессия с подходящей подпиской сохранена | Брокер ставит A и B в очередь ИС при QoS доставки 1 или 2. При QoS 0 хранение необязательно. [3.1.1 §3.1.2.4](https://docs.oasis-open.org/mqtt/mqtt/v3.1.1/errata01/os/mqtt-v3.1.1-errata01-os-complete.pdf#page=25), [5.0 §4.1](https://docs.oasis-open.org/mqtt/mqtt/v5.0/os/mqtt-v5.0-os.pdf#page=92). |
| Сессия утрачена или сброшена | При успешном подключении `Session Present=0` означает новую сессию. Нужно подписаться заново, старая очередь не восстановится. [3.1.1 §3.2.2.2](https://docs.oasis-open.org/mqtt/mqtt/v3.1.1/errata01/os/mqtt-v3.1.1-errata01-os-complete.pdf#page=32), [5.0 §3.2.2.1.1](https://docs.oasis-open.org/mqtt/mqtt/v5.0/os/mqtt-v5.0-os.pdf#page=45). |
| До подписки, оба события с `RETAIN=1` | Брокер хранит последнее событие по теме. B заменяет A. В 5.0 выдача при подписке зависит от `Retain Handling`. [3.1.1 §3.3.1.3](https://docs.oasis-open.org/mqtt/mqtt/v3.1.1/errata01/os/mqtt-v3.1.1-errata01-os-complete.pdf#page=34), [5.0 §3.3.1.3](https://docs.oasis-open.org/mqtt/mqtt/v5.0/os/mqtt-v5.0-os.pdf#page=54). |

Для возобновления сессии ИС нужен прежний `ClientID` и ответ `Session Present=1`. В 3.1.1 нужен `Clean Session=0` до и после разрыва. В 5.0 срок `Session Expiry Interval` должен покрывать отключение (по умолчанию 0, брокер может его изменить), а при возврате нужен `Clean Start=0`. [3.1.1 §3.1.2.4](https://docs.oasis-open.org/mqtt/mqtt/v3.1.1/errata01/os/mqtt-v3.1.1-errata01-os-complete.pdf#page=25), [5.0 §3.1.2.4](https://docs.oasis-open.org/mqtt/mqtt/v5.0/os/mqtt-v5.0-os.pdf#page=32), [5.0 §3.1.2.11.2](https://docs.oasis-open.org/mqtt/mqtt/v5.0/os/mqtt-v5.0-os.pdf#page=35), [5.0 §3.2.2.3.2](https://docs.oasis-open.org/mqtt/mqtt/v5.0/os/mqtt-v5.0-os.pdf#page=48).

В 5.0 у сообщения может быть свой срок `Message Expiry Interval`. Если он истёк до начала пересылки, брокер удаляет копию для ИС, даже если сессия действует. [5.0 §3.3.2.3.3](https://docs.oasis-open.org/mqtt/mqtt/v5.0/os/mqtt-v5.0-os.pdf#page=56). Ёмкость очереди, правила удаления сессий и сохранность после сбоя зависят от реализации и настроек брокера. [3.1.1 §4.1](https://docs.oasis-open.org/mqtt/mqtt/v3.1.1/errata01/os/mqtt-v3.1.1-errata01-os-complete.pdf#page=51), [5.0 §4.1.1](https://docs.oasis-open.org/mqtt/mqtt/v5.0/os/mqtt-v5.0-os.pdf#page=92).

## Если потерялся ответ

**Повтор MQTT.** При возобновлении сессии стороны повторяют неподтверждённые `PUBLISH` с QoS 1/2 и `PUBREL` с прежними идентификаторами пакетов. В 5.0 такой повтор в другое время запрещён. [3.1.1 §4.4](https://docs.oasis-open.org/mqtt/mqtt/v3.1.1/errata01/os/mqtt-v3.1.1-errata01-os-complete.pdf#page=55), [5.0 §4.4](https://docs.oasis-open.org/mqtt/mqtt/v5.0/os/mqtt-v5.0-os.pdf#page=96). Флаг `DUP` относится к пакету. Повтор события возможен и при `DUP=0`. [3.1.1 §3.3.1.1](https://docs.oasis-open.org/mqtt/mqtt/v3.1.1/errata01/os/mqtt-v3.1.1-errata01-os-complete.pdf#page=34), [5.0 §3.3.1.1](https://docs.oasis-open.org/mqtt/mqtt/v5.0/os/mqtt-v5.0-os.pdf#page=53).

**Повтор приложения.** Если ИС учла A, а её ответ пропал, сканер не знает результата. Возможное решение — повторить A с тем же уникальным идентификатором события. ИС фиксирует идентификатор вместе с результатом и при повторе возвращает его без повторного учёта. В 5.0 `Response Topic` и `Correlation Data` помогают связать запрос и ответ. Момент подтверждения учёта определяет ИС. [5.0 §4.10](https://docs.oasis-open.org/mqtt/mqtt/v5.0/os/mqtt-v5.0-os.pdf#page=104).
