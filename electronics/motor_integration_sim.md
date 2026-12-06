# Программная интеграция логики и симуляция (ИСИТ)

*Примечание: хотя в колонке нет мотора, данный код демонстрирует навыки работы с ШИМ и прерываниями для управления приводами (например, поворотной базой).*

```cpp
// Константы пинов исполнительных механизмов и датчиков положения
const int PIN_MOTOR_PWM = 12;   // ШИМ-управление скоростью двигателя
const int PIN_MOTOR_DIR = 14;   // Направление вращения
const int PIN_LIMIT_TOP = 26;   // Датчик верхнего крайнего положения
const int PIN_LIMIT_BTM = 27;   // Датчик нижнего крайнего положения

void setup() {
  Serial.begin(115200);
  pinMode(PIN_MOTOR_PWM, OUTPUT); pinMode(PIN_MOTOR_DIR, OUTPUT);
  pinMode(PIN_LIMIT_TOP, INPUT_PULLUP); pinMode(PIN_LIMIT_BTM, INPUT_PULLUP);
}

void loop() {
  bool isTopReached = (digitalRead(PIN_LIMIT_TOP) == LOW); // Срабатывание концевика
  
  if (isTopReached) {
    analogWrite(PIN_MOTOR_PWM, 0); // Аварийный останов
    Serial.println("ВНИМАНИЕ: Достигнуто предельное положение. Двигатель заблокирован.");
  } else {
    digitalWrite(PIN_MOTOR_DIR, HIGH); // Движение в рабочем режиме
    analogWrite(PIN_MOTOR_PWM, 180);  // Подача 70% мощности
  }
  delay(50);
}
