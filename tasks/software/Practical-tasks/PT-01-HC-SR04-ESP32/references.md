# References

1. **HC-SR04 Ultrasonic Sensor Module — Product Manual (PDF, hosted by Arduino Content).**  
   https://content.arduino.cc/assets/HCSR04.pdf  
   Used for the sensor pinout, trigger pulse, Echo timing behavior, and basic distance calculation.

2. **Espressif — ESP32 Series Datasheet (PDF).**  
   https://www.espressif.com/sites/default/files/documentation/esp32_datasheet_en.pdf  
   Used for ESP32 electrical characteristics and GPIO logic-level constraints. Check the exact chip/module and development-board documentation used in your build.

3. **Arduino Language Reference — `pulseIn()`.**  
   https://docs.arduino.cc/language-reference/en/functions/advanced-io/pulseIn/  
   Used for pulse-width measurement behavior, timeout, return value, and microsecond timing.

4. **Espressif — ESP32-DevKitC-1 Documentation.**  
   https://documentation.espressif.com/projects/arduino-esp32/en/latest/boards/ESP32-DevKitC-1.html  
   Useful board-specific pin reference. Confirm whether the physical board in this practical is this exact DevKitC revision before relying on its pinout.

## Reference-use note
The HC-SR04 is commonly specified with a 5 V Echo output. The ESP32 uses 3.3 V GPIO logic, so the Echo line is reduced using the documented 1 kΩ / 2 kΩ divider in this practical. Always verify electrical limits against the exact board and sensor documentation.
