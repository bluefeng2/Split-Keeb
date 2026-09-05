# SPLITKB

A custom wireless split mechanical keyboard powered by the nRF52840. Features an ergonomic split layout, OLED display on each half, rotary encoders, and a fully custom PCB and enclosure.

I made this project because I wanted to try something new, and there just so happened to be a guide on it, so I just followed it.

This project follows the Stasis Split Keyboard guide.

## 3D Model

Made in Fusion 360

![image](/Images/a.png)

## PCB

Made in KiCad

![image](/Images/b.png)

![image](/Images/c.png)

## BOM

| Name                          | Purpose            | Quantity | Total Cost (USD) | Distributor | Link                                                  |
| ----------------------------- | ------------------ | -------: | ---------------: | ----------- | ----------------------------------------------------- |
| Kailh V2 Choc Switches        | Switches           |        1 |            23.18 | AliExpress  | https://www.aliexpress.com/item/1005008382793794.html |
| SuperMini nRF52840            | Microcontroller    |        2 |             5.66 | AliExpress  | https://www.aliexpress.com/item/1005007383375306.html |
| EC11 Rotary Encoder           | Rotary Encoder     |        1 |             2.49 | AliExpress  | https://www.aliexpress.com/item/1005007644083514.html |
| Kailh Choc Hot Swap Sockets   | Hot Swap Sockets   |        1 |             0.99 | AliExpress  | https://www.aliexpress.com/item/1005009794038277.html |
| Keycaps                       | Keycaps            |        1 |            26.36 | AliExpress  | https://www.aliexpress.com/item/1005010264586378.html |
| LiPo Battery                  | Battery            |        1 |             7.28 | AliExpress  | https://www.aliexpress.com/item/1005009279554068.html |
| PCB                           | PCB                |        1 |            34.39 | JLCPCB      | N/A                                                   |
| Diodes                        | Key Matrix         |        1 |         Included | LCSC        | N/A                                                   |
| 806kΩ Resistor                | Battery Circuit    |        1 |         Included | LCSC        | N/A                                                   |
| 2MΩ Resistor                  | Battery Circuit    |        1 |         Included | LCSC        | N/A                                                   |
| Miscellaneous LCSC Components | Passive Components |        1 |             1.91 | LCSC        | N/A                                                   |

## Assembly Instructions:

### 1. PCB
 - Follow the schematic.
 - The only non-diode smd components are the resistors for the voltage divider.
 - The Pro Micro should be soldered with a gap large enough for the battery to fit underneath.
 - The OLED goes right above the Pro Micro

### 2. CASE
 - Screw in the pcb to the bottom case (CaseBottomR/L.stl), using heat set inserts and M3 bolts.
 - Rest the plate (CasePlateR/L.stl) on top of the pcb. The switches are hotswappabe.
 - Put in the switches.

### 3. Everything Else
 - Put the keycaps on.
 - Put the encoder knob on. (Knob.stl)

### 4. Firmware
 - Upload the Firmware in this repo to each side.