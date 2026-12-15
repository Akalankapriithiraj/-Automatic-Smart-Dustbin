# -Automatic-Smart-Dustbin
An Arduino-based Smart Dustbin that automatically opens its lid when a person or object approaches. The system uses an ultrasonic sensor to detect nearby objects and a servo motor to control the dustbin lid.


# 🗑️ Automatic Smart Dustbin

An Arduino-based Smart Dustbin that automatically opens its lid when a person or object approaches. The system uses an ultrasonic sensor to detect nearby objects and a servo motor to control the dustbin lid.

## 📌 Project Overview

Traditional dustbins require users to touch the lid manually. This can be inconvenient and may increase the spread of germs through frequent contact.

The **Automatic Smart Dustbin** is designed to provide a more convenient and hygienic waste disposal experience.

When a person brings their hand near the dustbin, the ultrasonic sensor detects the object. The Arduino processes the sensor reading and activates the servo motor to open the lid automatically. After a short delay, the lid closes automatically.

## 🎯 Project Objectives

- Develop a touchless waste disposal system.
- Reduce the need for physical contact with the dustbin.
- Improve convenience and hygiene.
- Use an ultrasonic sensor for object detection.
- Automatically control the dustbin lid.
- Demonstrate practical applications of embedded systems.

## ⚙️ Main Features

- Automatic lid opening.
- Touchless object detection.
- Ultrasonic distance measurement.
- Servo motor-controlled lid.
- Automatic lid closing.
- Low-cost and simple design.
- Arduino-based control system.

## 🛠️ Hardware Components

| Component | Purpose |
|---|---|
| Arduino UNO | Main controller |
| HC-SR04 Ultrasonic Sensor | Detects nearby objects |
| Servo Motor (SG90/MG996R) | Opens and closes the lid |
| Dustbin | Waste collection container |
| Jumper Wires | Electrical connections |
| Breadboard | Circuit connections |
| Power Supply | Supplies power to the system |

## 🔄 Working Principle

1. The system starts when the power supply is connected.
2. The ultrasonic sensor continuously measures the distance of nearby objects.
3. When a person's hand approaches within the predefined detection range, the sensor sends a signal to the Arduino.
4. The Arduino processes the distance measurement.
5. The servo motor rotates and opens the dustbin lid.
6. The lid remains open for a few seconds.
7. The servo motor returns to its original position and closes the lid.
8. The system continues monitoring for the next object.

## 📊 System Block Diagram

```text
       Object / Human Hand
                |
                v
      Ultrasonic Sensor
             HC-SR04
                |
                v
           Arduino UNO
                |
                v
           Servo Motor
                |
                v
       Automatic Dustbin Lid
         (Open / Close)
```

## 🔌 Technologies Used

- Arduino Programming (C/C++)
- Embedded Systems
- Ultrasonic Sensor Technology
- Servo Motor Control
- Electronics and Hardware Design

## 💰 Estimated Project Cost

| Component | Estimated Cost (LKR) |
|---|---:|
| Arduino UNO | 1,500–2,850 |
| HC-SR04 Sensor | 400–800 |
| Servo Motor | 450–1,500 |
| Dustbin | 1,000–2,500 |
| Jumper Wires and Breadboard | 500–1,000 |
| Power Supply | 500–1,000 |
| **Estimated Total** | **4,350–9,650** |

*Note: Prices are approximate and may vary depending on the supplier and component quality.*

## 🧪 Testing

The system can be tested using the following scenarios:

- Bring a hand close to the sensor.
- Check whether the lid opens automatically.
- Remove the hand and check whether the lid closes.
- Test different detection distances.
- Test repeated opening and closing.
- Check the servo motor response and power stability.

## 🚀 Future Improvements

- Add an ultrasonic sensor to measure the dustbin fill level.
- Send a notification when the dustbin becomes full.
- Add Wi-Fi connectivity using ESP8266 or ESP32.
- Develop a mobile application to monitor the dustbin.
- Add automatic waste-level monitoring.
- Use a rechargeable battery system.
- Add a solar-powered charging option.

## ⚡ Advantages

- Reduces physical contact.
- Provides convenient waste disposal.
- Improves everyday hygiene.
- Simple and affordable design.
- Easy to operate and maintain.
- Suitable for homes, offices, hospitals, and public places.

## ⚠️ Limitations

- Requires a suitable power supply.
- Sensor readings may be affected by the environment.
- Servo motor movement depends on the lid's weight.
- Regular cleaning and maintenance are required.

## 👨‍🎓 Project Information

**Project Name:** Automatic Smart Dustbin

**Project Category:** IoT / Embedded Systems / Hardware

**Microcontroller:** Arduino UNO

**Sensor:** HC-SR04 Ultrasonic Sensor

**Actuator:** Servo Motor

**Project Type:** University Academic Project

**Status:** Prototype Development

## 📄 License

This project is developed for educational and academic purposes. You may use and modify the design for learning and research with appropriate attribution.

---

⭐ If you find this project interesting, consider giving this repository a star!
