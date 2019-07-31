## Routine
The PMM can be anything you want. It is basically a very simple Operational System. But, it is a **Rocket Avionic**? It is a **PDA** (a system that receives data from another system, saves and displays it)?

It can be really anything, and will be far easier to program using the PMM. A Routine is exactly this, the specialization, the objective, the goal of the PMM.

Currently, there are 3 Routines: **rocketAvionic**, **pda** and **launchSim**.


***

## Session
Every time the sytem initializes, the sessions increments by 1. So, we can know if the system had rebooted, and the receiver of a telemetry packet can also be aware of it.

It is stored on the EEPROM.


***

## Modules
Special codes that will usually uses the SD card and the Telemetry. If uses the Telemetry, it will have a specific Port (https://en.wikipedia.org/wiki/Port_(computer_networking)).

SimpleDataLog is the only Module right now. On the past, DataLog, DataLogInfo and MessageLog also existed, but I removed them to make the code simpler to my coworkers (as stated many times in this Wiki).

Don't confuse the "Modules" term with a IMU module or a radio module. I simple couldn't think a better name for it (hmm... maybe Application? Or... App?! Maybe Program?.). On the past, I called them Packages instead. Bad, bad name.

***

## Extra Codes
Codes designed to be runned on a debug mode: to calibrate sensors, format the SD card, benchmark something, test another thing...

Enable them at pmmConsts.h .

***

