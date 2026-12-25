# parts

## electronics

i already have all of these. the last column is what i still need to write down, because the cad depends on it.

| part | job | which one do i have? |
|---|---|---|
| raspberry pi | runs everything | |
| micro sd card and power supply | for the pi | |
| pi camera | takes the photos | |
| hx8357d screen, 3.5 inch, 480 x 320 | progress and the finished model | |
| stepper motor | turns the plate | |
| motor driver | lets the pi control the motor | |
| push button | starts a scan | |
| jumper wires | connects it all | |

to find out which pi and camera:

```
cat /proc/device-tree/model
rpicam-hello --list-cameras
```

## might need to buy

only after checking what i have. prices from december 2026, before shipping.

| part | cost | why |
|---|---|---|
| 300mm camera cable, pi 4 or older | [$1.95](https://www.adafruit.com/product/1648) | the one in the box may be too short to reach the high camera spot |
| 300mm camera cable, pi 5 | [$3.16](https://www.adafruit.com/product/5819) | same, but the pi 5 has a smaller camera plug. pi zeros use the small plug too |
| 6mm airsoft bbs, about 20 | a few dollars | the plate rolls on them, so the motor only has to turn it |
| matte poster board | a few dollars | backdrop. two colors, so one always contrasts with the object |
| m3 and m2 screws | a few dollars | m2 for the camera, m3 for everything else |

two desk lamps with paper taped over them work for the lights.

## 3d printed parts

starting sizes. check them with the cardboard test before printing.

| part | size | notes |
|---|---|---|
| shaft test piece | 15mm cube | print this first. adjust until it grips the motor shaft |
| plate | 170mm across, 5mm thick | flat top for the marker ring, groove underneath for the bbs |
| base | 170mm across, about 46mm tall | holds the motor in the middle, matching groove on top |
| rail | 220 x 24 x 12mm | joins the base to the camera arm so the distance never changes. holds the pi |
| camera arm | curved, 280mm from the middle of the object | 3 camera spots: level, 15° and 30°. screw holes, not a slider, so it always goes back to the same place |
| backdrop holder | 210mm tall, 210mm wide | holds the poster board in a gentle curve. print in pieces |
| screen and button holder | fits the screen | tilted, beside the base |

camera lens position for each spot, measured from the middle of the plate's top:

| spot | out | up |
|---|---|---|
| level | 280mm | 50mm |
| 15° | 270mm | 122mm |
| 30° | 242mm | 190mm |

level and 30° are the two laps. 15° is an extra lap for version 2.

print everything the camera can see in matte, not silk or shiny.

## wiring

![wiring](images/wiring.svg)

| screen | pi | pin number |
|---|---|---|
| VIN | 3.3v | 17 |
| GND | GND | 20 |
| CLK | gpio 11 | 23 |
| MOSI | gpio 10 | 19 |
| CS | gpio 8 | 24 |
| D/C | gpio 25 | 22 |
| RST | gpio 24 | 18 |

| motor driver (uln2003) | pi | pin number |
|---|---|---|
| + | 5v | 2 |
| - | GND | 6 |
| IN1 | gpio 5 | 29 |
| IN2 | gpio 6 | 31 |
| IN3 | gpio 13 | 33 |
| IN4 | gpio 19 | 35 |

| button | pi | pin number |
|---|---|---|
| one leg | gpio 26 | 37 |
| other leg | GND | 39 |

* turn the pi off before changing any wires, and before plugging in the camera
* never connect 5v to a gpio pin
* if the screen is the adafruit one, it starts in the wrong mode. it needs a solder bridge or a wire on its IM pins to use these pins. see [adafruit's guide](https://learn.adafruit.com/adafruit-3-5-color-320x480-tft-touchscreen-breakout/python-wiring-and-setup)

### if my motor isn't a 28byj-48

the wiring above is for the small round 28byj-48 motor with a uln2003 board. if mine is a square nema 17 instead:

* it needs a driver like the a4988 and its own power supply, 9 to 12v. **never power it from the pi**
* STEP goes to gpio 5, DIR to gpio 6, ENABLE to gpio 13
* the driver's ground and the pi's ground have to be connected
* it's 42mm square, so the base has to be bigger inside
