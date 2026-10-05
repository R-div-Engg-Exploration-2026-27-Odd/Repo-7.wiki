# Mechanical Clock Mechatronics Project

## Component Identification

| No. | Component | Type | Mechanism / Subsystem | Source |
|---:|---|---|---|---|
| 1 | ESP32 | Electrical | Control mechanism | [Espressif](https://www.espressif.com/en/products/socs/esp32) |
| 2 | Arduino Uno | Electrical | Control mechanism | [Arduino](https://docs.arduino.cc/hardware/uno-rev3/) |
| 3 | Arduino Nano | Electrical | Control mechanism | [Arduino](https://docs.arduino.cc/hardware/nano/) |
| 4 | Raspberry Pi Pico | Electrical | Control mechanism | [Raspberry Pi](https://www.raspberrypi.com/products/raspberry-pi-pico/) |
| 5 | 28BYJ-48 Stepper Motor | Electrical | Motor drive mechanism | [Source](https://randomnerdtutorials.com/esp32-stepper-motor-28byj-48-uln2003/) |
| 6 | NEMA 17 Stepper Motor | Electrical | Motor drive mechanism | [Pololu](https://www.pololu.com/category/120/stepper-motors) |
| 7 | Servo Motor | Electrical | Position-control mechanism | [Adafruit](https://learn.adafruit.com/adafruit-arduino-lesson-14-servo-motors) |
| 8 | DC Gear Motor | Electrical | Rotary drive mechanism | [Pololu](https://www.pololu.com/category/115/25d-metal-gearmotors) |
| 9 | ULN2003 Driver | Electrical | Motor-driving mechanism | [Texas Instruments](https://www.ti.com/lit/ds/symlink/uln2003a.pdf) |
| 10 | A4988 Driver | Electrical | Stepper-drive mechanism | [Pololu](https://www.pololu.com/product/1182) |
| 11 | Motor Power Supply | Electrical | Power mechanism | [Espressif](https://docs.espressif.com/projects/esp-idf/en/latest/esp32/) |
| 12 | Power Switch | Electrical | Power-control mechanism | [Arduino](https://docs.arduino.cc/hardware/) |
| 13 | Push Button | Electrical | User-input mechanism | [Arduino](https://docs.arduino.cc/learn/digital/digital-pins/) |
| 14 | Main Drive Gear | Mechanical | Gear transmission | [HowStuffWorks](https://science.howstuffworks.com/innovation/everyday-innovations/clock.htm) |
| 15 | Pinion Gear | Mechanical | Gear transmission | [Britannica](https://www.britannica.com/technology/gear-machine-component) |
| 16 | Spur Gear | Mechanical | Gear transmission | [Britannica](https://www.britannica.com/technology/gear-machine-component) |
| 17 | Idler Gear | Mechanical | Gear transmission | [Britannica](https://www.britannica.com/technology/gear-machine-component) |
| 18 | Intermediate Gear | Mechanical | Gear transmission | [HowStuffWorks](https://science.howstuffworks.com/innovation/everyday-innovations/clock.htm) |
| 19 | Gear Train | Mechanical | Power transmission | [Britannica](https://www.britannica.com/technology/gear-machine-component) |
| 20 | Hour Gear | Mechanical | Time-display mechanism | [HowStuffWorks](https://science.howstuffworks.com/innovation/everyday-innovations/clock.htm) |
| 21 | Minute Gear | Mechanical | Time-display mechanism | [HowStuffWorks](https://science.howstuffworks.com/innovation/everyday-innovations/clock.htm) |
| 22 | Second Gear | Mechanical | Time-display mechanism | [HowStuffWorks](https://science.howstuffworks.com/innovation/everyday-innovations/clock.htm) |
| 23 | Main Shaft | Mechanical | Rotary transmission | [HowStuffWorks](https://science.howstuffworks.com/innovation/everyday-innovations/clock.htm) |
| 24 | Intermediate Shaft | Mechanical | Rotary transmission | [Britannica](https://www.britannica.com/technology/gear-machine-component) |
| 25 | Hour Shaft | Mechanical | Time-display mechanism | [HowStuffWorks](https://science.howstuffworks.com/innovation/everyday-innovations/clock.htm) |
| 26 | Minute Shaft | Mechanical | Time-display mechanism | [HowStuffWorks](https://science.howstuffworks.com/innovation/everyday-innovations/clock.htm) |
| 27 | Second Shaft | Mechanical | Time-display mechanism | [HowStuffWorks](https://science.howstuffworks.com/innovation/everyday-innovations/clock.htm) |
| 28 | Escape Wheel | Mechanical | Escapement mechanism | [Britannica](https://www.britannica.com/technology/clock/Mechanical-clocks) |
| 29 | Anchor | Mechanical | Escapement mechanism | [Britannica](https://www.britannica.com/technology/clock/Mechanical-clocks) |
| 30 | Pallet | Mechanical | Escapement mechanism | [Britannica](https://www.britannica.com/technology/clock/Mechanical-clocks) |
| 31 | Pendulum | Mechanical | Time-regulation mechanism | [Britannica](https://www.britannica.com/technology/clock/Pendulum-clock) |
| 32 | Pendulum Rod | Mechanical | Pendulum mechanism | [Britannica](https://www.britannica.com/technology/clock/Pendulum-clock) |
| 33 | Pendulum Bob | Mechanical | Pendulum mechanism | [Britannica](https://www.britannica.com/technology/clock/Pendulum-clock) |
| 34 | Pendulum Suspension | Mechanical | Pendulum support | [Britannica](https://www.britannica.com/technology/clock/Pendulum-clock) |
| 35 | Crutch | Mechanical | Escapement–pendulum link | [Britannica](https://www.britannica.com/technology/clock/Mechanical-clocks) |
| 36 | Pivot | Mechanical | Rotary support | [HowStuffWorks](https://science.howstuffworks.com/innovation/everyday-innovations/clock.htm) |
| 37 | Bearing | Mechanical | Shaft-support mechanism | [SKF](https://www.skf.com/group/products/rolling-bearings) |
| 38 | Bushing | Mechanical | Shaft-support mechanism | [SKF](https://www.skf.com/group/products/plain-bearings) |
| 39 | Shaft Coupling | Mechanical | Power transmission | [NPTEL](https://nptel.ac.in/) |
| 40 | Motor Mount | Mechanical | Motor-support mechanism | [Pololu](https://www.pololu.com/) |
| 41 | Gear Support Plate | Mechanical | Gear-support mechanism | [Britannica](https://www.britannica.com/technology/gear-machine-component) |
| 42 | Clock Frame | Mechanical | Structural support | [Britannica](https://www.britannica.com/technology/clock/Mechanical-clocks) |
| 43 | Base Plate | Mechanical | Structural support | [HowStuffWorks](https://science.howstuffworks.com/innovation/everyday-innovations/clock.htm) |
| 44 | Clock Dial | Mechanical | Time-display mechanism | [Britannica](https://www.britannica.com/technology/clock-timepiece) |
| 45 | Hour Hand | Mechanical | Time-display mechanism | [Britannica](https://www.britannica.com/technology/clock-timepiece) |
| 46 | Minute Hand | Mechanical | Time-display mechanism | [Britannica](https://www.britannica.com/technology/clock-timepiece) |
| 47 | Second Hand | Mechanical | Time-display mechanism | [Britannica](https://www.britannica.com/technology/clock-timepiece) |
| 48 | Hand Hub | Mechanical | Hand-mounting mechanism | [HowStuffWorks](https://science.howstuffworks.com/innovation/everyday-innovations/clock.htm) |
| 49 | Setting Mechanism | Mechanical | Time-setting mechanism | [Britannica](https://www.britannica.com/technology/clock/Mechanical-clocks) |
| 50 | Clock Movement | Mechanical | Complete clock mechanism | [Britannica](https://www.britannica.com/technology/clock/Mechanical-clocks) |