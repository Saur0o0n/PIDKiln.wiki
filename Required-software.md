
Some quick points to do/install in order:

* You definitely need [Arduino IDE](https://www.arduino.cc/en/main/software)
* You have to install ESP32 framework for Arduino - follow [this guide](https://github.com/espressif/arduino-esp32/blob/master/docs/arduino-ide/boards_manager.md)

at this point you can install PIDKiln with OTA Installer, but you will be unable to do some tweaks and you will know PIDKiln less - so if it's in your reach, I suggest to go with all next steps.

* Install [ESP32FS plugin](https://github.com/me-no-dev/arduino-esp32fs-plugin) (drop it to "/home/username/Arduino/tools")
* Install required additional libraries. Those can be installed from Arduino IDE Library Manager: [PID Library](https://github.com/br3ttb/Arduino-PID-Library/), [u8g2](https://github.com/olikraus/u8g2) and [emon](https://github.com/openenergymonitor/EmonLib) if you plan to use power meter. Those, you should "git clone" [ESPAsyncWebServer](https://github.com/me-no-dev/ESPAsyncWebServer), [AsyncTCP](https://github.com/me-no-dev/AsyncTCP), [Syslog](https://github.com/arcao/Syslog).
* Install my [clone of Adafruit-MAX31855-library](https://github.com/Saur0o0n/Adafruit-MAX31855-library) - this version implements second HW SPI for ESP32 and has some additional temperature readout features
* Update (there is no other way to do it) in file "libraries/ESPAsyncWebServer/src/WebResponseImpl.h" variable TEMPLATE_PLACEHOLDER to '~'.
* Clone/Download PIDKiln repository


