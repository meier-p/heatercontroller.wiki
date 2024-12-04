**Hardware Components**
-----------------------

### **1\. Microcontroller**

-   **YD-ESP32-22 2022-V1.3** (ESP32-S3-DEVKIT-C1 Clone)
    -   **Note:**
        -   This board is **not an exact replica** of the original ESP32-S3-DEVKIT-C1.
        -   It required initial troubleshooting and code adjustments to work properly.
        -   This involved research and help from online resources, but once configured, it operates effectively.
    -   **Pinout Differences:**
        -   If using a different ESP32 controller, adjust the pin configurations in the code accordingly.
    -   **Resources:**
        -   Offers more than sufficient computational power and I/O resources for managing sensors, actuators, and communication interfaces.

### **2\. Sensors**

-   **OneWire Temperature Sensors** (e.g., DS18B20)

    -   **Purpose:** Cost-effective solution for basic temperature measurements.
    -   **Use Cases:** Inside air ducts to verify heated air delivery; areas requiring only temperature data.
-   **DHT22 Sensors**

    -   **Purpose:** Measure temperature and humidity.
    -   **Use Cases:** Ideal for interior spaces for comfort monitoring.
-   **BME680 Sensors**

    -   **Purpose:** Advanced environmental monitoring (temperature, air quality, pressure).
    -   **Interface:** Connected via I2C protocol.
-   **Additional Sensor Support**

    -   **I2C Sensors:**
        -   A hardware connector for future I2C sensor integration is already on the PCB.
        -   Allows for adding displays, buttons, or other peripherals.

### **3\. Actuators**

-   **Servo-Controlled Valves**

    -   **Function:** Control airflow to different zones, providing heating only where needed.
    -   **Design Considerations:**
        -   **Physical Valves:** Need to be designed and 3D-printed to fit specific duct sizes in automotive or maritime environments.
        -   **Space Constraints:** Must have a small form factor due to tight installation spaces.
        -   **Material Requirements:** Must be printed with materials like **ABS** that can withstand high temperatures.
    -   **Future Enhancements:**
        -   **Temperature Sensors in Valves:** Already included in the code. Two features are planned:
            -   **Error Detection:** Check if the heater status (running) is actually true or if it has entered an error state. Errors can occur frequently, but the Airtronic's LED may not switch off in such cases. A failsafe is needed to turn off the heater, wait for some time, and attempt a restart.
            -   **Enhanced Control:** Improve zone heating control by calculating how open the valve should be to maintain the desired temperature, based on the actual temperature of the hot air provided by the heater.
-   **Heater Status Detection**

    -   **Implementation:**
        -   Uses an **optocoupler** to sense if the heater's status LED is on or off.
        -   This method doesn't require a direct connection to the LED; it can also sense signals directly from the heater or a switch.
    -   **Reasoning:**
        -   The Airtronic heater lacks a dedicated status output.
        -   A non-invasive method was desired, and using an optocoupler provides electrical isolation.
        -   Compatible with most systems that have a status LED or an accessible signal.
        -   If not, alternatives include CAN bus integration or measuring the heater's power consumption.
    -   **Isolation and Safety:**
        -   The heater status detection circuit is electrically isolated from the ESP32 using optocouplers.
        -   This ensures that the controller does not interfere with the heater's operation.
-   **Heater Control**

    -   **Method:**
        -   Simulates a short press on the EasyStart Web Module button using an optocoupler.
        -   **Modes Implemented:**
            -   **Toggle Mode:** Operates by toggling the heater state.
            -   **ON/OFF Mode:** Directly turns the heater on or off.
        -   **Configuration:** Modes can be configured in the system settings.
    -   **Isolation and Safety:**
        -   Actuator controls are electrically isolated from the ESP32 using optocouplers.
        -   This isolation is also applied to the heater status detection.

### **4\. Power Supply**

-   **12V Onboard Power Network:**
    -   The controller and actuators operate on the boat's 12V power system.
-   **Voltage Regulation:**
    -   **Fluctuations Handling:**
        -   Maritime and automotive power systems can vary significantly due to charging cycles and load variations.
    -   **Solution:**
        -   A power supply module that provides a constant **5.5V** output from an input voltage range of **7V to 20V**.
        -   Prevents damage to the controller and ensures stable operation.
-   **Dedicated Servo Power Supply:**
    -   **Specifications:**
        -   Provides a constant **5.5V** output.
        -   Handles input voltages from **7V to 20V**.
        -   Rated at **2A** to support multiple servos.
    -   **Isolation:**
        -   Servos are powered separately from the ESP32.
    -   **Software-Based Overload Protection:**
        -   Ensures servos do not exceed power limits and protects the system.

### **5\. Custom PCB**

-   **Current Status:**
    -   Built on a prototyping perfboard (breadboard).
    -   Provides connector terminals for easy connection of sensors and actuators.
-   **Documentation:**
    -   **Circuit Diagrams and Fritzing Files:**
        -   Available for replication or modification.
-   **Future Plans:**
    -   **Custom PCB Design:**
        -   A dedicated PCB will be designed and manufactured via services like PCBWay.
    -   **Protective Enclosure:**
        -   A specialized housing will be designed to protect the PCB and components from environmental factors.

* * * * *

**Software Components**
-----------------------

### **1\. Firmware**

-   **Programming Language:** C++ using the Arduino framework.
-   **Modular Structure:** Clear separation of functions into modules (e.g., sensor modules, communication modules).
-   **Configuration:**
    -   **Configuration Files:**
        -   Configurations are not just in `config.h` but also within individual modules.
        -   Users should check each module for configuration options.
        -   Detailed comments and instructions are provided in the code.
    -   **Pin Assignments:** Adjustable pin configurations to accommodate different hardware setups.
-   **Key Functionalities:**
    -   **Temperature Control Logic:** Implements hysteresis control to prevent frequent heater toggling.
    -   **Servo Control Logic:** Manages the position of servo-driven valves, including proportional and on/off modes.
    -   **Sensor Data Processing:** Reads and processes data from various sensors.
    -   **Communication:** Handles MQTT communication, OTA updates, and integration with external systems.
    -   **Heater Temperature Emulation:** Uses the MCP41HV51 to emulate the heater's temperature sensor based on zone temperatures.
    -   **Heater Control Modes:** Supports both toggle and direct ON/OFF modes for heater operation.

### **2\. Platform**

-   **Development Environment:** PlatformIO with Visual Studio Code.
-   **Configuration File:**
    -   **PlatformIO.ini:**
        -   Contains all necessary build and upload settings.
        -   Lists library dependencies.
        -   Users should refer to the `platformio.ini` file in the repository for the latest configurations.

