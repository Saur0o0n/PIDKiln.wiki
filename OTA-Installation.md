
Over-The-Air (OTA) installation is quick and not very secure way to install PIDKiln on your ESP32. You need to install Arduino IDE and ESP32 framework (read [here](https://github.com/Saur0o0n/pidkiln/wiki/Required-software)), then open sketch "OTA_Install.ino" from [OTA_Install directory](https://github.com/Saur0o0n/pidkiln/tree/master/OTA_Install).

In the script, you have to provide your local WiFi SSID and password, so ESP will be able connect to Internet. It has to be direct connection (without need to configure proxy).

When you upload the script, it will download filesystem image and PIDKiln compiled code from my Webserver. After installation, it will reboot and start in WiFI soft AP mode. You will be able to connect to it with your laptop/smart phone.

Binary files are not on Github, because ESP32 buildin OTA does not allow to use HTTPS (hopefully only now) - and this is the only protocol Githup accepts.

