## HC05 & HC06 Bluetooth Modules   
The major difference between these models is that HC05 is a "Classic" Bluetooth (BT) device based module, while the HC06 is a BLE (Bluetooth Low Energy) based module. Classic bluetooth devices require a 4 digit pin code when you pair for the first time and use more power. BLE devices may or may not require a pin code to pair; most modern BLE devices do not require a pin code to pair. 

### BT Terms   
* Pairing : When two BT devices communicate for the first time, and store each other's information. Think of it like meeting someone and asking for their number.
* Connecting : Connection is when the two, or more, BT devices are actively communicating. e.g. Now that two people have they're numbers, they're actually on the phone to talk.  
* Disconnecting : When the connection between BT devices has ended. e.g. Hanging up the phone.   
   > NOTE : There are multiple reasons as to why disconnection can happen i.e. signal loss, interference, manual disconnect, etc.   
* Deleting : Most phones provide the option to "Forget" a BT device, this is the act of deleting that devices information from memory. e.g. Deleting that person's number.   

### Wiring   
1. There are a lot of sites that suggest using a voltage divider circuit to drop the 5V logic output from the Arduino's pin down to 3.3V, but I have not seen this cause an issue with the Arduino Pro Mini, Nano, or Uno models. 
2. To configure the BT Device (e.g. name, baudrate, etc) the device must be placed into AT Mode. :   
   1. Wire the BT VCC - > Arduino VCC, BT GND -> Arduino GND, BT RX -> Arduin RX, BT TX -> Arduino TX.   
   2. Remove the RX/TX connection temporarily, upload an empty sketch to the arduino, then restore the RX/TX connections.
      > NOTE : Never program the arduino while the main RX/TX pins are connected to the BT module as it may cause damage.  
   3. If there is a button on the BT module, disconnect the ground pin, hold the button and while holding it reconnect the ground pin.   
   4. The BT Module will be in AT Mode if the LED is flashing slowly (2s frequency) as opposed to the normal quick flashing.   
3. Once in AT Mode, open the arduino IDE's serial monitor and set the baud rate to 38400 (default baudrate) and the output to "Both NL & CR". Type in "AT" to the message area of the serial moniter and hit the "Enter" key to send the message. The BT Module should respond with "OK".   
   > NOTE : There is something weird about the timing of these serial port settings. Be sure to follow this order as you will not get a response if the serial monitor hasn't registered the changes.    
4. The following commands can be used to configure the BT module:
   #### READ:
      _// Check the connection._   
      AT   
      _// See default name_   
      AT+NAME   
      _// Wee default address_   
      AT+ADDR   
      _// See version_   
      AT+VERSION   
      _// See baudrate_   
      AT+UART   
      _// See role of bt module(1=master/0=slave)_   
      AT+ROLE   
      _// Reset and exit AT mode_   
      AT+RESET   
      _// Restore factory settings_   
      AT+ORGL   
      _// see default password_   
      AT+PSWD  
   #### WRITE   
   - AT+NAME=SomeName   
   - AT+UART=9600,0,0
   - AT+PSWD=1111
5. Once your configuration is complete, the BT module can be reset and the RX/TX pins can be swapped for normal communication.    