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
You will also need good quality thermocouple, that can work up to 1350C. Usually this are thermocouples in ceramic or stainless steel housing. Those that you can buy together with MAX31855 board are not good enough.

### Extension:
Optionally, to not only measure temperature inside kiln (or other heated comparment), I wanted also to measure it's housing temperature. Both for protection (in case of insulation failure - it can crack, overheat etc.) and for scientific reasons (I've build my own kiln and I want to know how good/bad insulation is).

The second board is totally optional, but if you decide to use it - you will also need additional thermocouple. The one shipped with board will be enough (they are usually rated up to 350C).

# Relays

## SSR relays
Basic relay for this project is DC controller SSR relay(s). This are electronic relays (opposite to mechanical/magnetic ones) that can switch much faster and without creating sparks or welding connectors with high current. They use (or at least should) optoisolated triac (for AC) or transistor (for DC) for this task.
I've used this type Fotek SSR relay:
![40DA SSR relay](https://github.com/Saur0o0n/pidkiln/blob/master/Documentation/components/SSR-40a.jpg)

Markings means that it can be controlled with DC 3-32V, it can switch AC voltage in range of 24V to 380V and should withstand 40A of passing current.
When you buy relay you should make sure, it can be driven with 3,3V and needs less then 12mA. In my case, specs says this relay uses MAX 12mA, but measured value was less then 8mA. This is important, since ESP32 board pins can provide safely up to 12mA (chip itself can provide much more, up to 50mA, but 12mA is safe value for all board components and board itself).

Also if you buy relay from unknown source (you don't know if it's genuine) good practice is to buy SSR for twice the current you are planing to use - this is especially true for most of Chinese relays (Aliexpress, Bangood etc).

All SSR relays can get quite hot when used, so think on providing proper heat dissipation - there are dedicated heat sinks for those relays.

### More heaters

If you have more heaters you can control them in few ways:
* connect all heaters to single SSR relay - just make sure, sum of it's power does not exceed SSR safety margin
* connect more SSR relays to ESP SSR pin (usually 19), but keep in mind safety margin of 12mA (a bit more should work, but may shorten your ESP32 board lifespan)
* you can use additional pin (by default 22) for second SSR relay - both relays are turn on/off simultaneously
* you can use small transistor (like 2N3904) and just limit it's gate current with resistor (330R / 330 Ohm should limit current to 10mA)
* or you can use logic level converter module base on TXS0108E chip (this is just an example - you can use any other) to control up to 8 SSR relays. See [here](https://github.com/Saur0o0n/pidkiln/issues/1).

## EMR relay

As na extension, I've implemented second stage relay. There is small possibility of SSR failure in closed state - when it supply power to heaters all the time. For this scenario, I've installed additional, mechanical relay in front of the SSR. This relay is always on during program run, so it won't work/switch all the time. Since it mechanical, it only heats as much as coil inside of it - so not much comparing to SSR.
This way we can always power off our devices - even if SSR will fail. So this is only and optional safety feature.

![EMR relay](https://github.com/Saur0o0n/pidkiln/blob/master/Documentation/components/SLA-05VDC-SL-C.jpg)

I've used one as on the picture above. This relay should work with up to 30A of current (my heaters use 3,5kW on 230V - so around 15A).
EM relay requires much more juice to operate, since it needs to magnetise its coil to switch - because of it, we should provide it with 5V and at least 185mA.
