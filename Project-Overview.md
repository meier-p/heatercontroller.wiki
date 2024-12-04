**Project Overview**
--------------------

The Heating Controller is a versatile system that:

-   Enables **independent monitoring and regulation** of temperature in multiple zones.
-   Provides **efficient frost protection** functionalities.
-   Integrates with popular systems like **OpenPlotter/Signal K**, **Node-RED**, and **NMEA 2000 chart plotters** for monitoring and control.
-   Offers **remote access and control** over the internet using existing Wi-Fi connections.
-   Ensures **modularity and expandability** for future requirements.
-   Can be adapted for use in **caravans, mobile homes, and other applications** with similar heating setups.

* * * * *

**Features**
------------

### **1\. Independent Monitoring and Control of Temperature**

-   **Monitor and Regulate:** Continuously monitor and adjust the temperature in different zones (e.g., cabin, bathroom, cockpit, underfloor cabin).
-   **Servo-Controlled Air Outlets:**
    -   **Design Status:** The servo control logic is complete, but the physical valves need to be designed and 3D-printed.
    -   **Available Designs:** While several designs are available on platforms like Thingiverse and Printables, they often do not fit the duct sizes commonly used in automotive or maritime environments.
    -   **Space Constraints:** Valves need a very small form factor due to tight installation spaces.
    -   **Material Considerations:**
        -   Must be printed in **ABS** or other materials with sufficient glass transition temperature to withstand heating system temperatures.
        -   Users can utilize manufacturing services like **PCBWay** or print farms if their printer is unsuitable.
    -   **Future Enhancements:**
        -   Option to add a **temperature sensor** within the valve to verify if the heater is functioning correctly or has entered an error state.

### **2\. Efficient Frost Protection**

-   **Maintain Low Temperatures:** Keep temperatures just above freezing (e.g., 4°C or 39°F) to save fuel while protecting the boat.
-   **Automated Activation:** The controller activates the heater based on temperature readings from critical areas.
-   **Hysteresis Function:**
    -   **Purpose:** Prevents frequent toggling of the heater due to minor temperature fluctuations.
    -   **Customization:** Hysteresis thresholds can be configured in the code to ensure consistent operation and prevent wear on the heating system.

### **3\. Integration with Signal K, Node-RED, and Chart Plotters**

-   **Data Visualization:**
    -   **Node-RED Dashboard:** Displays all current data, including temperature, pressure, and system statuses.
    -   **Chart Plotters:** Data is integrated into the NMEA 2000 network via Signal K, allowing display on standard marine chart plotters (e.g., Simrad EVO NSS3).
    -   **Historical Data:** Provides access to historical data for analysis and trend tracking.
-   **System Control:**
    -   **Heater Control:** Turn the heater on or off manually.
    -   **Automation Toggle:** Enable or disable automatic temperature regulation for individual zones.
    -   **Valve Modes:** Switch between different valve operation modes (e.g., fully open/closed, proportional).
    -   **Heater Status Monitoring:** Monitor the operational status of the heater.
-   **Data Exchange:**
    -   **MQTT Communication:** Uses MQTT for data transmission between the controller and Signal K server.
    -   **NMEA 2000 Integration:** Signal K will automatically forward all data to your NMEA 2000 network (if you have an interface like PiCAN-M). You will be able to use it with your plotter or other NMEA 2000 displays. There is no need to configure names, paths, or PGNs; everything is properly sent from the controller. You can use the values everywhere in OpenPlotter, set alarms for zones, etc.

### **4\. Remote Access and Control**

-   **Internet Connectivity:**
    -   Utilizes the existing Wi-Fi connection on the boat or marina.
    -   Connects with **OpenPlotter** for network integration.
    -   Can use an **MQTT broker in the cloud** for remote control and monitoring.
-   **Firmware Updates:**
    -   **On-Site Updates:**
        -   Performed via **OTA (Over-The-Air)** using Visual Studio Code when on the boat.
        -   The ESP32 does not use router mode.
    -   **Remote Updates:**
        -   Send an MQTT command with a URL, and the controller will download and install the firmware automatically.
-   **Benefit:** Allows for updates and control even when not physically present on the boat.

### **5\. Emulation of Heater Temperature Sensor**

-   **Heater Compatibility:** Designed for heaters like the **Eberspächer Airtronic**.
-   **MCP41HV51 Usage:**
    -   The controller uses the **MCP41HV51** digital potentiometer to emulate the heater's standard temperature sensor.
    -   The **MCP41** is available in different resistance values and can be swapped as needed without other adjustments.
-   **Temperature Emulation Logic:**
    -   The controller sends the **lowest temperature** of all zones that are **below their target temperature**.
    -   If no zone is below target, it emulates the temperature of the **first zone** as a fallback.
-   **Purpose:**
    -   The Airtronic heater adjusts its heat output based on the difference between its target temperature and the measured temperature.
    -   **Current Operation:**
        -   The target temperature is set using the physical controller or the EasyStart Web app.
        -   It needs to be set to a value that makes sense for the current operational mode.
    -   **Planned Improvement:**
        -   Set the heater's target temperature to a high value (e.g., 30°C).
        -   Implement logic to emulate a calculated temperature reflecting an appropriate temperature difference, allowing for more precise control of the heater's output.

### **6\. Power Management**

-   **Dedicated Servo Power Supply:**
    -   Servos are powered using a **2A power supply** on the PCB, providing a constant **5.5V** output.
    -   **Reasoning:**
        -   There are no affordable 12V servos suitable for this application (a 2kg servo is appropriate).
        -   A wide range of 5.5V servos are available.
-   **Controller Power Supply:**
    -   The controller is powered using the **12V power system** commonly used in maritime and automotive environments.
    -   **Voltage Fluctuations:**
        -   These systems don't provide a constant 12V supply; voltage can vary when the battery is charging or under heavy load.
    -   **Solution:**
        -   The selected power supply provides a constant **5.5V** on an input voltage of **7-20V** to prevent damage to the controller or other electrical components.
        -   Lab-tested to confirm reliability.

### **7\. Expandability**

-   **Sensor Support:**
    -   **Additional Sensors:** Easy integration of new sensors (I2C, SPI, OneWire) due to modular code and hardware design.
    -   **I2C Connector:** A hardware connector for future I2C sensor integration is already on the PCB.
    -   **Future Possibilities:**
        -   Add a display and buttons using I2C.
-   **Heating System Compatibility:**
    -   **Alternative Systems:** Can be adapted to other heating systems beyond the Eberspächer Airtronic.
    -   **Resistance Range Configuration:** Users can adjust the emulated temperature sensor's resistance range to match different heaters.
    -   **User Calibration:** The code includes functionality for manually adjusting and testing the resistance to ensure compatibility.
