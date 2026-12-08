# Алгоритм главного цикла и симуляция (ИСИТ)

## Блок-схема Main Loop

```mermaid
graph TD
    Start["Старт (Питание)"] --> Init["Инициализация I2C, SPI, GPIO"]
    Init --> Poll["Опрос ToF-датчика"]
    Poll --> Check{"Дистанция < 50 мм?"}
    Check -- Нет --> Poll
    Check -- Да --> Timer["Таймер удержания 1.5 с"]
    Timer --> CheckTimer{"Таймер истёк?"}
    CheckTimer -- Нет --> Poll
    CheckTimer -- Да --> Toggle["Инверсия флага Play/Stop"]
    Toggle --> Poll
