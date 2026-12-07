# ASAR Software Team — Practical Task 01
## HC-SR04 Ultrasonic Sensor with ESP32

**Task ID:** ASAR-SW-PT-01  
**Task Type:** Practical Hardware/Software Integration  
**Status:** Functional test completed; accuracy measurements pending  
**Board:** ESP32 Dev Module (confirm exact board variant before reuse)

## 1. Objective
Connect one HC-SR04 ultrasonic sensor to an ESP32, measure the Echo pulse duration, calculate distance in centimeters, and display readings in the Arduino IDE Serial Monitor.

This task validates the sensor interface only. It does **not** implement obstacle avoidance, motor control, ROS 2, or full robot navigation.

## 2. Components
- ESP32 development board
- HC-SR04 ultrasonic sensor
- 1 × 1 kΩ resistor
- 1 × 2 kΩ resistor
- Breadboard and jumper wires
- USB cable and computer with Arduino IDE

## 3. Wiring

| HC-SR04 | Connection |
|---|---|
| VCC | ESP32 5V/VIN pin (verify the label and board documentation) |
| GND | ESP32 GND |
| TRIG | ESP32 GPIO25 |
| ECHO | Through the voltage divider described below, then to GPIO26 |

### Echo voltage divider
Do **not** connect the HC-SR04 ECHO output directly to an ESP32 GPIO. The HC-SR04 ECHO signal can be 5 V, while ESP32 GPIO operates at 3.3 V logic.

1. HC-SR04 ECHO → 1 kΩ resistor → junction.
2. Junction → ESP32 GPIO26.
3. Junction → 2 kΩ resistor → GND.
4. ESP32 GND and HC-SR04 GND must be connected together.

With 1 kΩ on the upper side and 2 kΩ from the junction to GND, the ideal divider output is approximately 3.33 V from a 5 V input. Actual voltage depends on resistor tolerance and board/sensor behavior.

See `wiring-diagram.png`.

## 4. Software Setup
1. Install/open Arduino IDE.
2. Select the appropriate ESP32 board (the demonstrated setup used **ESP32 Dev Module**).
3. Select the correct serial port.
4. Open `main.ino`.
5. Verify/compile, then upload.
6. Open Serial Monitor and set baud rate to **115200**.

## 5. Expected Output
The Serial Monitor should display lines similar to:

```text
HC-SR04 Distance Measurement Started
Distance: 24.6 cm
Distance: 24.8 cm
```

These are illustrative examples, not recorded accuracy-test results. If no complete Echo pulse is received before timeout, the sketch prints `No Echo - Out of Range`.

## 6. Test Status
The demonstrated setup successfully uploaded and produced changing distance readings in the Serial Monitor when the target/hand position changed. A controlled accuracy test at measured distances (for example 10 cm, 20 cm, and 30 cm) has **not yet been documented**.

Record actual measurements in `test-results.md`. Do not replace blank/pending values with estimates.

## 7. Limitations
- This is a beginner-level single-sensor demonstration.
- `pulseIn()` is blocking while it waits for the pulse/timeout.
- The sketch does not include filtering, multi-sensor scheduling, sensor-fault diagnostics, or robot-level safety logic.
- The timeout and update interval are demonstration settings and may need redesign for the integrated robot.
- HC-SR04 performance depends on target size, angle, surface, environment, and sensor quality.

## 8. ASAR Relevance
This practical validates a basic ultrasonic sensing interface that may later contribute to short-range obstacle detection. Integration into ASAR requires additional work: multi-sensor timing, crosstalk testing, filtering, sensor mounting, communication with the main controller, and system-level validation.

## 9. Files
- `README.md` — task overview and setup
- `main.ino` — Arduino sketch
- `wiring-diagram.png` — connection diagram
- `test-results.md` — test record and pending accuracy table
- `references.md` — technical references

---
**Engineering note:** Treat the exact board pin labels and electrical limits as board-specific. Check the documentation for the ESP32 development board in use before wiring.
