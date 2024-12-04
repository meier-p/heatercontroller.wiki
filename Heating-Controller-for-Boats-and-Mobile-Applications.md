**Heating Controller for Boats and Mobile Applications**
========================================================

A modular and customizable controller designed to manage heating systems on **boats, caravans, mobile homes**, or any application where a single air heating unit distributes heat to multiple zones. The system supports independent **monitoring and regulation** of temperature across zones, integration with **OpenPlotter/Signal K**, **Node-RED** (using Signal K or MQTT), and all **NMEA 2000 marine chart plotters** (currently via Signal K) for monitoring and operation. It offers expandability for future enhancements, including remote control and monitoring over the internet.

* * * * *

**Motivation**
--------------

The development of this controller was driven by several challenges associated with the existing heating system on a boat:

1.  **Limited Temperature Control:**

    -   The boat's heating system uses a single temperature sensor located in an inconvenient position within the cabin, which is divided into multiple zones (underfloor cabin, main cabin, cockpit, and bathroom).
    -   This setup does not allow for independent zone control, resulting in uneven heating---some areas become overly warm while others remain cold.
2.  **Inefficient Frost Protection:**

    -   The boat remains in the water during winter, requiring effective frost protection for critical components.
    -   The existing **Eberspächer EasyStart Web** controller only allows a minimum temperature setting of 8°C (46°F), leading to excessive fuel consumption.
    -   There is no option to maintain temperatures just above freezing (e.g., 4°C or 39°F) to conserve fuel while ensuring frost protection.
3.  **Limitations of Existing Controllers:**

    -   The EasyStart Web controller requires an expensive subscription and offers limited functionality.
    -   It does not provide reliable long-term operation for frost protection during winter months without manual intervention.
4.  **Need for Zone-Specific Heating:**

    -   Different zones have varying heating needs (e.g., the cockpit may need heating while the main cabin is warm enough).
    -   Overheating certain areas like the bathroom reduces comfort and wastes energy.
5.  **Technological Exploration:**

    -   The project also serves as a platform to experiment with new technologies, such as the Canvas mode of ChatGPT, and to test it as a pair-programming tool.

**Objective:** To develop a controller that addresses these challenges, enhances passenger comfort, improves heating efficiency, and provides remote control and monitoring capabilities over the internet.

* * * * *

**Note:** This project is a private initiative and is not intended for commercial or production use. It is currently in the **alpha stage**, still has a lot of "quick and dirty" code, and is under active development. This is my **first big ESP32 project** and includes hardware development and custom electronics. I'm by no means an expert in microcontrollers or electronics, and therefore using this could cause fire hazards or severe damage.

**Disclaimer:** If you are an expert, I'm very grateful to learn about any poor or dangerous design choices I've made!