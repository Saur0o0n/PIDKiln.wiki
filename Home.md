Welcome to the pidkiln wiki!

Currently most of the "documentation" is the README.md file.

## LCD usage
LCD menu has few main screens:![LCD menu sample](https://raw.githubusercontent.com/Saur0o0n/pidkiln/master/Documentation/images/PIDKiln_LCD_sample2.png)

* menu screen - where you can select other screens (you can always go here with long press >0,7s)
  * main screen view - where you can see running program, it's parameters and progress
    * screen 1 - basic informations on program status (Ready,Run,Paused,Failed,Ended), current time, start and ETA time. Target step temperature, current kiln temperature, ambient temperature and housing temperature. Step number and type (_r_un/_d_well), heating percent time.
    * screen 2 - simple graph of the program and current progress (inverses colour with progress)
    * screen 3 - action screen: start, stop, pause, abort
  * program list - you can browser all programs on your SPIFFS "/programs" directory
    * program description - program summary screen with name, short description, max. temperature and program time.
      * program show - all program steps
      * program load - load selected program to RUN memory - this is going to be your running program
      * program delete - removes program from disk
  * quick program - allows you to create one step program with desire temperature, time and dwell
  * information - some basic informations like IP, WiFi status
  * preferences - shows current (in memory) preferences
  * restart WiFi - reconnects WiFi (if SSID available)
  * about - where to find more informations

## Web usage

![WWW screen sample](https://raw.githubusercontent.com/Saur0o0n/pidkiln/master/Documentation/images/PIDKiln-web-chart.jpg)

* Main view - basic parameters of the running program, all temperatures, times, steps and progress. Large graph with loaded program and current program progress. On bottom you will find program control buttons.
* Manager programs - add, delete, show and load program.
* Logs - list of all program logs. Logs are divided in .csv file - with all recorded temperatures and .log files - with basic program parameters used to record .csv. 
* Preferences - screen where you can see and edit all PIDKiln preferences, save them to memory (until reboot) on or drive. All values are used at once - even if the program is running - so you can change PID parameters online.
* About - about screen
* Debug ESP - all physical informations of the ESP32 board, chip, memory, SPIFFS etc
* Flash firmware - empty for now


Resources:
- https://randomnerdtutorials.com/esp32-pinout-reference-gpios/ - general ESP 32 description with details
- https://github.com/chartjs/Chart.js - charts used on WebServer
- http://brettbeauregard.com/blog/2017/06/introducing-proportional-on-measurement/ - some explanations of Proportional on Measure vs on Error
- https://learn.openenergymonitor.org/electricity-monitoring/ct-sensors/interface-with-arduino - current sensor 
description (for power usage in future)
