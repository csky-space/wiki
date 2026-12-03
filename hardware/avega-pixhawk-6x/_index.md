---
order: 5
title: Avega Pixhawk 6X
---

![](./avega-pixhawk-6x.webp){width=1920px height=1080px}

Avega Pixhawk 6X - это промышленный полетный контроллер для профессиональных БПЛА, разработанный в соответствии с международным стандартом автопилота Pixhawk FMUv6X DS-012 и DS-010. Контроллер оснащён высокопроизводительным процессором STM серии H7, модульной конструкцией с тройным резервированием инерциальных датчиков, виброизолированной платой IMU с термостабилизацией, независимыми доменами питания и коммуникации и широчайшим набором интерфейсов, что обеспечивает высокую производительность, надёжность и гибкость в настройке и эксплуатации.

## Области применения

Avega Pixhawk 6X подходит для решения широкого спектра задач, от земледелия и логистики до инспекции, картографии и научных исследований.

## Технические характеристики

{% table header="none" %}

---

*  {% rowspan=2 colwidth=[202] align="center" %}

   **Процессоры**

*  {% colwidth=[236] %}

   FMU-процессор

*  {% colwidth=[318] %}

   STM32H753

   32 Bit Arm® Cortex®-M7, 480MHz, 2MB flash memory, 1MB RAM

---

*  {% colwidth=[236] %}

   IO-сопроцессор

*  {% colwidth=[318] %}

   STM32F103

   32 Bit Arm® Cortex®-M3, 72MHz, 64KB SRAM

---

*  {% rowspan=6 colwidth=[202] align="center" %}

   **Встроенные датчики**

*  {% colwidth=[236] %}

   Акселерометр / гироскоп 1

*  {% colwidth=[318] %}

   ICM-45686 (с технологией BalancedGyro™) или BMI088

---

*  {% colwidth=[236] %}

   Акселерометр / гироскоп 2

*  {% colwidth=[318] %}

   ICM-45686 (с технологией BalancedGyro™)

---

*  {% colwidth=[236] %}

   Акселерометр / гироскоп 3

*  {% colwidth=[318] %}

   ICM-42670-P

---

*  {% colwidth=[236] %}

   Барометр 1

*  {% colwidth=[318] %}

   ICP20100

---

*  {% colwidth=[236] %}

   Барометр 2

*  {% colwidth=[318] %}

   BMP390

---

*  {% colwidth=[236] %}

   Магнетометр

*  {% colwidth=[318] %}

   BMM150

---

*  {% rowspan=3 colwidth=[202] align="center" %}

   **Напряжение питания**

*  {% colwidth=[236] %}

   Максимальное напряжение питания

*  {% colwidth=[318] %}

   6 В

---

*  {% colwidth=[236] %}

   Напряжение питания USB

*  {% colwidth=[318] %}

   4,75 - 5,25 В

---

*  {% colwidth=[236] %}

   Входное питание сервоприводов

*  {% colwidth=[318] %}

   0 - 36 В

---

*  {% rowspan=2 colwidth=[202] align="center" %}

   **Ограничения тока**

*  {% colwidth=[236] %}

   Ограничение тока порта Telem1

*  {% colwidth=[318] %}

   1,5 A

---

*  {% colwidth=[236] %}

   Ограничение тока для остальных портов в сумме

*  {% colwidth=[318] %}

   1,5 A

---

*  {% rowspan=2 colwidth=[202] align="center" %}

   **Габаритные размеры**

*  {% colwidth=[236] %}

   Полетный контроллер

*  {% colwidth=[318] %}

   38,8 × 31,8 × 15,5 мм

---

*  {% colwidth=[236] %}

   Модуль коммутации

*  {% colwidth=[318] %}

   47,5 × 97,5 × 17,4 мм

---

*  {% rowspan=3 colwidth=[202] align="center" %}

   **Масса**

*  {% colwidth=[236] %}

   Полетный контроллер

*  {% colwidth=[318] %}

   30 г

---

*  {% colwidth=[236] %}

   Модуль коммутации

*  {% colwidth=[318] %}

   65 г

---

*  {% colwidth=[236] %}

   Общая

*  {% colwidth=[318] %}

   105 г

---

*  {% rowspan=13 colwidth=[202] align="center" %}

   **Внешние интерфейсы**

*  {% colspan=2 colwidth=[236,318] %}

   16 ШИМ-выходов (3,3 В)

---

*  {% colspan=2 colwidth=[236,318] %}

   1 R/C вход для Spektrum / DSM

---

*  {% colspan=2 colwidth=[236,318] %}

   1 Выделенный R/C вход для PPM и S.Bus

---

*  {% colspan=2 colwidth=[236,318] %}

   1 Выделенный аналоговый / PWM RSSI вход и S.Bus выход

---

*  {% colspan=2 colwidth=[236,318] %}

   1 Выделенный R/C вход для PPM и S.Bus

---

*  {% colwidth=[236] %}

   4 порта GPIO

*  {% colwidth=[318] %}

   - 3 с поддержкой flow control
   - 1 с ограничением по току 1,5 A (Telem1)
   - 1 с I2C и дополнительной линией GPIO для внешнего NFC приемника

---

*  {% colwidth=[236] %}

   2 GPS-порта

*  {% colwidth=[318] %}

   - 1 полный GPS порт с Safety Switch
   - 1 базовый GPS порт

---

*  {% colspan=2 colwidth=[236,318] %}

   1 I2C-порт

---

*  {% colwidth=[236] %}

   1 Ethernet-порт

*  {% colwidth=[318] %}

   - Безтрансформаторное применение
   - Скорость до 100Mbps

---

*  {% colwidth=[236] %}

   1 SPI-шина

*  {% colwidth=[318] %}

   - 2 линии CS
   - 2 линии Data Ready
   - 1 SPI reset линия
   - 1 SPI SYNC линия

---

*  {% colspan=2 colwidth=[236,318] %}

   2 CAN-шины

---

*  {% colwidth=[236] %}

   2 порта питания

*  {% colwidth=[318] %}

   - 1 порт I2C
   - 1 порт CAN

---

*  {% colwidth=[236] %}

   1 AD&IO-порт

*  {% colwidth=[318] %}

   - 2 дополнительных аналоговых входа
   - 1 PWM/Capture вход
   - 2 выделенных порта отладки

---

*  {% colwidth=[202] align="center" %}

   **Рабочая температура**

*  {% colspan=2 colwidth=[236,318] %}

   от -40 до +85 °C

{% /table %}

## Таблица размеров

![](./_index.webp){width=726px height=1031px scale=564px}

## Распиновка

![](./_index-3.webp){width=1709px height=876px scale=576px}

![](./_index-2.webp){width=1812px height=992px scale=577px}

![](./avega-pixhawk-6x-3.webp){width=1874px height=980px scale=577px}

![](./_index-6.webp){width=1067px height=1033px scale=569px}

![](./_index-7.webp){width=1865px height=1011px scale=554px}

## Пример схемы подключения

![](./avega-pixhawk-6x-2.webp){width=2979px height=4640px scale=780px}
