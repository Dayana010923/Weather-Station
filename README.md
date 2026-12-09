# Weather-Station
Weather Station using Arduino Uno, DHT22 and I2C LCD.

Weather Station Project

Introduction:
This project is a simulated weather station developed using Arduino Uno, DHT22 temperature and humidity sensor, and a 16x2 I2C LCD.

Project Components:

- Arduino Uno
- DHT22 Sensor
- I2C LCD Display
- Wokwi Simulation

Project Features:

- Measures temperature.
- Measures relative humidity.
- Displays readings on an LCD.
- Detects invalid sensor readings.
- Sends data to the Serial Monitor.

System Logic:

The DHT22 sensor collects temperature and humidity data. Arduino Uno processes the readings and checks whether they are valid. If the readings are valid, they are displayed on the LCD. Otherwise, the display shows “Sensor error”.

Data:

The project uses CSV format for data logging. Sample data and demonstration graphs are included.

Simulation:

Open Weather Station in Wokwi:
https://wokwi.com/projects/482770972669670401
