After assembling and testing your PIDKiln you can start to use it, in few quick steps.

# Configure PIDKiln

First you need to configure it. Easiest way is to provide your WiFi SID and password, and then configure it with WWW interface. Just edit your credentials in "data/etc/pidkiln.conf" before uploading SPIFFS to your ESP board (you can reupload it on any time - but always all SPIFFS data are overwritten).

Everything else is "ready to go", but it is advice to familiar yourself with all other parameters and set MIN/MAX temperature for safety and perhaps tune PID values.

# Prepare programs

Preparing program is easy. This are simple text files with comments and program data.
## Comments
You can write as many comments line as you want to, they all must start with #. First comment line is treated as short, program description - so make it short and meaningful, so you will later know what you are going to run.

You can also add comments after program inline.

`120:10:10 # This is inline comment`

## Program
Each line of the program consists of three natural numbers separated with . So no real numbers (float) or negative values.
# Operate on program
