## Parts ##

* dc t-motors (4) 
* Raspberry Pi Zero W
* Adafruit DC & Stepper Motor Pi Bonnet
* 32GB MicroSD card
* Mecanum wheels (2 Left, 2 Right)
* Raspberry PiCam v2


## Adafruit Pi Bonnet Setup ##

   1. Follow instructions found [HERE](https://learn.adafruit.com/adafruit-dc-and-stepper-motor-hat-for-raspberry-pi/overview) to install the software tools _(Python)_.    
   2.  Be sure to follow the I2C setup steps [HERE](https://learn.adafruit.com/adafruits-raspberry-pi-lesson-4-gpio-setup/configuring-i2c)
   3. This `sudo apt-get install -y python-smbus` did not work for me, instead I used `sudo pip install smbus2`
   4. I ran into issues detecting the pi bonnet, but going into `/boot/config.txt` and adding this line helped:
      `dtoverlay=i2c-gpio,i2c_gpio_sda=2,i2c_gpio_scl=3,i2c_gpio_delay_us=2,bus=1`
   > NOTE : Not sure, but going into `/etc/modules` and adding this line may habe helped as well: 
            `i2c-bcm2708&nbsp` 
   5. Once the pi bonnet was successfully detected using `sudo i2cdetect -y 1` , it was then possible to test the code below to observe all 4 motors move:    
```
import time
import board
from adafruit_motorkit import MotorKit

kit = MotorKit(i2c=board.I2C())
kit.motor1.throttle = 1.0
time.sleep(1)
kit.motor2.throttle = 1.0
time.sleep(1)
kit.motor3.throttle = 1.0
time.sleep(1)
kit.motor4.throttle = 1.0
time.sleep(1)

kit.motor1.throttle = 0
kit.motor2.throttle = 0
kit.motor3.throttle = 0
kit.motor4.throttle = 0
```

