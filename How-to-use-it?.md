After assembling and testing your PIDKiln you can start to use it, in few quick steps.

# Configure PIDKiln

First you need to configure it. Easiest way is to provide your WiFi SSID (name) and password, and then configure it with WWW interface. Just edit your credentials in "data/etc/pidkiln.conf" before uploading SPIFFS to your ESP board (you can reupload it on any time - but always all SPIFFS data are overwritten).

If you won't edit those settings (provide SSID and password) PIDKiln will start by default in AP mode - that is, it will create WiFi network called "PIDKiln_AP" with password "hotashell". You can connect to it, and update preferences.

Everything else is "ready to go", but it is advised to familiar yourself with all other parameters and set MIN/MAX temperature for safety and perhaps tune PID values.

# Prepare programs

Preparing program is easy. This are simple text files with comments and program data.
## Comments
You can write as many comments line as you want to, they all must start with #. First comment line is treated as short, program description - so make it short and meaningful, so you will later know what you are going to run.

You can also add comments after program inline.

`120:10:10 # This is inline comment`

## Program
Each line of the program represents it's single step, that consists of three natural numbers (so no real numbers or negative values) separated with colon (:) sign.
First number is the temperature in Celsius degrees, we would like to acquire in this step. Second value tells how long it should take - in minutes. Third value is time we would like to stay on target temperature - dwell - also in minutes.
Any of both time values can be 0 - but they still must be present.

### Example program:
```# Short, clear description of the program.
# Full description on as many lines you wish -
#   just remember about default program limit - 10KiB
# Program parameters target temperature in Celsius:minutes to achieve this temperature:dwelling time in minutes
95:30:20
134:20:30
# You can add as many comments as you wish
97:80:30
360:180:20
600:100:30 # You can even comment each line
970:120:50
600:90:0 # But in program you can use only numbers and : sign. Max value for temperature is 1350C
```

By default, program size is limited to 10KiB and 40 lines of actual steps. Both values can be changed in PIDKiln.h - they are just for sane reason.

# Operate on program

When editing program you can place it directly in programs directory "data/programs", and upload to ESP with other SPIFFS data. You can also upload programs with WWW interface.

After program is uploaded to ESP disk, you can browse it, delete it or load. When you load program - it makes it separate from disk (changes on drive does not influence on what's already loaded) and you can run it.
