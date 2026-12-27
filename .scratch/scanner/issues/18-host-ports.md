# Проверить доступные порты двух плат ESP32-S3

Type: research

Status: resolved

## Question

Какие интерфейсы для считывателя действительно выведены на разъёмы Waveshare ESP32-S3-Touch-LCD-4 и Espressif ESP32-S3-USB-OTG? Что известно о питании USB-устройств, доступных линиях UART и ограничениях при работающем экране?

Сверить точные модели по официальным схемам и руководствам. Разграничить возможности микроконтроллера, разводку конкретной платы и то, что предстоит проверить на экземпляре. Не переносить сведения с моделей с похожим названием.

## Answer

[Распиновка, питание и порядок проверки считывателя](https://github.com/berezzka/Scanner_esp32s3/blob/52ce160b50e0c7fe1e74586d20d5d3579a1b52a3/docs/research/esp32s3-reader-ports.md)

У [Espressif](https://dl.espressif.com/dl/schematics/SCH_ESP32-S3_USB_OTG.pdf#page=3) для UART1 можно использовать J5.9 и J5.11. [USB HOST J8](https://docs.espressif.com/projects/esp-dev-kits/en/latest/esp32s3/esp32-s3-usb-otg/user_guide.html#usb-host-interface-power-options) выдаёт 5 В до 500 мА при включении питания от J2 или батареи. Одного Micro‑USB недостаточно. У [Waveshare](https://docs.waveshare.com/ESP32-S3-Touch-LCD-4#interfaces) на H4.3 и H4.4 выведен RS‑485. Для UART TTL нужен преобразователь.

Сверены схемы Espressif Rev 1.0 и Waveshare V1–V4. На стенде остаётся проверить исполнение и уровни считывателя, пиковый ток, USB-класс либо обмен UART при работающем экране.
