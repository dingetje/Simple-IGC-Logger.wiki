# Welcome to the Simple-IGC-Logger wiki!

This IGC logger is a simple logger that can be used to log a sailplane flight on an SD card. The logger has no display and is of a type switch-on and off after landing. The created IGC file will start logging as soon a "take off" is detected. This mechanism can be disabled too, so the logger will start logging as soon as it has a GPS fix.

Because the G-record is written as soon as enough B-records are recorded, the file is always "valid", even in the case of power loss.

The Lithium-Ion battery of 3000 mAh is large enough for very long flights.

## A few photos of the prototype

<img src="https://github.com/dingetje/Simple-IGC-Logger/blob/1785e80d8c73b536c01e003369ec3df8c75859a3/images/2021-12-29%2018.42.46.jpg" width="20%" height="20%">

<img src="https://github.com/dingetje/Simple-IGC-Logger/blob/1785e80d8c73b536c01e003369ec3df8c75859a3/images/2021-12-29%2018.45.55.jpg" width="40%" eight="40%" align="top">

* In the upper left corner is the LiPo charger (micro USB)
* Below that in the left hand side is the main Arduino ATmega2560-16AU PRO MINI board
* At the bottom the (large) 3000 mA Lithium-Ion battery
* In the right hand side on the bottom is the micro SD interface
* The 'dangling' component is the BMP280 air pressure sensor
* The other 'dangling' shrink wrapped component is a 3.7V -> 5V DC/DC step-up converter to power the Arduino board
* The GPS is a Beitian BN-880Q TTL GPS
* Hard to see in these photos, there's a LED to show the state of the logger

## Housing
The whole prototype fits in a box with dimensions 100 x 60 x 25 mm and weighs aprox. 130 gram.

<img src="https://github.com/dingetje/Simple-IGC-Logger/blob/1785e80d8c73b536c01e003369ec3df8c75859a3/images/2021-12-29%2018.48.00.jpg"  width="40%" eight="40%" align="top">

I typically fire up the box before the flight, wait until the LED shows it has a valid GPS lock, place it in the side pocket in the cockpit, and go fly. After landing switch if off. The latest flight is stored in a date stamped folder and unique IGC file on the SD card for upload to Weglide or the OLC.