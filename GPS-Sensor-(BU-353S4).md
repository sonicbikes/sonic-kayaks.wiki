### Problems

Sometimes when connecting the GPS sensor via USB to the Raspberry Pi, it fails to produce any readings.

This could be because the device has swithced to SIRF binary mode rather than NMEA at a baud rate of 4800 (which is what we desire). The fix was found [here](http://www.spotwise.com/2014/11/26/switch-bu-353-to-nmea-mode/). The following commands allow us to do this:

`sudo apt-get install gpsd-clients`

`sudo stty -F /dev/ttyUSB0 4800`

`sudo gpsctl -n -D 4 /dev/ttyUSB0`