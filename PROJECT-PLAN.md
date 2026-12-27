# i.MX 8M Plus single-board computer: full project plan

**Goal:** go through the complete workflow of a complex board design, on one board, covering as many areas of board design as practical.
**Fabrication:** optional. You decide at the end of Stage 6, with a real quote.
**Tool:** KiCad 10.
**Written:** 27 December 2026.

Because the board may never be built, each stage ends with a **gate**: a calculation, simulation or review that has to pass before you move on. The gates replace the measurements you would make on real hardware.

## Contents

1. [How to use this plan](#1-how-to-use-this-plan)
2. [Scope](#2-scope)
3. [References](#3-references)
4. [Stage 0: Setup](#4-stage-0-setup)
5. [Stage 1: Architecture](#5-stage-1-architecture)
6. [Stage 2: Schematic](#6-stage-2-schematic)
7. [Stage 3: Stack-up and design rules](#7-stage-3-stack-up-and-design-rules)
8. [Stage 4: Placement, fanout and DRAM](#8-stage-4-placement-fanout-and-dram)
9. [Stage 5: Power planes and the other interfaces](#9-stage-5-power-planes-and-the-other-interfaces)
10. [Stage 6: Release, quote and bring-up plan](#10-stage-6-release-quote-and-bring-up-plan)
11. [Risks](#11-risks)
12. [What is not verified yet](#12-what-is-not-verified-yet)
13. [Appendix A: Power rail answer key](#appendix-a-power-rail-answer-key)
14. [Appendix B: Constraint tables](#appendix-b-constraint-tables)
15. [Appendix C: Design review checklist](#appendix-c-design-review-checklist)

---

## 1. How to use this plan

- Work through the stages in order. Later stages depend on decisions made in earlier ones, and changing a pin assignment after routing is expensive.
- Do the exercises before looking at NXP's answer. Comparing your answer with theirs teaches more than copying it.
- Keep a decision log (`docs/decisions.md`). For each choice, write what you picked, what you rejected and why. This is what you will reread if the board is ever built.
- Three kinds of statement appear below:
  - **[Doc]** comes from a document, with the section given.
  - **[Calc]** is arithmetic you can repeat.
  - **[Judgement]** is my recommendation. Challenge it.

Short names used for the documents:

| Short name | Document |
|---|---|
| **DS** | i.MX 8M Plus consumer datasheet, IMX8MPCEC |
| **HDG** | i.MX 8M Plus Hardware Developer's Guide, IMX8MPHDG Rev 1.2 |
| **PMIC** | PCA9450 datasheet, Rev 2.3 |
| **BB** | NXP base board schematic, `SPF-46370_B1.pdf` (page numbers refer to its sheets) |
| **RM** | i.MX 8M Plus Reference Manual, IMX8MPRM (you don't have this yet) |

---

## 2. Scope

### 2.1 What goes on the board

| Block | Choice | What it teaches |
|---|---|---|
| Processor | i.MX 8M Plus, 15 x 15 mm, 0.5 mm pitch FCBGA | Fine-pitch BGA fanout, multi-rail power |
| Memory | LPDDR4, 32-bit, 200-ball | Picosecond delay matching, crosstalk, signal simulation |
| Power chip | PCA9450C | Sequencing, dual-phase buck, remote sense |
| Input power | USB-C Power Delivery sink, then a 5 V main buck | Power negotiation, switching regulator design |
| Boot and storage | microSD (uSDHC2) and eMMC (uSDHC3) | Voltage switching, boot configuration |
| Ethernet | One Gigabit port, RGMII PHY | Parallel source-synchronous timing, magnetics |
| USB | One USB 3.0 Type-C data port (USB1) | 5 Gbit/s pairs, orientation switching, VBUS control |
| Display | HDMI 2.0 | TMDS pairs, level shifting, ESD |
| Expansion | M.2, PCIe Gen 3 x1 | Reference clocks, AC coupling, slot power |
| Camera | One 4-lane MIPI CSI connector (CSI1) | D-PHY pairs, connector pinout |
| Debug | USB-to-UART bridge and a 10-pin JTAG header | Level translation, bring-up access |
| Low-speed header | I2C, SPI, UART, GPIO | Pin multiplexing, protection |

### 2.2 What I left out, and why

| Left out | Reason |
|---|---|
| Second Ethernet port, second camera | Same techniques as the first one |
| Second USB port (USB2) | Same techniques. Good candidate to add if pins and space allow |
| LVDS and MIPI DSI displays | HDMI already covers display output |
| Audio codec, CAN | Mostly low-speed. Easy to add in Stage 2 if they interest you |
| QSPI NOR flash | It uses pads in the same NAND bank as eMMC (DS Table 75), and you already have two boot devices |
| Soldered Wi-Fi | Needs RF layout and certification. An M.2 or USB module does the job |

### 2.3 Decisions to make before pin assignment

1. **M.2 key.** NXP's base board uses a Key E slot for a Wi-Fi card (BB p.10), with SDIO, UART and audio signals as well as PCIe. **[Judgement]** Use **Key M** instead. It takes an NVMe SSD, needs far fewer signals, and keeps the exercise about PCIe. The connector pinout then comes from the M.2 specification, not from NXP's schematic.
2. **DRAM size and part.** NXP's kit uses Micron `MT53E1536M32D4DT-046 WT:A` (BB p.2). Pick a part in the same 200-ball package that you can buy. Each die inside must be x16, because the processor does not support byte mode (HDG Table 2, item 5).
3. **Processor variant.** `MIMX8ML8DVNLZAB` has the neural, image and video units (DS Table 3). Ball-compatible lower variants exist, so this can wait until the parts list.

---

## 3. References

### 3.1 What you have

| File | Use it for |
|---|---|
| [IMX8MPCEC (Rev. 2)](<Datasheets/IMX8MPCEC(Rev. 2).pdf>) | Rails, sequence, ball map, electrical limits |
| [IMX8MPHDG](Datasheets/IMX8MPHDG.pdf) | Checklists, stack-up, DRAM rules. **Your most important document** |
| [PCA9450](Datasheets/PCA9450.pdf) | Power chip design and layout |
| [SPF-46370_B1](References/8MPLUS-BB/SPF-46370_B1.pdf) | Worked peripheral circuits |
| `LAY-46370_B.brd` and your KiCad import of it | Peripheral layout examples |

**The 8MPLUS-BB files are only half of NXP's kit.** That board has no processor, DRAM or power chip. They sit on a separate CPU board that plugs into connectors J1 to J4.

### 3.2 What to download

| Priority | Item | Why | Where |
|---|---|---|---|
| 1 | `8MPLUSLPD4-CPU` design files | The DRAM layout, fanout and decoupling that HDG tells you to copy | [EVK page](https://www.nxp.com/design/design-center/development-boards-and-designs/8MPLUSLPD4-EVK), account needed |
| 2 | Reference Manual, IMX8MPRM Rev 3 | Boot modes, pin multiplexing | Same page |
| 3 | FRDM-IMX8MPLUS schematics and design files | NXP's own **single-board** design, closest to yours | [FRDM page](https://www.nxp.com/design/design-center/development-boards-and-designs/FRDM-IMX8MPLUS), account needed for layout |
| 4 | Errata, IMX8MP_1P33A | Silicon bugs that may affect the schematic | EVK page, account needed |
| 5 | IBIS model for the processor | Signal simulation in Stage 4 | EVK page, account needed |
| 6 | Datasheet Rev 2.2 | Yours is Rev 2. NXP's 2.2 notice only lists added part numbers. I could not see what 2.1 changed | EVK page |
| 7 | DRAM datasheet and IBIS model | Ball map, currents, simulation | Memory vendor |
| Optional | Olimex iMX8MP-SOM | A 6-layer design already in KiCad | [GitHub](https://github.com/OLIMEX/iMX8MP-SOM) |

**Licence warning.** The Olimex hardware is under CERN-OHL-S v2, which is strongly reciprocal. Study it freely, but if you copy its layout and distribute your board or files, you may have to publish yours under the same licence. Check NXP's terms on its files too.

### 3.3 Reading order

Don't read the datasheet from start to finish. Read for the question you are answering:

| Question | Read |
|---|---|
| What powers it, and in what order? | DS 3.1.3, 3.1.4, 3.1.7, 3.2, then PMIC 7.3, 7.5, 7.6 |
| How does it start? | DS 4, BB p.21, HDG 5.4, then RM "System Boot" |
| Which pins do what? | DS 5.1.2, RM pin multiplexing chapter |
| What do I do with unused pins? | DS 2.1, HDG 4.9 |
| What must the PCB look like? | HDG 4.1 to 4.5 |
| How do I route DRAM? | HDG 4.3 |
| How would I test it? | HDG 5 |
| How do I keep it cool? | HDG 7 |

---

## 4. Stage 0: Setup

**Purpose:** a clean project you can roll back.

### Tasks

- [ ] Put the project under Git. Commit at every gate.
- [ ] Use your existing empty project `References/KiCAD-Project/i.MX_8M-Plus-Hobby_Board`, or start one in a new `Hardware/` folder. **[Judgement]** I'd move it out of `References`, so your own work and NXP's files stay apart.
- [ ] Create `docs/` with `decisions.md`, `power-budget`, `pin-assignment` and `review-log`.
- [ ] Decide on libraries. You already have `Coscube-Footprints`. Use one symbol library and one footprint library for the project, and record where each part came from.
- [ ] Download the items in section 3.2.
- [ ] Open the `8MPLUSLPD4-CPU` layout in KiCad, the way you did for the base board. Find the processor, the DRAM and the power chip.

### Suggested folder layout

```text
Single-Board-Computer/
├── PROJECT-PLAN.md
├── Datasheets/
├── References/          NXP and other people's files, never edited
├── Hardware/            your KiCad project
├── Simulation/          one folder per simulation, with inputs and results
└── docs/                decisions, budgets, reviews
```

### Gate 0

- [ ] You can open NXP's CPU board layout and point to the DRAM routing on each layer.

---

## 5. Stage 1: Architecture

**Purpose:** decide everything that is expensive to change later.

**You produce:** a block diagram, a power budget, a power tree, a clock and reset plan, and a pin assignment.

### 5.1 Block diagram

One page. Show every chip and connector, the bus between them, and the I/O voltage of each bus. BB p.2 is a good model for the level of detail.

### 5.2 Power table

This is your first real exercise. Fill it in from the datasheet before you look at Appendix A.

| Rail | Voltage: min / typ / max | Max current | Turn-on order | PMIC output | Output rating | Margin |
|---|---|---|---|---|---|---|
| VDD_ARM *(worked example)* | 0.95 / 1.00 / 1.05 V at 1.8 GHz | 2200 mA | After VDD_SOC | BUCK2 | 3000 mA | 27% |
| VDD_SOC | | | | | | |
| VDD_xxx_0P8 (analog) | | | | | | |
| VDD_xxx_1P8 (analog) | | | | | | |
| NVCC_SNVS_1P8 | | | | | | |
| NVCC_xxx 1.8 V and PVCC | | | | | | |
| NVCC_DRAM | | | | | | |
| NVCC_xxx 3.3 V, VDD_USB_3P3 | | | | | | |
| NVCC_SD2 | | | | | | |

Sources: voltages from DS Table 12, currents from DS Table 19 and HDG Table 25, order from DS 3.2.1, ratings from PMIC Tables 17 and 18.

**Things to notice while you do it**

- **VDD_SOC is the hardest rail.** It needs 5 A. BUCK1 and BUCK3 run together as a dual-phase supply rated at 6 A, with `R_SNSP3_CFG` tied to ground (HDG 4.5.1).
- **VDD_SOC voltage depends on DRAM speed.** The PMIC starts it at 0.85 V, and software raises it to 0.95 V when the DRAM runs above 3200 MT/s (HDG Table 31, note 2).
- **The analog 1.8 V rail has no margin on paper.** LDO3 is rated at 300 mA (PMIC Table 18) and the maximum load is listed as 300 mA (DS Table 19). NXP's power tree uses it that way (BB p.3), and DS 3.1.7 says real use is lower. Don't add your own loads to it.
- **NXP's documents disagree on the 0.8 V analog supply.** HDG Figure 8 shows LDO4 feeding it. The BB p.3 power tree doesn't use LDO4, HDG Table 12 says the kit joins those rails to VDD_SOC, and LDO4 is off by default on the PCA9450C (PMIC Table 15). **[Judgement]** Follow the kit and join them to VDD_SOC, after checking the CPU board schematic.
- **NVCC minus PVCC must stay below 2 V** during power-up and power-down (DS 3.1.3).

### 5.3 System power budget

The input supply has to cover more than the processor. Starting estimate:

| Load | Power | Basis |
|---|---|---|
| Processor rails | 9.1 W | **[Calc]** 0.95 V x 5.33 A + 1.0 V x 2.2 A + 1.1 V x 1.0 A + 1.8 V x 0.3 A + 3.3 V x 0.056 A |
| M.2 slot | 8.3 W | 3.3 V x 2.5 A, the figure NXP uses (BB p.3) |
| USB-C data port, supplying a device | 4.5 W | 5 V x 0.9 A |
| DRAM device | 1.0 W | Placeholder. Replace from its datasheet |
| eMMC, microSD, Ethernet PHY, debug | 2.5 W | Placeholder. Replace from datasheets |
| Camera and HDMI 5 V | 1.3 W | Placeholder |
| **Total at the loads** | **about 27 W** | |
| **At the input, 85% efficiency assumed** | **about 31 W** | **[Calc]** |

**What this means**

- A plain 5 V, 3 A USB-C supply gives 15 W, which is not enough. You need Power Delivery at a higher voltage. A 15 V, 3 A (45 W) contract leaves comfortable margin.
- Every rail passes through the 5 V main buck, so it carries roughly 6 A. NXP uses an 8 A part, the MP8759GD (BB p.20).
- These are worst cases that rarely happen together, but the budget is where you size for them.

**[Judgement]** Use a **standalone** USB-C sink controller that negotiates without software. NXP's kit uses a controller managed over I2C (BB p.5), which means the board has to boot before it can ask for more power. Keep the M.2 supply switched off until the higher voltage is confirmed. A 12 V barrel jack is the simple fallback.

### 5.4 Clocks and reset

| Item | Requirement | Source |
|---|---|---|
| 24 MHz crystal | ESR up to 60 ohm, drive rating at least 100 uW, 510 kohm across it | HDG Table 10 |
| 32.768 kHz | The PMIC can supply it from its own crystal through `CLK_32K_OUT` | PMIC 7.7 |
| `RTC_XTALO` when driven externally | 100 kohm to NVCC_SNVS_1P8 | HDG Table 10 |
| PCIe 100 MHz reference | External generator, output valid within 400 ns of `CLKREQ#` | HDG Table 7 |
| Ethernet PHY | Its own 25 MHz crystal | BB p.8 |
| `POR_B` | Driven by the PMIC, held low until all boot rails are up | HDG Table 6 |
| Reset button | Connects to `PMIC_RST_B`, **not** to `POR_B` | HDG Table 6 |
| On/off button | `ONOFF` to ground, with an external pull-up | HDG Table 6 |
| Watchdog | `GPIO1_IO02` (WDOG_B) to the PMIC | HDG Table 6 |

### 5.5 Boot

| Mode | BOOT_MODE [3:0] |
|---|---|
| USB serial download | 0001 |
| eMMC on uSDHC3 | 0010 |
| microSD on uSDHC2 | 0011 |

This comes from BB p.21. Confirm it in the RM. Use a 4-way switch pulling up to **1.8 V**, as NXP does. The pins have internal pull-downs (DS Table 77).

Always keep USB serial download reachable. It lets you load code into a board whose storage is empty or broken, and it only works on the processor's own USB ports.

### 5.6 Pin assignment

Make a table with one row per signal: function, ball name, ball number, power bank, bank voltage, reset state, direction, destination.

| Function | Suggested pins | Bank voltage |
|---|---|---|
| Ethernet | `ENET_*` | 1.8 V, as on BB p.9 |
| microSD | `SD2_*` | 3.3 V switching to 1.8 V, from LDO5 |
| eMMC | uSDHC3 on `NAND_*` | 1.8 V |
| PMIC control | I2C1, PMIC address 0x25 | 1.8 V |
| Linux console | UART2 | 1.8 V |
| Cortex-M7 console | UART4 | 1.8 V |
| HDMI control | `HDMI_DDC_*`, `HDMI_HPD`, `HDMI_CEC` | 3.3 V suggested by HDG Table 11. The kit uses 1.8 V |
| Camera control | One I2C bus, a clock and two GPIOs | Match the camera module |

**Rules**

1. A bank has one voltage. Every signal in it lives at that voltage.
2. Check the reset state of each pin that enables power or resets something. The chip must be safe before software runs.
3. Give the PMIC its own I2C bus. A stuck peripheral must not be able to block power control.
4. Assign for routing as well as function. Group each bus on the side of the chip that faces its connector.

NXP's free pin configuration tool can check conflicts and generate the software side.

### Gate 1

- [ ] Every rail has a source, a current margin and a place in the sequence.
- [ ] Your power table matches BB p.3, or you can explain each difference.
- [ ] No ball is used twice, and every bank has a single voltage.
- [ ] No two devices on one I2C bus share an address.
- [ ] Boot from microSD, eMMC and USB is possible in the pin plan.
- [ ] The block diagram, budget and pin table agree with each other.

---

## 6. Stage 2: Schematic

**Purpose:** a complete schematic that someone else could review.

**You produce:** the schematic, a parts list with real part numbers, and a completed HDG section 3 checklist.

### 6.1 Sheet structure

| Sheet | Contents | Model to compare with |
|---|---|---|
| 1 | Cover, block diagram, revision history | BB p.1, 2 |
| 2 | USB-C input and protection | BB p.5 |
| 3 | 5 V and 3.3 V peripheral regulators | BB p.20 |
| 4 | PCA9450C | PMIC Figure 23, CPU board |
| 5 | Processor power and decoupling | HDG Table 12, CPU board |
| 6 | LPDDR4 | HDG Tables 2 and 18, CPU board |
| 7 | Clocks, reset, boot, JTAG | BB p.19, 21 |
| 8 | microSD and eMMC | BB p.11, CPU board |
| 9 | Ethernet | BB p.9 |
| 10 | USB-C data port | BB p.6 |
| 11 | HDMI | BB p.15 |
| 12 | M.2 and PCIe clock | BB p.10 |
| 13 | Camera | BB p.12 |
| 14 | Debug UART and expansion header | BB p.18, 19 |

### 6.2 Order of work

Do sheets 4, 5, 6 and 7 first. That is the smallest set that makes a computer. Then do the input power, then storage, then the interfaces.

### 6.3 Key points for each block

**Processor symbol**
- Split it into units by function. Check **every** ball against DS Tables 76 and 77. An error here cannot be fixed by routing.
- Generate the symbol from a table if you can, then have a script compare it back to the datasheet.

**PCA9450C**
- Fit an inductor and capacitors on every regulator, even unused ones. HDG Table 11 warns that an open output can make the whole PMIC malfunction.
- Typical values are 0.47 uH and 22 uF per buck, and 10 uF at each input (PMIC 9.2.1).
- For BUCK1 to BUCK4, choose an inductor like the listed Sunlord part with 5.6 A saturation current (PMIC Table 69).
- Route the remote sense lines from the processor's power balls, not from the inductor.

**Decoupling** (HDG Table 12)

| Rail group | 0.22 uF | 1 uF | 4.7 uF | 10 uF |
|---|---|---|---|---|
| VDD_SOC and the 0.8 V analog rails | | 16 | | 4 |
| VDD_ARM | | 8 | | 2 |
| NVCC_DRAM | | 7 | | 2 |
| 1.8 V analog | | 9 | | 1 |
| 1.8 V I/O and PVCC | | 8 | | 1 |
| NVCC_SNVS_1P8 | | 1 | | |
| VDD_SNVS_0P8_CAP | | 1 | | |
| NVCC_SD2 | 1 | | | |
| VDD_USB_3P3 | 1 | | | |
| VDD_MIPI_1P2_CAP | | | 1 | |

**LPDDR4** (HDG Table 2 and 4.3.2)
- `DRAM_ZN`: 240 ohm 1% to **ground**.
- `ZQ0` and `ZQ1` on the DRAM: 240 ohm 1% to **VDD2**, not ground.
- `ODT_CA` on the DRAM: to VDD2. The processor doesn't drive it.
- `DRAM_RESET_N`: 10 kohm to ground.
- `MTEST` (ball P2): leave open. `VREF` (ball R2): may be left open.
- You may swap bits inside a byte, and swap bytes inside a 16-bit channel. You may **not** swap command/address bits. Record every swap in the schematic, because the DRAM setup software needs it.

**microSD**
- Power the card through a switch that software can turn off. A card left in 1.8 V mode needs a power cycle to restart. The PMIC has a 400 mA load switch for this (PMIC 7.8).
- Supply `NVCC_SD2` from LDO5, which switches between 3.3 V and 1.8 V.

**Ethernet**
- NXP uses the Realtek RTL8211FDI (BB p.8, 9). Copy the strap resistors carefully: they set the PHY address, I/O voltage and clock delays at power-up.
- RGMII needs the clock shifted against the data by about 1.5 to 2 ns (DS Table 49, note 3). Let the PHY add it through its straps, and don't also add it in the traces.

**USB-C data port**
- 200 ohm 1% from `USB1_TXRTUNE` to ground (HDG Table 8).
- Never connect 5 V to `USB1_VBUS`. It accepts 3.6 V at most (DS Table 12). Use 30 kohm 1% in series, or NXP's comparator circuit (BB p.6).
- Do not use the `USBx_DNU` pins. They were ID pins in early documents.
- You need a CC controller, a VBUS switch, an orientation switch for the 5 Gbit/s pairs, and ESD protection.
- This port has to work as a device for USB serial download.

**HDMI**
- Level shift `DDC_SCL`, `DDC_SDA` and `HPD` between the processor and 5 V. `CEC` stays at 3.3 V (HDG 4.8).
- Limit the connector's 5 V with a load switch that blocks reverse current (BB p.15).
- Unused eARC: tie `VDD_EARC_1P8` to ground through 10 kohm and leave the signals open (HDG Table 28).

**PCIe and M.2**
- 0.22 uF in series on both transmit lines. Leave the receive lines direct on your board (HDG Table 7).
- 8.2 kohm 1% from `PCIE_RESREF` to ground.
- Connect `CLKREQ#` to the clock generator's output enable, not its power-down pin (BB p.10).
- Give the slot its own switched 3.3 V supply. Don't take 2.5 A from the PMIC's BUCK4.

**Camera**
- With CSI1 only, I found no exact row in DS Table 6. The nearest is "CSI1 and CSI2 used, DSI unused". Check the CSI2 pins against the RM and NXP's designs.
- Camera connectors have no universal pinout. Pick a specific camera module first, then copy its pinout from its own documentation.

**Debug**
- The consoles are at 1.8 V. A 3.3 V USB adapter connected directly can damage the processor. Use a bridge with a level shifter, as on BB p.19.
- The JTAG header reference pin must carry 1.8 V. `JTAG_MOD` needs 10 kohm to ground for normal use (HDG Table 5).

### 6.4 Design for test

Add test points on every rail, `POR_B`, `PMIC_ON_REQ`, the 32 kHz clock, each I2C bus and each console. Add zero-ohm links where you may want to isolate a supply. Use HDG Table 31 as the list of rails to measure.

### 6.5 Parts list

For each part, record manufacturer, part number, package, one alternative, stock and price. Check the processor, DRAM and PMIC first, because they decide whether the board could ever be built.

### Gate 2

- [ ] KiCad's electrical rules check is clean. Every waiver has a written reason.
- [ ] Every row of HDG Tables 2 and 4 to 11 is ticked or marked not applicable.
- [ ] The processor, DRAM and PMIC symbols have been compared ball by ball with their datasheets, twice, on different days.
- [ ] Every unused pin follows DS 2.1.
- [ ] Regulator outputs, feedback resistors and current limits have been calculated.
- [ ] You have compared your sheets with BB and the CPU board, and can explain each difference.
- [ ] A review has been done and its findings are closed (Appendix C).

---

## 7. Stage 3: Stack-up and design rules

**Purpose:** fix the physical rules before you place anything.

**You produce:** a stack-up, an impedance table, net classes, and KiCad design rules.

### 7.1 Layer count

HDG 4.2.1 gives **6 layers** as the minimum, with at least one mostly for power. Plated through holes are enough, and HDI is not needed (HDG 4.2.2).

NXP's CPU board stack-up (HDG Table 16):

| Layer | Use | Copper | Dielectric to the next layer |
|---|---|---|---|
| 1 | Signal | 0.33 oz + plating | 2.5 mil |
| 2 | Ground | 1 oz | 2.95 mil |
| 3 | Signal | 1 oz | 26.4 mil |
| 4 | Power | 1 oz | 2.95 mil |
| 5 | Ground | 1 oz | 2.5 mil |
| 6 | Signal | 0.33 oz + plating | |

Finished thickness is 1.2 mm in TU768.

**Why it works:** each signal layer has a ground plane right next to it, so return currents stay close. The thick middle keeps the two halves apart.

**[Judgement]** Start with this 6-layer stack-up. HDG Table 13 only supports copying the DRAM layout if you copy the stack-up and materials as well. Check what the FRDM board does, since it carries similar interfaces on a single board. Move to 8 layers only if placement shows you can't route the peripherals, and then redo the impedance and delay checks. NXP's own base board uses 8 layers (HDG Table 17).

### 7.2 Impedance targets

| Signals | Target | Tolerance |
|---|---|---|
| Single-ended, unless specified | 50 ohm | 10% |
| DDR clock and strobes, PCIe data | 85 ohm differential | 10% |
| USB | 90 ohm differential | 10% |
| Ethernet, MIPI, HDMI, PCIe clock | 100 ohm differential | 10% |

Source: HDG Table 24. Calculate the width and gap for each target on **each layer you will use**. KiCad's calculator gives a first answer. Your manufacturer's own calculator has the final word.

### 7.3 Manufacturing limits

| Feature | NXP's fanout needs (HDG 4.2.2) |
|---|---|
| Trace width | 3.2 mil (0.081 mm) |
| Trace to trace or pad | 3.2 mil |
| Via | 8 mil hole, 16 mil pad (0.2 / 0.4 mm) |
| Via pad to via pad | 4 mil |

**This is where cost gets decided.** [JLCPCB lists 3.5 mil](https://jlcpcb.com/Capabilities) as its minimum trace and space for 4 to 6 layers, slightly coarser than NXP's fanout. Your options are:

1. Use a manufacturer that supports 3.2 mil.
2. Work out a fanout that fits 3.5 mil. This is a good exercise, but it departs from NXP's proven layout.

Pick one manufacturer now and enter its rules in KiCad, even if you never order.

### 7.4 KiCad setup

- [ ] Enter the full stack-up with real dielectric constants, since delay calculations depend on it.
- [ ] Create a net class for each impedance group and each power group.
- [ ] Write custom rules for the BGA area, where thinner traces are allowed.
- [ ] Set up delay constraints. KiCad 10 [supports time-based tuning](https://www.kicad.org/blog/2026/03/Version-10.0.0-Released/) as well as length.
- [ ] Find out how to include the processor's package delays from HDG Table 23. Pads can carry a pad-to-die length. Check whether your version also accepts a delay. If not, keep a spreadsheet.

### Gate 3

- [ ] Every impedance target has a calculated width and gap on every layer it uses.
- [ ] The manufacturer's published limits cover every rule you set.
- [ ] A trial fanout of one quarter of the processor passes the design rules.
- [ ] You can explain the return path for a signal on each layer.

---

## 8. Stage 4: Placement, fanout and DRAM

**Purpose:** solve the hardest routing while the board is still empty.

### 8.1 Floorplan

1. Fix the board outline, mounting holes and connector edges.
2. Put the processor near the centre. NXP's simulation found 8 to 10% higher junction temperature when it was off-centre (HDG 7.6).
3. Place the DRAM about 200 mil (5 mm) away, on the side with the DRAM balls (HDG 4.3.2, item 11).
4. Place the PMIC so that BUCK1/3 has the shortest and widest path to VDD_SOC.
5. Place each interface chip near its connector, on the side of the processor where its balls are.
6. Keep the 5 V buck and the crystals away from each other and from the high-speed pairs.
7. Reserve space for a heatsink and its mounting.

**Why a heatsink:** **[Calc]** the package is 21.1 °C/W junction to ambient on a standard test board (DS Table 11). From 25 °C ambient to the 95 °C limit, that allows about 3.3 W. The rail maximums add up to 9.1 W. Real use is lower, but plan for a heatsink.

### 8.2 Fanout and decoupling

- Fan out the whole processor before routing any bus, so nothing gets trapped.
- Put decoupling on the bottom, under the balls. Keep each capacitor within 50 mil of its power via (HDG 4.1.1).
- Don't let rows of vias cut the ground plane into strips.

### 8.3 DRAM routing

Rules from HDG 4.3.2:

- Reference every DRAM signal to solid ground only.
- Space traces at least 2 widths apart, and 3 to 4 where there is room.
- Keep clock and strobe pairs at least 5 widths from other signals.
- Use no more than two vias per trace. Add a ground via within 50 mil of each signal via that changes reference plane.
- Route single-ended signals on layers 1 and 3. Clock and strobes often go on the bottom.
- Match **delay**, not length, and include vias and package delay.

| Group | Limit (HDG Table 19) |
|---|---|
| Clock | 200 ps maximum, pair matched within 1 ps |
| Command, address and control | Clock ± 50 ps |
| CA0 to CA3 / CA4 and CA5 / CS and CKE | Each group matched within 2 ps |
| Strobe to clock | ± 75 ps, pair matched within 1 ps |
| Data and mask to their strobe | ± 50 ps |

**[Calc] What a picosecond looks like:** on an inner layer with a dielectric constant near 4, a signal travels 1 mm in about 6.7 ps. So 50 ps is about 7.5 mm, and 1 ps is about 0.15 mm. The data limits are forgiving, and the pair limits are not.

**Method**

1. Study NXP's CPU board one layer at a time. Write down why each group is where it is.
2. Rebuild the DRAM section in your project with the same placement, layers and vias.
3. Put the package delays (HDG Table 23) and your trace delays in a spreadsheet.
4. Compare your totals with NXP's worked examples in HDG Tables 20 and 21.

### 8.4 Simulation

NXP describes a full DRAM simulation in HDG 4.3.4: extract the traces to 20 GHz with a tool such as Cadence PowerSI, then run IBIS models and measure the eye.

| Signal, LPDDR4-4000 | Eye width needed |
|---|---|
| Data write | over 187 ps at VREF ± 60 mV |
| Data read | over 152 ps at VREF ± 70 mV |
| Command and address | over 353 ps at VREF ± 72.5 mV |

**A realistic version with free tools**

1. Start with one simple trace: a 50 ohm line, a driver and a load. Check that the simulated delay matches your hand calculation.
2. Extract one data line and one strobe pair with [gerber2ems](https://github.com/antmicro/gerber2ems) and openEMS. Look at impedance and loss.
3. Add the two neighbouring traces and look at crosstalk.
4. Change one thing, such as removing a ground via or halving the spacing, and see what gets worse. This teaches more than a passing result does.

Be honest in your notes about what this covers. A few extracted nets are **not** a full eye check of the interface. If you decide to build, either copy NXP's layout exactly or get access to a commercial tool.

### Gate 4

- [ ] The whole processor is fanned out within the design rules.
- [ ] A spreadsheet shows every DRAM net inside its limit, including package and via delay.
- [ ] No DRAM trace crosses a gap in its reference plane.
- [ ] Your hand calculation and simulation agree on a simple trace.
- [ ] Simulation of at least one data line, one strobe pair and one command line is written up.
- [ ] A review of placement and DRAM is closed.

---

## 9. Stage 5: Power planes and the other interfaces

**Purpose:** finish the layout.

### 9.1 Power delivery

| Rail | Max current | Allowed path resistance | Impedance below 20 MHz | 20 to 100 MHz |
|---|---|---|---|---|
| VDD_SOC | 5.0 A | under 3.8 mohm | 8 mohm | 38 mohm |
| VDD_ARM | 2.2 A | under 9.1 mohm | 20 mohm | 90 mohm |
| NVCC_DRAM | 1.0 A | under 22 mohm | 15 mohm | 68 mohm |

Source: HDG Tables 26 and 27.

**[Calc] A feel for 3.8 mohm:** 1 oz copper is about 0.5 mohm per square. A path 5 times as long as it is wide already uses 2.5 mohm, before any vias. VDD_SOC has to be a short, wide shape.

- Remote sense corrects the voltage at the processor, but NXP still requires the 2% limit, because path resistance affects the regulator's stability (HDG 4.5.1).
- Use several vias wherever a power path changes layer.
- [KiPI](https://github.com/drewsum/KiPI) is an open-source voltage drop tool that works with KiCad 9 and 10. It is a young project, so check it against a hand calculation first.
- For the PMIC, follow its layout guide (PMIC 9.3): input capacitors closest, then inductors, with short switching nodes.

### 9.2 Routing order

Route the most constrained interface first:

| Order | Interface | Key rules |
|---|---|---|
| 1 | PCIe | 85 ohm data, 100 ohm clock, few vias, capacitors placed symmetrically |
| 2 | HDMI | 100 ohm, ESD parts at the connector, no stubs |
| 3 | USB 3.0 | 90 ohm, under 6 inches in total (HDG Table 8), ESD at the connector |
| 4 | MIPI CSI | 100 ohm, matched within and between pairs |
| 5 | Ethernet RGMII | 50 ohm, data matched to its clock |
| 6 | Ethernet, PHY to jack | 100 ohm, away from digital signals |
| 7 | eMMC and microSD | 50 ohm, matched to the clock |
| 8 | Everything else | Normal spacing |

For all differential pairs:
- Match the two halves within 1 ps (HDG Table 13, item 5).
- Fix a mismatch near the place where it happens.
- Never cross a plane split. Add ground vias beside every layer change.
- Test points go directly on the trace with no stub, and no larger than 20 mil across (HDG Table 13, item 7).

### 9.3 EMC and protection

- Put ESD parts next to the connector, before anything else on the line.
- Decide how connector shields join ground, and record why.
- Keep fast signals away from board edges.
- Stitch ground planes together around the edge and between interfaces.

### 9.4 Thermal

Use HDG Table 35 as the checklist. Work out junction temperature for idle, typical and worst case, with and without a heatsink, and write down your assumptions.

### Gate 5

- [ ] Design rules check is clean, with no unrouted nets.
- [ ] VDD_SOC, VDD_ARM and NVCC_DRAM are each below 2% voltage drop, by calculation and by tool.
- [ ] Every high-speed pair meets its impedance and matching limits.
- [ ] You have followed each high-speed net from end to end and looked at its return path.
- [ ] The thermal estimate stays below 95 °C junction in your chosen use case.
- [ ] A full layout review is closed (Appendix C).

---

## 10. Stage 6: Release, quote and bring-up plan

**Purpose:** finish as if you were going to build it.

### 10.1 Outputs

- [ ] Gerbers or ODB++, drill files and an IPC netlist
- [ ] Fabrication drawing: stack-up, impedance table, material, finish, tolerances
- [ ] Assembly drawing and pick-and-place file
- [ ] Parts list with alternatives
- [ ] Schematic PDF
- [ ] 3D model, checked for collisions and connector fit

Open the Gerbers in a separate viewer. Don't rely on the editor that made them.

### 10.2 Quote

Ask for the bare board and the assembly separately, at the smallest quantity. Include:
- Impedance control and your exact stack-up
- X-ray inspection of the BGAs
- Whether they can source, or accept from you, the processor, DRAM and PMIC

Then decide:

| Result | Next step |
|---|---|
| Affordable | Do one more independent review, then order the smallest quantity |
| Too expensive | List what drives the cost. Consider a smaller learning board, such as the PMIC circuit or a USB and Ethernet test board |
| Not buildable as drawn | Go back to Stage 3 with the manufacturer's comments |

### 10.3 Bring-up plan

Write this even if you never build. It exposes missing test points. Follow HDG 5.5:

1. Inspect, then measure each rail's resistance to ground with power off.
2. Power from a current-limited supply. Check the 5 V rail with the PMIC held off if your design allows it.
3. Measure every rail and compare with your voltage table (HDG Table 31).
4. Check the power-up order and that `POR_B` rises last.
5. Check the 24 MHz and 32.768 kHz clocks. Use an active probe, since a passive one can stop the oscillator (HDG 5.3).
6. Connect JTAG and read and write the internal RAM.
7. Boot in USB serial download mode and see the processor appear on a PC.
8. Run DRAM setup and a stress test. Start at a lower speed.
9. Boot from microSD, then test the interfaces one at a time.

### Gate 6

- [ ] A stranger could order the board from your files without asking a question.
- [ ] You have a real quote.
- [ ] Every bring-up step has a test point or connector that makes it possible.
- [ ] You have written a short review of what you would do differently.

---

## 11. Risks

| Risk | Effect | What to do |
|---|---|---|
| Wrong ball in the processor or DRAM symbol | Dead board | Two independent checks, script comparison |
| DRAM layout differs from NXP's | Unstable memory | Copy placement, layers, stack-up and material |
| VDD_SOC path too resistive | Crashes under load | Place the PMIC first, calculate before routing |
| 3.3 V or 5 V reaching a 1.8 V pin | Damaged processor | Label the voltage of every bus in the schematic |
| USB-C input can't supply enough power | Resets under load | Budget in Stage 1, gate the M.2 supply |
| Fanout too fine for a low-cost manufacturer | High cost | Choose the manufacturer in Stage 3 |
| Simulation trusted too much | False confidence | Record what each simulation does not cover |
| Too many features at once | Project stalls | Finish the core sheets first. Any interface can be dropped |

A clean design check and good simulations still can't prove that the board would boot. Software setup, assembly quality and errors in the models are outside what you can check on a screen.

---

## 12. What is not verified yet

- I haven't seen the `8MPLUSLPD4-CPU` or FRDM design files, the RM or the errata. Check the plan against them once you have downloaded them.
- The boot table comes from NXP's base board schematic, not the RM.
- The DRAM, storage, Ethernet, camera and HDMI figures in the power budget are placeholders.
- I haven't tested gerber2ems or KiPI on an LPDDR4 board.
- I couldn't confirm how KiCad 10 handles package delay in time-based tuning.
- The JLCPCB limit is its published figure for 4 to 6 layers. Confirm it for your exact order.
- No costs are given, because I have no quotes to base them on.

---

## Appendix A: Power rail answer key

Fill in section 5.2 first.

| Order | PMIC output | Rail | Voltage | Load (max) | Rating |
|---|---|---|---|---|---|
| 1 | LDO1 | NVCC_SNVS_1P8 | 1.8 V | 2 mA (DS), 10 mA (BB) | 10 mA |
| 2 | BUCK1 + BUCK3 | VDD_SOC, with the 0.8 V analog rails | 0.85 / 0.95 V | 5000 mA + 330 mA | 6000 mA |
| 3 | BUCK2 | VDD_ARM | 0.85 / 0.95 / 1.0 V | 2200 mA | 3000 mA |
| 4 | LDO3 | 1.8 V analog | 1.8 V | 300 mA | 300 mA |
| 5 | BUCK5 | 1.8 V I/O, PVCC | 1.8 V | Add up your loads | 2000 mA |
| 6 | BUCK6 | NVCC_DRAM and the DRAM's 1.1 V supply | 1.1 V | 1000 mA + the DRAM | 2000 mA |
| 7 | BUCK4 | 3.3 V I/O, VDD_USB_3P3 (56 mA) | 3.3 V | Add up your loads | 3000 mA |
| 8 | LDO5 | NVCC_SD2 | 3.3 / 1.8 V | 10 mA | 150 mA |
| 8 | Load switch | microSD card | 3.3 V | 300 mA | 400 mA |
| Last | | `POR_B` released | | | |

- LDO2 also starts with the always-on group. The BB p.3 power tree doesn't use it. Still fit its output capacitor.
- LDO4 is off by default and not used in the BB p.3 power tree. Still fit its output capacitor.
- The PMIC waits about 2 ms between rails and 20 ms before releasing `POR_B` (PMIC Table 6). Compare that with DS Table 23.

Sources: DS Tables 19, 20 and 23, HDG Table 25, PMIC Tables 6, 15, 17 and 18, BB p.3.

---

## Appendix B: Constraint tables

### Net classes to create

| Net class | Impedance | Notes |
|---|---|---|
| DDR_SE | 50 ohm | Data, mask, command, address, control |
| DDR_DIFF | 85 ohm | Clock and strobes |
| PCIE_DATA | 85 ohm | 0.22 uF on transmit |
| PCIE_CLK | 100 ohm | |
| USB_DIFF | 90 ohm | USB 2.0 and 3.0 pairs |
| HDMI_DIFF | 100 ohm | |
| MIPI_DIFF | 100 ohm | |
| ETH_MDI | 100 ohm | PHY to jack |
| RGMII | 50 ohm | |
| SDMMC | 50 ohm | |
| PWR_CORE | | VDD_SOC, VDD_ARM: shapes, not traces |
| PWR_MAIN | | 5 V, 3.3 V, 1.8 V, 1.1 V |
| BGA_ESCAPE | | Thinner rules inside the BGA area only |

### Precision resistors to double-check

| Pin | Value | Connects to |
|---|---|---|
| `DRAM_ZN` | 240 ohm 1% | Ground |
| DRAM `ZQ0`, `ZQ1` | 240 ohm 1% | VDD2 (1.1 V) |
| `PCIE_RESREF` | 8.2 kohm 1% | Ground |
| `USB1_TXRTUNE` | 200 ohm 1% | Ground |
| `HDMI_REXT` | Not stated in the documents here | Take it from the CPU board schematic |

---

## Appendix C: Design review checklist

Do each review at least a day after finishing the work. Print it or read it on a different screen, and try to prove the design wrong. A second person is better. You can also send me the files and I'll review them.

**Schematic**
- [ ] Every chip pin compared with its datasheet
- [ ] Every bus has matching voltages at both ends
- [ ] Every open-drain signal has exactly one pull-up, to the right rail
- [ ] Every enable and reset pin has a defined state before software runs
- [ ] No supply can feed current backwards into an unpowered chip
- [ ] Transmit goes to receive on every UART and high-speed link
- [ ] Every connector pinout checked against the mating part, from the correct side

**Layout**
- [ ] Footprints checked against package drawings, including pin 1 and top or bottom view
- [ ] Return path followed for every high-speed net
- [ ] Decoupling reached through short, wide connections
- [ ] Switching nodes small and away from sensitive signals
- [ ] Sense lines routed quietly to the point of load
- [ ] Heatsink, connectors and M.2 card fit in the 3D view
- [ ] Polarity marks and connector labels readable on the silkscreen

**Release**
- [ ] Gerbers viewed layer by layer in a separate tool
- [ ] Parts list matches the schematic, with unfitted parts marked
- [ ] Revision and date on the board and in every file
- [ ] Release tagged in Git
