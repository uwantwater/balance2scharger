# BQ25887 2S Balance Charger (Design Block)

A KiCad schematic design block for an I²C-controlled **2-cell (2S) LiPo boost-mode charger with integrated cell balancing**, built around the **Texas Instruments [BQ25887RGER](https://www.ti.com/lit/ds/symlink/bq25887.pdf)** (24-pin VQFN, RGE).

* **Target batteries:** 2× **503035** LiPo cells in series (2S, 8.4 V max, **200–250 mA** recommended charge current depending on manufacturer).
* **Target host MCU:** **STM32F411CEU6** (3.3 V logic).
* **Status:** Schematic block complete and ERC/connectivity reviewed. Battery and MCU connectors are **intentionally omitted** until the team decides whether to integrate this onto the main PCB or build a separate power board.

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
| **Connectors** | Full battery/host harness | **Omitted** (left as named net labels) | Deferred until final architecture (combined PCB vs. separate power + main PCBs). |

### Choices That Match the Datasheet
* **`MID` (pin 9):** **`R9 = 300 Ω`** in series to `BAT_MID` (for reverse-plug protection of the bottom cell).
* **`L1`:** **`1 µH`** (`Inductor_SMD:L_APV_ANR252012`), matching the BQ25887's 1.5 MHz boost stage.
* **Power decoupling:** `C1 = 1 µF` (`VBUS`), `C2 = 10 µF` (`PMID`), `C3 = 47 nF` (`BTST`–`SW`), `C4 = 4.7 µF` (`REGN`), `C6 = 10 µF` (`BAT`).

---

## Interface Nets (For Integration / Connectors)

When integrating this block into a larger schematic or adding headers/pads, expose/connect these nets:

| Group | Net Labels | Notes |
| :--- | :--- | :--- |
| **Power & Ground** | `3v3`, `GND` | `3v3` must come from the STM32 / system 3.3 V rail (powers pull-ups and `STAT` LED). `BAT-` and `USB_POWER_GND` are shorted to `GND`. |
| **2S Battery Pack** | `BAT+`, `BAT_MID`, `BAT-` | Connect to top cell positive, cell mid-point, and bottom cell negative (`GND`). |
| **USB Input** | `USB_POWER_IN` | Already connected to `J1` (`VBUS`) and `U1:23`. |
| **MCU Control / I²C** | `PIN_SDA`, `PIN_SCL`, `PIN_~INT`, `PIN_~PG`, `PIN_CD`, `PIN_STAT` | `PIN_CD` drives chip disable (active-HIGH, internally pulled down 900 kΩ). `PIN_STAT` can be a plain floating input (external `10 kΩ` pull-up already on board). |

---

## BOM & Ordering Notes

* **`R10` (`82 Ω`, `0805`):** Ensure the selected part is rated **≥ 0.25 W** (worst-case balancing dissipation is ~0.22 W at 4.2 V; consider stepping up to `1206` / 0.5 W if you want more thermal margin).
* **`C5`, `C7` (`22 µF`, `1206`) & `C6` (`10 µF`, `0805`):** Use **≥ 16 V** rated ceramic capacitors (**25 V** preferred for better DC bias derating on the 8.4 V 2S output).
* **`D1` (`LED_0603`):** Use a **red, amber, or yellow-green** LED ($V_f \approx 1.8\text{–}2.2\text{ V}$). Avoid blue/white LEDs ($V_f \approx 3.0\text{–}3.2\text{ V}$) since they do not have enough headroom on 3.3 V.
* **All other resistors (`R1`–`R9`, `R11`–`R14`):** Standard **imperial `0603`** (`R_0603_1608Metric`). Each dissipates < 4 mW.
* **`L1` (`1 µH`):** Verify saturation current rating matches your peak inductor current and that the physical part matches `Inductor_SMD:L_APV_ANR252012`.

---

## Notes on the SnapEDA Symbol & ERC

The `BQ25887RGER` symbol in `lib/BQ25887RGER.kicad_sym` was imported from SnapEDA. Keep these quirks in mind when running ERC or modifying the schematic:

* **Duplicate pin suffixes (`__1`, `__2`, ...):** Multi-pin nets (`BAT`/`BAT__1`, `SNS`/`SNS__1`, `SW`/`SW__1`, `PMID`/`PMID__1`, `GND`/`GND__1`, `EXP`/`EXP__1`–`EXP__5`) are suffixed for uniqueness. Pads `26`–`30` are the thermal vias inside exposed pad `25`; **all of `25`–`30` are tied to `GND`**.
* **Footprint property in `.kicad_sym`:** The raw library symbol references `BQ25887RGER:IC_BQ25887RGER`, while `fp-lib-table` registers the local footprint library as `foots` (`${KIPRJMOD}/lib/foots.pretty`). The schematic instance `U1` already overrides this correctly to `foots:IC_BQ25887RGER`.
* **Expected ERC messages (harmless):**
  * `power_pin_not_driven` on `U1`'s `BAT`, `BTST`, `VBUS`, `CBSET`, `REGN`, `SW`, `PMID`, `GND` — caused by SnapEDA marking them all `power_in` without `PWR_FLAG` symbols.
  * `Output` connected to `Output` on `U1:15` (`SNS`) and `U1:16` (`SNS__1`) — shorting those two pins together is required by the datasheet.
  * `pin_not_driven` on `CD` (`U1:3`) — expected until connected to the MCU GPIO.
  * `multiple_net_names` warnings (`PIN_SDA`/`SDA`, `PIN_SCL`/`SCL`, `BAT`/`BAT+`, `BAT-`/`GND`, etc.) — purely naming redundancy for readability before integration.
* **PCB layout reminder:** Join high-current pin pairs (`SW`, `BAT`, `PMID`, `GND`, and exposed pad `25` + vias `26–30`) with wide copper pours/planes, and place decoupling capacitors (`C1`, `C2`, `C4`, `C5`/`C7`, `C6`) and `C3` (`BTST`–`SW`) as close to the IC as possible per the TI layout guidelines.
