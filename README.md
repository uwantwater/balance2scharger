# BQ25887 2S Balance Charger

A KiCad schematic and 2-layer PCB for an I²C-controlled **2-cell (2S) LiPo boost-mode charger with integrated cell balancing**, built around the **Texas Instruments [BQ25887RGER](https://www.ti.com/lit/ds/symlink/bq25887.pdf)** (24-pin VQFN, RGE).

* **Target batteries:** 2× **503035** LiPo cells in series (2S, 8.4 V max, **200–250 mA** recommended charge current depending on manufacturer).
* **Target host MCU:** **STM32F411CEU6** (3.3 V logic).
* **Status:** Schematic and 2-layer PCB complete (`35.65 × 32.05 mm`). DRC is clean (**0 errors, 0 warnings, 0 unconnected items, 0 schematic parity mismatches**). Host header (`J2`), dual JST-PH cell connectors (`J3`/`J4`) with polarity silkscreen (`BAT1+-`/`BAT2+-`), battery solder/test pads (`TP1`–`TP3`), and BOM MPN fields are populated.

---

## Previews

> Auto-generated on the [`renders`](https://github.com/uwantwater/balance2scharger/tree/renders) branch by [`.github/workflows/kicad-renders.yml`](.github/workflows/kicad-renders.yml) whenever KiCad files are pushed to `main`.

### Schematic

![Schematic](https://github.com/uwantwater/balance2scharger/blob/renders/schematic.svg?raw=true)

### PCB 3D Views

| Isometric | Top | Bottom |
| :---: | :---: | :---: |
| ![PCB 3D Isometric](https://github.com/uwantwater/balance2scharger/blob/renders/pcb_3d_iso.png?raw=true) | ![PCB 3D Top](https://github.com/uwantwater/balance2scharger/blob/renders/pcb_3d_top.png?raw=true) | ![PCB 3D Bottom](https://github.com/uwantwater/balance2scharger/blob/renders/pcb_3d_bottom.png?raw=true) |

### PCB Footprint & Copper Views

| Front (`F.Cu`, `F.SilkS`, `F.CrtYd`, `F.Fab`) | Back (`B.Cu`, `B.SilkS`, `B.CrtYd`, `B.Fab`, mirrored) |
| :---: | :---: |
| ![PCB Front View](https://github.com/uwantwater/balance2scharger/blob/renders/pcb_front.svg?raw=true) | ![PCB Back View](https://github.com/uwantwater/balance2scharger/blob/renders/pcb_back.svg?raw=true) |

> **Critical firmware requirement**  
> The BQ25887's power-on reset (POR) default fast-charge current (`ICHG`) is **1.5 A**, which is **6× higher** than 503035 cells can safely accept.  
> Even with `PSEL = HIGH` and `R_ILIM = 2.7 kΩ` (~473 mA max input at 5 V), a discharged 2S pack (~6.0–7.4 V) can still receive **~300–370 mA** at startup.  
> **Host firmware must lower `ICHG` to 200–250 mA over I²C on startup and handle/disable the I²C watchdog timer** so it does not reset back to 1.5 A.

---

## Deviations from the Datasheet Typical Application Circuit

| Block / Pin | Datasheet Typical Circuit | This Design | Reason |
| :--- | :--- | :--- | :--- |
| **`PSEL` (pin 24)** | Driven by USB PHY / host or tied LOW (3 A default) | **Permanently pulled HIGH** to `REGN` via **`R1 = 10 kΩ`** (500 mA default `IINDPM`) | Board may be plugged into a laptop USB 2.0 port (500 mA limit). 2S charging at 200–250 mA only needs ~375–495 mA from 5 V (~85–90% boost efficiency), fitting inside 500 mA. |
| **`ILIM` (pin 8)** | Typically sized for higher adapter currents (e.g. `820 Ω` → ~1.55 A) | **`R8 = 2.7 kΩ`** (1%, 0603) to `GND` | Hardware cap of **≤ 473 mA** worst-case ($I_{\text{INMAX}} = 1276 / 2700$), protecting laptop USB ports as a backstop independent of firmware. |
| **`TS` (pin 7)** | NTC thermistor (e.g. `103AT-2`) + resistor divider from `REGN` to `GND` for JEITA monitoring | **NTC omitted**; replaced with fixed **50% divider**: **`R6 = 10 kΩ`** (`REGN`→`TS`) and **`R7 = 10 kΩ`** (`TS`→`GND`) | The 503035 cells used here have no thermistor lead, and `TS` cannot be disabled over I²C. Holding `TS` at ~50% of `REGN` keeps it in the normal room-temperature window and prevents charging suspension / 1 Hz `STAT` fault blinking. |
| **`CBSET` (pin 10)** | `~9.5 Ω` (for up to **400 mA** max balancing current at 4.2 V/cell) | **`R10 = 82 Ω`** (0805, **≥ 0.25 W**) to `BAT_MID` | Caps passive cell balancing to **~50 mA** ($4.2\text{ V} / 82\ \Omega$), which is far better suited to small 200–250 mA 503035 cells and keeps balancing dissipation manageable (~0.22 W worst-case). |
| **`STAT` (pin 2)** | Single open-drain pull-up to a logic rail **or** an indicator LED on `REGN` (~5 V) | **Both LED and MCU GPIO on the 3.3 V rail** (parallel **`R12 = 10 kΩ`** pull-up to `3v3` + **`D1` red LED** with **`R11 = 470 Ω`** to `3v3`) | Allows visual status *and* STM32 polling from one node without exposing the 3.3 V MCU to ~5 V `REGN` or relying on `REGN` when VBUS is unplugged. Keeps sink current safely under the 6 mA pin max. |
| **`~{PG}`, `~{INT}`, `SDA`, `SCL`** | Pull-ups to host logic rail (often drawn as `VDD`/`VREF`) | Explicitly pulled up to **`3v3`** via `10 kΩ` (`R2`–`R5`) | Matches the STM32F411CEU6 3.3 V I/O domain; `REGN` (~5 V) is **not** used because it would exceed 3.3 V logic levels and turns off when unplugged. |
| **`SNS` (pins 15, 16)** | Shown as a single **44 µF** ceramic capacitor to `GND` | **2× `22 µF`** (`C5`, `C7`, `1206`) in parallel | `44 µF` is not a standard single ceramic capacitor value. Using two `22 µF` caps is easier to source and lowers ESR. |
| **USB input (`J1`)** | Generic 5 V `VBUS` supply | **6-pin power-only USB-C** (`GCT_USB4125`) with separate **`5.1 kΩ`** resistors on `CC1` (`R13`) and `CC2` (`R14`) to `GND`; shield tied to `GND` | Easier to hand-solder and route than 16P/24P USB-C since no USB data pins are needed. Dual independent `5.1 kΩ` Rd resistors ensure proper 5 V negotiation across USB-C cables and chargers. |
| **Connectors** | Full battery/host harness | **`J2`** (1×8 2.54 mm header), **`J3`/`J4`** (2× horizontal 2-pin JST-PH), **`TP1`–`TP3`** (2×2 mm pads) | Separate per-cell JST-PH connectors for the 2S pack (`BAT+`/`BAT_MID`/`BAT-`) plus solder/test pads and a standard 2.54 mm host header. |

### Choices That Match the Datasheet
* **`MID` (pin 9):** **`R9 = 300 Ω`** in series to `BAT_MID` (for reverse-plug protection of the bottom cell).
* **`L1`:** **`1 µH`** (`Inductor_SMD:L_APV_ANR252012`), matching the BQ25887's 1.5 MHz boost stage.
* **Power decoupling:** `C1 = 1 µF` (`VBUS`), `C2 = 10 µF` (`PMID`), `C3 = 47 nF` (`BTST`–`SW`), `C4 = 4.7 µF` (`REGN`), `C6 = 10 µF` (`BAT`).

---

## PCB Details

| Parameter | Value |
| :--- | :--- |
| **Board size** | `35.65 × 32.05 mm` (`35.60 × 32.00 mm` outline) |
| **Stackup** | 2-layer FR4 (`F.Cu` / `B.Cu`), `1.6 mm` total thickness (`35 µm` / 1 oz copper) |
| **Complexity** | `31` footprints, `24` nets, `192` tracks, `14` vias, `8` copper zones |
| **Mounting holes** | None |
| **Design rules** | `0.20 mm` min clearance & track width, `0.50 mm` min via dia, `0.30 mm` min drill, `0.10 mm` min annular ring, `0.50 mm` copper-to-edge, `0.80 mm` min silkscreen text height |
| **Track widths** | `0.50 mm` on power/switching nets (`BAT`, `BAT-`, `BAT_MID`, `PMID`, `SNS`, `SW`, `USB_POWER_IN`) with `0.20–0.30 mm` neck-downs at `U1`'s `0.50 mm`-pitch QFN pins; `0.20 mm` on signals |
| **Vias & thermal pad** | `0.60 mm` pad / `0.30 mm` drill (`0.15 mm` annular ring) on board vias; `U1` pads `26`–`30` use `0.50 mm` pad / `0.30 mm` drill (`0.10 mm` annular ring), tented on `B.Cu` |
| **Copper zones** | All `8` zones set to `0.15 mm` min width; solid `B.Cu` ground pour (`/BAT-`, `0.25 mm` clearance) |
| **DRC / parity** | **PASS** — `0` violations, `0` unconnected items, `0` schematic parity mismatches (KiCad `10.99.0`) |

### Layout & Fabrication Notes
* **Switching node (`SW`) & bootstrap (`C3`):** The high-current boost path (`U1.17/18 → L1.2`) stays short on `F.Cu` with no vias, and `SNS`/`BAT` stay on `F.Cu` directly at `C5`/`C7`/`C6`. Because `BAT` and `SNS` sit between `BTST` (`U1.12`) and `SW` (`U1.17/18`), only the low-current `C3` (`47 nF`) bootstrap branch drops to `B.Cu` to cross over.
* **QFN solder mask (`U1`):** All `25` SMD pads on `U1` (`1`–`25`, including the exposed pad) use `solder_mask_margin = 0` to preserve adequate solder-mask dams on the `0.50 mm`-pitch package.
* **Thermal vias (`U1.26`–`30`):** `0.30 mm` drill / `0.50 mm` pad gives a `0.10 mm` annular ring; `F.Paste` on pad `25` is split into 4 quadrants with `0.20 mm` cross gaps aligned to the vias.
* **Silkscreen:** Component reference designators are hidden for a clean top face; board edges, battery connectors, and test pads are labeled directly (`3v3`, `GND`, `~PG`, `STAT`, `CD`, `SDA`, `SCL`, `~INT`, `STATUS`, `BAT2+-`, `BAT1+-`, `-`, `MID`, `+`).
* **Connector polarity:** `J3` is labeled `BAT1+-` (top cell: `BAT` / `BAT_MID`) and `J4` is labeled `BAT2+-` (bottom cell: `BAT_MID` / `BAT-`) to prevent reversed JST-PH LiPo leads.

---

## Connectors & Interface Pinouts

### `J1` — USB Power Input (`USB_C_Receptacle_GCT_USB4125`, 6-pin power-only)
* `A9`, `B9` → `USB_POWER_IN` (`5 V` VBUS)
* `A12`, `B12`, `SH` ×4 → `GND` (`/BAT-`)
* `A5` (`CC1`) / `B5` (`CC2`) → `5.1 kΩ` Rd pull-downs (`R13`, `R14`) to `GND`

### `J2` — Host MCU Header (`PinHeader_1x08_P2.54mm_Vertical`)

| Pin | Label | Net | Notes |
| :---: | :--- | :--- | :--- |
| 1 | `3v3` | `/3v3` | System `3.3 V` input from MCU board (powers pull-ups and `D1` `STAT` LED) |
| 2 | `GND` | `/BAT-` | Common ground (`BAT-` and USB `GND` tied here) |
| 3 | `~PG` | `/~PG` | Power good, open-drain (`10 kΩ` pull-up to `3v3`) |
| 4 | `STAT` | `/STAT` | Charge status, open-drain (`10 kΩ` pull-up + red LED `D1` to `3v3`) |
| 5 | `CD` | `/CD` | Chip disable, active-HIGH (internal `900 kΩ` pull-down) |
| 6 | `SDA` | `/SDA` | I²C data (`10 kΩ` pull-up to `3v3`) |
| 7 | `SCL` | `/SCL` | I²C clock (`10 kΩ` pull-up to `3v3`) |
| 8 | `~INT` | `/~INT` | Interrupt, open-drain (`10 kΩ` pull-up to `3v3`) |

### `J3`, `J4` & `TP1`–`TP3` — 2S Battery Pack (`JST_PH_S2B-PH-K`, horizontal + `2.0 × 2.0 mm` pads)

| Connector / Pad | Pin | Net | Connection |
| :--- | :---: | :--- | :--- |
| **`J3`** (top cell) | 1 / 2 | `/BAT` / `/BAT_MID` | Cell 2 positive (`BAT+`) / cell midpoint |
| **`J4`** (bottom cell) | 1 / 2 | `/BAT_MID` / `/BAT-` | Cell midpoint / cell 1 negative (`GND`) |
| **`TP1`** (`+`) | 1 | `/BAT` | `BAT+` test / solder pad |
| **`TP2`** (`MID`) | 1 | `/BAT_MID` | `BAT_MID` test / solder pad |
| **`TP3`** (`-`) | 1 | `/BAT-` | `BAT-` (`GND`) test / solder pad |

---

## Selected BOM Parts

All populated components carry `MPN` and `Manufacturer` fields on the schematic (synced to the PCB); `TP1`–`TP3` are bare copper pads.

| Refs | Value | Package | MPN | Key Rating / Reason |
| :--- | :--- | :--- | :--- | :--- |
| `U1` | `BQ25887RGER` | VQFN-24-EP | `BQ25887RGER` (TI) | 2S boost charger with cell balancing |
| `L1` | `1uH` | `ANR252012` | `ANR252012T1R0M` (APV) | `Isat` 2.9 A, `Irms` 2.1 A, shielded |
| `C1` | `1uF` | `0603` | `CL10A105KB8NNNC` (Samsung) | 50 V, X5R (`VBUS`) |
| `C2`, `C6` | `10uF` | `0805` | `CL21A106KAYNNNE` (Samsung) | 25 V, X5R (`PMID`, 8.4 V `BAT`) |
| `C3` | `47nF` | `0603` | `CL10B473KB8NNNC` (Samsung) | 50 V, X7R (`BTST`–`SW`) |
| `C4` | `4.7uF` | `0603` | `CL10A475KO8NNNC` (Samsung) | 16 V, X5R (`REGN`) |
| `C5`, `C7` | `22uF` | `1206` | `CL31A226KAHNNNE` (Samsung) | 25 V, X5R (DC-bias headroom on `SNS`) |
| `R10` | `82` | `0805` | `HP05W3F820JT5E` (UNI-ROYAL) | **333 mW**, ±1% (covers ~0.22 W max balance load) |
| `R1`–`R7`, `R12` | `10k` | `0603` | `0603WAF1002T5E` (UNI-ROYAL) | ±1%, 100 mW |
| `R8` | `2.7k` | `0603` | `0603WAF2701T5E` (UNI-ROYAL) | ±1%, 100 mW (`ILIM` cap) |
| `R9` | `300` | `0603` | `0603WAF3000T5E` (UNI-ROYAL) | ±1%, 100 mW (`MID` protection) |
| `R11` | `470` | `0603` | `0603WAF4700T5E` (UNI-ROYAL) | ±1%, 100 mW (`STAT` LED limit) |
| `R13`, `R14` | `5.1k` | `0603` | `0603WAF5101T5E` (UNI-ROYAL) | ±1%, 100 mW (USB-C `CC1`/`CC2` Rd) |
| `D1` | `red` | `0603` | `KT-0603R` (KENTO) | Red, `Vf` 1.8–2.4 V (headroom on 3.3 V) |
| `J1` | 6P USB-C | `GCT_USB4125-xx-x-0190` | `USB4125-GF-A-0190` (GCT) | Power-only 6-pin receptacle |
| `J2` | 1×8 header | `P2.54mm` TH | `PZ254V-11-08P` (XFCN) | Host MCU interface |
| `J3`, `J4` | 1×2 JST-PH | `P2.00mm` RA | `S2B-PH-K-S(LF)(SN)` (JST) | Per-cell 2S battery connectors |

---

## Notes on the SnapEDA Symbol & ERC

The `BQ25887RGER` symbol in `lib/BQ25887RGER.kicad_sym` was imported from SnapEDA. Keep these quirks in mind when running ERC or modifying the schematic:

* **Duplicate pin suffixes (`__1`, `__2`, ...):** Multi-pin nets (`BAT`/`BAT__1`, `SNS`/`SNS__1`, `SW`/`SW__1`, `PMID`/`PMID__1`, `GND`/`GND__1`, `EXP`/`EXP__1`–`EXP__5`) are suffixed for uniqueness. Pads `26`–`30` are the thermal vias inside exposed pad `25`; **all of `25`–`30` are tied to `GND` (`BAT-`)**.
* **Footprint property in `.kicad_sym`:** The raw library symbol references `BQ25887RGER:IC_BQ25887RGER`, while `fp-lib-table` registers the local footprint library as `foots` (`${KIPRJMOD}/lib/foots.pretty`). The schematic instance `U1` already overrides this correctly to `foots:IC_BQ25887RGER`.
* **Expected ERC messages (`9` errors, `4` warnings — harmless):**
  * `power_pin_not_driven` (8 errors) on `U1`'s `BAT`, `BTST`, `VBUS`, `CBSET`, `REGN`, `SW`, `PMID`, `GND` — caused by SnapEDA marking them all `power_in` without `PWR_FLAG` symbols.
  * `Output` connected to `Output` (1 error) on `U1:15` (`SNS`) and `U1:16` (`SNS__1`) — shorting those two pins together is required by the datasheet.
  * `multiple_net_names` (4 warnings: `GND`/`USB_POWER_GND`, `BAT`/`BAT+`, `BAT-`/`GND`, `USB_POWER_IN`/`VBUS`) — naming redundancy kept for readability (`GND`, `BAT`, `BAT-`, and `USB_POWER_IN` are used in the netlist).
