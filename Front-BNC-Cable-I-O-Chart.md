## Front-Panel I/O (BNC) Connector Information ##

This chart shows the internal and external connection information for the eight front-panel BNC ports.

| Output Signal | MESA Signal | MESA Pin       | LinuxCNC Module/Pin            | M-Code               |
|---------------|-------------|----------------|--------------------------------|----------------------|
| AOUT1         | AOUT6       | 7i83.TB2.19-20 | hm2_5i25.0.7i83.0.1.analogout6 | <M67\|M68> Q?? E0     |
| AOUT2         | AOUT7       | 7i83.TB2.23-24 | hm2_5i25.0.7i83.0.1.analogout7 | <M67\|M68> Q?? E1     |
| DOUT1         | OUTPUT13    | TB5.22         | hm2_5i25.0.7i76.0.0.output-13  | <M62|M63|M64|M65> P0 |
| DOUT2         | OUTPUT14    | TB5.23         | hm2_5i25.0.7i76.0.0.output-14  | <M62|M63|M64|M65> P1 |
| DIN1          | INPUT11     | TB6.12         | hm2_5i25.0.7i76.0.0.input.11   | M66 L0 E0            |
| DIN2          | INPUT12     | TB6.13         | hm2_5i25.0.7i76.0.0.input.12   | M66 L0 E1            |
| DIN3          | INPUT13     | TB6.14         | hm2_5i25.0.7i76.0.0.input.13   | M66 L0 E2            |
| DIN4          | INPUT14     | TB6.15         | hm2_5i25.0.7i76.0.0.input.14   | M66 L0 E3            |