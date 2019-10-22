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
