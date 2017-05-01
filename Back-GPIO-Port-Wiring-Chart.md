## Control Box Back-Panel GPIO Wiring Chart ##

This chart contains the wiring information for the connectors on the rear side of the controller box. Connectors are numbered from left to right, and pins are numbered from left to right & top to bottom.

### JP1 ###

| Connector Pin (From top) | Internal Wire Color | Output Signal   | MESA Signal | MESA Pin    | LinuxCNC Module/Pin          | Device     | MCode |
|--------------------------|---------------------|-----------------|-------------|-------------|------------------------------|------------|-------|
| 1                        | Blue                | ESTOP_IN_CH1_A  | INPUT27     | 7I76.TB5.12 | hm2_5i25.0.7i76.0.0.input-27 | ESTOP_LOOP |       |
| 2                        | Blue/White          | ESTOP_IN_CH1_B  |             |             |                              | ESTOP_LOOP |       |
| 3                        | Brown               | ESTOP_IN_CH2_A  |             |             |                              | ESTOP_LOOP |       |
| 4                        | Brown/White         | ESTOP_IN_CH2_B  |             |             |                              | ESTOP_LOOP |       |
| 5                        | Green               | ESTOP_OUT_CH1_A |             |             |                              | ESTOP_LOOP |       |
| 6                        | Green/White         | ESTOP_OUT_CH1_B |             |             |                              | ESTOP_LOOP |       |
| 7                        | Orange              | ESTOP_OUT_CH2_A |             |             |                              | ESTOP_LOOP |       |
| 8                        | Orange/White        | ESTOP_OUT_CH2_B |             |             |                              | ESTOP_LOOP |       |

### JP2 ###

| Connector Pin (From top) | Internal Wire Color | Output Signal | MESA Signal | MESA Pin    | LinuxCNC Module/Pin          | Device | MCode |
|--------------------------|---------------------|---------------|-------------|-------------|------------------------------|--------|-------|
| 1                        | Brown               | GPI0          | INPUT4      | 7I76.TB6.5  | hm2_5i25.0.7i76.0.0.input-4  |        |       |
| 2                        | Brown/White         | GPI1          | INPUT5      | 7I76.TB6.6  | hm2_5i25.0.7i76.0.0.input-5  |        |       |
| 3                        | Blue                | GPI2          | INPUT6      | 7I76.TB6.7  | hm2_5i25.0.7i76.0.0.input-6  |        |       |
| 4                        | Blue/White          | GPI3          | INPUT7      | 7I76.TB6.8  | hm2_5i25.0.7i76.0.0.input-7  |        |       |
| 5                        | Green               | GPI4          | INPUT7      | 7I76.TB6.9  | hm2_5i25.0.7i76.0.0.input-8  |        |       |
| 6                        | Green/White         | GPI5          | INPUT9      | 7I76.TB6.10 | hm2_5i25.0.7i76.0.0.input-9  |        |       |
| 7                        | Orange              | GPI6          | INPUT10     | 7I76.TB6.11 | hm2_5i25.0.7i76.0.0.input-10 |        |       |
| 8                        | Orange/White        | GND           |             | GND         |                              |        |       |

### JP3 ###

| Connector Pin (From top) | Internal Wire Color | Output Signal | MESA Signal | MESA Pin    | LinuxCNC Module/Pin           | Device               | MCode                |
|--------------------------|---------------------|---------------|-------------|-------------|-------------------------------|----------------------|----------------------|
| 1                        | Brown               | GPO0          | OUTPUT0     | 7I76.TB6.17 | hm2_5i25.0.7i76.0.0.output-00 | Electronic gas valve | <M62|M63|M64|M65> P2 |
| 2                        | Brown/White         | GPO1          | OUTPUT1     | 7I76.TB6.18 | hm2_5i25.0.7i76.0.0.output-01 | Electronic gas valve | <M62|M63|M64|M65> P3 |
| 3                        | Blue                | GPO2          | OUTPUT2     | 7I76.TB6.19 | hm2_5i25.0.7i76.0.0.output-02 |                      |                      |
| 4                        | Blue/White          | GPO3          | OUTPUT3     | 7I76.TB6.20 | hm2_5i25.0.7i76.0.0.output-03 |                      |                      |
| 5                        | Green               | GPO4          | OUTPUT4     | 7I76.TB6.21 | hm2_5i25.0.7i76.0.0.output-04 |                      |                      |
| 6                        | Green/White         | GPO5          | OUTPUT5     | 7I76.TB6.22 | hm2_5i25.0.7i76.0.0.output-05 |                      |                      |
| 7                        | Orange              | GPO6          | OUTPUT6     | 7I76.TB6.23 | hm2_5i25.0.7i76.0.0.output-06 |                      |                      |
| 8                        | Orange/White        | GND           |             | GND         |                               |                      |                      |

### JP4 ###

| Connector Pin (From top) | Internal Wire Color | Output Signal | MESA Signal | MESA Pin   | LinuxCNC Module/Pin         | Device | MCode |
|--------------------------|---------------------|---------------|-------------|------------|-----------------------------|--------|-------|
| 1                        | Brown               | GPI7          | INPUT16     | 7I76.TB5.1 | hm2_5i25.0.7i76.0.0.input16 |        |       |
| 2                        | Brown/White         | GPI8          | INPUT17     | 7I76.TB5.2 | hm2_5i25.0.7i76.0.0.input17 |        |       |
| 3                        | Blue                | GPI9          | INPUT18     | 7I76.TB5.3 | hm2_5i25.0.7i76.0.0.input18 |        |       |
| 4                        | Blue/White          | GPI10         | INPUT19     | 7I76.TB5.4 | hm2_5i25.0.7i76.0.0.input19 |        |       |
| 5                        | Green               | GPI11         | INPUT20     | 7I76.TB5.5 | hm2_5i25.0.7i76.0.0.input20 |        |       |
| 6                        | Green/White         | GPI12         | INPUT21     | 7I76.TB5.6 | hm2_5i25.0.7i76.0.0.input21 |        |       |
| 7                        | Orange              | GPI13         | INPUT22     | 7I76.TB5.7 | hm2_5i25.0.7i76.0.0.input22 |        |       |
| 8                        | Orange/White        | GND           |             | GND        |                             |        |       |

### JP5 ###

| Connector Pin (From top) | Internal Wire Color | Output Signal | MESA Signal | MESA Pin   | LinuxCNC Module/Pin         | Device        | MCode |
|--------------------------|---------------------|---------------|-------------|------------|-----------------------------|---------------|-------|
| 1                        | Brown               | GPI14         | INPUT0      | 7I76.TB6.1 | hm2_5i25.0.7i76.0.0.input-0 | Y-Home Switch |       |
| 2                        | Brown/White         | GND           |             | 24V        |                             | -             |       |
| 3                        | Blue                | GPI15         | INPUT1      | 7I76.TB6.2 | hm2_5i25.0.7i76.0.0.input-1 | X-Home Switch |       |
| 4                        | Blue/White          | GND           |             | 24V        |                             | -             |       |
| 5                        | Green               | GPI16         | INPUT2      | 7I76.TB6.3 | hm2_5i25.0.7i76.0.0.input-2 | Z-Home Switch |       |
| 6                        | Green/White         | GND           |             | 24V        |                             | -             |       |
| 7                        | Orange              | GPI17         | INPUT3      | 7I76.TB6.4 | hm2_5i25.0.7i76.0.0.input-3 |               |       |
| 8                        | Orange/White        | GND           |             | 24V        |                             |               |       |

### JP6 ###

| Connector Pin (From top) | Internal Wire Color | Output Signal | MESA Signal | MESA Pin    | LinuxCNC Module/Pin | Device | MCode |
|--------------------------|---------------------|---------------|-------------|-------------|---------------------|--------|-------|
| 1                        | Brown               | AOUT0         | AOUT0       | 7I83.TB2.4  |                     |        |       |
| 2                        | Brown/White         | AGND          | AGND        | 7I83.TB2.3  |                     |        |       |
| 3                        | Blue                | AOUT1         | AOUT1       | 7I83.TB2.8  |                     |        |       |
| 4                        | Blue/White          | AGND          | AGND        | 7I83.TB2.7  |                     |        |       |
| 5                        | Green               | AOUT2         | AOUT2       | 7I83.TB2.16 |                     |        |       |
| 6                        | Green/White         | AGND          | AGND        | 7I83.TB2.15 |                     |        |       |
| 7                        | Orange              | AOUT3         | AOUT3       | 7I83.TB2.12 |                     |        |       |
| 8                        | Orange/White        | AGND          | AGND        | 7I83.TB2.11 |                     |        |       |

### JP7 ###

| DB25 Pin | Wire Color        | Output Signal | MESA Signal | MESA Pin | LinuxCNC Module/Pin           |
|----------|-------------------|---------------|-------------|----------|-------------------------------|
| 1        | WHITE             | XSTEP         | STEP0+      | TB2.3    | hm2_5i25.0.stepgen.00.        |
| 2        | BLACK/RED         | GND           | GND         | TB2.1    |                               |
| 3        | GREEN             | XDIR          | DIR0+       | TB2.5    | hm2_5i25.0.stepgen.00.        |
| 4        | ORANGE            | GND           | GND         | TB2.1    |                               |
| 5        | BLUE              | XEN           | OUTPUT8     | TB5.17   | hm2_5i25.0.7i76.0.0.output-08 |
| 6        | RED               | GND           | GND         |          |                               |
| 7        | WHITE/BLACK       | YSTEP         | STEP1+      | TB2.9    | hm2_5i25.0.stepgen.01.        |
| 8        | GREEN/BLACK       | GND           | GND         | TB2.7    |                               |
| 9        | RED/BLACK         | YDIR          | DIR1+       | TB2.11   | hm2_5i25.0.stepgen.01.        |
| 10       | BLUE/BLACK        | GND           | GND         | TB2.7    |                               |
| 11       | ORANGE/BLACK      | YEN           | OUTPUT9     | TB5.18   | hm2_5i25.0.7i76.0.0.output-09 |
| 12       | BLACK/WHITE       | GND           | GND         |          |                               |
| 13       | RED/WHITE/BLACK   | GPO7          | OUTPUT7     | TB6.24   | hm2_5i25.0.7i76.0.0.output-07 |
| 14       | GREEN/BLACK/WHITE | ZSTEP         | STEP2+      | TB2.15   | hm2_5i25.0.stepgen.02.        |
| 15       | RED/GREEN         | GND           | GND         | TB2.13   |                               |
| 16       | BLUE/RED          | ZDIR          | DIR2+       | TB2.17   | hm2_5i25.0.stepgen.02.        |
| 17       | WHITE/RED/BLACK   | GND           | GND         | TB2.13   |                               |
| 18       | ORANGE/RED        | ZEN           | OUTPUT10    | TB5.19   | hm2_5i25.0.7i76.0.0.output-10 |
| 19       | BLACK/RED/WHITE   | GND           | GND         |          |                               |
| 20       | WHITE/RED         | N/C           | OUTPUT13    | TB5.22   | hm2_5i25.0.7i76.0.0.output-13 |
| 21       | ORANGE/GREEN      | GPI18         | INPUT23     | TB5.8    | hm2_5i25.0.7i76.0.0.input-23  |
| 22       | BLUE/WHITE        | GPI19         | INPUT24     | TB5.9    | hm2_5i25.0.7i76.0.0.input-24  |
| 23       | BLACK             | GPI20         | INPUT25     | TB5.10   | hm2_5i25.0.7i76.0.0.input-25  |
| 24       | GREEN/WHITE       | GPI21         | INPUT26     | TB5.11   | hm2_5i25.0.7i76.0.0.input-26  |
| 25       | RED/WHITE         | GND           | GND         |          | Rewire to +24V                |

### JP8 ###

| DB25 Pin | Wire Color      | Output Signal | MESA Signal  | MESA Pin | LinuxCNC Module/Pin           |
|----------|-----------------|---------------|--------------|----------|-------------------------------|
| 1        | BLACK           | ASTEP         | STEP3+       | TB2.21   | hm2_5i25.0.stepgen.03.        |
| 2        | RED             | GND           | GND          | TB2.19   |                               |
| 3        | WHITE           | ADIR          | DIR3+        | TB2.23   | hm2_5i25.0.stepgen.03.        |
| 4        | GREEN           | GND           | GND          | TB2.19   |                               |
| 5        | ORANGE          | AEN           | OUTPUT11     | TB5.20   | hm2_5i25.0.7i76.0.0.output-11 |
| 6        | BLUE            | GND           | GND          |          |                               |
| 7        | BROWN           | BSTEP         | STEP4+       | TB3.3    | hm2_5i25.0.stepgen.04.        |
| 8        | YELLOW          | GND           | GND          | TB3.1    |                               |
| 9        | VIOLET          | BDIR          | DIR4+        | TB3.5    | hm2_5i25.0.stepgen.04.        |
| 10       | GREY            | GND           | GND          | TB3.1    |                               |
| 11       | PINK            | BEN           | OUTPUT12     | TB5.21   | hm2_5i25.0.7i76.0.0.output-12 |
| 12       | TAN             | GND           | GND          |          |                               |
| 13       | RED/GREEN       | GPO8          | OUTPUT14     | TB5.23   | hm2_5i25.0.7i76.0.0.output-14 |
| 14       | RED/YELLOW      | SPINDLE-      | SPINDLE-     | TB4.1    |                               |
| 15       | RED/BLACK       | SPINDLE_OUT   | SPINDLE_OUT  | TB4.2    |                               |
| 16       | WHITE/BLACK     | SPINDLE+      | SPINDLE+     | TB4.3    |                               |
| 17       | WHITE/RED       | SPINDLE_EN-   | SPINDLE_EN-  | TB4.5    |                               |
| 18       | WHITE/GREEN     | SPINDLE_EN+   | SPINDLE_EN+  | TB4.6    |                               |
| 19       | WHITE/YELLOW    | SPINDLE_DIR-  | SPINDLE_DIR- | TB4.7    |                               |
| 20       | WHITE/BLUE      | SPINDLE_DIR+  | SPINDLE_DIR+ | TB4.8    |                               |
| 21       | WHITE/BROWN     | IDX           | IDX          | TB3.13   |                               |
| 22       | WHITE/ORANGE    | ENCA          | ENCA         | TB3.7    |                               |
| 23       | WHITE/GREY      | ENCB          | ENCB         | TB3.10   |                               |
| 24       | WHITE/VIOLET    | 5V            | +5VP         | TB3.12   |                               |
| 25       | WHITE/BLACK/RED | GND           | GND          | TB3.9    |                               |
