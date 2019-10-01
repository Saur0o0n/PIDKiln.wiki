Welcome to the pidkiln wiki!

Currently most of the "documentation" is the README.md file.

## LCD usage
LCD menu has few main screens:![LCD menu sample](https://raw.githubusercontent.com/Saur0o0n/pidkiln/master/Documentation/images/PIDKiln_LCD_sample.png)
* menu screen - where you can select other screens (you can always go here with long press >0,5s)
  * main screen view - where you can see running program, it's parameters and progress
    * screen 1 - basic informations on program status (Ready,Run,Paused,Stopped,Ended), temperature step target, current temperature, current time and ETA time.
    * screen 2 - simple graph of the program and current progress
    * screen 3 - action screen: start, stop, pause
  * program list - you can browser all programs on your SPIFFS "/programs" directory
    * program description - program summary screen with name, short description, max. temperature and program time.
      * program show - all program steps
      * program load - load selected program to RUN memory - this is going to be your running program
      * program delete - removes program from disk
  * information - some basic informations like IP, WiFi status
  * about - where to find more informations

## Web usage

![WWW screen sample](https://raw.githubusercontent.com/Saur0o0n/pidkiln/master/Documentation/images/PIDKiln-web-chart.jpg)

* Main view - basic parameters of the running program, graphs etc
* Manager programs - add, delete, show, edit programs
* Preferences - screen where you can see and edit all PIDKiln preferences
* About - about screen
* Debug ESP - all physical informations of the ESP32 board, chip, memory, SPIFFS etc
* Flash firmware - empty for now


Resources:
- https://randomnerdtutorials.com/esp32-pinout-reference-gpios/ - general ESP 32 description with details
- https://github.com/chartjs/Chart.js - charts used on WebServer
- http://brettbeauregard.com/blog/2017/06/introducing-proportional-on-measurement/ - some explanations of Proportional on Measure vs on Error
- https://learn.openenergymonitor.org/electricity-monitoring/ct-sensors/interface-with-arduino - current sensor 
description (for power usage in future)
