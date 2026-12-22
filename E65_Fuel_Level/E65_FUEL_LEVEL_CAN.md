# BMW E65 / E66 Fuel Tank Level — Architecture & K-CAN Protocol Specification

**Platform:** BMW E65 / E66 (7-Series)  
**Bus:** K-CAN (Body CAN, **100 kbps**) `[C]`  
**Immobiliser / Auth Check:** None — no VIN gate, ISN, EWS challenge-response, rolling counter, or checksum/MAC on any fuel-level frame `[C]`.

### Evidence Labels
- `[C]` **Confirmed** directly in disassembled firmware (`9132581A.0pa`, `9140819S.0pa`, NRV2B-decompressed `A9140821.0da`) or EDIABAS `.prg` descriptors (`POW_65_3.prg`, `KOMB65_2.prg`).
- `[I]` **Inferred** from surrounding firmware tables, coding parameters, or K-CAN conventions.
- `[U]` **Undetermined** from static firmware alone (requires live bench measurement or vehicle coding dump).

---

## 1. Plain-Language Executive Summary

1. **Critical E65 architectural finding — `PM_65` does NOT read fuel level `[C]`:**  
   Unlike later E60/E90 platforms (where the Junction Box `JBE` reads the fuel senders and transmits CAN `0x349` to the cluster), the E65/E66 has **no standalone fuel-tank module** and **no CAN `0x349` message**.
   - **Power Module (`PM_65`, Freescale MC9S12 / Star12)** does **not** read the fuel tank level sensors and does **not** transmit any fuel-level CAN frame `[C]`. Its only fuel-related hardware output is the fuel filler flap lock motor (`TKLM_E` / `TKLM_V`, `Fehler Tankklappenmotor` in `POW_65_3.prg`). `PM_65` *receives* `0x330` from `KOMB65`.
   - **Instrument Cluster (`KOMB65`, Motorola MPC555 PowerPC)** reads **both resistive fuel tank level senders** (`Hebelgeber 1` right, `Hebelgeber 2` left) **directly on its own MPC555 10-bit QADC64 inputs** (`0..1023` counts, ratiometric `0..5 V`), converts resistance to litres via internal lookup tables, damps and sums them, drives the fuel gauge, and **broadcasts** the fuel level and range onto **K-CAN (100 kbps)** in **`0x330`** and refuel deltas in **`0x311`** `[C]`.
2. **What this means for bench / EV-conversion work:**
   - **To read E65 fuel level on CAN** (e.g. logging or feeding another module): listen to **`0x330`** (DLC 8) and optionally **`0x311`** (DLC 2) on **K-CAN 100 kbps** `[C]`.
   - **To drive the E65 `KOMB65` fuel gauge from EV battery SOC:** you **cannot** send a CAN frame like `0x349` to `KOMB65` (it is not in `KOMB65`'s CAN RX table at `0x223C4`) `[C]`. Instead, drive `KOMB65`'s two hardwired resistive tank-sender inputs directly (e.g. via a digital potentiometer, DAC/voltage divider referenced to `KOMB65`'s 5 V sensor supply, or KWP2000 diagnostic override `$30 $91` `STEUERN_PPC_ADC_SCHREIBEN` on the bench) `[C]`.

---

## 2. Firmware & Diagnostic Provenance

| Artifact | Role / Architecture | Key Addresses Verified |
|---|---|---|
| `E65/data/PM_65/9132581A.0pa` | `PM_65` Power Module — Freescale **MC9S12 (Star12)** paged flash (`PPAGE 0x38..0x3B`) `[C]` | TX table `0x47D7` (7 IDs: `0x3B4, 0x334, 0x0F2, 0x5C3, 0x2F6, 0x643, 0x4C3`); RX table `0x481F` (21 IDs incl. `0x330`) |
| `E65/ecu/POW_65_3.prg` | EDIABAS descriptor for `PM_65` Star12 SW >= 104 `[C]` | Confirms no fuel-level jobs; only `TKLM_K1/K2` filler flap motor |
| `E65/data/KOMB65/9140819S.0pa` | `KOMB65` internal flash — Motorola **MPC555 PowerPC** (`0x00008000..0x0005FAFF`) `[C]` | K-CAN baudrate `0x227BA` (`0x000186A0 = 100,000 bps`); CAN Table 1 `0x223C4` (27 IDs); `0x330` packer `0x57B48`; `0x311` packer `0x57F04`; QADC64A/B reader `0x5E838` |
| `E65/data/KOMB65/A9140821.0da` | `KOMB65` external flash — **NRV2B-compressed** PowerPC image (`0x00800000..0x00A49F6C`) + uncompressed cal (`0x00060000..0x000605BF`) `[C]` | Fuel module `0x8FEC90..0x9006EC`; `STATUS_TANKINHALT_LESEN` (`$21 $0A`) `0x8F892C`; 1D LUT interp `0x904D18`; `0x311` refuel delta `0x899DF0`; reserve hysteresis `0x000602D6` (`1.5 L`) |
| `E65/ecu/KOMB65_2.prg` | EDIABAS descriptor for `KOMB65` `[C]` | `STATUS_PPC_ADC_LESEN` (`$30 $91`), `STATUS_TANKINHALT_LESEN` (`$21 $0A`, confirms `/2` = `0.5 L/LSB` on individual senders), complete `CAN_ID_*_ERROR` list (no `0x349`) |

---

## 3. Complete CAN Inventory Verification

### 3.1 `PM_65` CAN Table (`9132581A.0pa`) `[C]`
- **TX IDs (7 total, `0x47D7`):** `0x3B4` (DLC 8, Battery voltage/PM), `0x334` (DLC 3, PM status), `0x0F2` (DLC 8, PM alive/status), `0x5C3` (DLC 8, Services), `0x2F6` (DLC 2, PM status), `0x643` (DLC 8, Diag TX), `0x4C3` (DLC 8, Network Management).
- **Fuel-level TX IDs:** **None** `[C]`.
- **RX IDs (21 total, `0x481F`):** Includes `0x330` (`RX[3]`, reads bytes at `0x05B9`/`0x05BA`), `0x130`, `0x1A0`, `0x1D0`, `0x0AA`, etc.

### 3.2 `KOMB65` CAN Table 1 (`9140819S.0pa` @ `0x223C4`, 27 messages) `[C]`
- **TX IDs (6 total):**
  - `0x330` (DLC 8, `p1=100` -> **10,000 ms cyclic** + event-driven on >= 2 km odometer/range change) — **`Kilometerstand/Reichweite` (carries fuel level, left/right senders, reserve, range)** `[C]`
  - `0x311` (DLC 2, `p1=2` -> **200 ms event burst** for 11 ticks on refuel) — **`Nachtankmenge` (refuel amount)** `[C]`
  - `0x2F8` (DLC 8, Time/Date), `0x2CA` (DLC 2, Ambient Temp), `0x2C0` (DLC 3, LCD Brightness), `0x1B4` (DLC 8, `Status Kombi`, 100 ms).
- **RX IDs (21 total):** `0x1EE, 0x1D2, 0x190, 0x1A6, 0x1D0, 0x332, 0x0AA, 0x1A0, 0x200, 0x0BE, 0x21A, 0x2FC, 0x19E, 0x0AE, 0x326, 0x3B4, 0x2E4, 0x0C0, 0x202, 0x1F6, 0x2FF`.
  - **No `0x349` anywhere in `KOMB65`** `[C]`.
  - `0x2FF` (DLC 5) is `CleanEnergy` (BMW Hydrogen 7 `E68` H2 subsystem only; gated by coding flags `0x4037B1` & `0x4037E9`) `[C]`.

---

## 4. Fuel-Level CAN Frame Specifications (K-CAN 100 kbps)

### 4.1 CAN ID `0x330` — `Kilometerstand/Reichweite` (TX: `KOMB65`) `[C]`
- **Bus:** K-CAN, **100 kbps**, standard 11-bit ID `[C]`
- **DLC:** **8 bytes** `[C]`
- **Timing:** **10,000 ms** cyclic (`p1=100` x 100 ms base tick `[I]`), plus immediate on-change TX whenever Odometer changes by >= 2 km (`0x570D8`) or Driving Range changes by >= 2 km (`0x57134`) `[C]`.
- **Counter / Checksum:** **None** `[C]`.
- **Endianness:** **Intel (Little-Endian)** for all multi-byte signals `[C]`.

| Byte | Bits (Intel) | Signal Name | Type | Scale / Offset | Physical Range | SNA / Fault | Firmware Source (`0x57B48`) |
|---|---|---|---|---|---|---|---|
| `0..2` | `0|24@1+` | `Odometer` (`Kilometerstand`) | uint24 LE | `1 km/LSB` | `0 .. 16,777,214 km` | `0xFFFFFF` | `0x402230` <- `0x420F54` `[C]` |
| `3` | `24|8@1+` | `FuelLevel_Total_Damped` | uint8 | **`1.0 L/LSB`** | `0 .. 254 L` | `0xFF` | `0x4021B7` <- `0x3FFE22` (`Q7 >> 7`) `[C]` |
| `4` | `32|8@1+` | `FuelLevel_Sender_Left` (`Hebelgeber 2`) | uint8 | **`0.5 L/LSB`** | `0.0 .. 127.0 L` | `0xFF` | `0x4021B8` <- `0x3FFE21` (`Q7 >> 6`) `[C]` |
| `5` | `40|8@1+` | `FuelLevel_Sender_Right` (`Hebelgeber 1`) | uint8 | **`0.5 L/LSB`** | `0.0 .. 127.0 L` | `0xFF` | `0x4021B9` <- `0x3FFE20` (`Q7 >> 6`) `[C]` |
| `6` | `48|2@1+` | `FuelReserve_Warning` | uint2 | `0=Normal, 1=Reserve` | `0 .. 1` | — | `0x4021BA` <- `0x420F1E` (`0x8FF6C0`) `[C]` |
| `6` | `50|2@1+` | `Cluster_Status_B6_32` | uint2 | `0 or 1` | `0 .. 1` | — | `0x4021BB` <- `0x403928` (`0x5AFD8/5B10C`) `[C]` |
| `6..7` | `52|12@1+` | `DrivingRange` (`Reichweite`) | uint12 LE | `1 km/LSB` | `0 .. 4,094 km` | `0xFFF` | `0x4021FC` <- `0x420E10` (`B6[7:4]=val[3:0]`, `B7=val[11:4]`) `[C]` |

> **Important scaling note `[C]`:** **Byte 3** (damped total) is **`1.0 L/LSB`** (`>> 7` from internal Q7 `1/128 L` fixed-point at `0x8FF620`), whereas **Bytes 4 and 5** (individual left and right senders) are **`0.5 L/LSB`** (`>> 6` from Q7 at `0x8FF078` and `0x8FF1C8`, independently cross-checked against `KOMB65_2.prg` `STATUS_TANKINHALT_LESEN` BEST/2 `/ 2` divisor).

### 4.2 CAN ID `0x311` — `Nachtankmenge` / Refuel Amount (TX: `KOMB65`) `[C]`
- **Bus:** K-CAN, **100 kbps**, standard 11-bit ID `[C]`
- **DLC:** **2 bytes** `[C]`
- **Timing:** Event-driven burst when refuelling is detected (`0x420F32 != 0xFFFF`): transmits for **11 ticks** (`0x5756C: cmpwi r11, 0xa`) at **200 ms** (`p1=2` `[I]`), then resets to `0xFFF` (SNA) and stops `[C]`.
- **Counter / Checksum:** **None** `[C]`.

| Byte | Bits (Intel) | Signal Name | Type | Scale / Offset | Physical Range | SNA / Idle | Firmware Source (`0x57F04`, `0x899DF0`) |
|---|---|---|---|---|---|---|---|
| `0..1` | `0|12@1+` | `RefuelAmount` (`Nachtankmenge`) | uint12 LE | **`0.1 L/LSB`** | `0.0 .. 409.4 L` | `0xFFF` | `(Q7_new * 5 >> 6) - (Q7_old * 5 >> 6)` = `128 * 5 / 64 = 10 counts/L` `[C]` |
| `1` | `12|4@1+` | Reserved | — | — | — | `0xF` | Untouched upper nibble (`0x57F40`) `[C]` |

---

## 5. Direct Tank-Sender ADC & Calibration Logic inside `KOMB65` `[C]`

1. **Hardware ADC (`9140819S.0pa` @ `0x5E838`, `0x5EAFC`):**
   - `KOMB65`'s MPC555 **QADC64A** samples the tank senders and a 5 V reference channel (`0x403CF2`) at **10-bit resolution** (`0..1023` counts = `0..5 V`, confirmed in `KOMB65_2.prg` `STATUS_PPC_ADC_LESEN` `$30 $91`) `[C]`.
   - Channels are normalized **ratiometrically**: `norm = (raw_adc * 1022) / ref_adc` (`0x5EB04..0x5EB54`), so sender voltage tracks `Vref` accurately even if 5 V drifts `[C]`.
2. **ADC -> Resistance (Ohm) & Short/Open Fault Detection (`0x5B678..0x5B77C`):**
   - Filtered ADC counts (`0x403D1C` / `0x403D1E`) are converted via `0x8DCA30` and divided by 10 to yield resistance in **Ohms** (`0x403952` Right, `0x403954` Left) `[C]`.
   - **Short-to-GND fault:** `R < *(u8*)0x403B86` (coding parameter, Ohm) `[C]`.
   - **Open-circuit fault:** `R >= *(u8*)0x403B87 + 300` Ohm (coding parameter + `0x12C`) `[C]`.
   - On a sender fault, `KOMB65` outputs `0xFF` in the affected sender's `0x330` byte (`Byte 4` or `Byte 5`), and `0xFF` in `Byte 3` if total level is invalid (`0x8FF614`) `[C]`.
3. **Resistance -> Litres Lookup Tables & Damping (`0x8FEFF0..0x8FF6B0`):**
   - Each sender is mapped through its own piecewise-linear 1D lookup table (`0x904D18`) stored in coding RAM (`0x4038B6` Right / Hebelgeber 1, `0x4038CC` Left / Hebelgeber 2), outputting **Q7 fixed-point litres** (`128 counts = 1.0 L`, clamped at `0x4B00 = 150.0 L` per sender) `[C]`.
   - The actual ohm-to-litre breakpoints in `0x4038B6` / `0x4038CC` are loaded from the vehicle's **NCS Expert / EEPROM coding data** (varies by E65/E66 tank variant, e.g. 88 L petrol vs diesel) rather than hardcoded in `.0pa` flash `[C]` — exact ohm breakpoints for a specific cluster can be read from its coding dump or measured on the bench `[U]`.
   - **Reserve warning (`0x8FF654..0x8FF6C8`):** Threshold comes from coding byte `0x4038E3` (whole litres, clamped <= 50 L) with **1.5 L hysteresis** (`0x000602D6 = 0x00C0 = 192 / 128 = 1.5 L`) `[C]`.

---

## 6. Ready-to-Send Example CAN Frames (Pass 2 Verified)

All frames below were independently round-trip encoded and decoded against `E65_Fuel_Level.dbc` (0 errors, 0 overlaps).  
*Assumes an 88 L E65 petrol tank (split 50/50 left/right for illustration) and Odometer = `120,000 km` (`0x01D4C0`).*

### `0x330` (`Kilometerstand/Reichweite`, DLC 8, K-CAN 100 kbps)

| Scenario | Total (L) | Left / Right (L) | Reserve | Range (km) | Raw CAN Payload (Hex) |
|---|---|---|---|---|---|
| **0% (Empty, Reserve ON)** | 0 L | 0.0 / 0.0 L | 1 | 0 km | `C0 D4 01 00 00 00 01 00` |
| **25% (22 L)** | 22 L | 11.0 / 11.0 L | 0 | 180 km | `C0 D4 01 16 16 16 40 0B` |
| **50% (44 L)** | 44 L | 22.0 / 22.0 L | 0 | 360 km | `C0 D4 01 2C 2C 2C 80 16` |
| **75% (66 L)** | 66 L | 33.0 / 33.0 L | 0 | 540 km | `C0 D4 01 42 42 42 C0 21` |
| **100% (Full, 88 L)** | 88 L | 44.0 / 44.0 L | 0 | 720 km | `C0 D4 01 58 58 58 00 2D` |
| **SNA / Sensor Fault** | SNA | SNA / SNA | 0 | SNA | `FF FF FF FF FF FF F0 FF` |

### `0x311` (`Nachtankmenge`, DLC 2, K-CAN 100 kbps)

| Scenario | Refuel Delta (L) | Raw CAN Payload (Hex) |
|---|---|---|
| **Refuel +15.5 L** | 15.5 L (`155 = 0x09B`) | `9B F0` |
| **Refuel +40.0 L** | 40.0 L (`400 = 0x190`) | `90 F1` |
| **Idle / SNA** | SNA (`0xFFF`) | `FF FF` |

---

## 7. Remaining `[U]` Items (Bench / Coding Specific)

- **Exact ohm-to-litre LUT breakpoints (`0x4038B6` / `0x4038CC`)** and **short/open ohm thresholds (`0x403B86` / `0x403B87`)** are stored in `KOMB65` EEPROM coding data (tank-variant specific) rather than `.0pa` program flash `[U]`. On the bench, feed a decade resistance box (typical BMW E65 senders sweep roughly 50-400 Ohm) into `Hebelgeber 1` / `Hebelgeber 2` while reading KWP2000 `$21 $0A` (`STATUS_TANKINHALT_LESEN`) or watching `0x330` Bytes 3-5 to log the exact ohms-to-litres curve for your cluster.
- **Exact semantic label of `Cluster_Status_B6_32` (`0x330` Byte 6[3:2], RAM `0x403928`)**: confirmed as a 2-bit flag (`0` or `1`) set in `0x5AEA8..0x5B590` `[C]`, not required for fuel-level decoding `[U]`.
