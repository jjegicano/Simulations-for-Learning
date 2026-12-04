# Simulations for Learning — HVAC/R Concepts

Interactive, browser-based thermodynamic and electrical simulators built for HVAC/R students, technicians, and engineers. Runs directly in desktop and mobile browsers with zero installation required.

🔗 **Live Simulator:** [Launch Simulations for Learning](https://jjegicano.github.io/Simulations-for-Learning/)

---

## Available Simulators

### 1. R-410A 10 TR Split System Trainer (`38HOP + 40RUA`)
An interactive simulation of a 10-ton commercial split air-conditioning system featuring a scroll compressor, air-cooled condensing unit, air handler, and adjustable Danfoss-type TXV, powered by real R-410A refrigerant property tables (CoolProp 8.1).

* **Basic Trainer v1.0** ([PC/Laptop](https://jjegicano.github.io/Simulations-for-Learning/Basic_Trainer_v1.0_Desktop.html) | [Mobile](https://jjegicano.github.io/Simulations-for-Learning/Basic_Trainer_v1.0_Mobile.html))
  * Real-time digital manifold gauges (suction/discharge pressures, dew/bubble saturation temps, live superheat & subcooling)
  * 3-phase clamp meter (L1/L2/L3 currents, locked-rotor inrush, RLA %, kW, PF)
  * Live logarithmic P-h diagram with cycle trail and multi-variable trend charts
  * Interactive TXV adjustment, sensing bulb faults (loose, unmounted, dead power element), and system fault injection
  * Guided measurement practice bench and random PT chart exercises
* **Advanced Trainer v1.0** ([PC/Laptop](https://jjegicano.github.io/Simulations-for-Learning/Advanced_Trainer_v1.0_Desktop.html) | [Mobile](https://jjegicano.github.io/Simulations-for-Learning/Advanced_Trainer_v1.0_Mobile.html))
  * Everything in Basic Trainer, plus:
  * Configurable metering devices (TXV, fixed orifice/piston, capillary tube) and oversized TXV testing
  * Fixed-speed vs. inverter-driven scroll compressor & heat pump heating mode
  * Line-set length, lift, liquid receiver option, non-condensables (air), and moisture contamination
  * 3-phase voltage unbalance, control circuit faults, and compressor winding fault diagnostics
  * Commissioning mode (nitrogen pressure test, evacuation, weigh-in charge) and Mystery Fault diagnostics

*(More engineering and thermodynamics simulators will be added in future updates.)*

---

## Key Highlights

* **Philippine Climate Integration:** Simulate constant manual conditions or real Philippine weather profiles across PAGASA climate stations (Metro Manila, Cebu, Davao, Baguio, and Iloilo).
* **Dynamic Mass & Energy Balance:** Superheat, subcooling, sight-glass flash gas, and compressor amp draw respond dynamically to charge level, airflow, and heat load rather than using static scripted outputs.
* **Synthesized Equipment Audio:** Optional browser-synthesized audio reflecting compressor speed, locked-rotor hum, and liquid floodback knock.
* **Time Scaling:** Speed up simulation time from `1×` to `600×` to observe full thermostat cycling and pull-down behavior in seconds.

---

## Screenshots

![Desktop Simulator View](assets/desktop-preview.png)
![Mobile Simulator View](assets/mobile-preview.png)

---

## Educational Disclaimer

Component parameters (compressor displacement, coil UA values, TXV capacity, internal volumes, and motor data) are representative values calibrated to deliver 10 TR at 35 °C outdoor / 27 °C return air for instructional purposes. **They are not manufacturer catalogue data and must not be used for field equipment sizing or live service diagnostics.** Always consult official OEM charging charts and nameplates on actual equipment.

---

## Author & License

* **Author:** Joseph John Evidente Gicano, RMEE, LPT
* **License:** [GNU General Public License v3.0 (GPL-3.0)](LICENSE)
* **Acknowledgments:** R-410A refrigerant property tables generated via CoolProp 8.1. Simulation engine and interface built with Claude (Anthropic).
