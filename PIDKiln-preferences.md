# PIDKiln configuration

## First step

On the very beginning of PIDKiln usage you need to configure it. Easiest way is to do it with Web interface. You can do it "out of the box", since PIDKiln will create WiFi AP after powering on. WiFi network will be called "PIDKiln_AP" with password "hotashell".
Or you can edit config file in advance, and provide your local WiFi name and password - then PIDKiln will connect to it for easier connectivity.

Everything else is "ready to go", but it is advised to familiar yourself with all other parameters and set at least MIN/MAX temperature for safety and perhaps tune PID values.

## Configuration file

Configuration file is located in "data/etc/" directory that is whole transferred to SPIFFS filesystem during installation (step after compilation).