---
title: Настройка Ardupilot
order: 1
---

Для подключения PM13I установите в Ardupilot следующие значения параметров:

- `BATT_MONITOR = 21`
- `BATT_I2C_BUS = 1`
- `BATT_I2C_ADDR`
  - `= 0` для автоопределения
  - `= 64` для подключения PM13I
- `BATT_SHUNT = 0.0002`
