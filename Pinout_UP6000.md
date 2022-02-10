# Pinout

> ![](https://github.com/up-board/up-community/blob/5e060db828f69a319bc8c90b34ee4d38f654fa0f/images/up6000/up%206000%20pinout%20linux.PNG)

***

> **Warning:** **Pin Linux number** for I2C devices depend on kernel configuration. To check your bus numbering go to **I2C Ports**

***


# Accessing the peripherals on the UP Squared 6000
## GPIO 
On UP Squared 6000 at the system start, all the pins in the hat connector are configured in function mode.

So for example the hat pin 3 associated with I2C_SDA function at the start is configured as an I2C channel

You can switch the function after booting accessing the gpio pin using linux sysfs gpio interface. For example the following commands will blink an led connected to pin 13 :
```
 $ sudo -i
 $ cd /sys/class/gpio
 $ echo 216 > export
 $ cd gpio216
 $ echo "out" > direction
 $ watch -n 0.5 'echo 1 > value; sleep 0.5 ; echo 0 > value'
```
after finishing to use the gpio we need to unexport it.
```
 $ echo "in" > direction
 $ cd ..
 $ echo 216 > unexport
```
***

> **Warning:** The current pinctrl driver implementation does not allow to restore a pin in function mode (e.g. UART) once it has been already switched to GPIO mode until the operating system is rebooted.

> **Warning:** When a pin is unexported it retains the last value/direction. So if you don't intend to use the GPIO again better set it to input to protect it from short/electrical problems.

***

The GPIO could also be accessed with RPi numbering so for example we can have done the same example with  
```
 $ sudo -i
 $ cd /sys/class/gpio
 $ echo 27 > export
 $ cd gpio27
 $ echo "out" > direction
 $ watch -n 0.5 'echo 1 > value; sleep 0.5 ; echo 0 > value'
 $ echo "in" > direction
 $ cd ..
 $ echo 27 > unexport
```
Of course, you cannot use a different numbering scheme on the same pin at the same time.

### Interrupts 
Currently interrupts are only supported using the Linux GPIO numbering scheme (e.g. use 432 GPIO number instead of Rpi GPIO number 27).

The most simple way to use interrupts from userspace is to use a userspace software library like mraa

#### Example IRQ test using Python Periphery

1. Download this [file](https://github.com/up-board/up-community/blob/main/scripts/irqtest.zip) and extract it on the board
2. install python3-pip

` sudo apt update && sudo apt install python3-pip`

3. install periphery from pip

` sudo -H pip3 install python-periphery`

4. launch the script

` sudo python3 irqtest.py`

## UART
To identify the TTY device node number in Linux corresponding to a particular hardware UART open a terminal and execute the following command
```
 $ ls /sys/bus/pci/devices/0000\:00\:18.?/dw-apb-uart.*/tty/ | grep tty
 
 /sys/bus/pci/devices/0000:00:18.0/dw-apb-uart.8/tty/:
 ttyS4
 /sys/bus/pci/devices/0000:00:18.1/dw-apb-uart.9/tty/:
 ttyS5
```
The first UART (associated to <b>dw-apb-uart.8</b>) is the uart on the M10 connector, and the one associated with <b>dw-apb-uart.9</b> is the one on the HAT.

So to access the UART on the HAT you have to open the device file '''/dev/ttyS5'''

` sudo screen /dev/ttyS5 115200`

## I2C ports
Similar to UART ports above, I2C device nodes in Linux can be identified as follows:

* i2c_designware.0 -> I2C channel 0 on hat (ID_SD ID_SCL)
```   
 ls /sys/bus/pci/devices/*/i2c_designware.0/ | grep i2c
 i2c-0
```
* i2c_designware.1 -> I2C channel 0 on hat (pin 3,5 on HAT)
```  
 ls /sys/bus/pci/devices/*/i2c_designware.1/ | grep i2c
 i2c-1
```
So the Linux device node for the first i2c channel is /dev/i2c-0

To detect all the peripherals on the first i2c bus do the following
```
 $ sudo apt install i2c-tools
 $ sudo i2cdetect -y -r 0
     0  1  2  3  4  5  6  7  8  9  a  b  c  d  e  f
 00:          -- -- -- -- -- -- -- -- -- -- -- -- -- 
 10: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- 
 20: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- 
 30: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- 
 40: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- 
 50: 50 -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- 
 60: -- 61 -- -- -- -- -- -- -- -- -- -- -- -- -- -- 
 70: -- -- -- -- -- -- -- --
```
### Change I2C clock speed 

Reboot the board and enter the BIOS settings menu.
* During boot, hit **Del** on the USB keyboard.
* Enter the BIOS password at the prompt. [BIOS password]](https://github.com/up-board/up-community/wiki/Firmware#Engineering_BIOS_password)

* Navigate through the following menus
  * CRB Setup
  * CRB Chipset
  * South Cluster Configuration
  * LPSS Configuration

You should now see the I2C configuration menu.
```
 LPSS I2C #1 refers to I2C0 on HAT pins 27,28
 LPSS I2C #2 refers to I2C1 on HAT pins 3,5
```
* To change the speed on I2C1, **select Set LPSS I2C #2 Speed** and press **Enter**.
![](https://github.com/up-board/up-community/blob/main/images/up2/900px-I2C_Speeds_UP2.jpg)


* The 4 speeds listed are:
  * Standard Mode = 100kHz
  * Fast Mode = 400kHz
  * Fast Plus Mode = 1MHz
  * High Speed Mode = 3MHz

* Select the desired speed and press **Enter**.
* Press **F4** to save changes and reboot.

## SPI Ports 
SPI device nodes in Linux can be identified as follows:
```
 
```
### Installing ACPI overrides to enable SPI in userspace 
By default, no SPI device is created for user access by default.
To enable access to SPI from userspace you should add an ACPI override on the kernel


1. Download this [zip file](https://github.com/up-board/up-community/blob/main/driver/spi-enable_up_squared_up_core_plus.zip) and uncompress it.
2. Enter in the extracted directory and type in a terminal:
```
$ chmod +x acpi-add acpi-upgrades install_hooks
$ sudo ./install_hooks && sudo acpi-add spidev*
```
3. Reboot the system

Now you should see the SPI devices under /dev
```
 $ ls /dev/spi*
 /dev/spidev1.0  /dev/spidev1.1
```
## PWM ports 




# LEDs

The UP Squared includes 4 LEDs (0, 1, 2, and 3) on the underside of the board (underneath Ethernet dual port), which are controlled by the pin control FPGA on the board.  As root, you can use the following commands to control the LEDs:
```
 # Turn on the LED 0
 echo 1 > /sys/class/leds/led\:0\:/brightness
 # Turn off the LED 0
 echo 0 > /sys/class/leds/led\:0\:/brightness
```
For other LEDs, replace "0" with "1", "2" or "3" in the commands above.

# Watchdog
The iTCO Watchdog is implemented on UP Squared since [BIOS](https://github.com/up-board/up-community/wiki/Firmware) 4.6.

To check the device, follow the instructions in [Ubuntu guides](https://github.com/up-board/up-community/wiki/iTCO_Watchdog) section.
