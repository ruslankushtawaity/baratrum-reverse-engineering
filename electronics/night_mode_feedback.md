# Новый функционал: Ночной режим и Аудио-отклик (ИСИТ)

## Описание фич
1. **Night Dimming:** Снижение яркости светодиодного кольца до 10% с 23:00 до 07:00.
2. **Audio Feedback:** Генерация звукового сигнала 880 Гц (нота Ля) при распознавании жеста.

## Концепт кода (C++)

```cpp
void checkNightMode(int currentHour) {
  const int LED_PIN_PWM = 13;
  if (currentHour >= 23 || currentHour < 7) {
    analogWrite(LED_PIN_PWM, 25); // 10% яркости
    Serial.println("Активирован ночной режим.");
  } else {
    analogWrite(LED_PIN_PWM, 255); // 100% яркости
  }
}

void playGestureBeep() {
  int frequency = 880; // 880 Гц
  int duration = 100;  // 100 мс
  tone(BUZZER_PIN, frequency, duration);
}
