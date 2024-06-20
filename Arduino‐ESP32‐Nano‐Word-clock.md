Welcome to the Arduino-ESP32-Nano-Wordclock wiki!
![316888113-d5d450ce-df3c-4274-94ba-184792a7ee3d](https://github.com/ednieuw/Arduino-ESP32-Nano-Wordclock/assets/12166816/884a133c-1cf6-46e0-9c48-8fae89a3325c)

Built your own word clock with one or four languages with an Arduino ESP32 Nano.
You can control it with your phone of with a web page.
Software updates can be uploaded with OTA (Over the Air).
It will keep its time within the second correct with the internet NTP time and a time zone selection.

The [Manual_ArduinoESP32Nano.pdf](https://github.com/ednieuw/Arduino-ESP32-Nano-Wordclock/blob/main/Manual_ArduinoESP32Nano.pdf) will contain the latest changes.

If you have a ILI9341 display [have a look here](https://github.com/ednieuw/ESP32-C3-Clock-and-more) for an alternative word clock.

Do you happen to have a €50 LilyGo watch looking like a iWatch have [a look here](https://github.com/ednieuw/Lilygo-T-Watch-2020)

But you can also not built a word clock and use the software to control SK6812 or WS2812 LEDs with your phone with Bluetooth or a web page.

The Arduino Nano word clocks from my older projects, https://github.com/ednieuw/Word-Colour-Clock-SK6812-WS2812, must have a DS3231 RTC and a Bluetooth module attached to get and keep the time.

The Arduino Nano ESP32 can receive its time with WIFI from the internet and has an built-in RTC module.
Futher more it has the same form faxtor as the Nano and Nano Every.

The older Arduino MKR1000, Nano BLE 33 and all its variants with Bluetooth and WIFI has the disadvantage that only WIFI or BLE could be used. The ESP32 has an Espressif BLE/WIFI module. Bluetooth LE does not use the TI CC2541 chip but a Nordic nRF52 chip.
That means you have to use a different BLE service for the serial communication. Not FFE0 but 6e400001-b5a3-... et cetera in your serial terminal app that is used to communicate with the settings of the clock software. Depending on the app you use you probably must specify which protocol to use.

See here: [Use BLE on mobile to control the ESP32](https://github.com/ednieuw/nRF-ESP32)