_Path to it is selfLib/pmmMain/pmmTelemetry_

The system only allows the RFM95W radio module, but won't be too hard to allow other modules.

Uses the RadioHead library (https://www.airspayce.com/mikem/arduino/RadioHead), and it was changed a bit, to remove those bad default headers it add. Also, to allow the validation of the received packet using the PMM Neo Protocol, a simple but very useful protocol I made for the PMM.

***

![PMM Telemetry Basic Format](https://i.imgur.com/zqwrjod.png)

***

![PMM Neo Protocol](https://i.imgur.com/dsJdXYs.png)

***

![SimpleDataLog](https://i.imgur.com/xZD9Aqg.png)

_That's why both Transmitter and Receiver of SimpleDataLog needs to have the same addXYZ() and in the same order._


