-   **Humidity and Mold Prevention:**

    -   Implement automated humidity control to prevent mold growth.
    -   Integrate humidity sensors for real-time monitoring.
-   **Alarm Notifications:**

    -   Send alerts to mobile devices when temperatures fall below critical thresholds.
-   **Boat Mode Integration:**

    -   Automatically adjust heating based on boat status (e.g., turn off heater when the boat is moving).
-   **Enhanced Calibration:**

    -   Develop a wizard or user interface for guided calibration of sensors and valves.
-   **Configuration Interface:**

    -   Implement an interface (or Node-RED dashboard) for configuration, with settings stored persistently on the controller.
-   **Failsafe Mechanisms:**

    -   Improve error detection and handling, especially for heater errors that are not indicated by the Airtronic's LED.
-   **CAN Protocol Support:**

    -   Integrate heating systems that use the CAN protocol for control and data exchange.
-   **Remote Control of Additional Appliances:**

    -   Use control relays for water boilers or other appliances that would benefit from remote access.
    -   Enable control via interfaces like the chart plotter.
-   **Air Inlet Selection:**

    -   Ability to select the air inlet of the heater between outside air (fresh air) or inside air (recirculation) for better efficiency and faster heating.
-   **Temperature Sensors in Valves:**

    -   Enhance control by calculating valve positions based on the actual hot air temperature provided by the heater.
    -   Implement failsafes to detect heater errors and automatically attempt restarts.
-   **Security Enhancements:**

    -   Incorporate security measures for network communication, especially for remote access.
-   **Data Logging and Analysis:**

    -   Implement historical data logging for performance analysis and optimization.