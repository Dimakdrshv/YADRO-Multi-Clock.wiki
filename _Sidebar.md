## 🏠 Home
- [YADRO Multi Clock Wiki](Home)
  - [Обобщенное содержание](Home#обобщенное-содержание)

## 📘 Project Overview
- [Описание проекта](Project-Overview)
  - [Название проекта](Project-Overview#название-проекта)
  - [Цели разработки](Project-Overview#цели-разработки)
  - [Основные функции системы](Project-Overview#основные-функции-системы)
  - [Поддерживаемые UART-команды](Project-Overview#поддерживаемые-uart-команды)

## 🔧 Project Hardware
- [Используемое оборудование](Project-Hardware)
  - [Компоненты системы](Project-Hardware#компоненты-системы)
  - [Схема подключения](Project-Hardware#схема-подключения)
    - [LCD 16x2 (I2C)](Project-Hardware#lcd-16x2-i2c)
    - [DHT11](Project-Hardware#dht11)
    - [Buzzer](Project-Hardware#buzzer)
  - [Общий вид подключения](Project-Hardware#общий-вид-подключения)

## 💻 Project Firmware
- [Архитектура прошивки](Project-Firmware)
  - [Уровень платформы](Project-Firmware#уровень-платформы)
    - [io_mapping.h](Project-Firmware#io_mappingh)
    - [clock_control.h / clock_control.c](Project-Firmware#clock_controlh-clock_controlc)
    - [pad_control.h / pad_control.c](Project-Firmware#pad_controlh-pad_controlc)
    - [epic_irq.h / epic_irq.c](Project-Firmware#epic_irqh-epic_irqc)
    - [irq_dispatcher.h / irq_dispatcher.c](Project-Firmware#irq_dispatcherh-irq_dispatcherc)
    - [mtimer.h / mtimer.c](Project-Firmware#mtimerh-mtimerc)
    - [system.h / system.c](Project-Firmware#systemh-systemc)
  - [Уровень драйверов](Project-Firmware#уровень-драйверов)
    - [uart_driver.h / uart_driver.c](Project-Firmware#uart_driverh-uart_driverc)
    - [buzzer_driver.h / buzzer_driver.c](Project-Firmware#buzzer_driverh-buzzer_driverc)
    - [timer_driver.h / timer_driver.c](Project-Firmware#timer_driverh-timer_driverc)
    - [dht11_driver.h / dht11_driver.c](Project-Firmware#dht11_driverh-dht11_driverc)
    - [i2c_driver.h / i2c_driver.c](Project-Firmware#i2c_driverh-i2c_driverc)
    - [lcd_driver.h / lcd_driver.c](Project-Firmware#lcd_driverh-lcd_driverc)
    - [rtc_driver.h / rtc_driver.c](Project-Firmware#rtc_driverh-rtc_driverc)
  - [Уровень сервисов](Project-Firmware#уровень-сервисов)
  - [Уровень приложения](Project-Firmware#уровень-приложения)
    - [app_init.h / app_init.c](Project-Firmware#app_inith-app_initc)
    - [app_commands.h](Project-Firmware#app_commandsh)
    - [app_events.h](Project-Firmware#app_eventsh)
    - [app_controller.h / app_controller.c](Project-Firmware#app_controllerh-app_controllerc)
  - [Вспомогательные файлы](Project-Firmware#вспомогательные-файлы)
  - [Тестирование](Project-Firmware#тестирование)

## ✅ Getting Started
- [Установка и запуск](Getting-Started)
  - [Установка](Getting-Started#-установка)
  - [Настройка отладчика (Windows)](Getting-Started#-настройка-отладчика-windows)
  - [Запуск](Getting-Started#-запуск)
  - [Сборка](Getting-Started#-сборка)
  - [Загрузка прошивки](Getting-Started#-загрузка-прошивки)
  - [CoolTerm](Getting-Started#-coolterm)

## 📚 References
- [Список используемой литературы](References)