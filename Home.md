# NEW WITH FIRMWARE 9.02.05 modified by OldMaker:

* modified the auto-brightness mechanism (hardware and software);
* added Italian language support;
* only in RELEASE_VERSION, reset the number of NTP errors after a successful ntp_get_time, to suppress the message "NTP errors: #";
* add a repetition of the Wi-Fi access, until it is succesfull.

I'll explain the changes in detail.

### Auto-brightness - hardware.

* Replaced resistor R8 with a 1.5 MOhm resistor (any value between 1 and 2 M is ok);

* added a 2200 pF capacitor in parallel with photo-resistor R7 (any value between 1000 and 4700 pF is ok); it's an optional change, it makes the readings more stable and add a little "natural" hysteresis;

* made a 7-8 mm hole in the plastic container, nearby the photo-resistor, then closed it with a transparent lens.

These hardware changes improve considerably the sensitivity to ambient light: now the values of the readings (adc_read_light) actually vary in the range from 5 to over 4000.

### Auto-brightness - software.

* Defined two new user-customisable parameters: MIN_LIGHT_LEVEL (the light level at which the display brightness will be set at 10% - default 10) and MAX_LIGHT_LEVEL (the light level at which the display brightness will be set at 100% - default 1000); so the user can choose the response of the display to the ambient light, e.g. if the room is dark or sunny or he didn't make the hardware changes;

* modified adjust_clock_brightness() function; due to the new and variable range of readings, I adopted a new algorithm to calculate the corresponding DutyCycle, based on the equation of the straight line through two given points:
1. given points: (x1=MIN_LIGHT_LEVEL, y1=10%), (x2=MAX_LIGHT_LEVEL, y2=100%)
1. standard equation: y - y1 = (y2 - y1) * (x - x1) / (x2 - x1)
1. so: y - 10 = (100 - 10) * (x - MAX_LIGHT_LEVEL) / (MAX_LIGHT_LEVEL - MIN_LIGHT_LEVEL)
1. finally (line 3766): DutyCycle = (90 * (AverageLevel - MIN_LIGHT_LEVEL) / (MAX_LIGHT_LEVEL - MIN_LIGHT_LEVEL) + 10);

* moved adjust_clock_brightness() function call from timer_callback_ms() to timer_callback_s() (executes it every second instead of every millisecond) and reduced from 5000 to 5 the number of readings for the average calculation; this reduces the Pico's load.

### Italian language support.

* Added in bitmap.h a and i with grave accent (à, ì);
* added #define ITALIAN 0x05;
* added italian names for months and days;
* added all "case (ITALIAN)" in switch instructions.

### "NTP errors" message.

* At line 3281, after a successful ntp_get_time, if in RELEASE_VERSION (normal operation), the number of NTP errors is resetted, to avoid a sporadic NTP error is displayed forever in the periodic scrolling message.

### Wi-Fi access.

* Since in some circumstances the start-up of the Pico-Green-Clock is faster than that of the router, in the event of a power failure, the Pico-Green-Clock may fail to connect to the Wi-Fi network and will remain disconnected indefinitely. So, if the first attempt to connect to WiFi fails, it will try again 3 times, with a one minute delay.