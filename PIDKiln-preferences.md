# Configure PIDKiln

First you need to configure it. Easiest way is to provide your WiFi SSID (name) and password, and then configure it with WWW interface. Just edit your credentials in "data/etc/pidkiln.conf" before uploading SPIFFS to your ESP board (you can reupload it on any time - but always all SPIFFS data are overwritten).

If you won't edit those settings (provide SSID and password) PIDKiln will start by default in AP mode - that is, it will create WiFi network called "PIDKiln_AP" with password "hotashell". You can connect to it, and update preferences.

Everything else is "ready to go", but it is advised to familiar yourself with all other parameters and set MIN/MAX temperature for safety and perhaps tune PID values.
