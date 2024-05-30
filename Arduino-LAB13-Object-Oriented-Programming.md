In the procedural code version, the program is structured around functions and global variables to control the robot. Let's analyze the procedural code step by step:
Procedural Programming version
```cpp
#include <Arduino.h>

const int trigger_pin = 14;
const int echo_pin = 15;
const int left_sensor_pin = 3;
const int right_sensor_pin = 2;

const int motor1_pwm_pin = 10;
const int motor1_dir_pin = 12;
const int motor2_pwm_pin = 11;
const int motor2_dir_pin = 13;

const int pwm_frequency = 1000;

void setup() {
  pinMode(trigger_pin, OUTPUT);
  pinMode(echo_pin, INPUT);
  pinMode(left_sensor_pin, INPUT);
  pinMode(right_sensor_pin, INPUT);

  pinMode(motor1_pwm_pin, OUTPUT);
  pinMode(motor1_dir_pin, OUTPUT);
  pinMode(motor2_pwm_pin, OUTPUT);
  pinMode(motor2_dir_pin, OUTPUT);

  // Set PWM frequency for motors
  ledcSetup(0, pwm_frequency, 16);
  ledcAttachPin(motor1_pwm_pin, 0);
  ledcAttachPin(motor2_pwm_pin, 1);
}

float measureDistance() {
  digitalWrite(trigger_pin, LOW);
  delayMicroseconds(2);
  digitalWrite(trigger_pin, HIGH);
  delayMicroseconds(10);
  digitalWrite(trigger_pin, LOW);

  unsigned long pulse_width = pulseIn(echo_pin, HIGH, 30000);  // 30ms timeout (max range)
  float distance = pulse_width * 0.034 / 2;  // Speed of sound = 0.034 cm/us
  return round(distance);
}

void motorsSpeed(int left_wheel_speed, int right_wheel_speed) {
  // Control direction
  digitalWrite(motor1_dir_pin, left_wheel_speed > 0 ? HIGH : LOW);
  digitalWrite(motor2_dir_pin, right_wheel_speed > 0 ? HIGH : LOW);

  // Set PWM duty cycle
  int left_speed = constrain(abs(left_wheel_speed), 0, 100);
  int left_duty_cycle = map(left_speed, 0, 100, 0, 65535);
  ledcWrite(0, left_duty_cycle);

  int right_speed = constrain(abs(right_wheel_speed), 0, 100);
  int right_duty_cycle = map(right_speed, 0, 100, 0, 65535);
  ledcWrite(1, right_duty_cycle);
}

int getTracking() {
  int left = digitalRead(left_sensor_pin);
  int right = digitalRead(right_sensor_pin);

  if (left == LOW && right == LOW) {
    return 0;
  } else if (left == LOW && right == HIGH) {
    return 1;
  } else if (left == HIGH && right == LOW) {
    return 10;
  } else if (left == HIGH && right == HIGH) {
    return 11;
  }
}

int generateRandom20() {
  return random(2) ? -20 : 20;
}

void loop() {
  int tracking_state = getTracking();
  float distance_cm = measureDistance();
  delay(10);  // Adjust sleep duration as needed

  if (distance_cm > 3) {
    if (tracking_state == 0) {
      tracking_state = getTracking();
      int speed = generateRandom20();
      motorsSpeed(speed, -speed);  // Turn right
      delay(200);
    } else if (tracking_state == 10) {
      tracking_state = getTracking();
      motorsSpeed(-30, 30);  // Turn right
      digitalWrite(left_led_pin, LOW);
      digitalWrite(right_led_pin, HIGH);  // Turn on right LED
    } else if (tracking_state == 1) {
      tracking_state = getTracking();
      motorsSpeed(30, -30);  // Turn left
      digitalWrite(left_led_pin, HIGH);  // Turn on left LED
      digitalWrite(right_led_pin, LOW);
    } else if (tracking_state == 11) {
      tracking_state = getTracking();
      motorsSpeed(50, 50);  // Move forward
      digitalWrite(left_led_pin, HIGH);  // Turn on left LED
      digitalWrite(right_led_pin, HIGH);  // Turn on right LED
    }
  } else {
    tracking_state = getTracking();
    motorsSpeed(0, 0);  // Turn left
  }
}

```
