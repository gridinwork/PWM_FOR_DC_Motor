# PWM speed controller with start / stop and emergency stop for a 12 V, 60 W DC motor

[Русская версия](README_RU.md)

![Board, 3D view](images/3d_front.png)

A general-purpose board for running a 12 V brushed DC motor. It does three things:

- **sets the speed** with PWM, from a potentiometer;
- **starts and stops the motor** with RUN and STOP buttons with lamps;
- **protects**: an emergency stop button switches the motor driver off in hardware, and the board watches current, voltage and temperature.

Inside: an STM32F107 microcontroller, a TI DRV8701 gate driver, an H-bridge of eight MOSFETs and an INA381 current amplifier.

> **Status: v1n, 18 Dec 2026. The board has not been built yet and there is no firmware for it.**
> The design was checked from the files only (schematic, Gerber, netlist, DRC). The currents below are design targets, not measurements. The pictures are 3D renders, not photos.

| Parameter | Value |
|---|---|
| Supply | 12 V DC, working range 11–14.8 V |
| Motor | brushed DC, one direction, **12 V / 60 W**, 5–7 A under load |
| Motor current | design target: 15 A continuous, 30 A for 1 s |
| PWM | 20 kHz or higher, 0–100 % |
| Current limit | set by firmware through a DAC, 10–12 A suggested |
| Speed control | 10 kΩ potentiometer |
| Start / stop | RUN (normally open) and STOP (normally closed) buttons, 12 V lamp outputs |
| Protection | emergency stop in hardware, two overcurrent circuits, supply voltage and MOSFET temperature sensing, fuses, TVS diodes |
| Supply capacitors | 4 × 1000 µF, 50 V |
| Board | 112.75 × 74.93 × 1.6 mm, 2 layers, 1 oz copper |
| Parts | 131 on the board, all with LCSC part numbers, **all SMD parts on the top side** |

## How it works

```mermaid
flowchart LR
  IN["X1<br/>12 V in"] --> F2["F2 30 A<br/>D2 TVS 3 kW<br/>4 x 1000 uF"]
  F2 --> BR["H-bridge<br/>Q1-Q8"]
  BR <--> M["X2<br/>motor"]
  BR --> SH["4 mOhm shunt"]
  F2 --> F1["F1 1.5 A<br/>D7, D4"] --> BK["U15 buck<br/>3.3 V"]
  BK --> MCU["U7<br/>STM32F107"]
  MCU -- "PWM, current limit" --> DRV["U2<br/>DRV8701"]
  DRV -- gates --> BR
  SH --> DRV
  SH --> INA["U8 INA381"] -- "current, overcurrent" --> MCU
  POT["X4<br/>speed"] --> MCU
  BTN["X3<br/>RUN, STOP"] <--> MCU
  ES["X5<br/>E-stop"] -- "nSLEEP, in hardware" --> DRV
  ES --> MCU
```

1. **Speed control.** The microcontroller reads the potentiometer and sends PWM to the DRV8701. The driver switches the bridge MOSFETs, so the motor gets full voltage in short pulses. The longer the pulse, the higher the average voltage and the speed.
2. **Between pulses** both low-side switches are on. The motor current keeps circulating through them and is not pushed back into the supply.
3. **Current is watched twice.** The DRV8701 limits it on every PWM cycle by itself. The INA381 gives the microcontroller a current reading and a separate overcurrent signal.
4. **The emergency stop does not depend on firmware.** Its contact holds the driver awake. When the contact opens, or the wire breaks, the driver turns all eight MOSFETs off.

### Power input

`X1 → F2 (30 A) → VCC` feeds the bridge. D2 (SMDJ24A, 3 kW) clamps short voltage spikes, four 1000 µF capacitors smooth the bridge current.

The logic has its own branch: `VCC → F1 (1.5 A) → D4 → VCC2 → U15 → 3.3 V`. D7 (SMCJ33A) works together with F1: at a dangerous voltage D7 conducts and blows the fuse, which saves the 3.3 V converter and the microcontroller.

**There is no reverse polarity protection.** Check the polarity with a multimeter before the first power-up.

### Motor driver and bridge

![Driver and bridge schematic](images/sch_bridge.png)

Each of the four bridge arms has two MOSFETs in parallel. The driver is controlled with two signals:

| IN1 (PA8) | IN2 (PA9) | Motor |
|---|---|---|
| 0 | 0 | coasts |
| 0 | 1 | runs, plus on terminal M+ (working direction) |
| 1 | 0 | would run the other way, not used |
| 1 | 1 | brakes through the low-side switches |

To run at part speed, keep IN2 = 1 and put inverted PWM on IN1. The bridge then alternates between "runs" and "brakes".

The driver's current limit is `I = (VREF − VOFF) / (20 × 0.004 Ω)`, where VREF comes from DAC output PA4 and VOFF is 50–250 mV. About 0.85 V gives 10 A, about 1.01 V gives 12 A (at VOFF = 50 mV).

### Measurements

| Signal | Pin | Scale |
|---|---|---|
| Motor current | PA2 | 80 mV per amp, saturates near 40 A |
| Supply voltage | PA3 | 0.0834 V per volt, reads about 0.4 V low because of D4 |
| MOSFET temperature | PC5 | NTC 10 kΩ, B3950 |
| Potentiometer | PA1 | full scale about 2.1 V; above 2.5 V means a broken ground wire |
| Overcurrent from INA381 | PB12 | low = fault, threshold from DAC PA5 |
| Driver fault | PB14 | low = fault |
| Driver is limiting current | PD11 | low = limiting |

While the bridge brakes, the current does not pass through the shunt, so neither protection sees it.

### Emergency stop

![Emergency stop schematic](images/sch_estop.png)

Use a latching button with one NC and one NO contact. Both contacts get +12 V from X5 pin 1.

- **NC contact (pin 2)** feeds `ESTOP_OK`, which drives nSLEEP of the driver and pin PE4. Contact open means the driver is off and the motor coasts. D11 also pulls PB12 low, so the timer can block the PWM at the same moment.
- **Q14 and Q13 watch the driver supply.** Q14 (P-MOSFET) compares VM_DRV with VCC. If VM is 0.5–1.5 V or more below VCC, for example when fuse F4 has blown or while VM is still decaying, Q14 turns on Q13 (N-MOSFET), and Q13 pulls `ESTOP_OK` to ground. The DRV8701 datasheet (p. 27, figure 33) does not allow nSLEEP to be high without a proper VM.
- **NO contact (pin 3)** feeds `ESTOP_NO` (pin PE2) and lets the firmware check the button.

| PE4 | PE2 | Meaning | Action |
|---|---|---|---|
| 1 | 0 | button released | motor may run |
| 0 | 1 | button pressed | stop |
| 0 | 0 | broken wire, or F3 has tripped | stop |
| 1 | 1 | NC wire shorted to +12 V or to the NO wire | fault, do not start until repaired |

The "1 / 1" case is important: the hardware stop does not work there, only the firmware can refuse to start.

This circuit is not a certified safety function. It does not brake the motor and cannot help if a MOSFET or the driver has failed short.

### Buttons and lamps

RUN is a normally open contact, STOP is normally closed, so a broken STOP wire acts like a pressed STOP. The inputs tolerate 12 V on the wire. R55 and R56 give about 5 mA through the contacts to keep them reliable. The lamps are 12 V, about 15–20 mA each, switched by Q11 and Q12, and their supply is protected by the resettable fuse F3.

## Connectors

![Connector map](images/connectors.png)

| Connector | Pins | Use |
|---|---|---|
| **X1** KF7.62-2P | 1 +12 V, 2 GND | supply, 14 AWG wire |
| **X2** KF7.62-2P | 1 M−, 2 M+ | motor, 14 AWG wire |
| **X3** DB125-2.54-6P | 1 GND, 2 RUN, 3 STOP, 4 +12 V lamps, 5 RUN lamp −, 6 STOP lamp − | buttons |
| **X4** DB125-2.54-3P | 1 3.3 V through 5.1 kΩ, 2 wiper, 3 GND | 10 kΩ linear potentiometer |
| **X5** DB125-2.54-3P | 1 +12 V, 2 NC return, 3 NO return | emergency stop |
| **H1** 1×6, 2.54 mm | 1 3.3 V, 2 SWCLK, 3 GND, 4 SWDIO, 5 NRST, 6 SWO | ST-Link |
| **H2** 1×3, 2.54 mm | 1 GND, 2 RX (PC11), 3 TX (PC10) | UART4, 3.3 V levels |

## Test points

Six bare pads, Ø1.5 mm, on the top side. Values are calculated, not measured.

| Point | Label | Signal | Expected |
|---|---|---|---|
| TP1 | VM | driver supply | same as the input, 11–14.8 V |
| TP2 | IOUT | INA381 output | 0.08 V per amp |
| TP3 | OCP# | overcurrent and emergency stop | 3.3 V in normal work, below 0.5 V on a fault |
| TP4 | ESTOP | driver enable | 2.5–3.4 V, about 0.15 V when the button is pressed |
| TP5, TP6 | GND | ground at U8 and at the driver | 0 V |

## What the firmware must do

The board needs its own firmware. The [original author's firmware](https://github.com/sascha432/motor_controller_stm32) is for a board with a display, an encoder and USB, so it is useful only as a reference for the clock, TIM1, ADC, DAC and DRV8701 setup.

1. Run TIM1 on PA8 and PA9 at 20 kHz or higher.
2. Set both DAC thresholds (PA4, PA5) before the motor starts.
3. Enable the TIM1 break input on PB12, **active low, with automatic output off** (`BreakState = TIM_BREAK_ENABLE`, `BreakPolarity = TIM_BREAKPOLARITY_LOW`, `AutomaticOutput = TIM_AUTOMATICOUTPUT_DISABLE`). The original code uses the opposite settings. With them the motor would restart by itself when the emergency stop is released.
4. Before every start check PE4 = 1 and PE2 = 0. After an emergency stop, start only on a new press of RUN.
5. Do not start if RUN is already held at power-up.
6. Treat PD9 high as STOP (the contact is normally closed).
7. Stop on low voltage (about 9 V), overheating, a driver fault and a stalled motor.
8. Enable the independent watchdog.
9. Stop if the potentiometer reads above 0.76 of the ADC range (code about 3110 of 4095): its ground wire is broken.
10. If PWM is on but the current is zero, fuse F4 may have blown. Since v1m Q14 and Q13 hold nSLEEP low in hardware, and PE4 then reads 0 as if the button were pressed. The firmware may also switch PE4 to an open-drain output and drive it **only low, never high**.
11. Overvoltage: above about 18 V on VCC (about 19 V at 25 °C) D14 makes Q14 and Q13 pull nSLEEP, PE4 and PB12 low — the same signal as the emergency button or a blown F4. Do not restart the motor automatically; require a new RUN press. A short spike when the supply is connected may trip it once: clear the fault after start-up if `ESTOP_OK` and PE2 are normal.

Other pins: RUN lamp PB11, STOP lamp PE6, RUN button PD8, EEPROM AT24C02 on PB8 / PB9 (address 0x50). The full list is in [nets.md](hardware/schematic/nets.md).

## Checking the design

Notes for anyone who wants to review the board, a person or an AI agent.

**Source of truth for connections:** the netlist [PCB_PWM_v1n_netlist_protel2.net](hardware/schematic/PCB_PWM_v1n_netlist_protel2.net), [nets.md](hardware/schematic/nets.md) and [pins.csv](hardware/schematic/pins.csv). The PDF schematic is for reading. The EasyEDA project has the same schematic and board.

**Expected numbers.** If you count something else, something is wrong.

| What | Value |
|---|---|
| Parts | 131, plus 6 test points TP1–TP6 (bare pads, not in the BOM and not in the placement file) |
| Nets | 77 |
| Connected pins | 392 (386 on parts, 6 on test points) |
| JLCPCB BOM | 55 LCSC part numbers; the F1 fuse link is bought separately |
| Placement file (CPL) | 131 rows, **all on the top side** |
| DRC | 16 messages, all expected: 8 silkscreen polarity lines inside the footprints of U9–U12 and 8 at the Kelvin pads of RSHUNT. The full list is in [DRC_report.txt](hardware/checks/DRC_report.txt). Any other message is a real problem |
| Ground vias under the shunt | 107 in the top ground pour around RSHUNT (one more or less depending on where you draw the area) |
| Copper against the netlist | no opens. The only joined nets are the Kelvin connections of RSHUNT: SP and SP2 with `$2N13`, SN and SN2 with GND |
| Bottom side | no SMD parts and no bottom paste layer in the Gerber. Only through-hole leads come out: X1–X5, H1, H2, U9–U12 and the F1 holder, up to 3.4 mm |

**What to check:**

1. Every IC and transistor against its datasheet ([DATASHEETS.md](hardware/DATASHEETS.md)): pin 1, pinout, ratings at 11–14.8 V.
2. Power path for 15 A continuous and 30 A for 1 s on 1 oz copper: pours from X1 through F2, the bridge, RSHUNT and X2.
3. Input protection: D2 clamps at 38.9 V at 77 A. Compare with the DRV8701 VM limit (47 V) and the MOSFETs (100 V).
4. Gate drive, current sensing and the emergency stop chain as described above.
5. Placement: rotation and pin 1 of every part in the CPL against its footprint.
6. The firmware requirements in "What the firmware must do".

**Not verified yet:**

- stock of D2 (LCSC C438159), Q14 (C15127), Q13 (C37130), D13 (C2103), D14 (C43490) and R57 (C160067) at the JLCPCB warehouse at the time of ordering;
- the VM monitor on a built board: with F4 removed and 11–14.8 V at X1, TP4 must be below 0.05 V; with VM fed below VCC, TP4 must drop before VCC − VM reaches 1.9 V (11 V input);
- rotation of D2 in the JLCPCB assembly preview: the cathode band must face U10;
- voltage spikes on VCC and the temperature near the shunt at 15 A: only on a built board. VCC spikes on the drains of Q1 and Q5, measured against the low-side sources, should stay below 17 V in all modes including braking: since v1n the VM monitor (D14) also stops the driver at about 18–19 V.

`hardware/checks/pcb_state.json` lists every part with its pads and nets, every track, via and pour. Coordinates there are in mil, in the EasyEDA coordinate system.

## Changes in v1n (18 Dec 2026)

Fixes after the review of v1m:
- **D14 BZT52C18 (18 V)** across Q14 (cathode on VCC, anode on VM_FLT). Without it, a 38.9 V surge clamped by D2 would put up to 38.9 V across the closed Q14, whose limit is 30 V. Now VDS of Q14 stays at or below 19.1 V. During such a surge D14 conducts, Q13 turns on and the driver sleeps for the duration of the surge.
- **R62 30 kΩ / R63 10 kΩ** instead of 100 kΩ / 33 kΩ: lower node impedance, so the leakage of Q14 when hot cannot turn on Q13 (0.19 V at 25 µA instead of up to 1.3 V).
- F4 is a time-lag fuse, not a PTC; descriptions corrected. Unused encoder notes removed from the schematic.
- The reviewer approved v1n for a prototype order (18 Dec 2026). It has not been built or measured yet.

## Changes in v1m (18 Dec 2026)

- **Fix: the VM monitor of v1l did not work.** In v1l a P-MOSFET (Q13 AO3401A) with its gate and drain at ground had to pull nSLEEP low when VM was missing. Such a switch cannot pull its source below its own threshold, 0.5–1.3 V, while nSLEEP needs ≤ 0.8 V for a guaranteed low. Found by two independent reviews.
- **New circuit:** Q14 (AO3401A) compares VM_DRV with VCC: source on VCC, gate on VM_DRV through R61 100 kΩ, D13 BZT52C10 (10 V) and C48 10 nF between gate and source. When VM is 0.5–1.5 V or more below VCC (F4 blown or VM still decaying), Q14 turns on and drives the gate of **Q13 (AO3422, N-channel)** through R62 30 kΩ / R63 10 kΩ (v1n) to 2.7–3.8 V. Q13 pulls `ESTOP_OK` (nSLEEP) to about 2 mV. This acts before the limit of the DRV8701 datasheet, figure 33 (at 11 V input VM may sag by 1.9 V). In normal work VCC − VM is about 10 mV, so Q14 stays off.
- R57 now uses the matching library part for KOA RK73H2ATTD1501F (in v1l only the part numbers were changed).
- The unused display note was removed from the schematic.

## Changes in v1l (18 Dec 2026)

- *(replaced in v1m, did not work)* **Q13 (AO3401A, P-channel, SOT-23) with R61 33 kΩ and R62 10 kΩ** were meant to hold nSLEEP of the driver low when VM is missing (fuse F4 blown). Worst case with 1 % resistors: at 11–14.8 V input VGS of Q13 is −0.12…+0.16 V, so it stays off; at the 38.9 V TVS clamp its gate sees at most 9.2 V (limit ±12 V).
- **R57** is now a 0.25 W 0805 resistor (KOA RK73H2ATTD1501F, LCSC C160067). With Q13 on, it dissipates up to 0.136 W at 14.8 V, more than the old 0.125 W part allows.
- **H2 (UART)** moved 2 mm to the right, away from mounting hole MH1; its TX and RX tracks on the bottom layer were rerouted.
- New net VM_OK; 2 new ground vias near Q13. The board size and all other connectors are unchanged; all SMD parts stay on the top side.

## Changes in v1k (18 Dec 2026)

Fixes after an independent review of v1j. The circuit and all connections are unchanged; all SMD parts stay on the top side.

- **D2 anode** is joined to ground with solid copper (a 2.54 mm track to three ground vias) instead of four 0.25 mm thermal spokes. The ground pads of C42–C45 are also joined with solid copper.
- **C42 and C43** moved 0.8 mm away from terminal X1: the gap to the X1 housing is now about 1.3 mm. They stay at the input next to D2 and work as an input filter.
- **C44 and C45** moved next to the ground end of the shunt RSHUNT: about 3 mm to RSHUNT pin 2 through solid copper. VCC reaches them through one via and a 1 mm track on the bottom layer into the bottom VCC pour.
- To make room, 41 ground vias under C44 and C45 were removed and 12 were added nearby. The 6 VCC vias near Q5 and Q6 removed in v1j are back.
- The "Bottom" notes and dashed frames were removed from the schematic.

## Changes in v1j (18 Dec 2026)

- **All SMD parts are on the top side**, so the board is assembled on one side only. Through-hole parts are soldered from the bottom as before.
- Two TVS diodes SMCJ24A (1.5 kW each, D2 and D3, on the bottom) are replaced with **one SMDJ24A (3 kW, LCSC C438159)** on the top next to X1. Same 24 V standoff voltage, same 38.9 V clamping, same SMC package, twice the pulse current of one old diode. D3 is gone.
- C42–C45 (10 µF) moved to the top: C42 and C43 next to D2, C44 and C45 next to the drains of Q5 and Q6.
- New 3 mm VCC track to D2, 4 ground vias added, 6 VCC vias under C44 and C45 removed. All other routing, the board size, holes and connectors are unchanged.

## Dimensions

Origin is the lower left corner, top view, in mm.

| Item | Value |
|---|---|
| Board | 112.75 × 74.93 × 1.6, corner radius 3 |
| Holes | 4 × Ø3.2 (M3): (3.55; 3.80), (109.19; 3.80), (3.55; 71.13), (109.19; 71.13) |
| Height above the board | 24.9 (capacitors), terminals X1 and X2 12.1 |
| Below the board | 3.4 (only through-hole leads, no parts) |

![Side view](images/3d_side.png)

## Files

| Folder | Contents |
|---|---|
| [hardware/easyeda](hardware/easyeda) | ready EasyEDA Pro project, schematic and board together. Open with File → Import → EasyEDA Pro |
| [hardware/schematic](hardware/schematic) | schematic as PDF and SVG, netlist, and plain-text tables: [nets](hardware/schematic/nets.md) and [pins](hardware/schematic/pins.csv) |
| [hardware/gerber](hardware/gerber) | Gerber and drill files, one zip |
| [hardware/assembly](hardware/assembly) | BOM and placement file for JLCPCB, full BOM with manufacturers |
| [hardware/3d](hardware/3d) | STEP model with all parts |
| [hardware/checks](hardware/checks) | DRC report and rules, IPC-D-356A netlist, `pcb_state.json` (parts, tracks, vias and pours for scripts) |
| [hardware/DATASHEETS.md](hardware/DATASHEETS.md) | links to the part pages with datasheets |

To download everything at once: **Code → Download ZIP**.

## Ordering

2 layers, 1.6 mm, 1 oz copper, lead-free HASL, assembly on **one side**: all SMD parts are on the top. Through-hole parts are soldered from the bottom.

- In the JLCPCB viewer check the rotation and pin 1 of every IC, diode, transistor and terminal before paying. The placement file has not been checked there yet.
- The fuse link for F1 is not assembled by the factory. Buy it separately: 5 × 20 mm, 1.5 A, fast-acting, with a DC voltage rating in its datasheet.

## First power-up

1. Check the polarity on X1 and look for a short between +12 V and GND.
2. Power the board from a bench supply with a low current limit, motor disconnected. The 3.3 V LED (D8) should light up.
3. Flash the firmware through H1 and check the buttons, the potentiometer and all four emergency stop states without the motor.
4. Connect the motor with a low current limit first, then raise it and watch the MOSFET temperature.

## Known limits

- No reverse polarity protection and no isolation between two supplies.
- A long automotive load dump (tens to hundreds of milliseconds) can destroy D2. Short spikes are clamped.
- If F4 blows, the driver loses power but its fault output stays high. Since v1m Q14 and Q13 then hold nSLEEP low, and the firmware can detect the fault as "PWM is on, current is zero".
- A broken ground wire on the potentiometer looks like a high speed setting. From v1i the firmware can detect it (item 9), there is no hardware protection.
- Heating at 15 A has not been measured. By calculation the board dissipates about 4–5 W there and about 1 W at 5–7 A.
- The MOSFET manufacturer gives no package drawing for this exact part. The footprint was checked against another part in the same package.

## Schematic

![Schematic](images/schematic.png)

## More views

| Power side | Top | Bottom |
|---|---|---|
| ![Power side](images/3d_power_side.png) | ![Top](images/3d_top.png) | ![Bottom](images/3d_bottom.png) |

| PCB top (Gerber) | PCB bottom (Gerber, seen from below) |
|---|---|
| ![PCB top](images/pcb_top.png) | ![PCB bottom](images/pcb_bottom.png) |

## Origin and license

This board is derived from [DC Motor Controller](https://oshwlab.com/sascha23095123423/project_dzierqaj) rev 1.2 by sascha432, Apache License 2.0.

**Removed:** display, encoder, USB, LED string driver, speed sensor connector.
**Added:** screw terminals, RUN and STOP inputs, lamp switches, speed potentiometer input, two-channel emergency stop, separate driver fuse, test points.
**Replaced:** MOSFETs, input TVS diodes and several passive parts. The board was rearranged and shortened.

Published under the same [Apache License 2.0](LICENSE), see [NOTICE](NOTICE). The design comes without any warranty; check it yourself before building.

GEC Engineering
