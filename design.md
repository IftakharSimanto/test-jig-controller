# Test jig controller v1: block diagram, pin map, part list

Status: schematic and 4-layer board layout are complete (`test-jig-v1.kicad_sch`, `test-jig-v1.kicad_pcb`). Not yet built.

Added while drawing: a 220 Ω series resistor between each GPIO and its level shifter (limits current if firmware drives a pin while the shifter also drives it), 100 Ω series and a 100 k pull-down on each DUT-side IO, and a 1 k discharge resistor on the switched DUT rail.

## 1. Block diagram

```mermaid
flowchart LR
    USB[USB-C 5 V + data] --> ESD[USB ESD]
    ESD --> MCU[RP2040 + 4 MB flash + 12 MHz crystal]
    USB --> LDO[3.3 V LDO]
    LDO --> MCU

    subgraph DUT power
        SEL[Source jumper: 5 V / 3.3 V / EXT] --> SW[TPS2553 switch + current limit]
        SW --> SHUNT[0.1 ohm shunt + INA219]
    end
    USB --> SEL
    LDO --> SEL
    MCU -- EN / FAULT --> SW
    MCU -- I2C --> SHUNT

    subgraph Analog
        DIV[8 dividers + filter caps] --> ADC[MCP3208 12-bit ADC]
        REF[REF3030 3.0 V] --> ADC
    end
    MCU -- SPI --> ADC

    subgraph Digital IO
        LS[8 x SN74LVC1T45, one per pin]
        VIO[VIO jumper: 3.3 V / 5 V / from DUT] --> LS
    end
    MCU -- 8 data + 8 direction --> LS

    MCU --> RLY[2 x DPDT relay + drivers]
    MCU --> UI[Start button, lid input, pass LED, fail LED]

    SHUNT --> CONN[DUT connector 2x20]
    DIV --- CONN
    LS --- CONN
    PROG[Programmer headers: SWD + serial] --- CONN
    RLY --- RCON[Relay contact header]
```

## 2. Decisions and why

| Block | Choice | Reason |
|---|---|---|
| MCU | RP2040 | In stock at JLCPCB, most reference designs. |
| Current measurement | INA219 over I2C, 0.1 Ω shunt | Changed from my earlier suggestion of the RP2040's own ADC. The INA219 resolves about 0.1 mA and also reads the DUT rail voltage; the RP2040 ADC's offset would cost several mA of error. |
| Rail voltage readings | MCP3208 with a 3.0 V reference | 12-bit, 8 channels, one chip. |
| Level shifting | 8 × SN74LVC1T45, one direction pin each | An auto-direction shifter (TXS0108E) cannot do this job: its MCU-side supply must not exceed its DUT-side supply, so a 3.3 V MCU rules out 1.8 V targets. It is also unreliable into unknown loads. The LVC1T45 covers 1.65–5.5 V on both sides and drives 24 mA. |
| DUT power switch | TPS2553, limit set by one resistor | Hard current limit plus a fault flag. Firmware can trip at lower thresholds using the INA219 reading. |
| Programming pass-through | Passive: programmer header pins wired straight to the DUT connector | No extra parts. IO0/IO1 sit on UART0-capable pins, so the RP2040 can also talk serial to the DUT through the level shifters. |

### Limits of v1

- **DUT supply is 2.5–5.5 V only.** The TPS2553 does not go higher. A 12 V target needs a different switch (v2).
- **All 30 GPIOs are used.** There are no spare pins and the RP2040's own ADC is unused. If v2 needs more, move to the RP2350B (48 GPIOs).
- **Current limit is fixed by a resistor** at 400-500 mA (59 k), not software-adjustable.

## 3. RP2040 pin map

| GPIO | Net | Direction | Notes |
|---|---|---|---|
| 0 | IO0_A | bidir | Level shifter 0, MCU side. UART0 TX capable. |
| 1 | IO1_A | bidir | Level shifter 1. UART0 RX capable. |
| 2–7 | IO2_A … IO7_A | bidir | Level shifters 2–7. |
| 8–15 | IO0_DIR … IO7_DIR | out | High = drive DUT, low = read DUT. 10 k pull-down each, so every pin powers up as an input. |
| 16 | ADC_MISO | in | SPI0 RX, from MCP3208 DOUT. |
| 17 | ADC_CS | out | SPI0 CSn. |
| 18 | ADC_SCK | out | SPI0 SCK, 1 MHz max at 3.3 V. |
| 19 | ADC_MOSI | out | SPI0 TX, to MCP3208 DIN. |
| 20 | I2C_SDA | bidir | I2C0, INA219 at 0x40. 4.7 k pull-up. |
| 21 | I2C_SCL | out | I2C0. 4.7 k pull-up. |
| 22 | DUT_PWR_EN | out | TPS2553 enable, 10 k pull-down so DUT power is off at boot. |
| 23 | DUT_PWR_FAULT | in | TPS2553 fault, open drain, 10 k pull-up. Low = fault. |
| 24 | RELAY1 | out | To 2N7002 gate, 10 k pull-down. |
| 25 | RELAY2 | out | Same. |
| 26 | START_BTN | in | Active low, pull-up + 100 nF. |
| 27 | LID_CLOSED | in | Active low, pull-up + 100 nF + series 1 k. |
| 28 | LED_PASS | out | Green. |
| 29 | LED_FAIL | out | Red. |

Fixed-function pins: USB D+/D− through 27 Ω each, QSPI to flash, XIN/XOUT to the crystal, RUN to a reset button, SWCLK/SWDIO to a 3-pin debug header for the RP2040 itself.

## 4. Analog inputs

| Channel | Divider (top / bottom) | Full scale | Resolution |
|---|---|---|---|
| AIN0–3 | 100 k / 100 k | 6.0 V | 1.5 mV |
| AIN4–7 | 390 k / 100 k | 14.7 V | 3.6 mV |

Each channel has 100 nF to ground at the ADC pin. The high resistor values keep the load on the DUT rail under 60 µA; the cost is a slower settling time (about 25 ms after a step), which is fine for rail checks.

## 5. DUT connector (2×20, 2.54 mm)

| J7 pin | Signal |
|---|---|
| 1, 2 | DUT_PWR |
| 3, 4, 13, 14, 39, 40 | GND |
| 5-12 | AIN0-AIN7 |
| 15, 17, ... 29 (odd) | IO0-IO7 |
| 16, 18, ... 30 (even) | GND, one next to each IO |
| 31 | VIO (output with JP2 fitted, input from the DUT with JP2 open) |
| 32 | T_NRST |
| 33, 34, 35 | T_SWCLK, T_SWDIO, T_SWO |
| 36, 37 | T_UART_RX (to DUT RX), T_UART_TX (from DUT TX) |
| 38 | Spare, not connected |

Relay contacts (2 relays × 2 poles × 3 contacts = 12) go to a separate 2×6 header, J4.

## 6. Part list

"Checked" means I confirmed the part number against LCSC/JLCPCB listings on 2026-12-05. Stock moves, so confirm quantities when you order. 

### ICs and main parts

| Part | MPN | Package | LCSC # | JLCPCB type | Status |
|---|---|---|---|---|---|
| MCU | RP2040 | QFN-56 | C2040 | Extended | Checked |
| Flash, 32 Mbit | W25Q32JVSSIQ | SOIC-8 208 mil | C179173 | Extended | Checked |
| Crystal, 12 MHz, 20 pF | X322512MSB4SI | 3225 | C9002 | Basic | Checked |
| ADC, 8-ch 12-bit | MCP3208-CI/SL | SOIC-16 | C16939 | Extended | Checked, about 800 in stock, about $3.50 |
| Voltage reference, 3.0 V | REF3030AIDBZR | SOT-23 | C38423 | Extended | Checked |
| Current monitor | INA219AIDR | SOIC-8 | C138706 | Extended | Checked |
| DUT power switch | TPS2553DBVR | SOT-23-6 | C55266 | Extended | Checked |
| Level shifter × 8 | SN74LVC1T45DBVR | SOT-23-6 | C7843 | Extended | Checked |
| Relay × 2, DPDT 5 V | HFD4/5-SR | SMD 10×6.5 mm | C64399 | — | Number checked on LCSC; JLCPCB assembly stock not checked |
| USB-C receptacle | TYPE-C-31-M-12 | SMD | C165948 | Extended | Checked |
| USB ESD | USBLC6-2SC6 | SOT-23-6 | C7519 | — | Checked |
| LDO, 3.3 V 1 A | AMS1117-3.3 | SOT-223 | C6186 | Basic | Checked |
| Relay driver × 2 | 2N7002 | SOT-23 | C8545 | Basic | Checked |
| Flyback diode × 2 | 1N4148W | SOD-123 | C81598 | Basic | Checked |
| BOOTSEL / reset / start buttons | TS-1187A-B-A-B | SMD 5.1 mm | C318884 | — | Checked |
| LEDs, green and red | 0603 | 0603 | — | Basic | Pick from basic list |

### Passives (0402 unless noted)

| Value | Use | Qty (approx.) | LCSC # | Status |
|---|---|---|---|---|
| 100 nF | Decoupling, ADC input filters, debounce | 30 | C1525 | Checked |
| 1 µF | RP2040 core, reference output | 4 | C52923 | Checked |
| 10 µF (0805) | LDO in/out, DUT power in/out | 5 | — | Pick from basic list |
| 30 pF | Crystal load | 2 | C1570 | Checked |
| 27 Ω | USB series | 2 | C138021 | Checked |
| 1 k | Crystal series, LED, lid input | 5 | C11702 | Checked |
| 5.1 k | USB-C CC pull-downs | 2 | C25905 | Checked |
| 10 k | Pull-ups and pull-downs | 16 | C25744 | Checked |
| 4.7 k | I2C pull-ups | 2 | — | Pick from basic list |
| 100 k, 1 % | Dividers, DUT-side IO pull-downs | 20 | — | Pick from basic list |
| 390 k, 1 % | Dividers AIN4–7 | 4 | — | Pick from basic list |
| 0.1 Ω, 1 % (1206) | Current shunt | 1 | — | Pick; needs 1 % or better |
| 59 k, 1 % | TPS2553 current limit, 400-500 mA (datasheet equations 1-3) | 1 | - | Pick from basic list |

### Connectors (through-hole, cheapest to hand-solder yourself)

2×20 box header (DUT), 2×6 header (relay contacts), 2×5 1.27 mm (SWD in), 1×6 (serial in), 2-pin screw terminal (external DUT supply), 1×3 jumper headers × 2 (DUT source, VIO source), 2-pin headers for external start button and lid switch.

### Cost note

Parts come to roughly $12–15 per board. Most ICs are JLCPCB "extended" parts, each of which adds a one-time loading fee per order (about $3 each), so expect roughly $30 in fees on a small batch.
