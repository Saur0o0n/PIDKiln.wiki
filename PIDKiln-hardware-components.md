# ESP32 board

This is essential component that is the base of whole controller. You will need ESP32-Wrover board. Some version (rare) of ESP32-Wroom with PSRAM will also work, but to make yourself life easier find Wrover.
I've used two TTGO boards, first one - because I had it, second one - because it has external antenna connector - this can be beneficial, if you plan to put it in the metal case.
![ESP32-Wrover type1 board](https://github.com/Saur0o0n/pidkiln/blob/master/Documentation/components/TTGO-ESP32-WROVER-Board1.jpg)
![ESP32-Wrover type2 board](https://github.com/Saur0o0n/pidkiln/blob/master/Documentation/components/TTGO-ESP32-WROVER-Board2.jpg)
Both will work just fine - and also all others that have enough pins available (some dedicated for camera or with LCD don't have all the necessary pins provided).

# MAX31855 breakout board

There are few other boards on the market, some are more common, some are more expensive. We will use this breakout board to measure readouts from the most commonly used thermocouple - K-type.
I've decided to use this [chip](https://datasheets.maximintegrated.com/en/ds/MAX31855.pdf), because:

* it works with 3,3V logic,
* it can read temperature up to max K-type thermocouple limit 1350C
* and uses SPI protocol to communicate with controller.
![MAX31855 breakout board](https://github.com/Saur0o0n/pidkiln/blob/master/Documentation/components/MAX31855.jpg)

There are many other shapes of this breakout board, they all work the same. If you want to use my 3d printable case, it's best if you buy this one.
You will also need good quality thermocouple, th

### Extension:
Optionally to just measure temperature of kiln (or other component) inside, I wanted also to measure it's housing temperature. Both for protection (in case of insulation failure - it can crack, overheat etc) and for scientific reasons (I've build my own kiln and I want to know how good/bad insulation is).

The second board is totally optional, but if you decide to use it - you will also need additional thermocouple. The one shipped with board will be enough (they are rated up to 350C).


