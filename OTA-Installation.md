
Over-The-Air (OTA) installation is quick and not very secure way to install PIDKiln on your ESP32. You need to install Arduino IDE and ESP32 framework (read [here](https://github.com/Saur0o0n/pidkiln/wiki/Required-software)), then open sketch "OTA_Install.ino" from [OTA_Install directory](https://github.com/Saur0o0n/pidkiln/tree/master/OTA_Install).

In the sketch, you have to provide your local WiFi SSID and password, so ESP will be able connect to Internet. It has to be direct connection (without need to configure proxy).
```
static char* WiFi_SSID="";
static char* WiFi_PASS="";
//           EDIT THIS ^^^^^^^^^^^^^^
```

When you upload the script, ESP will download filesystem image and PIDKiln compiled code from my Webserver. After installation, it will reboot and start in WiFi soft AP mode. You will be able to connect to it with your laptop/smart phone.
```
#define DEFAULT_AP "PIDKiln_AP"
#define DEFAULT_PASS "hotashell"
```
Binary files are not on Github, because ESP32 build-in OTA does not allow to use HTTPS (hopefully only for now) - and this is the only protocol Github accepts.

This binary package is configured without power meter support, without additional MAX31855 to measure housing temperature and in debug mode (with verbose output to Serial console).

