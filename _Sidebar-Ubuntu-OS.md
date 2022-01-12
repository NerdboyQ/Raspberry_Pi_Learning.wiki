# Why Ubuntu

_The Raspberry Pi 4 has a arm 64-bit architecture, but the basic Pi OS is a 32bit OS. Ubuntu OS is a 64-bit based OS, so 64 bit applications can be used in most cases._   

> NOTE : This wiki was created as there was an error found when attempting to simply install this application and run it: `java.lang.UnsatisfiedLinkError: /usr/lib/aarch64-linux-gnu/liblistSerialsj.so.1.4.0: /usr/lib/aarch64-linux-gnu/liblistSerialsj.so.1.4.0: undefined symbol: sp_get_port_usb_vid_pid`   

### Installing Arduino 64 bit   

1. Go to the [Arduino Site](https://www.arduino.cc/en/software) and download the **Linux
ARM 64 bits** version of Arduino IDE 
2. Open terminal and navigate to your Downloads folder:   
     `cd ~/Downloads`   
3. Extract the files from the downloaded file and then go into that directory to install the IDE:
     ```
     tar -xf arduino-1.8.19-linuxaarch64.tar.xz
     cd arduino-1.8.19/
     sudo ./install.sh
     ```   
4. Install these dependencies; if this isn't done the IDE will always fail to start.
     ```
     sudo apt install libserialport0 patchelf
     sudo patchelf --add-needed /usr/lib/aarch64-linux-gnu/libserialport.so.0 /usr/lib/aarch64-linux-gnu/liblistSerialsj.so.1.4.0 
     ```
5. You can now start the Arduino IDE by typing in Arduino.   
     `arduino`
     > NOTE : You may have to enter your password to open the application as a trusted application. 