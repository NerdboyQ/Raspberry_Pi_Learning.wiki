# Setting up the Pi as a Kiosk [Chromium]   
#### Why?   
* To create a light-weight UI (User Interface) for any pi project   
* Chromium is a common browser for linux that will enable web-design elements for the UI     
* Web-based design instead (html/css/python) of Raw Programming design (python)?    
   1. Less time can be focused on learning about design, while more time can be focused on functionality
   2. In my experience, the web-based design approach will have a better performance
   3. Web-based will make it easy to incorporated css _(cascading style sheet)_ frameworks (i.e. material & bootstrap), <br>
      these are more familiar to common users
* Using Raspberry Pi OS Lite uses much less memory, allowing for more memory to be used for development resources  

#### Hardware Needed
* Raspberry Pi 
   > NOTE: Using a 3B+ or newer will not require a wifi adapter.
* 8GB Micro SD-Card or larger
* Keyboard 
* Monitor (or any tv display w/ an hdmi connection)
* HDMI cable
* 5 Volt, 2.5 Amp, or more power supply 
   * Micro USB connection for any Pi that is older than the Raspberry Pi 4
   * USB-C connector for Raspberry Pi 4
* Laptop/Desktop w/ a Micro SD-Card adapter
   > NOTE : This will be necessary to write the OS (Operating System) to the Pi's Micro SD-Card 

#### Installation Steps
1. Go to the [Raspberry Pi Website](https://www.raspberrypi.org/software/operating-systems/) and download **Raspberry Pi OS Lite**
2. Go to the [Balena Etcher Website](https://www.balena.io/etcher/) and download the software to write the OS to the Micro SD-Card
3. Insert the Micro SD-Card, open the Balena Etcher software, and write the downloaded OS to the Micro SD-Card by selecting the <br>
   inserted card & the downloaded OS zip file.
   > NOTE : The SD-Card should be completely empty and formatted as FAT32 _(MS-DOS on MAC)_.    
4. Once the software has completed writing, remove the Micro SD-Card from the laptop/desktop and insert it into the Raspberry Pi. 
5. Connect the keyboard to the Pi, and connect the display/screen using the HDMI cable, and then power the pi using the power supply.
6. Using `sudo raspi-config` the wifi settings can be setup with the specific home network you have.

#### Extended Wifi Setup   
> NOTE : In some instances users have issues setting up wifi. So here are manual steps to set it up   
1. Start the menu setup with:   
`sudo raspi-config`   
2. Then go to **Localisation Options>WLAN Country** and set the appropriate country for your region.

3. Open the wpa file to set your home/office network and password:
`sudo nano /etc/wpa_supplicant/wpa_supplicant.conf`   
 
   then paste in the following w/ your network credentials then save your updates:
   ```
   ctrl_interface=DIR=/var/run/wpa_supplicant GROUP=netdev
   update_config=1
   country=US

   network={
      ssid="YourWifiNetworkName"
      psk="YourWifiNetworkPassword"
   }
   ```

4. Finally enter the command below to apply the wifi settings:   
   `wpa_cli -i wlan0 reconfigure`

5. To get your ipaddress for your pi, enter the following:   
   `ifconfig wlan0`

#### Python PIP 
Follow the [PIP Install](https://www.raspberrypi.org/documentation/linux/software/python.md) for Raspberry Pi OS Lite as it is not included by default with the non-Desktop OS versions. 

#### Kiosk Setup
1. Run the following commands:   
   `sudo apt-get install update`    
   `sudo apt-get install upgrade`  
   `sudo apt-get install vim`   
   `sudo apt-get install --no-install-recommends xserver-xorg x11-xserver-utils xinit openbox`      
   `sudo apt-get install --no-install-recommends chromium-browser`     
   > NOTE : Be sure to confirm all prompts with _'yes'_
2. Edit the openbox autostart file using vim:
   `sudo vim /etc/xdg/openbox/autostart`   
   
   Add the following lines to the end of the file, then save it and close:   
   ```   
   # To Start: startx

   ## Kiosk System level setup parameters ---------------------
   # disables screen saver after certain time period of inactivity
   xset s off
   # disables black screen after certain time period of inactivity
   xset s noblank
   # disables monitor/screen powerdown after a certain time period of inactivity 
   xset -dpms

   #=============================================================

   ## Chromium Experience parameters ---------------------------
   # removes address bar and sets the starting site to open to google
   chromium-browser --start-fullscreen --disable-infobars --kiosk 'https://www.google.com/'

   #==============================================================
   ```

   > NOTE : To change the startup site change the text between the single quotes under the Chromium Experience parameters line.

3. To setup autologin in console mode: go into `sudo raspi-config` and going to **System Options>Boot / Auto Login>Console Autologin**   
4. To auto start in kiosk mode edit the bash_profile file : `sudo vim ~/.bash_profile` and adding the following lines:   
   ```   
   # auto login to the first terminal instance and then run the startx command
   [[ -z $DISPLAY && $XDG_VTNR -eq 1 ]] && startx  
   ```
5. To start the browser you can use the following command:   
   `startx`  
   > NOTE : There was an issue starting this remotely via an SSH connection, so an alias <br>   
            was created in `~/.bashrc` to attempt the command remotely by adding the following line <br>   
            `alias runkiosk='startx'`
6. To go back into terminal mode press `CTRL+ALT+F2` on the keyboard.
7. To go back into kiosk mode press `CTRL+ALT+F1` on the keyboard.