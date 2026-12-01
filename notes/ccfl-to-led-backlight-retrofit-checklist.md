# Industrial TFT-LCD CCFL-to-LED Backlight Retrofit Field Checklist

Bench verification notes for converting legacy CCFL-illuminated industrial TFT-LCD panels (CNC controllers, PLC HMIs, and medical analyzers) to constant-current LED backlights.

## 1. Why Direct Harness Swaps Fail
- A **CCFL tube** is a negative-impedance gas-discharge load driven by a high-voltage AC resonant inverter.
- An **LED backlight bar** consists of series diode strings requiring a regulated DC constant-current boost/buck-boost driver (`I_LED = V_FB / R_sense`).
- Because LED forward voltage (`V_F`) rises at low ambient temperatures, always verify cold-start string headroom: `N_series * V_F(max, cold) < V_OVP(trip)`.

## 2. 4-Point Pre-Power Bench Checks
1. **Measure `ENA / BLON` Under Load:** Legacy hosts with a weak `10 kΩ` pull-up feeding a driver with an internal `4.7 kΩ–10 kΩ` pull-down can drag `ENA` into an undefined `1.0–1.6 V` region. Confirm `V_IH` with the driver connected and keep host `VCC -> LVDS -> BLON` sequencing intact.
2. **Verify Dimming Mode & Polarity:** Confirm whether the host outputs a digital `PWM` square wave or `0–5 V` analog DC, and verify active-high vs. active-low polarity before closing the enclosure.
3. **Check Boost OVP & Input Rail UVLO:** Verify `12 V / 24 V` chassis rails do not sag below UVLO during startup inrush, and confirm LED string voltage sits safely below the driver's OVP trip point.
4. **Enforce Multi-String Balance & Thermal Path:** Never parallel unmatched LED strings on a single-channel constant-current output; bond the LED `MCPCB` directly to the metal rear frame instead of foam tape.

## 3. Quick Fault Isolation Matrix

| Observed Symptom | Likely Electrical Root Cause | First Bench Check |
| :--- | :--- | :--- |
| Faint image, backlight completely dark | Attenuated `ENA` voltage, swapped power pins, or UVLO | Measure `ENA` and `V_in` under load |
| Lights for ~0.5–1.0 s then shuts off | Boost OVP latch-off (open string, reversed polarity, or high `V_F`) | Scope `V_out` peak at startup; check strip continuity |
| Brightness works backward (100% = off) | Active-low host vs. active-high driver PWM polarity mismatch | Compare PWM duty cycle vs. brightness at 10% / 90% |
| Snaps full-on or off with no mid dimming | Analog DC dimming rail connected to a digital PWM pin | Scope `DIM` pin for flat DC vs. square wave |
| Audible whine or low-brightness flicker | Low host PWM frequency (<300 Hz) exciting MLCCs | Measure `DIM` frequency; move to higher PWM or hybrid driver |
| Rapid dimming or dark corners | Unbalanced parallel strings, unbonded MCPCB, or yellowed PMMA LGP | Check per-string current and rear-frame temperature |

---
**Extended Reading:** [CCFL-to-LED Backlight Conversion in Industrial TFT-LCDs: Constant-Current Driver Matching, PWM Dimming, and Fault Isolation](https://www.slw-ele.com/ccfl-to-led-backlight-driver-dimming-troubleshooting.html)
