# Studio Jan pedal case

[Back to the main README](../README.md) · [Effects unit files](../hardware/receiver/) · [Gesture controller files](../hardware/transmitter/)

A 3D-printed case for the Studio Jan pedal. The **electronics are on the left** and the **foot pedal is on the right**, on a metal ball joint. The foot pedal holds the gesture controller, the motion sensor and a battery, so no cable runs to it.

![The Studio Jan pedal case](images/01-overview.png)

> **Status: designed on screen, not printed or tested yet.** It is built around the rev 1.0 Gerber files. The ball head and the touchscreen sizes are not confirmed, so read [What to check first](#10-what-to-check-first) before you print.

**Open the [interactive floorplan](floorplan.html)**: on GitHub, open that link, press **Download raw file**, then open the downloaded file in your browser. Click any number to see what a part does, why it is made that way and what it joins to. You can also follow the foot movement, the guitar sound, the power, the push of the foot or the assembly order. It works offline.

## Contents

1. [How it is laid out](#1-how-it-is-laid-out)
2. [Floorplan: every part](#2-floorplan-every-part)
3. [Main sizes](#3-main-sizes)
4. [The foot pedal](#4-the-foot-pedal)
5. [The ball joint](#5-the-ball-joint)
6. [The electronics box](#6-the-electronics-box)
7. [Printing it](#7-printing-it)
8. [BOM](#8-bom)
9. [Building it](#9-building-it)
10. [What to check first](#10-what-to-check-first)
11. [Files](#11-files)

---

## 1. How it is laid out

![The lids off, with the boards inside](images/04-lid-off.png)

| Where | What is there |
|---|---|
| **Left, front** | Footswitch, effect light, volume knob and a RESET pinhole |
| **Left, sloping up** | 3.5" touchscreen |
| **Left, back** | Guitar in and out, MIDI in and out, 9V DC and the power switch |
| **Right** | Foot pedal on the ball joint |

The effects board is turned so that its own sockets reach the back and its own footswitch sits at the front.

## 2. Floorplan: every part

![Every part pulled apart and numbered](images/09-exploded.png)

The numbers are the same here, in the [interactive floorplan](floorplan.html) and in the BOM. The three grey names are hidden in this picture.

| No. | Part | Made or bought | What it does |
|---|---|---|---|
| 1 | **Rubber sole** | Cut from sheet | Gives the shoe grip. |
| 2 | **Tread, front and heel** | Printed | The flat top your foot rests on. |
| 3 | **LiPo battery** | Bought | Runs the gesture controller with no cable. |
| 4 | **Motion sensor** | Bought | Feels how the foot moves. |
| 5 | **Gesture controller board** | From this repo | Reads the sensor and sends the movement over Bluetooth. |
| 6 | **Foot plate shell** | Printed | Holds the board, sensor and battery, and carries the foot. |
| 7 | **Vents** | Part of the shell | Let warm air out. |
| 8 | **On/off slider** | Printed | Turns the pedal on and off from underneath. |
| 9 | **Ball joint collar** | Printed | Locks the ball head into the pedal. |
| 10 | **Metal ball head** | Bought | Lets the pedal tilt and turn in any direction. |
| 11 | **Screw and big washer** | Bought | Pulls the ball head down into the base. |
| 12 | **Pedal base** | Printed | Carries the ball head and the pushes of the foot. |
| 13 | **Rubber stops** | Bought | Stop the pedal softly at the end of its travel. |
| 14 | **Touchscreen** | Bought | Shows and changes the effects. |
| 15 | **Screen panel** | Printed | Holds the screen and covers the electronics. |
| 16 | **Screen clips** | Printed | Hold the screen from behind. |
| 17 | **Foot control panel** | Printed | The plate you press when you use the footswitch. |
| 18 | **Volume knob** | Bought | Sets the output level. |
| 19 | **Footswitch** | On the board | Switches the effect in and out. |
| 20 | **Effect light** | On the board | Shows when the effect is on. |
| 21 | **Effects unit board** | From this repo | Makes the sound, runs the screen and handles MIDI. |
| 22 | **MIDI IN and MIDI OUT** | On the board | MIDI to and from other gear. |
| 23 | **GUITAR IN and OUT** | On the board | Guitar in, and sound out to the amp. |
| 24 | **Socket panel** | Printed | Closes the back round the sockets. |
| 25 | **Power switch** | Bought | Turns the effects unit on and off. |
| 26 | **9V DC socket** | Bought | Brings in the power. |
| 27 | **Electronics box** | Printed | Holds the effects board and all the panels. |
| 28 | **Rubber feet** | Bought | Stop the pedal sliding on the floor. |

## 3. Main sizes

![Main sizes from the front and the pedal side](images/08-sizes.png)

| | Size |
|---|---|
| Width | 271 mm |
| Depth of the case | 192 mm |
| Length of the foot pedal | 280 mm |
| Height, with feet | 102 mm |
| Printed plastic | about 1 kg |

## 4. The foot pedal

![The foot pedal cut open](images/02-inside-the-pedal.png)
![Underneath the foot pedal](images/05-pedal-underneath.png)

| Decision | Why |
|---|---|
| **Flat top with one rubber sole** | It gives grip, and one piece covers both halves. |
| **Vents underneath** | The sole covers the top. |
| **Screws from underneath** | The sole stays on when you open the pedal. |
| **Shell in two halves** | A 280 mm pedal is too long for most printer beds. The seams in the shell and the tread are in different places, so each one bridges the other. |
| **USB opening in the side** | You can charge the pedal without opening it. |
| **On/off slider under the toe** | A shoe cannot knock it. |
| **Sensor beside the ball joint** | It is held firmly, close to the point the pedal turns about. |

## 5. The ball joint

It uses a metal [tripod ball head](https://thepihut.com/products/heavy-duty-tripod-swivel-ball-adapter). A short screw replaces its big side knob. A hex key through a hole in the front of the base sets how stiff it is, and the pedal then stays where the foot leaves it.

![The toe pushed right down](images/07-toe-down.png)

| How it is held | Why |
|---|---|
| **Collar under the top disc**, six M3 screws | The pedal does not hang on the ball head's small thread. |
| **Deep cup in the base** | It holds the sides of the ball head. |
| **Screw and 25 mm steel washer from below** | They pull on 9 mm of solid base. |
| **Side stops on the base** | They stop the pedal leaning too far, at about 17°. |
| **Toe and heel stops** | They reach the floor at about 27°, so a hard push goes into the floor. |

### Strength, worked out on a computer

These are estimates for PETG parts printed with the settings below. No real part has been tested. It is a foot control, not a step to stand on.

| Test | Load | Margin |
|---|---|---|
| Foot pressing on the tread | 30 kg | about 3.6 times |
| Foot pressing on the shell, toe on the floor | 30 kg | about 3 times |
| Foot on the footswitch panel | 30 kg | about 3.1 times |
| Pulling the pedal off the ball joint | 30 kg | about 3.4 times |
| Pushing the ball joint sideways | 30 kg | about 7 times |

## 6. The electronics box

![The electronics box cut open](images/03-inside-the-box.png)
![The back of the case](images/06-back.png)

| Decision | Why |
|---|---|
| **Sockets level with the back panel** | Any lead plugs straight in. |
| **Socket panel fitted last** | The board goes in first, then the panel slides over its sockets. |
| **Power switch on the back** | It is well away from the footswitch. |
| **Screen on an 11° slope** | It faces the player. |
| **Footswitch clamped to a ribbed panel** | The panel takes the push and not the solder joints. |
| **Flat panels** | They print without supports. |

## 7. Printing it

Every STL file is already turned the right way up and is shaped to print **without supports**. All of them fit a 220 × 220 mm bed.

| File | Quantity | Colour in the pictures | Walls | Infill |
|---|---|---|---|---|
| `01-electronics-box.stl` | 1 | Red | 4 | 25% |
| `02-pedal-base.stl` | 1 | Red | 5 | 30% |
| `03-foot-control-panel.stl` | 1 | Black | 5 | 80% |
| `04-screen-panel.stl` | 1 | Red | 4 | 30% |
| `05-socket-panel.stl` | 1 | Black | 4 | 40% |
| `06-foot-plate-front.stl` | 1 | Light blue | 5 | 70% |
| `07-foot-plate-heel.stl` | 1 | Light blue | 5 | 40% |
| `08-tread-front.stl` | 1 | Blue | 5 | 80% |
| `09-tread-heel.stl` | 1 | Blue | 5 | 80% |
| `10-ball-joint-collar-half-print-2.stl` | **2** | Orange | 6 | 100% |
| `11-screen-clip-print-4.stl` | **4** | Any | 4 | 100% |
| `12-power-slider.stl` | 1 | Orange | 4 | 100% |

- Use PETG with a 0.2 mm layer height.
- The four `all-parts-plate` 3MF files hold every part, with the right quantities, walls and infill, laid out for a 256 × 256 mm bed. They mix colours, so use the STL files if you want each part in its own colour.
- `rubber-sole-template.svg` is the full-size outline of the sole. Print it at 100% and cut round it. It is 276 mm long, so it needs A3 paper or two sheets of A4.

## 8. BOM

Also in [`BOM.csv`](build-files/BOM.csv). The parts on the two boards are in their own BOM files under [`hardware/`](../hardware/).

| No. | Part | Made or bought | Qty | Size or model | Used for | Size is |
|---|---|---|---|---|---|---|
| 27 | Electronics box | Printed | 1 | 01-electronics-box.stl, PETG, about 146 g | Effects board and panels | Design size |
| 12 | Pedal base | Printed | 1 | 02-pedal-base.stl, PETG, about 328 g | Ball head and foot push | Design size |
| 17 | Foot control panel | Printed | 1 | 03-foot-control-panel.stl, PETG, about 41 g | Footswitch, light and volume | Design size |
| 15 | Screen panel | Printed | 1 | 04-screen-panel.stl, PETG, about 55 g | Touchscreen | Design size |
| 24 | Socket panel | Printed | 1 | 05-socket-panel.stl, PETG, about 15 g | Closes the back | Design size |
| 6 | Foot plate shell, front half | Printed | 1 | 06-foot-plate-front.stl, PETG, about 199 g | Gesture board and ball joint | Design size |
| 6 | Foot plate shell, heel half | Printed | 1 | 07-foot-plate-heel.stl, PETG, about 70 g | Battery and motion sensor | Design size |
| 2 | Tread, front | Printed | 1 | 08-tread-front.stl, PETG, about 83 g | Flat top of the pedal | Design size |
| 2 | Tread, heel | Printed | 1 | 09-tread-heel.stl, PETG, about 81 g | Flat top of the pedal | Design size |
| 9 | Ball joint collar, half | Printed | 2 | 10-ball-joint-collar-half-print-2.stl, PETG, about 5 g each | Locks the ball head to the pedal | Depends on the ball head |
| 16 | Screen clip | Printed | 4 | 11-screen-clip-print-4.stl, PETG, under 1 g each | Holds the screen | Design size |
| 8 | On/off slider | Printed | 1 | 12-power-slider.stl, PETG, under 1 g | Works the gesture board switch | Design size |
| 1 | Ribbed rubber sheet | Bought | 1 | At least 280 x 105 mm, 3 mm thick, cut with rubber-sole-template.svg | Grip | Design size |
| 21 | Effects unit board rev 1.0, assembled | From this repo | 1 | 185 x 125 mm | Sound, screen and MIDI | Gerber files; guitar jack height is an estimate |
| 5 | Gesture controller board rev 1.0, assembled | From this repo | 1 | 81.28 x 63.5 mm | Reads and sends the movement | Gerber files |
| 10 | Heavy-duty tripod swivel ball adapter | Bought | 1 | The Pi Hut SKU 103593, [shop page](https://thepihut.com/products/heavy-duty-tripod-swivel-ball-adapter) | Ball joint | Scaled from the shop photo, measure yours |
| 10 | Short set screw for the ball head | Bought | 1 | Same thread as the ball head side knob | Sets the stiffness | Measure the knob thread |
| 11 | 1/4"-20 UNC x 5/8" hex or cap screw | Bought | 1 | Head no taller than 5 mm | Holds the ball head to the base | Assumes a standard tripod thread |
| 11 | Steel washer | Bought | 1 | 25 mm across, 1.5 mm thick, hole for 1/4" or M6 | Under that screw | Design size |
| 10 | 1/4"-20 UNC hex nut | Bought | 1 | 7/16" across the flats | Holds the ball head to the pedal | Assumes a standard tripod thread |
| 14 | 3.5 inch capacitive touch IPS screen, ST7796 | Bought | 1 | Board 98 x 55.5 mm, glass 85 x 55.5 mm | Display and touch | Common module, check yours |
| 4 | M5Stack 6-axis IMU unit | Bought | 1 | About 32 x 24 x 8 mm | Feels the movement | Check the part you buy |
| 3 | Protected single-cell LiPo battery | Bought | 1 | 3.7 V, 1000 mAh or more, up to 52 x 35 x 10 mm, 2-pin PH plug | Powers the pedal | Check the part you buy |
| 25 | Snap-in rocker switch, KCD11 type | Bought | 1 | 15 x 10 mm face, 13.5 x 9 mm hole, 2 pins | Power switch on the back | Seller size |
| 26 | Panel DC socket | Bought | 1 | For a 5.5 mm plug, 11.2 mm hole | 9 V in | Check the part you buy |
| 18 | B20k pot and knob | Bought | 1 | 16 mm pot, 7 mm thread | Volume | Common size |
| 13, 28 | Stick-on rubber foot | Bought | 12 | 12 mm across, 4 mm high | Eight feet and four stops | Design size |
|  | M3 x 20 mm cap screw | Bought | 14 | Head no wider than 6 mm | Shell to treads, from below | Design size |
|  | M3 x 12 mm countersunk screw | Bought | 8 |  | Control panel and screen panel | Design size |
|  | M3 x 10 mm countersunk screw | Bought | 2 |  | Socket panel | Design size |
|  | M3 x 8 mm countersunk screw | Bought | 6 |  | Ball joint collar | Design size |
|  | M3 x 8 mm pan head screw | Bought | 2 |  | Effects board | Design size |
|  | M3 x 6 mm pan head screw | Bought | 8 |  | Gesture board and screen clips | Design size |
|  | M4 x 12 mm pan head screw | Bought | 2 |  | Joins the two halves of the shell | Design size |
|  | M4 x 10 mm pan head screw | Bought | 4 |  | Box to pedal base | Design size |
|  | M3 heat-set insert | Bought | 6 | For a 4.2 mm hole, up to 6 mm long | Ball joint collar | Design size |
|  | M4 heat-set insert | Bought | 4 | For a 5.6 mm hole, up to 8 mm long | Box to pedal base | Design size |

## 9. Building it

Test both boards on the bench before they go in the case.

**Ball joint and base**

1. Press the four M4 inserts into the side of the pedal base, and the six M3 inserts round the ball joint seat under the foot plate's front half.
2. Take the big knob off the ball head and fit the short set screw. Leave it a little loose.
3. Drop the 1/4" nut into its pocket in the foot plate's front half. Screw the ball head's thread into it until the disc sits flat in its seat.
4. Fit the two collar halves round the disc with six M3 × 8 countersunk screws.
5. Lower the ball head into the cup in the base, with the set screw facing the hex key hole. Fit the 1/4" screw and the big washer from below, and tighten them.
6. Bolt the electronics box to the base with four M4 × 10 screws from inside the box.

**Foot pedal**

7. Drop the slider into its slot in the front half.
8. Join the two halves of the shell with two M4 × 12 screws.
9. Fit the gesture board on its posts with four M3 × 6 screws. Its switch goes between the two prongs of the slider.
10. Put the motion sensor and the battery in their fences and pass their leads through the openings to the board. Check the battery plug against **B+** and **B-** on the board before you plug it in, because battery makers do not all wire it the same way.
11. Fit both treads, then fourteen M3 × 20 screws from underneath.
12. Glue on the rubber sole. Stick one rubber stop under the toe, one under the heel and two on the base.

**Electronics box**

13. Slide the effects board in from the back, front edge first, under the rails. Lower its back edge onto the two pegs and fit two M3 × 8 screws at the front.
14. Fit the 9V socket and the power switch to the socket panel, slide the panel over the sockets and fit two M3 × 10 countersunk screws.
15. Do the wiring below.
16. Put one footswitch nut on its thread, set to the height of the panel. Fit the foot control panel with four M3 × 12 countersunk screws, then the top nut.
17. Hold the screen in its panel with the four clips and M3 × 6 screws, connect it, and fit the panel with four M3 × 12 countersunk screws.
18. Stick on the eight rubber feet. Set the stiffness of the pedal with the hex key.

**Wiring**

| From | To on the effects board |
|---|---|
| 9V socket on the back | The 2-pin screw terminal **P1**: pin 1 is ground, pin 2 is +9 V |
| Power switch on the back | Test points **TP4** and **TP22**. Leave the board's own switch off |
| Volume pot | The **VOLUME** pads |
| Touchscreen | The 3.5" display header beside the Pico |

## 10. What to check first

| Check | Why |
|---|---|
| **The ball head**: height, body width, top disc width, thread, and the height and thread of its side screw | The shop gives no sizes. The design uses 55 mm, 33 mm, 33 mm and 1/4"-20, scaled from a photo. |
| **The touchscreen**: board, glass and pin positions | No exact model is chosen. The design uses a 98 × 55.5 mm board with 85 × 55.5 mm glass. |
| The height of the guitar jacks | The middle of the hole is taken as 6.35 mm above the board. |
| The effect light reaches the panel | Its legs must be left about 20 mm long. |
| The battery fits | No bigger than 52 × 35 × 10 mm. |
| The 9V plug polarity | Check it against P1 before you connect power. |

Print the screen panel and the two collar halves first. They are quick, and they show whether the screen and the ball head fit. Have someone qualified check the design before you use it, especially with a battery.

## 11. Files

| File | What it is |
|---|---|
| [`floorplan.html`](floorplan.html) | Interactive floorplan |
| [`build-files/print-files/`](build-files/print-files/) | Twelve STL files, and four 3MF plates with every part |
| [`build-files/cad/studio-jan-pedal-case-assembly.step`](build-files/cad/studio-jan-pedal-case-assembly.step) | The full design for CAD programs, with simple models of the boards |
| [`build-files/rubber-sole-template.svg`](build-files/rubber-sole-template.svg) | Full-size cutting outline for the sole |
| [`build-files/BOM.csv`](build-files/BOM.csv) | Everything to print and buy |
| [`images/`](images/) | The pictures on this page |

Under the same [licence](../LICENSE) as the rest of the project.
