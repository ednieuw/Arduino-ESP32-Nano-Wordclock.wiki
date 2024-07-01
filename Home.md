# Arduino-ESP32-Nano-Word clock

![image](https://github.com/ednieuw/Arduino-ESP32-Nano-Wordclock/assets/12166816/d5d450ce-df3c-4274-94ba-184792a7ee3d)

Built your own word clock with one or four languages with an Arduino ESP32 Nano.<br>
You can control it with your phone of with a web page.<br>
Software updates can be uploaded with OTA (Over the Air).<br>
It will keep its time within the second correct with the internet NTP time and a time zone selection.

The  [Manual_ArduinoESP32Nano.pdf](https://github.com/ednieuw/Arduino-ESP32-Nano-Wordclock/blob/main/Manual_ArduinoESP32Nano.pdf) will contain the latest changes.

If you own an ILI9341 display, consider exploring [this link](https://github.com/ednieuw/ESP32-C3-Clock-and-more) for an alternative word clock design.

For those with a €50 LilyGo watch resembling an iWatch, [this resource](https://github.com/ednieuw/Lilygo-T-Watch-2020) might be of interest.

Alternatively, you can opt not to build a word clock and instead use the software to control SK6812 or WS2812 LEDs via your smartphone with Bluetooth or through a webpage.

For the Arduino Nano word clocks from my previous projects, found at https://github.com/ednieuw/Word-Colour-Clock-SK6812-WS2812, a DS3231 RTC and a Bluetooth module are required to obtain and maintain the time.

The Arduino Nano ESP32 can synchronize its time via WIFI from the internet and features an integrated RTC module. Moreover, it shares the same form factor as the Nano and Nano Every.

The older Arduino MKR1000, Nano BLE 33, and all its variants with Bluetooth and WIFI have the limitation that only WIFI or BLE can be active. The ESP32 includes an Espressif BLE/WIFI module. Instead of the TI CC2541 chip, Bluetooth LE employs a Nordic nRF52 chip. Consequently, a different BLE service is needed for serial communication. Rather than FFE0, use 6e400001-b5a3-... etc., in your serial terminal app for interacting with the clock software's settings. Depending on the app, you may need to specify the protocol to use.

The Arduino Nano ESP32 can receive its time with WIFI from the internet and has an built-in RTC module.<br>
Further more it has the same form factor as the Nano and Nano Every.

The older Arduino MKR1000, Nano BLE 33 and all its variants with Bluetooth and WIFI has the disadvantage that only WIFI or BLE could be used. The ESP32 has an Espressif BLE/WIFI module. Bluetooth LE does not use the TI CC2541 chip but a Nordic nRF52 chip.<br>
That means you have to use a different BLE service for the serial communication. Not FFE0 but 6e400001-b5a3-... et cetera in your serial terminal app that is used to communicate with the settings of the clock software. Depending on the app you use you probably must specify which protocol to use.

See here: [Use BLE on mobile to control the ESP32](https://github.com/ednieuw/nRF-ESP32)
The ESP32-S3 chip in the Nano ESP32 features a greater number of ports and a different port numbering system compared to the ATMEGA chips, necessitating a change in pin numbering within the Arduino software.

There are two methods for compiler pin numbering: one uses the GPIO numbering of the ESP32-S3, and the other uses Arduino pin numbering. This code should be compiled with the GPIO numbering option selected. If the LEDs do not illuminate, verify the GPIO numbering setting.

For the Arduino macro numbering (D1, D2, ..., D13 for digital pins and A0, A1, ..., A7 for analog pins) and LED_BUILTIN, LED_RED, LED_GREEN, LED_BLUE for the LEDs on the Nano ESP32 board, ensure 'GPIO numbering' is chosen in the compiler.