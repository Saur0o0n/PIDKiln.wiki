Welcome to the pidkiln wiki!

Currently most of the "documentation" is the README.md file.

## LCD usage
LCD menu has few main screens:![LCD menu sample](https://raw.githubusercontent.com/Saur0o0n/pidkiln/master/Documentation/LCD_sample01.jpg)
* main screen view - where you can see running program, it's parameters and progress
  * screen 1 - basic informations on program and current status + program start
  * screen 2
  * screen 3
* menu screen - where you can select other screens
  * program list - you can browser all programs on your SPIFFS "/programs" directory
    * program description - program summary
    * program show - all program steps
    * program load - load selected program to RUN memory - this is going to be your running program
    * program delete - removes program from disk
  * information - some basic informations like IP, WiFi status
  * about - where to find more informations

## Web usage

Resources:
- https://randomnerdtutorials.com/esp32-pinout-reference-gpios/ - general ESP 32 description with details
- https://github.com/chartjs/Chart.js - charts used on WebServer
- https://learn.openenergymonitor.org/electricity-monitoring/ct-sensors/interface-with-arduino - current sensor description

