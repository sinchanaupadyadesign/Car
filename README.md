#define BLYNK_TEMPLATE_ID "YOUR_TEMPLATE_ID"
#define BLYNK_TEMPLATE_NAME "WiFiCar"
#define BLYNK_AUTH_TOKEN "YOUR_AUTH_TOKEN"

#include <ESP8266WiFi.h>
#include <BlynkSimpleEsp8266.h>

char ssid[] = "POCO X3"; //Replace with wifi name
char pass[] = "11111111"; //Replace with wifi password

#define IN1 D1
#define IN2 D2
#define IN3 D5
#define IN4 D6

void setup()
{
  Serial.begin(9600);

  pinMode(IN1, OUTPUT);
  pinMode(IN2, OUTPUT);
  pinMode(IN3, OUTPUT);
  pinMode(IN4, OUTPUT);

  stopCar();

  Blynk.begin(BLYNK_AUTH_TOKEN, ssid, pass);
}

void loop()
{
  Blynk.run();
}

// Forward Button (Virtual Pin V0)
BLYNK_WRITE(V0)
{
  if(param.asInt() == 1)
    forward();
  else
    stopCar();
}

// Backward Button (V1)
BLYNK_WRITE(V1)
{
  if(param.asInt() == 1)
    backward();
  else
    stopCar();
}

// Left Button (V2)
BLYNK_WRITE(V2)
{
  if(param.asInt() == 1)
    left();
  else
    stopCar();
}

// Right Button (V3)
BLYNK_WRITE(V3)
{
  if(param.asInt() == 1)
    right();
  else
    stopCar();
}

void forward() {
  digitalWrite(IN1, HIGH);
  digitalWrite(IN2, LOW);
  digitalWrite(IN3, HIGH);
  digitalWrite(IN4, LOW);
}

void backward() {
  digitalWrite(IN1, LOW);
  digitalWrite(IN2, HIGH);
  digitalWrite(IN3, LOW);
  digitalWrite(IN4, HIGH);
}

void left() {
  digitalWrite(IN1, LOW);
  digitalWrite(IN2, HIGH);
  digitalWrite(IN3, HIGH);
  digitalWrite(IN4, LOW);
}

void right() {
  digitalWrite(IN1, HIGH);
  digitalWrite(IN2, LOW);
  digitalWrite(IN3, LOW);
  digitalWrite(IN4, HIGH);
}

void stopCar() {
  digitalWrite(IN1, LOW);
  digitalWrite(IN2, LOW);
  digitalWrite(IN3, LOW);
  digitalWrite(IN4, LOW);
}
