# 📊 Results

This document records the outcome of testing the assembled **Arduino Footstep Generator** prototype.

## Test Setup

The prototype was assembled on a breadboard using the following components, matching the design described in the [README](README.md):

- **Arduino Uno** — main controller, running `FootstepGenerator.ino`
- **Piezoelectric footstep sensor** — mounted on the breadboard, wired to A0
- **16×2 I2C LCD** — wired via SDA/SCL to display live readings
- **LED** — step-detection indicator
- **2× 18650 Li-ion battery pack** — used as a portable power source for the standalone demo
- **Breadboard + jumper wires** — for prototyping all connections

![Assembled footstep generator circuit](results/final_ckt.png)
*Assembled prototype: breadboard sensor circuit, Arduino Uno, and I2C LCD, powered by a 2×18650 battery pack.*

## Observed Output

With the circuit powered and the sensor pad pressed repeatedly to simulate footsteps, the LCD correctly updated in real time:

| Reading | Value Displayed |
|---|---|
| Step Count | `4` |
| Generated Voltage | Live reading shown on line 2 of the LCD |

The step counter incremented reliably with each detected pulse, and the voltage reading updated alongside it, confirming that:

- ✅ Analog pulses from the piezo sensor were correctly detected on A0
- ✅ The step counter logic incremented accurately per step
- ✅ The LED flashed in sync with each detected step
- ✅ The I2C LCD updated both values without flicker or lag
- ✅ The system ran successfully on battery power (2×18650 pack), confirming portability

## Notes / Observations

- Occasional double-counting can occur from mechanical bounce/noise in the piezo signal — this motivates the **noise filtering** item listed under [Future Improvements](README.md#future-improvements).
- Voltage readings are instantaneous per-step values rather than cumulative energy; cumulative energy logging is planned as a future enhancement.

## Conclusion

The prototype successfully demonstrates real-time footstep detection, counting, and voltage display on a self-contained, battery-powered Arduino setup, validating the core functionality described in the project overview.
