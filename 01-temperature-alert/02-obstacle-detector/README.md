# Obstacle Detector

An ESP32 based system that detects obstacles in front of it using an ultrasonic sensor.

## How it works
- HC-SR04 sensor sends an ultrasonic pulse and measures the echo time
- Distance is calculated from the echo time
- If an obstacle is closer than 20 cm, the buzzer and LED turn ON
- If the path is clear, both stay OFF

## Components Used
| Component | Purpose |
| --- | --- |
| ESP32 | Main controller |
| HC-SR04 | Ultrasonic distance sensor |
| Buzzer | Alert sound |
| LED | Visual alert |

## Pin Connections
| Component | ESP32 Pin |
| --- | --- |
| HC-SR04 Trig | GPIO 5 |
| HC-SR04 Echo | GPIO 18 |
| Buzzer | GPIO 19 |
| LED | GPIO 2 |

## Why this matters
This is the basic idea behind obstacle avoidance in robots. The same concept is used in autonomous warehouse robots to avoid hitting shelves and people.
