# Архитектура прошивки

## Структура проекта
Ниже представлена общая структура проекта:

```text
YADRO-Multi-Clock/
├── .devcontainer/
│   ├── Dockerfile
│   └── devcontainer.json
│
├── .vscode/
│   ├── c_cpp_properties.json
│   ├── launch.json
│   └── mik32v2.svd
│
├── app/
│   ├── apps/
│   │   ├── command/
│   │   │   └── app_commands.h
│   │   ├── controller/
│   │   │   ├── app_controller.c
│   │   │   └── app_controller.h
│   │   ├── event/
│   │   │   └── app_events.h
│   │   └── init/
│   │       ├── app_init.c
│   │       └── app_init.h
│   │
│   ├── drivers/
│   │   ├── buzzer/
│   │   │   ├── buzzer_driver.c
│   │   │   └── buzzer_driver.h
│   │   ├── dht11/
│   │   │   ├── dht11_driver.c
│   │   │   └── dht11_driver.h
│   │   ├── i2c/
│   │   │   ├── i2c_driver.c
│   │   │   └── i2c_driver.h
│   │   ├── lcd/
│   │   │   ├── lcd_driver.c
│   │   │   └── lcd_driver.h
│   │   ├── rtc/
│   │   │   ├── rtc_driver.c
│   │   │   └── rtc_driver.h
│   │   ├── timer/
│   │   │   ├── timer_driver.c
│   │   │   └── timer_driver.h
│   │   └── uart/
│   │       ├── uart_driver.c
│   │       └── uart_driver.h
│   │
│   ├── platform/
│   │   ├── clock_control.c
│   │   ├── clock_control.h
│   │   ├── epic_irq.c
│   │   ├── epic_irq.h
│   │   ├── io_mapping.h
│   │   ├── irq_dispatcher.c
│   │   ├── irq_dispatcher.h
│   │   ├── mtimer.c
│   │   ├── mtimer.h
│   │   ├── pad_control.c
│   │   ├── pad_control.h
│   │   ├── system.c
│   │   └── system.h
│   │
│   ├── services/
│   │   ├── buzzer/
│   │   │   ├── buzzer_service.c
│   │   │   └── buzzer_service.h
│   │   ├── command/
│   │   │   ├── command_service.c
│   │   │   └── command_service.h
│   │   ├── dht11/
│   │   │   ├── dht11_service.c
│   │   │   └── dht11_service.h
│   │   ├── lcd/
│   │   │   ├── lcd_service.c
│   │   │   └── lcd_service.h
│   │   ├── rtc/
│   │   │   ├── rtc_service.c
│   │   │   └── rtc_service.h
│   │   └── timer/
│   │       ├── timer_service.c
│   │       └── timer_service.h
│   │
│   ├── CMakeLists.txt
│   └── main.c
│
├── cmake/
│   └── toolchain_config.cmake
│
├── hardware/
│   ├── mik32-hal/
│   ├── mik32v2-shared/
│   └── CMakeLists.txt
│
├── .gitignore
├── .gitmodules
├── CMakeLists.txt
├── LICENSE
├── Makefile
└── README.md
```
## Уровень "платформа"

## Уровень "драйвер"

## Уровень "сервис"

## Уровень "приложение"

## Вспомогательные файлы
