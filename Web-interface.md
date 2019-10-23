## Web usage

![WWW screen sample](https://raw.githubusercontent.com/Saur0o0n/pidkiln/master/Documentation/images/PIDKiln-web-chart.jpg)

* Main view - basic parameters of the running program, all temperatures, times, steps and progress. Large graph with loaded program and current program progress (temperature inside kiln and it's housing). On bottom you will find program control buttons depending on program status.
* Manage programs - add, delete, show and load program.
* Logs - list of all program logs. Logs are divided in .csv file - with all recorded temperatures and .log files - with basic program parameters used to record .csv. 
* Preferences - screen where you can see and edit all PIDKiln preferences, save them to memory (until reboot) or drive. All values are used at once - even if the program is running - so you can change for example PID parameters online.
* About - about screen, just some basic information.
* Debug ESP - all physical informations of the ESP32 board, chip, memory, SPIFFS etc.
* Flash firmware - allows you to upload binary images of SPIFFS or PIDKiln to easy update.


