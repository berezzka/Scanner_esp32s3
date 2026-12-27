# Что останется в очереди ESP32-S3 после отключения питания

**[Документация ESP-IDF v6.1 для ESP32-S3][fs] не гарантирует сохранность всей очереди при любом отключении.** Важны момент сбоя, способ записи и [стабильность питания][power]. Для конкретной платы и сборки прошивки эти выводы нужно проверить на стенде.

## Где заканчивается запись

| Хранилище | Что описано в документации | Граница применимости |
|---|---|---|
| NVS | После успешной записи значения или удаления ключа изменения нужно зафиксировать. Успех `nvs_commit` означает, что изменения записаны. Закрытие через `nvs_close` этого не гарантирует. [API NVS][nvs] | При отключении библиотека пытается восстановить данные. Новая пара ключ–значение, которую записывали в момент сбоя, может потеряться. Указание на атомарность обновления не даёт гарантии совместного сохранения события и индекса в разных ключах. [Восстановление NVS][recover] · [Свойства NVS][limits] |
| FatFs на SPI flash | При включённой `CONFIG_FATFS_IMMEDIATE_FSYNC` после записи вызывается синхронизация файла. Она повышает согласованность ценой задержки. [Настройки FatFs][fat] | Для логических секторов по 512 байт при прерывании стирания режим Performance может потерять все 4096 байт физического сектора. Safety сохраняет данные во flash для восстановления при запуске. Эта защита относится к стиранию сектора. Целостность всей файловой системы при сбое не гарантирована. [Выравнивание износа][wl] · [Ограничения FatFs][fatlimits] |

Для [SPIFFS][spiffs] описана частичная защита с проверкой после перезапуска. У [LittleFS][little] есть встроенная защита от сбоев питания. Это внешний компонент, поэтому условия завершения записи следует сверять с конкретной версией.

Руководство [по применению NVS][limits] не рекомендует NVS для ведения журнала и частых крупных обновлений. Предпочтительны небольшие и редкие изменения. Если вся очередь хранится в одном значении, при обновлении потребуется место и для старой, и для новой версии.

**Отдельный риск для NVS** возникает при нестабильном питании. Незавершённое стирание может остаться незамеченным. В редких случаях инициализация завершается ошибкой `ESP_ERR_NVS_NO_FREE_PAGES`. Для проверки стирания предусмотрена настройка `CONFIG_NVS_FLASH_VERIFY_ERASE`. [Нестабильное питание][power]

## Что проверить на стенде для ТЗ

Для приёмки нужно определить, когда устройство вправе показать «сохранено», что подтверждает ответ сервера и как учитывать повторы. Предлагаемые испытания разделяют эти моменты.

| Когда отключить питание | Что сверить после включения |
|---|---|
| В процессе добавления события, в том числе между записью данных и обновлением индекса | Проверить, что прежние события читаются, а незавершённая запись не выдаётся за целую. [Восстановление NVS][recover] · [Файловые системы][fs] |
| Сразу после сигнала «сохранено», до отправки | По независимому журналу сравнить идентификаторы и содержимое всех подтверждённых событий с восстановленной очередью. Отдельно учесть ошибки открытия раздела. [Фиксация NVS][nvs] · [Настройки FatFs][fat] |
| В двух отдельных опытах — после обработки на сервере до получения ответа и сразу после ответа при записи отметки об отправке | Если устройство по-прежнему считает событие неотправленным, оно может отправить его повторно. Сравнить число отправок и число обработок одного идентификатора на сервере. Риск следует из разрыва между ответом и [фиксацией в NVS][nvs] или [синхронизацией файла][fat]. |
| После завершения записи отметки или удаления события | Проверить отсутствие повторной отправки этого события и сохранность остальных. При ошибке монтирования проверить, не скрыло ли автоматическое форматирование потерю данных. [Удаление ключа и фиксация][nvs] · [Форматирование FatFs][format] |

Повторить испытания при резком отключении, медленном спаде напряжения и серии перезапусков. Зафиксировать модель платы и flash, схему питания, версии компонентов, настройки и размер раздела. [Питание и сброс ESP32-S3][hw] · [Поведение NVS][power]

Варьировать размер и частоту событий, длительность работы без связи и заполнение вплоть до исчерпания места. Измерить задержки записи и восстановления, число потерь, повреждений и повторов. Для NVS существенны число ключей и история обновлений, для файлового хранения — свободное место и частота стираний. [Нагрузка на NVS][load] · [Износ flash][wear]

[fs]: https://docs.espressif.com/projects/esp-idf/en/v6.1/esp32s3/api-guides/file-system-considerations.html
[nvs]: https://docs.espressif.com/projects/esp-idf/en/v6.1/esp32s3/api-reference/storage/nvs_flash.html
[recover]: https://docs.espressif.com/projects/esp-idf/en/v6.1/esp32s3/api-reference/storage/nvs_flash.html#security-tampering-and-robustness
[power]: https://docs.espressif.com/projects/esp-idf/en/v6.1/esp32s3/api-reference/storage/nvs_flash.html#unstable-power-conditions
[limits]: https://docs.espressif.com/projects/esp-idf/en/v6.1/esp32s3/api-guides/file-system-considerations.html#nvs-library
[load]: https://docs.espressif.com/projects/esp-idf/en/v6.1/esp32s3/api-reference/storage/nvs_flash.html#large-amount-of-data-in-nvs
[fat]: https://docs.espressif.com/projects/esp-idf/en/v6.1/esp32s3/api-reference/storage/fatfs.html#configuration-options
[format]: https://docs.espressif.com/projects/esp-idf/en/v6.1/esp32s3/api-reference/storage/fatfs.html#format-a-fat-filesystem
[wl]: https://docs.espressif.com/projects/esp-idf/en/v6.1/esp32s3/api-reference/storage/wear-levelling.html#overview
[fatlimits]: https://docs.espressif.com/projects/esp-idf/en/v6.1/esp32s3/api-guides/file-system-considerations.html#fatfs
[spiffs]: https://docs.espressif.com/projects/esp-idf/en/v6.1/esp32s3/api-guides/file-system-considerations.html#spiffs
[little]: https://docs.espressif.com/projects/esp-idf/en/v6.1/esp32s3/api-guides/file-system-considerations.html#littlefs
[hw]: https://docs.espressif.com/projects/esp-hardware-design-guidelines/en/latest/esp32s3/schematic-checklist.html#chip-power-up-and-reset-timing
[wear]: https://docs.espressif.com/projects/esp-idf/en/v6.1/esp32s3/api-guides/file-system-considerations.html#file-handling-design-considerations
