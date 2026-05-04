# Установка и запуск

## 📦 Установка
1. Скачать и установить [VS Code](https://code.visualstudio.com/)
2. Следуя инструкции [DevContainers Installation](https://code.visualstudio.com/docs/devcontainers/containers#_installation), установить Docker и DevContainer плагин для VS Code

## 🛠 Настройка отладчика (Windows)

1. Открыть терминал от имени администратора
2. Ввести команду `winget install usbipd`
3. Выполнить все инструкции на экране
4. Подключить отладчик по USB
5. Ввести команду `usbipd list`
6. Найти в списке устройство с именем "Dual RS232-HS" (или с VID:PID "0403:6010") и скопировать его "BUSID" <br>
7. Ввести команду `usbipd bind --busid=<BUSID> --force`
8. Ввести команду `usbipd attach --auto-attach --wsl --busid <BUSID>` <br>

## 🚀 Запуск

1. Открыть папку с репозиторием в VS Code
2. Нажать сочетание клавиш "Ctrl + Shift + P"
3. Ввести "Dev Containers: Open Folder in Container"
4. Нажать Enter
5. Дождаться сборки контейнера и настройки VS Code

## 🔨 Сборка
В терминале Dev Containers ввести команду `make`
*(для удаления артефактов сборки ввести `make clean`)*

## 📥 Загрузка прошивки

В терминале Dev Containers ввести команду `make flash`

## 🖥 CoolTerm

1. Скачать и установить программное обеспечение CoolTerm.
2. Подключить плату через USB type-c провод.
3. Произвести настройку Coolterm: `Options -> Serial Port -> Baudrate: 57600`; `Options -> Terminal -> Line Mode: ON, Enter Key Emulation: LF`.
4. Нажать на кнопку `Connect`.

