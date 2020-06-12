Documentation of the hardware we're using

# RC Car
* Chassis: [Reely/XTM X-Cellerator 1:10 2WD Stadium Truck](http://www.offroad-cult.org/Tracktest/Reely_XTM_X-Cellerator/Reely_XTM_X-Cellerator_1.htm)
* Drive Controller: [Reely WP-1040](https://www.conrad.de/de/p/reely-wp-1040-automodell-brushed-fahrtregler-belastbarkeit-max-180-a-motorlimit-turns-1851824.html?refresh=true)
  * All power flows through here ("BEC")
    * 6V, 2A
* Motor: [Abisma 18 Turn, Type 540](https://www.amazon.de/gp/product/B007N5EJWU/ref=ppx_yo_dt_b_asin_title_o01_s00?ie=UTF8&psc=1)
* Receiver / RF Remote: [Reely GT2+1 EVO 3 Channel 2,4 GHz Remote](https://www.conrad.de/de/p/reely-gt2-1-evo-pistolengriff-fernsteuerung-2-4-ghz-anzahl-kanaele-3-inkl-1897778.html)
* 2x 7.2V NiMH (6 Cell) Battery pack 3000-3300 mAh)

## Measurements
* Values measured using the remote control
* PWM Frequency 60hz
* PWM Voltage 3.44V
* Steering-Servo
  * min steering angle (steer right) : 1040 microsecs
  * center steering angle: 1440 microsecs
  * max steering angle (steer left) : 1820 microsecs
* Motor
  * maxspeed backwards: 1040 microsecs
  * stop: 1500 microsecs
  * maxspeed forward: 1980 microsecs
* Mode switch
  * mode0: 1000 microsecs
  * mode1: 2000 microsecs

# Microcontroller
* Minimum Requirements:
  * The right Pins to communicate with the RC Car hardware (PWM for servos)
    * PWM Range: -100% 1100µs, +100% 1900µs [Source (Graupner System)](http://wiki.rc-network.de/index.php/PWM)
  * Wifi
* Arduino Mega
  * Power Supply Options
    * 5V pins not advised - use only with perfectly stable power supply. Bypasses regulators.
    * USB Connector: 5V
    * DC Jack: 7-12V
    * Vin pin: 7-12V <-- probably best option
* Arduino Nano
  * More Information:
    * Store page with tech specs: https://store.arduino.cc/arduino-nano
    * Manual: https://www.arduino.cc/en/uploads/Main/ArduinoNanoManual23.pdf
  * 14 Digital I/O Pins: D0 to D13
    * 2 for Serial: RX (aka D0) & TX (D1)
    * 6 PWM Pins: D3, D5, D6, D9, D10, D11 (8 bit PWN)
      * 1 for motor controller
      * 1 for steering servo
    * 8 Analog Input Pins
      * maybe use 2 for I2C: A4 (SDA) & A5 (SDL)
  * 2 Interrupt Pins
  * Power Supply: 
    * The power source is automatically selected to the highest voltage source.
    * Sources  
      * Mini-B USB
      * VIN: 6-20V unregulated external power supply
      * 5V: 5V regulated external power supply

# Other Electronics
First idea for implementing switch function:
* 2x [Universal Switch](https://www.conrad.de/de/p/elektronischer-227389.html)
* 1x [Y-Cable JR Plug](https://www.ebay.de/itm/Servo-Y-Kabel-150mm-Verlangerungskabel-JR-Servokabel-Futaba/202938087821?hash=item2f400d798d:g:2vIAAOSwUBlZsUB9)
* misc JR plugs (male & female) [e.g. these](https://www.ebay.de/itm/5er-Set-Servo-Verl%C3%A4ngerungskabel-22AWG-Leitung-JR-RC-100mm-150mm-300mm-500mm/143444880771?var=442527697768)