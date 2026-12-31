# Smart Battery Management System (Smart-BMS)

An ESP32-based 3S Lithium-ion Battery Monitoring and Management System with IoT integration and MATLAB/Simulink modelling.

## Project Overview

This project focuses on monitoring and analysing a 3S Li-ion battery pack using an ESP32-based embedded system.

The system measures individual cell voltages, pack voltage, current, power and battery temperature. MATLAB/Simulink will be used for battery modelling and SOC estimation.

## Hardware Components

- ESP32 DevKit V1
- 3 × 18650 Li-ion cells
- 3S BMS protection board
- ADS1115 ADC
- INA219 current and power sensor
- DS18B20 temperature sensor
- 0.96-inch OLED display
- Resistive load

## Technologies

- Arduino IDE
- Embedded C++
- MATLAB R2024b
- Simulink
- ESP32 Wi-Fi

## Project Features

- Individual cell voltage monitoring
- Battery pack voltage monitoring
- Charging and discharging current measurement
- Power measurement
- Temperature monitoring
- SOC estimation
- Wireless data monitoring
- Battery modelling and experimental analysis

## Project Status

**Work in Progress**

Hardware integration and voltage measurement calibration have been completed. Charging and discharging experiments, SOC estimation and MATLAB/Simulink modelling are ongoing.

## Repository Structure

- `ESP32/` – ESP32 firmware
- `MATLAB/` – MATLAB and Simulink files
- `Hardware/` – Circuit diagrams and hardware photographs
- `Data/` – Experimental measurements
- `Documentation/` – Project documentation and reports

---
