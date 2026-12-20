# 408_FinalExamPrep

## Section 1: `[DEV-ANSI]` IEEE / ANSI Device Numbers

**Anchor:** `[DEV-ANSI]` | **Scope:** Master lookup for IEEE/ANSI protection device numbers, names, operating principles, and equipment pairings.  
**Source grounding:** `ENGR 408 Lectures - Week 10W.pdf` (primary), cross-checked against `ENGR 408 Lectures - Week 11W.pdf` and `ENGR 408 Lectures - Week 13W.pdf`. Note: `Week 10W.pdf` lists **21** under transmission-line protection examples without a standalone row in the device-number table; **52** is a switching device (circuit breaker) rather than a measuring relay; **11** is a multifunction package.

### Quick Lookup Table (`Ctrl+F` by number or name)

| ANSI / IEEE | Name (Source) | Core Function & How It Works | Typical Equipment / Role |
| :--- | :--- | :--- | :--- |
| **11** | Multifunction device | Combines multiple protection/control functions in one relay/package. | Modern substations, feeders, generators |
| **21** | Distance relay *(cited in text)* | Measures impedance/voltage-to-current ratio to reach; trips for faults within zone (not in standalone table in `Week 10W`). | Transmission lines |
| **25** | Synchronism check relay | Verifies voltage magnitude, frequency/slip, and phase angle before closing a breaker to parallel sources. | Interconnection (IEEE 1547), tie breakers |
| **27** | Undervoltage relay | Detects voltage sag/loss below pickup; trips or sheds load/interconnection to protect equipment. | Generators, interconnection |
| **32** | Directional power relay | Evaluates real power flow direction (e.g., reverse/inadvertent export); trips when power crosses threshold in blocked direction. | Generators, interconnection |
| **47** | Phase sequence relay | Monitors ABC/ACB rotation and unbalance; blocks/trips on reverse phase sequence or severe asymmetry. | Motors, generators, interconnection |
| **50** | Instantaneous overcurrent relay | Trips with no intentional time delay once current exceeds pickup threshold for fast close-in fault clearing. | Transformers, transmission lines, feeders |
| **51** | Timed overcurrent relay | Inverse/definite-time overcurrent; operating time shortens as fault current rises, supporting coordination with upstream/downstream devices. | Transformers, transmission lines, feeders, IPP |
| **52** | Circuit breaker | Switching device (not a relay) that interrupts load/fault current on trip command from protection relays. | All protected zones |
| **59** | Overvoltage relay | Detects voltage above pickup threshold; trips to prevent insulation/overexcitation damage. | Generators, interconnection |
| **67** | Directional overcurrent relay | Adds polarizing (voltage/current reference) to overcurrent so it trips only for faults in a designated direction. | Transmission lines, looped/parallel paths |
| **79** | Reclosing relay ("recloser") | Automatically recloses a breaker after a trip to clear temporary faults; locks out if fault persists. | Transmission lines, distribution feeders |
| **81** | Frequency (over or under) relay | Tracks system frequency excursions (over/under/df/dt); trips or sheds load/generation to stabilize grid. | Generators, interconnection |
| **87** | Differential relay | Compares phasor/magnitude currents entering and leaving a protected zone; trips fast for internal faults while restraining on through-faults. | Transformers, generators |

### Exam-Style Deep Dives (`[DEV-51]`, `[DEV-87]`)

* **ANSI 51 — Timed Overcurrent Relay (`[DEV-51]`):**
  * **Function:** Provides time-delayed overcurrent protection—trip time is an inverse (or definite-time) function of current magnitude rather than an immediate flat trip.
  * **How it works:** Monitors phase/ground current; above pickup, timing integrates faster for higher currents so downstream devices can clear first (coordination selectivity). Commonly paired with **50** (`50/51`) on transformers, transmission lines, distribution feeders, and IEEE 1547 interconnections.
* **ANSI 87 — Transformer Differential Relay (`[DEV-87]`):**
  * **Function:** Unit (zone) protection for the transformer windings/bushing zone; operates only for faults *inside* the CT boundary.
  * **How it works:** Compares currents at all terminals of the transformer (HV and LV CT secondaries). Under normal load or an external (through) fault, the differential (spill) current is ideally zero (subject to CT ratio/tap compensation and phase-shift matching). An internal winding or phase fault creates a net differential current that trips the breaker(s) rapidly.

### Gotchas & Sign Conventions
* **CT polarity & dot convention:** Differential (`87`) math assumes consistent polarity references on all sides; reversed CT leads look like an internal fault.
* **Transformer vector groups & ratios:** Winding turns ratios and $\Delta\text{–Y}$ phase shifts must be compensated (in CTs or numerical relay) so load/through-fault currents cancel.
* **Inrush vs. internal fault (`87`):** Magnetizing inrush is unilateral/harmonic-rich and can mimic differential current if unrestrained; **no inrush/harmonic-restraint equations or slope curves are given in `Week 10W.pdf`** (flag as source gap for exam prep).
* **Coordination (`50/51`):** `50` alone cannot distinguish close-in heavy faults from upstream needs without selective zones; `51` provides grading margin.
* **Terminology:** `52` is the breaker, `79` is the recloser logic, and `11` is multifunction.

### Micro-Examples (3–5 lines)
* **51 lookup:** A feeder sees $3\times$ pickup on a **51** relay; it waits a coordinated time delay to let a lateral fuse/breaker clear before tripping.
* **87 check:** Balanced $1.0\text{ pu}$ through-current enters HV and leaves LV with matched CT scaling $\rightarrow I_{\text{diff}} \approx 0 \rightarrow$ no trip; internal turn-to-turn fault $\rightarrow I_{\text{diff}} > \text{pickup} \rightarrow$ trip.
