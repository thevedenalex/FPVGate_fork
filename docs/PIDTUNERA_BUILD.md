# Сборка FPVGate на ESP32-S3 N16R8 и NiceMCU C5 Mini

- **ESP32-S3 N16R8** — таймер, точка доступа Wi-Fi и локальный веб-сервер. Профиль форка `ESP32S3N16R8` рассчитан на 16 МБ flash и 8 МБ octal PSRAM.
- **NiceMCU ESP32-C5 Mini v1.0** — приёмник сигнала 5,8 ГГц. На экземпляре подтверждены ESP32-C5HF4 ревизии v1.2, 4 МБ flash, кварц 48 МГц и USB Serial/JTAG. [Распиновка NiceMCU](https://wiki.icbbuy.com/doku.php?id=developmentboard:esp32-c5mini)
- **ESP32-C3** для этой сборки не требуется.

## Схема соединений

Проверьте, что на вашей плате S3 выведены указанные GPIO. Номера GPIO отличаются от номеров контактов на разъёме.

```mermaid
flowchart LR
    subgraph S3["ESP32-S3 N16R8"]
        STX["GPIO43 · TX"]
        SRX["GPIO44 · RX"]
        SG["GND"]
        CS["GPIO39"]
        CLK["GPIO7"]
        MOSI["GPIO8"]
        MISO["GPIO9"]
        SU["USB · питание"]
    end
    subgraph C5["NiceMCU ESP32-C5 Mini"]
        CRX["RX · GPIO12"]
        CTX["TX · GPIO11"]
        CG["GND"]
        CU["USB-C · питание"]
    end
    subgraph SD["Модуль microSD · SPI"]
        DCS["CS"]
        DCLK["SCK"]
        DI["MOSI / DI"]
        DO["MISO / DO"]
        DG["GND"]
        DV["VCC по схеме модуля"]
    end
    STX --> CRX
    CTX --> SRX
    SG --- CG
    CS --> DCS
    CLK --> DCLK
    MOSI --> DI
    DO --> MISO
    SG --- DG
```

| Сигнал | ESP32-S3 | Второй контакт |
| --- | --- | --- |
| UART S3 → C5 | GPIO43 / TX | C5 GPIO12 / RX |
| UART C5 → S3 | GPIO44 / RX | C5 GPIO11 / TX |
| Общая земля | GND | C5 GND и microSD GND |
| SPI CS | GPIO39 | microSD CS |
| SPI SCK | GPIO7 | microSD SCK |
| SPI MOSI | GPIO8 | microSD MOSI / DI |
| SPI MISO | GPIO9 | microSD MISO / DO |

Перед подключением отключите питание. Для первого запуска питайте S3 и C5 через их USB-разъёмы и соедините земли. Линии питания 5 В между платами при таком подключении оставьте раздельными. UART использует логику 3,3 В, 921600 бод, 8N1. Для microSD нужен модуль с логикой 3,3 В. Питание VCC подключите согласно схеме модуля: у карты и модулей со встроенным стабилизатором требования могут отличаться.

GPIO35–37 заняты octal PSRAM в N16R8. Используйте схему SPI выше вместе с профилем `ESP32S3N16R8`. [Руководство Espressif](https://docs.espressif.com/projects/esp-hardware-design-guidelines/en/latest/esp32s3/schematic-checklist.html)

## Сборка и загрузка на S3

Установите Git и PlatformIO Core. В PowerShell выполните:

```powershell
git clone https://github.com/thevedenalex/FPVGate_fork.git
cd FPVGate_fork
pio run -e ESP32S3N16R8
pio run -e ESP32S3N16R8 -t buildfs
pio run -e ESP32S3N16R8 -t upload --upload-port COMx
pio run -e ESP32S3N16R8 -t uploadfs --upload-port COMx
```

Замените `COMx` фактическим портом **S3**. Прошивку и образ LittleFS собирайте из одной версии исходников. Перед обновлением имеющегося таймера экспортируйте результаты. Для истории с трассами RSSI и голосовых пакетов подготовьте microSD FAT32. [Подготовка microSD](SD_CARD_MIGRATION_GUIDE.md)

## Подготовка C5

Готового проверенного образа для NiceMCU в C5MK пока нет. Профиль C5MK AIO можно взять за основу отдельной сборки: в нём используются те же GPIO11/12 для UART. На NiceMCU пользовательский светодиод подключён к GPIO23. Перед загрузкой нужно сверить настройки платы и совместимость образа с чипом v1.2. Радиотракт upstream проверялся на v1.0, поэтому для v1.2 нужен отдельный стендовый прогон. [Исходники C5MK](https://github.com/LouisHitchcock/FPVGateC5MK) · [Радиотракт C5MK](https://github.com/LouisHitchcock/FPVGateC5MK/blob/main/docs/RADIO_INTERNALS.md)

В этой сборке USB-подключение C5 уже определялось как `COM3`. Windows может назначить другой порт после переподключения.

## Первый запуск

1. Сначала включите S3 отдельно. Подключитесь с телефона или ПК к сети `FPVGate_XXXX` (заводской пароль `fpvgate1`) и откройте [локальный таймер](http://192.168.4.1/). Если телефон предупредит об отсутствии интернета, оставьте подключение к сети.
2. Когда будет готов образ C5, подключите платы по схеме. В настройках таймера выберите **ESP32-C5 Multi-Pilot** в поле **Receiver Module**. Проверьте, что приёмник отображается онлайн.
3. В **Calibration** настройте один слот на фактическую частоту VTX. Проверьте изменение RSSI при приближении и удалении дрона, затем настройте пороги Enter / Exit и проведите короткий пробный заезд.
4. С подключённой microSD сохраните результат и откройте его в истории. Повторите открытие локального таймера с телефона и ПК.

Интерфейс с живыми кругами обслуживает ESP32-S3 по локальному Wi-Fi. На GitHub Pages размещена стартовая страница со ссылкой на таймер. [Калибровка C5](C5_MULTI_PILOT.md)

Схема отражает настройки исходников. Сборка и загрузка S3, обмен по UART и радиоприём C5 v1.2 на этом комплекте ещё не проверены.
