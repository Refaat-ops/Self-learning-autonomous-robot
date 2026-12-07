# Test Results — ASAR Practical Task 01

**Task:** HC-SR04 Ultrasonic Sensor with ESP32  
**Date:** ____________________  
**Tester:** ____________________  
**Board/variant:** ESP32 Dev Module (demonstrated selection; record exact physical board variant)  
**Serial baud rate:** 115200

## 1. Functional Test

| Test | Expected result | Observed result | Status |
|---|---|---|---|
| ESP32 detected by Arduino IDE | Board/port available | ESP32 was recognized; board and port selected | PASS |
| Code verification | Sketch compiles | Verify completed successfully | PASS |
| Upload | Sketch uploads to ESP32 | Upload completed successfully | PASS |
| Serial output | Startup message and distance output appear | Serial Monitor showed readings | PASS |
| Response to target movement | Reading changes when target distance changes | Readings changed with hand movement | PASS |

## 2. Accuracy Test

**Important:** The controlled ruler-based measurements have not been supplied yet. Complete this table using actual readings. Take several readings at each distance and record the average if possible.

| Actual distance (cm) | Measured distance (cm) | Absolute error (cm) | Error (%) |
|---:|---:|---:|---:|
| 10 | Pending | Pending | Pending |
| 20 | Pending | Pending | Pending |
| 30 | Pending | Pending | Pending |

Formula:

`Absolute error (cm) = |Measured distance - Actual distance|`

`Error (%) = (Absolute error / Actual distance) × 100`

Example only: if the actual distance is 20 cm and the measured distance is 19.7 cm, the absolute error is 0.3 cm and the percentage error is 1.5%. This is an example calculation, **not** a result from this test.

## 3. Test Conditions
- Target type/surface: ____________________
- Sensor-to-target measurement method: ____________________
- Number of readings per distance: ____________________
- Environment/notes: ____________________

## 4. Issues / Observations
Write any unstable readings, missed echoes, unusual behavior, or wiring changes here:

- ______________________________________
- ______________________________________

## 5. Conclusion
Functional operation was demonstrated: the ESP32 uploaded the sketch and displayed readings that changed when the target position changed. Accuracy is **not yet evaluated** because controlled ruler-based measurements have not been recorded.

Do not mark the accuracy test as PASS until actual measurements have been collected and reviewed.
