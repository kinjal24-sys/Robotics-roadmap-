# Temperature Alert System

An ESP32 based system that monitors temperature and humidity using a DHT11 sensor.

## How it works
- DHT11 reads temperature and humidity every 2 seconds
- Values are printed on the Serial Monitor
- If temperature goes above 35 C, the buzzer turns ON as an alert
- When temperature comes back to normal, the buzzer turns OFF

## Components Used
| Component | Purpose |
| --- | --- |
| ESP32 | Main controller |
| DHT11 | Temperature and humidity sensor |
| Buzzer | Alert sound |

## Pin Connections
| Component | ESP32 Pin |
| --- | --- |
| DHT11 Data | GPIO 4 |
| Buzzer | GPIO 5 |
