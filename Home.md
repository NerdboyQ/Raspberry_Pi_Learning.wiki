# The Code in this Repository is being used as I Learn more about the Raspberry Pi

#### The learning will be compiled by documented my headaches and hiccups while developing projects and or
general programming practice.

### VNC View dimensions:
* In the `/boot/config.txt file` uncomment to force a console size. By default it will be display's size minus overscan.   
```
framebuffer_width=1900
framebuffer_height=1024
```   

## Map Network Drive

1. Install samba & samba-common-bin   
   `sudo apt-get install samba samba-common-bin`   
2. After that is successfull, the samba config file will need to be update (create a backup just in case):   
   `cp /etc/samba/smb.conf /etc/samba/smb.old`
   `vim /etc/samba/smb.conf`
3. In the config file under Authentication enter the following:   
   a. Set the security to the user level   
   `security = user`   
   b. Under "Share Definitions" change read only parameter:     
   `read only = no`   
   c. save and close      
4. Set the network password:   
   `sudo smbpasswd -a pi`   
   > NOTE: Enter the password when prompted.
5. Reboot he pi to register the changes:    
   `sudo reboot now`
