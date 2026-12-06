# Стресс-тестирование и верификация алгоритмов (ИСИТ)

## Матрица верификации на критические ошибки

| Ошибка | Метод симуляции | Реакция SoC | Индикация |
| :--- | :--- | :--- | :--- |
| Низкое напряжение | Падение на АЦП ниже 4.5V | Снижение частоты, отключение УНЧ | Желтое мигание 1 Гц, сообщение «Низкий заряд» |
| Обрыв ToF-датчика | Таймаут на линии I2C (SDA/SCL) | `I2C_Bus_Recovery()`, переход на тач | Оранжевое мигание, логирование в PDM |

## Концепт кода обработки ошибок

```cpp
void I2C_Bus_Recovery() {
  Serial.println("ERROR: I2C Bus Timeout. Initiating recovery...");
  setLedColor(ORANGE);
  
  Wire.end();        // Сброс модуля I2C
  delay(10);
  Wire.begin();      // Реинициализация
  
  if (!sensorToF.begin()) {
    Serial.println("CRITICAL: ToF Sensor offline. Switching to Touch control.");
    disableToF = true; 
  }
  logErrorToPDM("I2C_Timeout_ToF");
}

void checkPowerVoltage() {
  int rawAdc = analogRead(PIN_ADC_POWER);
  float voltage = (rawAdc / 1024.0) * 5.0;
  
  if (voltage < 4.5) {
    setCpuFrequencyMhz(80);  
    digitalWrite(PIN_AMPLIFIER_EN, LOW); 
    setLedBlink(YELLOW, 1000); 
    Serial.println("WARNING: Low Power Voltage!");
  }
}
