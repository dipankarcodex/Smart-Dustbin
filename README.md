# Smart-Dustbin
📌 Overview
The Smart Dustbin is an automated waste disposal system designed to promote hygiene and modern waste management. The project uses an ultrasonic sensor to detect the presence of a hand near the dustbin and an ESP8288 microcontroller to control a servo motor that automatically opens and closes the lid.
This touchless mechanism helps reduce the spread of germs and demonstrates the practical application of embedded systems and automation.
✨ Features
Touchless dustbin operation
Ultrasonic-based hand detection
Automatic lid opening and closing
Low-cost and compact design
Suitable for smart homes and public hygiene systems
🧰 Components Used
🔌 Electronics
ESP8288 microcontroller
HC-SR04 ultrasonic sensor
SG90 servo motor
Jumper wires
External 5V power supply (for servo)
🏗 Structure
Cardboard dustbin body
Cardboard lid
Glue / tape
🔧 Wiring Connections
⭐ HC-SR04
Pin
Connection
VCC
ESP 5V
GND
Common GND
TRIG
D5
ECHO
D6 (via voltage divider recommended)
⭐ Servo Motor
Wire
Connection
Red
External +5V
Brown
Common GND
Yellow
ESP D4
👉 All grounds must be connected together (common ground).
⚠️ Voltage Divider (Recommended)
To protect the ESP8288 from 5V logic:
1kΩ between ECHO and D6
2kΩ between D6 and GND
💻 Software
Arduino IDE
ESP8266 Board Package
Board selection: Generic ESP8266 Module
🚀 Working Principle
Ultrasonic sensor measures distance to detect hand presence.
When distance falls below threshold (~15 cm), ESP8288 triggers servo.
Servo rotates to open lid.
After delay, servo returns to close position.

📂 Code
#include <Servo.h>

Servo lidServo;

#define TRIG D5
#define ECHO D6
#define SERVO_PIN D4

long duration;
int distance;

void setup() {
  pinMode(TRIG, OUTPUT);
  pinMode(ECHO, INPUT);
  lidServo.attach(SERVO_PIN);
  lidServo.write(0);
}

void loop() {

  digitalWrite(TRIG, LOW);
  delayMicroseconds(2);
  digitalWrite(TRIG, HIGH);
  delayMicroseconds(10);
  digitalWrite(TRIG, LOW);

  duration = pulseIn(ECHO, HIGH);
  distance = duration * 0.034 / 2;

  if(distance > 0 && distance < 15){
    lidServo.write(90);
    delay(3000);
    lidServo.write(0);
  }

  delay(200);
}



🎯 Applications
Smart homes
Public sanitation systems
Hospitals
Schools and offices
IoT-based waste management research.


🤝 Contribution
Contributions and improvements are welcome.


📜 License
This project is open-source and free to use for educational purposes.
