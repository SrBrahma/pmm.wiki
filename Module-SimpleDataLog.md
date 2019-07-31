_Path to it: selfLib/pmmMain/pmmModules/simpleDataLog_

This is a simple and smart way to save and transmit all the useful system data. It is not very complex (as the Simple in its name suggests), but it's a little painful to write about it.

Just **read** the rocketAvionic Routine and the pda Routine. It's easy to understand how it works, and you WILL agree with me that it isn't that easy to explain. If you want to, feel free to suggest a edit on this page.

***

Here it is a very quick explanation:

## Transmitter
Doesn't necessarily needs to transmit. Is the "Active" unit. Can save its own data to the SD.
The main functions are **init()**, **send()**, **storeOnSd()** and some default **addXYZ()**, which will add variables to the saving/transmitting.

There are also 2 print functions, the **printHeader()**, which prints to the console the names of all the current added variables, and the **printContent()**, which prints all the values of the current added variables. Very useful to know the sensors data at real time.

The data is stored as a .csv . The path will be:

_**PMM/$System_Name$/Session $Session$/_self/simpleDataLog.csv**_

Will also write on a backup file, by default. Same path, but the filename is simpleDataLogBckup.csv .


## Receiver
Listens to the specified address and saves the received data on the SD. Is the "Passive" unit.

The main functions are **init()**, **receivedPacket()** and **storeOnSd()**.

There are also the functions **getVarIndex()**, **getVarIndex()** and **getVar_$type$()**. Read how to use them on receiver.h or on pda Routine code.
The received data is stored also in a .csv . The path will be:

_**PMM/$System_Name$/Session $Session$/$Tx_Address$/Session $Tx_Session$/simpleDataLog.csv**_

Will also write a backup file by default.