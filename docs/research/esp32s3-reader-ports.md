# Подключение считывателя к двум платам ESP32-S3

**Для первой проверки GM810 по UART удобнее Espressif.** У неё есть свободная пара GPIO на J5 и отдельный USB HOST. У Waveshare можно использовать клеммы RS‑485 с внешним преобразователем у считывателя. [Разъёмы Espressif](https://docs.espressif.com/projects/esp-dev-kits/en/latest/esp32s3/esp32-s3-usb-otg/user_guide.html#pin-layout) · [Интерфейсы Waveshare](https://docs.waveshare.com/ESP32-S3-Touch-LCD-4#interfaces)

У GM810 раздельные разъёмы USB и UART. Для UART производитель допускает прямое соединение с микроконтроллером 3,3 В, самому модулю нужны 5 В. Максимум по паспорту — 180 мА. У MP719 указан максимум 600 мА, выше предела USB HOST платы Espressif. Для него нужно отдельно проверить тип кабеля, уровни сигналов и питание. Источники — *GM810 Series Bar Code Reader Module User Manual* V1.2.3, §§1.2–1.4 и *MP719 Presentation Imager User Manual* V1.0.0, §§1-1 и 2-1.

## Espressif ESP32-S3-USB-OTG

Комплект с ESP32-S3-MINI-1-N8 имеет 8 МБ Flash, без PSRAM. Экран SPI ST7789, 1,3″, 240 × 240, занимает GPIO4–9. [Руководство платы](https://docs.espressif.com/projects/esp-dev-kits/en/latest/esp32s3/esp32-s3-usb-otg/user_guide.html) · [Разрешение в коде Espressif](https://github.com/espressif/arduino-esp32/blob/master/variants/esp32s3usbotg/pins_arduino.h)

**UART.** На обороте есть площадки J5 (2 × 7, шаг 2,54 мм). Ниже предложено назначение UART1 через [`uart_set_pin`](https://docs.espressif.com/projects/esp-idf/en/stable/esp32s3/api-reference/peripherals/uart.html). Номера контактов взяты со [схемы Rev 1.0, лист 3, Free pins connection](https://dl.espressif.com/dl/schematics/SCH_ESP32-S3_USB_OTG.pdf#page=3). Нумерация `FREE_n` в [таблице Extended pin](https://docs.espressif.com/projects/esp-dev-kits/en/latest/esp32s3/esp32-s3-usb-otg/user_guide.html#pin-layout) отличается от номеров J5.

| Контакт J5 | Цепь платы | Подключение |
|---|---|---|
| 9 | GPIO48, FREE_3 | RX платы ← TX считывателя |
| 11 | GPIO47, FREE_5 | TX платы → RX считывателя для команд |
| 2, 13 или 14 | GND | Общий провод |
| 1 | VDD33 | На J5 нет 5 В. Для испытания питание считывателя подать отдельно по его спецификации |

Для штатного N8 использовать логику 3,3 В. При VDD = 3,3 В для высокого уровня на входе указан диапазон 0,75 × VDD … VDD + 0,3 В. Сигнал 5 В требует согласования. Перед переносом на другую плату сверить маркировку чипа. У S3R8V и S3R16V GPIO47/48 работают при 1,8 В. [MINI-1, таблицы вариантов и параметров входов](https://documentation.espressif.com/esp32-s3-mini-1_mini-1u_datasheet_en.pdf#page=27) · [ESP32-S3, примечание 4 к таблице выводов](https://documentation.espressif.com/esp32-s3_datasheet_en.pdf#page=18)

**USB.** Функции разъёмов указаны по [руководству Espressif](https://docs.espressif.com/projects/esp-dev-kits/en/latest/esp32s3/esp32-s3-usb-otg/user_guide.html#hardware-reference) и [листам 2–4 схемы](https://dl.espressif.com/dl/schematics/SCH_ESP32-S3_USB_OTG.pdf#page=2). Имена внутренних цепей `USB_DEV_D±` относятся к гнезду HOST, а `USB_HOST_D±` к вилке DEV.

| Разъём | Функция |
|---|---|
| J1, Micro‑B | Прошивка и журнал через отдельный мост UART0 (GPIO43/44). Одного J1 хватает для платы и экрана, питание на HOST не поступает |
| J2, вилка Type‑A, USB_DEV | Вход 5 В, зарядка и подключение к ПК в роли устройства. По умолчанию GPIO18 = 0 выбирает для данных J2 |
| J8, гнездо Type‑A, USB_HOST | Вход данных от USB-считывателя. GPIO18 = 1 переводит общую пару GPIO19 D− и GPIO20 D+ на J8. Выход питания 5 В, максимум 500 мА |

Для проверки J8 подать 5 В через J2, поставить выключатель батареи в OFF, установить сначала `BOOST_EN` (GPIO13) = 0, затем `DEV_VBUS_EN` (GPIO12) = 1. Включить ключ питания `IDEV_LIMIT_EN` (GPIO17) = 1 и выбрать J8 (GPIO18 = 1). Для батареи предусмотрены ON, GPIO12 = 0, затем GPIO13 = 1. Обе единицы на GPIO12 и GPIO13 дают неопределённое состояние. [Выбор источника и ограничитель тока](https://docs.espressif.com/projects/esp-dev-kits/en/latest/esp32s3/esp32-s3-usb-otg/user_guide.html#usb-host-interface-power-options)

## Waveshare ESP32-S3-Touch-LCD-4

Сенсорная модель **SKU 28154** имеет RGB LCD 4″, 480 × 480, 16 МБ Flash и 8 МБ PSRAM. GPIO47/48 заняты синим каналом дисплея, GPIO1/2 делят LCD и карту памяти, GPIO15/7 использует сенсор. В V1 расширитель подключён к GPIO8/9, в V2–V4 устройства I²C делят GPIO15/7. Сверять маркировку и [набор примеров для ревизии](https://docs.waveshare.com/ESP32-S3-Touch-LCD-4/Resources-And-Documents). [Характеристики и назначение GPIO](https://docs.waveshare.com/ESP32-S3-Touch-LCD-4)

**Клеммник H4, 10 контактов, шаг 3,5 мм.** Во всех четырёх схемах контакт 1 — VIN, 2 — GND, 3 — RS485_TX+ (A), 4 — RS485_TX− (B), 5/6 — CANL/CANH, 7 — I2C_VCC, 8 — GND, 9/10 — SDA/SCL. Контакты 3 и 4 образуют одну дифференциальную пару. Отдельного свободного разъёма UART TTL нет. Площадки ESP_TXD и ESP_RXD связаны с той же схемой RS‑485. [Схема V1](https://files.waveshare.com/wiki/ESP32-S3-Touch-LCD-4/ESP32-S3-Touch-LCD-4datasheet.pdf) · [V2](https://files.waveshare.com/wiki/ESP32-S3-Touch-LCD-4/ESP32-S3-Touch-LCD-4_V2.0.pdf) · [V3](https://files.waveshare.com/wiki/ESP32-S3-Touch-LCD-4/ESP32-S3-Touch-LCD-4_V3.0.pdf) · [V4](https://files.waveshare.com/wiki/ESP32-S3-Touch-LCD-4/ESP32-S3-Touch-LCD-4%20V4.0.pdf)

**Вариант для стенда.** Поставить у считывателя преобразователь UART ↔ RS‑485 с автоматическим направлением и совместимыми логическими уровнями, например на [TI THVD1406](https://www.ti.com/lit/ds/symlink/thvd1406.pdf#page=3). TX считывателя вести на D, R на RX для команд, A на H4.3, B на H4.4. Для неизолированного преобразователя соединить GND с H4.2. Питание подобрать отдельно. Сначала проверить односторонний приём, затем время разворота при обмене командами в [полудуплексе](https://www.ti.com/product/THVD1406).

В прошивке Waveshare для RS‑485 задать **RX = GPIO43, TX = GPIO44**. В таблицах на схемах встречается обратная маркировка. После сброса вывод консоли UART0 на GPIO43 мешает приёму. В примере ESP-IDF производитель рекомендует настроить GPIO43 как вход с подтяжкой и перенести журнал на USB Serial/JTAG. [Направления UART](https://docs.waveshare.com/ESP32-S3-Touch-LCD-4#interfaces) · [Разбор конфликта и проверка приёма](https://docs.waveshare.com/ESP32-S3-Touch-LCD-4/FAQ)

**USB‑C H1.** Данные идут на GPIO19/20. Производитель указывает питание платы, прошивку и журнал. В V1–V3 питание связано с SW6106, в V4 на CC стоят подтяжки 5,1 кОм к земле. Документированной мощности выхода VBUS для считывателя нет. Закладывать питание USB Host через пассивный переходник без проверки конкретной ревизии нельзя. [Назначение USB‑C](https://docs.waveshare.com/ESP32-S3-Touch-LCD-4#hardware-overview) · [Схема питания V3](https://files.waveshare.com/wiki/ESP32-S3-Touch-LCD-4/ESP32-S3-Touch-LCD-4_V3.0.pdf) · [H1 в V4](https://files.waveshare.com/wiki/ESP32-S3-Touch-LCD-4/ESP32-S3-Touch-LCD-4%20V4.0.pdf)

## Что подтвердить на экземпляре

Проверены документы и схемы плат. Стендовых испытаний GM810 и MP719 не проводилось. Перед подключением сверить исполнение, кабель, питание и уровни TX/RX. Для UART проверить скорость, формат и целостность строк при включённом дисплее и после сброса. Для USB проверить напряжение и пиковый ток при включении подсветки считывателя, прочитать дескрипторы и выбрать драйвер по фактическому классу. ESP32-S3 поддерживает Host с драйверами HID и CDC‑ACM. Встроенный USB Serial/JTAG делит с OTG один физический интерфейс, поэтому при работе Host на Espressif журнал удобно оставить на J1. [ESP-USB, драйверы и общий PHY](https://docs.espressif.com/projects/esp-usb/en/latest/esp32s3/usb_host.html#external-phy-configuration)
