# Структурная электрическая схема (ИСИТ)

Ниже представлена логическая схема взаимодействия модулей.

```mermaid
graph TD
    USB[USB Type-C 5V/2A] --> PMIC[Контроллер питания PMIC]
    PMIC -->|1.2V| SoC[SoC Allwinner H616]
    PMIC -->|3.3V| Sensors[Датчики и Сенсоры]
    PMIC -->|5V| Amp[УНЧ Класс D]
    
    Sensors -->|I2C / SPI| SoC
    SoC -->|I2S| Codec[Аудиокодек AC100]
    Codec -->|Аналоговый сигнал| Amp
    Amp -->|Ток| Speaker[Акустическая головка]
    
    Mute[Кнопка Mute] -->|Разрыв питания| Codec
