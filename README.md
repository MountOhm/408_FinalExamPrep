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

### Example 1 — Answering an ANSI 51 Question
* **Prompt:** *In power system protection, what specific function does a device designated as ANSI 51 perform?*
* **Solution:**
  1. Identify **51** as a **timed overcurrent relay** (inverse/time-delayed overcurrent).
  2. State its role: trips after a current-dependent (or preset) time delay when current exceeds pickup, enabling time-graded coordination with adjacent devices.
  3. Note typical pairing: **50/51** on transformers, transmission lines, distribution feeders, and IEEE 1547 interconnections.
* **Sanity check:** If the question asks for *zero-delay* high-current tripping, cite **50** (instantaneous), not **51**.

### Example 2 — Answering a Transformer ANSI 87 Question
* **Prompt:** *A protective relay has a label that says it is an 87 relay for a transformer. Explain what the relay does and how it detects faults.*
* **Solution:**
  1. **What it does:** Acts as zone-differential protection for the transformer, isolating internal faults quickly while staying secure for external faults.
  2. **How it detects faults:** Sums/compares currents entering and leaving the protected boundary via CTs on each winding.
  3. **Decision rule:** Healthy/external fault $\Rightarrow$ net differential current $\approx 0$ (no trip); internal fault $\Rightarrow$ significant net differential current $\Rightarrow$ trip command to **52** breakers.
  4. **Practical setup note:** Must account for CT ratios, winding connections/phase shifts, and CT polarity (plus restraint/blocking features if covered in your lab/textbook).

### Source Conflicts & Gaps Flagged
* **Missing in `Week 10W.pdf`:** Device **21** is referenced under transmission lines without a row in the device-number list; **87** transformer details in the lecture slides are high-level (no slope/percentage-differential formulas or harmonic-restraint math).

## Section 2: `[VOLT-LL-LG]` Line-to-Line vs. Line-to-Ground Voltage Conventions

**Anchor:** `[VOLT-LL-LG]` | **Scope:** Fast lookup for nominal system voltage ratings (e.g., `500 kV`), converting between line-to-line ($V_{LL}$) and line-to-ground/neutral ($V_{LN}$), and checking per-unit base conventions.  
**Source grounding:** General power systems / IEEE nominal-voltage convention (no explicit $V_{LL}$ vs. $V_{LN}$ conversion table retrieved in `408 Energy Systems Final Exam` or `ENGR 408` sources yet; flag to verify against your course's per-unit lecture notes).

### Rule of Thumb (`Ctrl+F` by `500 kV`, `V_LL`, `V_LN`)
* **Default meaning:** Unless explicitly stated as line-to-neutral/ground, a **500 kV** rating means **500 kV line-to-line (RMS)** ($V_{LL} = 500\text{ kV}$).
* **Balanced 3-phase conversion:**
  $$V_{LN} = \frac{V_{LL}}{\sqrt{3}}, \qquad V_{LL} = \sqrt{3}\,V_{LN}$$
* **For 500 kV:** $V_{LN} = \frac{500\text{ kV}}{\sqrt{3}} \approx 288.68\text{ kV}_{\text{rms}}$ to ground (in a solidly grounded Y system).

### Gotchas & Sign Conventions
* **Wye vs. Delta ratings:** Equipment nameplates and system ratings usually quote $V_{LL}$, even if windings are connected in Y or $\Delta$.
* **Ungrounded / impedance-grounded / faulted states:** $V_{LN} = V_{LL}/\sqrt{3}$ assumes balanced nominal operation; during a single line-to-ground fault on an ungrounded or resonant-grounded system, healthy phases can rise toward $V_{LL}$ (or higher).
* **Per-unit (pu) traps:** Match $V_{\text{base},LL}$ with 3-phase $S_{\text{base},3\phi}$, or $V_{\text{base},LN}$ with per-phase $S_{\text{base},1\phi}$—never mix them.
* **Three-phase power:** $S_{3\phi} = \sqrt{3}\,V_{LL} I_L = 3\,V_{LN} I_{\phi}$ (for Y, $I_L = I_{\phi}$).

### Micro-Example
* Given a **500 kV** line carrying $I_L = 1.0\text{ kA}$ balanced: $V_{LN} \approx 288.7\text{ kV}$ and $S_{3\phi} = \sqrt{3}(500\text{ kV})(1.0\text{ kA}) \approx 866\text{ MVA}$.

* ## Section 3: `[VAR-SHUNT-CAP]` Shunt Capacitors & Reactive Power (VAR) Conventions

**Anchor:** `[VAR-SHUNT-CAP]` | **Scope:** Quick lookup for how ideal shunt capacitors (and inductors) behave with reactive power ($Q$), sign conventions, and common exam configurations (Y vs. $\Delta$, shunt vs. series).  
**Source grounding:** General power systems / IEEE convention (verify sign convention against your lecture slides—some textbooks use $Q_{\text{cap}} < 0$ from a *load* perspective, while others say it *supplies* $+Q$ from a *generator* perspective).

### Core Answer (`Ctrl+F` by `shunt capacitor`, `vars`, `leading`)
* **Categorization:** An ideal shunt capacitor is a **source (supplier/generator) of reactive power (vars)** to the AC system (equivalently, it **absorbs negative vars**, $Q < 0$, in load convention).
* **Current–Voltage:** Current **leads** voltage by $90^\circ$ ($\theta = -90^\circ$ for impedance $Z = -jX_C$).
* **Effect on system:** Raises/supports local bus voltage and improves **lagging power factor** toward unity.

### Quick Comparison Table (Shunt vs. Series & Cap vs. Inductor)

| Element / Config | VAR Role | $I$ vs. $V$ | Typical Exam Use / Effect |
| :--- | :--- | :--- | :--- |
| **Shunt Capacitor** | **Supplies** vars (absorbs $-Q$) | $I$ **leads** $V$ by $90^\circ$ | Voltage support, PF correction at load/substation bus |
| **Shunt Inductor (Reactor)** | **Absorbs** vars ($+Q > 0$) | $I$ **lags** $V$ by $90^\circ$ | Controls overvoltage on lightly loaded/long transmission lines (Ferranti effect) |
| **Series Capacitor** | **Supplies** vars (proportional to $I^2 X_C$) | $I$ **leads** $V_C$ by $90^\circ$ | Cancels line inductive reactance $X_L$ to increase power transfer limit |

### Key Equations & Y vs. $\Delta$ Configurations
* **Per-phase reactive power:**
  $$Q_{1\phi} = \frac{V_{\text{cap}}^2}{X_C} = \omega C V_{\text{cap}}^2, \qquad Q_{3\phi} = 3\,Q_{1\phi}$$
* **Wye (Y) vs. Delta ($\Delta$) bank** (for the **same** per-capacitor $C$ and line-to-line voltage $V_{LL}$):
  * **$\Delta$-connected:** $V_{\text{cap}} = V_{LL} \implies Q_{3\phi,\Delta} = 3\,\omega C V_{LL}^2$
  * **Y-connected:** $V_{\text{cap}} = \dfrac{V_{LL}}{\sqrt{3}} \implies Q_{3\phi,Y} = 3\,\omega C \left(\dfrac{V_{LL}}{\sqrt{3}}\right)^2 = \omega C V_{LL}^2$
  * **Ratio rule:** $Q_{3\phi,\Delta} = 3\,Q_{3\phi,Y}$ (same $C$ in $\Delta$ delivers **3× the vars** as Y; conversely, to get the same $Q_{3\phi}$, you need $C_Y = 3\,C_\Delta$).

### Gotchas & Sign Conventions
* **Active power:** Ideal capacitor has $P = 0\text{ W}$ (purely reactive).
* **Voltage dependence:** Shunt cap VAR output drops as $V^2$ during sags ($Q \propto V^2$)—less support right when you need it most.
* **Resonance / harmonics:** Shunt caps can form parallel/series resonance with system inductance, amplifying harmonics.
* **Exam phrasing trap:** Always state both clearly if unsure of the grader's sign convention: *"acts as a source/supplier of reactive power (supplies vars to the grid; absorbs negative vars)."*

### Micro-Example
* **Prompt:** *In a 3-phase AC system, how is an ideal shunt capacitor categorized with respect to reactive power (vars)?*
* **Answer:** It is a **reactive power source (supplier/generator)**—it supplies lagging vars to (or equivalently absorbs negative vars from) the system, draws current leading voltage by $90^\circ$, and boosts bus voltage / power factor.

## Section 3: `[VAR-SHUNT-CAP]` AC Load Types, Leading/Lagging & Shunt Capacitors

**Anchor:** `[VAR-SHUNT-CAP]` | **Scope:** Fast lookup for inductive, capacitive, and resistive load behavior, leading/lagging PF rules, reactive power (VAR) sign conventions, and shunt capacitor bank configurations (Y vs. $\Delta$, shunt vs. series).  
**Source grounding:** General power systems / IEEE convention (verify sign convention against your course slides—some texts use $Q_{\text{cap}} < 0$ from a *load* perspective, others say it *supplies* $+Q$ from a *generator* perspective).

### Core Answer — Inductive Loads (`Ctrl+F` by `inductive load`, `lagging`)
* **Behavior:** An inductive load **absorbs positive reactive power ($Q > 0$, vars)** and **consumes real power ($P > 0$, watts)** if it has resistance.
* **Phase angle:** Current **lags** voltage by $\theta \in (0^\circ, 90^\circ]$ ($\text{PF} = \cos\theta$, **lagging**).
* **System effect:** Draws lagging vars from the grid, tending to **lower** local bus voltage across line impedance.

### Load Types & Phase Behavior Table

| Load Type | Impedance $Z$ | $P$ (Active) | $Q$ (Load Conv.) | $I$ vs. $V$ | PF Label | Typical Examples |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Purely Resistive** | $R$ ($\theta = 0^\circ$) | $P > 0$ | $Q = 0$ | **In phase** ($0^\circ$) | Unity ($\text{PF} = 1$) | Heaters, incandescent lamps, resistive ovens |
| **Inductive (RL)** | $R + jX_L$ ($0^\circ < \theta < 90^\circ$) | $P > 0$ | $Q > 0$ (absorbs) | $I$ **lags** $V$ | **Lagging** | Induction motors, transformers, solenoids |
| **Purely Inductive** | $jX_L$ ($\theta = +90^\circ$) | $P = 0$ | $Q > 0$ (absorbs) | $I$ **lags** $V$ by $90^\circ$ | $0$ lagging | Shunt reactors, magnetizing branch (idealized) |
| **Capacitive (RC)** | $R - jX_C$ ($-90^\circ < \theta < 0^\circ$) | $P > 0$ | $Q < 0$ (supplies) | $I$ **leads** $V$ | **Leading** | RC filters, some power electronics (rare as net load) |
| **Purely Capacitive (Shunt Cap)** | $-jX_C$ ($\theta = -90^\circ$) | $P = 0$ | $Q < 0$ (supplies) | $I$ **leads** $V$ by $90^\circ$ | $0$ leading | Shunt capacitor banks, PF correction caps |

### Leading vs. Lagging Decoder (`Ctrl+F` by `ELI the ICE`)
* **Mnemonic:** **ELI** ($E$/$V$ leads $I$ in $L$ $\Rightarrow$ inductive = **lagging** current) and **ICE** ($I$ leads $E$/$V$ in $C$ $\Rightarrow$ capacitive = **leading** current).
* **Power triangle:** $S = P + jQ = VI^*$, $|S| = \sqrt{P^2 + Q^2}$, $\text{PF} = \frac{P}{|S|} = \cos(\theta_V - \theta_I)$.
  * **Lagging PF:** $\theta_I < \theta_V$ (current lags voltage) $\iff Q_{\text{load}} > 0$.
  * **Leading PF:** $\theta_I > \theta_V$ (current leads voltage) $\iff Q_{\text{load}} < 0$.

### Shunt Capacitor Configurations & Equations
* **Categorization:** An ideal shunt capacitor is a **reactive power source (supplier/generator)** to the AC system (equivalently, **absorbs negative vars**, $Q < 0$, in load convention).
* **Per-phase & 3-phase reactive power:**
  $$Q_{1\phi} = \frac{V_{\text{cap}}^2}{X_C} = \omega C V_{\text{cap}}^2, \qquad Q_{3\phi} = 3\,Q_{1\phi}$$
* **Wye (Y) vs. Delta ($\Delta$) bank** (same per-unit $C$ and line-to-line voltage $V_{LL}$):
  * **$\Delta$-connected:** $V_{\text{cap}} = V_{LL} \implies Q_{3\phi,\Delta} = 3\,\omega C V_{LL}^2$
  * **Y-connected:** $V_{\text{cap}} = \dfrac{V_{LL}}{\sqrt{3}} \implies Q_{3\phi,Y} = \omega C V_{LL}^2$
  * **Ratio rule:** $Q_{3\phi,\Delta} = 3\,Q_{3\phi,Y}$ (same $C$ in $\Delta$ delivers **3× the vars** as Y; for equal $Q_{3\phi}$, need $C_Y = 3\,C_\Delta$).
* **Shunt vs. Series comparison:**
  * **Shunt capacitor:** Parallel to bus; supplies vars ($Q \propto V^2$) for PF correction and voltage support.
  * **Shunt reactor:** Parallel to bus; absorbs vars ($+Q$) to limit overvoltage on light/long lines.
  * **Series capacitor:** In line; cancels part of $X_L$ ($Q \propto I^2 X_C$) to raise transfer capacity.

### Gotchas & Sign Conventions
* **Double-negative trap:** "Absorbs negative vars" = "supplies positive vars" = "capacitor behavior."
* **Sag penalty:** Shunt cap VAR output drops as $V^2$ during sags.
* **Resonance/harmonics:** Shunt caps can resonate with system inductance and amplify harmonics.
* **Note on sources:** No extra lecture/lab text was attached inside the `[Notebook sources]` block for this turn, so these additions are general power-systems conventions.

### Micro-Examples
* **Inductive load MC:** Current lags voltage, $P > 0$ (if RL), and $Q > 0$ (load convention); adding a shunt capacitor cancels part of $Q$ and raises PF toward $1$.
* **Shunt cap bank:** At $V_{LL} = 500\text{ kV}$ with $I_L = 1.0\text{ kA}$ balanced, $S_{3\phi} = \sqrt{3}(500)(1.0) \approx 866\text{ MVA}$.

### Real Power ($P$) vs. Reactive Power ($Q$) & Apparent Power ($S$) (`Ctrl+F` by `J/s`, `net energy`)
* **Instantaneous power:** $p(t) = v(t)i(t) = P[1 - \cos(2\omega t)] - Q\sin(2\omega t)$ (where $P = VI\cos\theta$, $Q = VI\sin\theta$).
* **Why $P$ (W, J/s) does net work:** Its average over one full AC cycle is non-zero ($\langle P \rangle = P$)—representing unidirectional energy converted into heat, mechanical work, or radiation.
* **Why $Q$ (var, J/s-equivalent) does zero net work:** Its average over one full AC cycle is zero ($\langle Q\sin(2\omega t) \rangle = 0$); energy simply oscillates back and forth between the source and electric/magnetic fields (charging $C$ / magnetizing $L$, then returning it).
* **Why $Q$ still matters:** Even with zero net energy transfer, reactive current increases $|I|$, causing real $I^2 R$ line losses, voltage drops, and consuming thermal/current capacity ($|S| = \sqrt{P^2 + Q^2}$).
* **Plain-English intuition:** Think of real power ($P$) as drinking the coffee (actually used up), while reactive power ($Q$) is the sloshing foam in the mug that bounces back each cycle without leaving the cup. For example, a motor takes $P$ to spin the shaft and borrows $Q$ to build its magnetic field, then hands that magnetic energy back—still making the wire carry more total current.


## Section 4: `[PU-SOLVE-EX]` Per-Unit Circuit & Load Voltage Calculation
<img width="610" height="253" alt="image" src="https://github.com/user-attachments/assets/b8340dc9-c1c8-4bee-9b39-dfd169039833" />

**Anchor:** `[PU-SOLVE-EX]` | **Scope:** Step-by-step per-unit conversion with an ideal transformer, parallel resistive feeders, and solving load voltages ($S_B = 100\text{ MVA}$).

### Step 1: Set Voltage Zones & Base Impedances
Because the transformer is ideal ($X_L = 0\%$, ratio $230\text{–}12\text{ kV}$), it disappears in per-unit and splits the circuit into two voltage zones sharing $S_B = 100\text{ MVA}$:
$$Z_B = \frac{V_B^2}{S_B}$$

* **Zone 1 (HV Source Side, $V_{B1} = 230\text{ kV}$):**
  $$Z_{B1} = \frac{230^2}{100} = 529.00\ \Omega, \qquad I_{B1} = \frac{100\times 10^6}{\sqrt{3}(230\times 10^3)} = 251.02\text{ A}$$
* **Zone 2 (LV Feeder Side, $V_{B2} = 12\text{ kV}$):**
  $$Z_{B2} = \frac{12^2}{100} = 1.44\ \Omega, \qquad I_{B2} = \frac{100\times 10^6}{\sqrt{3}(12\times 10^3)} = 4811.25\text{ A}$$

### Step 2: Convert All Components to Per-Unit ($Z_{\text{pu}} = Z_{\Omega} / Z_B$)
* **Source:** $V_S = \dfrac{230\angle 0^\circ\text{ kV}}{230\text{ kV}} = \mathbf{1.0\angle 0^\circ\text{ pu}}$
* **HV Line:** $Z_{\text{HV,pu}} = \dfrac{5 + j18}{529} = \mathbf{0.00945 + j0.03403\text{ pu}}$
* **Ideal Transformer ($4\text{ MVA}$):** Leakage reactance $= 0\% \implies$ direct wire (ignore the $4\text{ MVA}$ rating when converting $0\ \Omega$).
* **Each LV Feeder ($\times 2$):** $Z_{f,\text{pu}} = \dfrac{5 + j7}{1.44} = \mathbf{3.4722 + j4.8611\text{ pu}}$
* **Purely Resistive Loads (Constant-Impedance Model at $1.0\text{ pu}$ nominal):**
  $$R_{\text{pu}} = \frac{\vert{}V_{\text{nom,pu}}\vert{}^2}{P_{\text{pu}}} = \frac{S_B}{P_{\text{load}}}$$
  * **Load 1 ($1.0\text{ MW}$):** $P_{1,\text{pu}} = 0.010\text{ pu} \implies R_{1,\text{pu}} = \dfrac{100}{1.0} = \mathbf{100.00\text{ pu}}$ ($144.00\ \Omega$)
  * **Load 2 ($1.4\text{ MW}$):** $P_{2,\text{pu}} = 0.014\text{ pu} \implies R_{2,\text{pu}} = \dfrac{100}{1.4} = \mathbf{71.43\text{ pu}}$ ($102.86\ \Omega$)

### Part (a): Per-Unit Circuit Diagram
```text
(1.0 ∠ 0° pu) ---[ 0.00945 + j0.03403 pu ]---+---[ 3.4722 + j4.8611 pu ]---[ 100.00 pu (1 MW) ]---+
                                             |                                                      |
                                             +---[ 3.4722 + j4.8611 pu ]---[ 71.43 pu (1.4 MW) ]----+--- (ref)
```

### Part (b): Calculate Load Voltages (Constant-Impedance Method)
1. **Branch impedances:**
   * $Z_{b1} = Z_{f,\text{pu}} + R_{1,\text{pu}} = 103.4722 + j4.8611\text{ pu}$
   * $Z_{b2} = Z_{f,\text{pu}} + R_{2,\text{pu}} = 74.9008 + j4.8611\text{ pu}$
2. **Parallel combination & total impedance:**
   $$Z_{\text{par}} = \frac{Z_{b1} Z_{b2}}{Z_{b1} + Z_{b2}}, \qquad Z_{\text{tot}} = Z_{\text{HV,pu}} + Z_{\text{par}} = 43.4620 + j2.5268\text{ pu}$$
3. **Total current & LV bus voltage:**
   $$I_{\text{tot}} = \frac{1.0\angle 0^\circ}{Z_{\text{tot}}} = 0.0230\angle -3.33^\circ\text{ pu}$$
   $$V_{\text{bus}} = V_S - I_{\text{tot}} Z_{\text{HV,pu}} = \mathbf{0.9997\angle -0.04^\circ\text{ pu}} \;\;(11.997\text{ kV}_{LL})$$
4. **Voltage divider for each load:**
   * **Load 1 ($1.0\text{ MW}$):**
     $$V_{L1} = V_{\text{bus}} \frac{R_{1,\text{pu}}}{Z_{b1}} = \mathbf{0.9651\angle -2.73^\circ\text{ pu}} \implies \mathbf{11.58\text{ kV}_{LL}}$$
   * **Load 2 ($1.4\text{ MW}$):**
     $$V_{L2} = V_{\text{bus}} \frac{R_{2,\text{pu}}}{Z_{b2}} = \mathbf{0.9514\angle -3.76^\circ\text{ pu}} \implies \mathbf{11.42\text{ kV}_{LL}}$$

### Gotchas
* **Ideal transformer rating:** The `4 MVA` nameplate does *not* change your $S_B = 100\text{ MVA}$ base—it's only there to distract you or check overloading (total load here is $\approx 2.2\text{–}2.4\text{ MW} < 4\text{ MVA}$).
* **Actual vs. rated load power:** Under constant impedance, the slight voltage drop reduces actual delivered power to $P_1 \approx 0.93\text{ MW}$ and $P_2 \approx 1.27\text{ MW}$ (because $P \propto V^2$).


**Anchor:** `[PU-CORE]` | **Scope:** What per-unit (pu) is, how base conversion works, transformer/3-phase rules, and quick lookup math.

* **Core idea:** Per-unit normalizes physical quantities ($V$, $I$, $Z$, $S$, $P$, $Q$) by dividing by chosen base values so voltages, currents, and powers are dimensionless ratios relative to operating/rating baselines:
  $$\text{Quantity}_{\text{pu}} = \frac{\text{Quantity}_{\text{actual}}}{\text{Base Value}}$$
* **Why engineers use it:**
  * Eliminates $\sqrt{3}$ / $3$ mismatches in balanced 3-phase calculations when bases are chosen consistently.
  * Makes ideal/nominal transformers effectively "disappear" in single-line diagrams once voltage zones are matched to turns ratios.
  * Makes equipment ratings easier to sanity-check (e.g., $V \approx 1.0\text{ pu}$, transformer $X \approx 0.05\text{–}0.15\text{ pu}$).
* **Base selection (independent vs. derived):**
  * Choose **two** independent bases for the system: system-wide $S_{\text{base},3\phi}$ (e.g., $100\text{ MVA}$) and a reference $V_{\text{base},LL}$ (e.g., $230\text{ kV}$).
  * Propagate $V_{\text{base}}$ across transformers using nameplate voltage ratios ($V_{\text{base},2} = V_{\text{base},1} \cdot \frac{V_{\text{rated},2}}{V_{\text{rated},1}}$).
  * Derive $Z_{\text{base}}$ and $I_{\text{base}}$:
    $$Z_{\text{base}} = \frac{V_{\text{base},LL}^2}{S_{\text{base},3\phi}}, \qquad I_{\text{base}} = \frac{S_{\text{base},3\phi}}{\sqrt{3}\,V_{\text{base},LL}}$$
* **Change-of-base formula (transformers / given $Z_{\text{pu}}$):**
  $$Z_{\text{pu,new}} = Z_{\text{pu,old}} \left(\frac{V_{\text{base,old}}}{V_{\text{base,new}}}\right)^2 \left(\frac{S_{\text{base,new}}}{S_{\text{base,old}}}\right)$$
* **Gotchas:**
  * Never mix per-phase $S_{\text{base},1\phi}$ with $V_{\text{base},LL}$ in $Z_{\text{base}} = V_{\text{base},LL}^2 / S_{\text{base},3\phi}$.
  * Keep angles unchanged during base scaling (magnitude-only ratio).
  * Shunt/load impedances follow the same $Z_{\text{pu}} = Z_{\Omega}/Z_{\text{base}}$ rule; for a purely resistive load at nominal voltage, $R_{\text{pu}} \approx S_{\text{base},3\phi}/P_{\text{load}}$.
* **Micro-example:** With $S_{\text{base}} = 100\text{ MVA}$ and $V_{\text{base}} = 230\text{ kV}$, $Z_{\text{base}} = 230^2/100 = 529\ \Omega$; a $52.9\ \Omega$ line is $0.10\text{ pu}$.

**Anchor:** `[SEQ-CLOCK]` | **Scope:** Phasor rotation (CCW), phase sequences (`abc` vs. `acb`), reference angles, and transformer clock/vector notation.

* **Phasor rotation convention:** Standard AC phasors rotate **counterclockwise (CCW)** at angular frequency $\omega$. If $V_a$ is the reference ($0^\circ$), leading phasors have **positive** angles and lagging phasors have **negative** angles.
* **Phase sequences (`abc` vs. `acb`):**
  * **Positive (`abc`, normal):** $V_a = V\angle 0^\circ$, $V_b = V\angle -120^\circ$ ($+240^\circ$), $V_c = V\angle +120^\circ$ ($-240^\circ$). Under CCW rotation, the peaks pass a fixed sensor in the order **A $\rightarrow$ B $\rightarrow$ C**.
  * **Negative (`acb`, reverse):** $V_a = V\angle 0^\circ$, $V_b = V\angle +120^\circ$, $V_c = V\angle -120^\circ$. Under CCW rotation, peaks pass in the order **A $\rightarrow$ C $\rightarrow$ B** (matches ANSI **47** phase-sequence checks).
* **Symmetrical components operator:** $a = 1\angle 120^\circ = -\frac{1}{2} + j\frac{\sqrt{3}}{2}$, $a^2 = 1\angle 240^\circ = 1\angle -120^\circ$, and $1 + a + a^2 = 0$.
* **Clock / vector-group notation (transformers):** Expresses the phase shift from HV to LV using a 12-hour clock where **1 hour = $30^\circ$** (e.g., `Dyn11` $\rightarrow$ $11 \times 30^\circ = 330^\circ \equiv -30^\circ$ lag; `Yd1` $\rightarrow$ $30^\circ$ lead; `Dyn5` $\rightarrow$ $150^\circ$). Confirm whether the standard/diagram defines shift as $V_{\text{LV}}$ relative to $V_{\text{HV}}$ or vice versa.
* **Gotchas:**
  * Changing the reference phasor (e.g., setting $V_{ab} = V\angle 0^\circ$ instead of $V_a = V\angle 0^\circ$) shifts *all* angles by the same offset—relative phase differences stay invariant.
  * In `abc` with $V_a = 1\angle 0^\circ$, $V_{ab} = \sqrt{3}\,V\angle +30^\circ$ (leads $V_a$ by $30^\circ$).
  * Do not confuse **sequence** (`abc` vs. `acb`, physical rotation order) with **symmetrical component sequence** ($0, 1, 2$ = zero, positive, negative).
* **Micro-example:** In `abc` sequence with $V_a = 1\angle 0^\circ$ and a `Dyn11` transformer ($-30^\circ$ shift), the corresponding shifted phasor moves by $-30^\circ$ (1 clock step backward from 12 to 11).

**Anchor:** `[SUB-EQUIP]` | **Scope:** Quick lookup for substation layouts, common high-voltage/distribution equipment, and what each device does.  
**Source grounding:** `ENGR 408 Lectures - Week 9F.pdf` & `ENGR 408 Lectures - Week 11W.pdf` (plus general power-systems context for standard busbar/grounding/control-house roles).

### Common Substation Equipment (`Ctrl+F` by device name)

| Equipment | What It Does / Core Function | Key Notes & Gotchas |
| :--- | :--- | :--- |
| **Power Transformer** | Steps voltage up (generation/transmission) or down (supply to distribution/customers). | Substation units are large oil-filled banks; distribution equivalents are pole-mounted ("cans") or ground-mounted ("padmounts"). |
| **Circuit Breaker (ANSI 52)** | Interrupts normal load **and fault current** on trip command from protective relays. | Almost always located inside substations; paired with **disconnect switches** on both sides for visible isolation during maintenance. |
| **Disconnect / Isolator Switch** | Used for **load transfer and visible physical isolation**—**NOT** for fault interruption. | May be 1$\phi$ or 3$\phi$ ("gang-operated"), typically manual. Never open a plain disconnect under load/fault unless rated as a load-break switch. |
| **Recloser (ANSI 79)** | Automatic fault interruption and reclosing to clear temporary faults; locks out if permanent. | Typically located out on distribution feeders (outside substations); may be 1$\phi$ or 3$\phi$. |
| **Voltage Transformer (VT / CVT)** | Steps high voltage down ("across" measurement) for metering and relays. | Inductive **VTs** used at lower voltages ($< 72\text{ kV}$); capacitive **CVTs** used at higher voltages (capacitor in series with primary reduces turns ratio). |
| **Current Transformer (CT)** | Steps high line current down (series measurement) for protection relays and meters. | **Never open-circuit** an energized CT secondary (causes dangerous high voltage). |
| **Surge / Lightning Arrestor** | Shunts high-voltage impulses (lightning strikes, switching surges) safely to ground. | Applied universally to high-value assets like power transformers and HV cable terminations. |
| **Voltage Regulator** | Adjustable-ratio autotransformer (1$\phi$ or 3$\phi$) that holds bus/feeder voltage near constant. | Compensates for voltage drops/rises as load changes. |
| **Capacitor Bank (Shunt)** | Injects reactive current ($Q$) to support bus voltage and improve lagging PF. | May be fixed or switched; output drops as $V^2$ during sags. |
| **Current-Limiting Reactor** | Series inductor installed to increase impedance and reduce available fault current. | Helps keep fault levels within existing breaker interrupting ratings. |
| **Fuses (Cutouts)** | Simple, low-cost overcurrent and fault protection. | Always **single-phase**—can cause single-phasing on 3$\phi$ loads if one blows. |
| **Busbars** | Rigid conductors (tubes/bars/strands) tying incoming and outgoing feeders, transformers, and breakers together inside the yard. | Common configurations: single bus, main-and-transfer, breaker-and-a-half, ring bus. |
| **Metering Units & Fault Detectors** | **Metering units:** HV revenue metering between utility and customer. **Fault detectors:** clip-on indication-only devices that flag overcurrent events. | Fault detectors do *not* interrupt current—they just speed up crew patrolling. |
| **Control House / Relay Panels** | Houses protective relays (e.g., 50/51, 87, 11), SCADA/RTUs, DC battery bank, and communications. | DC batteries power tripping coils and relays even when AC station service is lost during a fault. |
| **Grounding Grid** | Buried copper mesh beneath the substation yard to keep step and touch potentials safe during ground faults. | All metallic frames, arrestors, transformer tanks, and neutrals tie into it. |

### Gotcha Summary
* **Breaker vs. Switch vs. Fuse:** **Circuit breaker** interrupts faults; **switch** isolates (no fault interruption); **fuse** is 1$\phi$ sacrificial fault protection.
* **VT vs. CVT:** Below **72 kV** $\rightarrow$ inductive **VT**; higher voltages $\rightarrow$ capacitive **CVT**.

**Anchor:** `[SLD-SYM]` | **Scope:** One-line / single-line diagram (SLD) reading checklist, switching/protection symbols, grounding/winding cues, and common exam traps (also called a PIC / person-in-control map on distribution systems).

* **Symbols to recognize fast (`Ctrl+F` by `SLD`, `breaker`, `disconnect`, `ground`):**
  * **Circuit breaker (52):** Square/box (often filled/colored when closed, hollow/open when open); trips fault current.
  * **Disconnect / isolator switch:** Angled blade/gap (no fault-interrupting rating); look for **pairings** bracketing a breaker for visible isolation.
  * **Recloser (79):** Breaker-like symbol with reclosing/trip-free or `79` tag; common on feeders outside the substation.
  * **Fuse / cutout:** Sawtooth/squiggle or angled drop-out line; always single-phase in distribution SLDs.
  * **Transformer:** Two (or three) coupled circles/loops or `Y`/`Δ` markings; check vector group, MVA, %X, and tap/regulator arrows.
  * **CT / VT (CVT):** Small core/ring on a line (CT) or two-winding/capacitor tap off a bus (VT/CVT); check polarity dots for `87` zones.
  * **Shunt capacitor / reactor:** Parallel capacitor plates (`-||-`) or coil (`~`) hanging off a bus; note fixed vs. switched.
  * **Surge arrester:** Valve/zig-zag branch to ground near transformers/cables.
  * **Ground / neutral:** Solid ground (3-bar/rake), resistance/reactance-grounded neutral (resistor/inductor before ground), or ungrounded/floating.
* **What to check FIRST on any SLD (60-second scan):**
  * **Normal open/closed states & tie points:** Identify normally open (NO) vs. normally closed (NC) switches, loop splits, and backup feeds before assuming fault paths.
  * **Voltage zones & transformer boundaries:** Mark every step-up/step-down ratio so you don't cross per-unit zones or mix $V_{LL}$ bases.
  * **Grounding path for zero-sequence ($I_0$):** Ground faults only return through grounded Y neutrals/paths; delta and ungrounded sides block $I_0$ flow.
  * **Protection zones (`87`, `21`, `50/51`):** Trace CT locations to see whether a fault is *inside* or *outside* a differential boundary.
  * **Source/generation equivalents:** Check swing/slack bus, fault MVA/Thevenin equivalents, and DG/IPP interconnection points.
* **Gotchas:**
  * **Vintage / PIC map drift:** Field diagrams can lag actual switching states—verify tags/clearances before assuming de-energization.
  * **Single-phase vs. three-phase notation:** A single line does *not* mean single-phase; look for slash marks, `1Ø`/`3Ø` labels, or per-phase gang-operated notes.
  * **Open-point backfeed:** Parallel feeders with an open tie can still backfeed if a crew closes the wrong switch.
* **Micro-example:** Reading a feeder SLD with a closed breaker (`52`), open tie switch, `Y-Δ` transformer, and blown `1Ø` cutout: load is fed radially from the main bus, zero-sequence fault current stops at the `Δ` side, and the blown cutout can leave remaining phases energized (single-phasing risk).

**Anchor:** `[UNIT-CONV]` | **Scope:** Fast unit-conversion reference for energy, power, length/area, and per-unit scaling in `Ctrl+F` lookups.

* **Energy (`1 kWh = 3.6 MJ = 0.0036 GJ`):**
  * `1 GJ = 277.78 kWh` (`1 MWh = 3.6 GJ`, `1 GWh = 3.6 TJ`)
  * `1 kWh = 3,412.14 BTU` (`1 MMBtu ≈ 1.055 GJ`, `1 therm ≈ 0.1055 GJ`)
* **Power (`1 MW = 1,000 kW = 10^6 W`):**
  * `1 hp (mechanical) ≈ 0.746 kW` (`1 kW ≈ 1.341 hp`)
  * `Energy (kWh) = Power (kW) × Time (h)` (watch `MW` vs. `MWh`, `kW` vs. `kWh`, and `kVA` vs. `kW` via `PF`)
* **Distance & Conductor Units (from `Line Characteristic Calculations` sheet):**
  * `1 mi = 1.60934 km` (`1 km = 0.62137 mi`, `1 ft = 0.3048 m`, `1 in = 2.54 cm = 0.0254 m`)
  * Convert `Ω/mi` to `Ω/km` by dividing by `1.60934` before multiplying by line length in `km`.
* **SI Prefixes (`Ctrl+F` by `M`, `G`, `T`, `k`):**
  * `k = 10^3`, `M = 10^6`, `G = 10^9`, `T = 10^{12}` (so `MVA / kV = kA` only when units are aligned: `I_kA = S_MVA / (√3 × V_kV)`).
* **Gotchas:**
  * Check **HHV vs. LHV** before converting fuel/thermal heat rates to electrical `kWh`.
  * Keep **per-unit bases** (`S_base` in MVA, `V_base` in kV) matched before applying `Z_base = V_base^2 / S_base`.
* **Micro-example:** A `10 GJ` heat load is `10 × 277.78 = 2,777.8 kWh` (`2.78 MWh`); if delivered over `2 h` at `PF = 1`, average power is `1.39 MW`.

**Anchor:** `[CAP-ENERGY]` | **Scope:** Capacity (power/flow rate) vs. energy (volume/fuel/storage over time), reservoir analogies, and sizing/duration math.

* **Core distinction:**
  * **Capacity (Power / Rate):** Maximum instantaneous (or peak-window) delivery rate—e.g., `MW`, `kW`, `GW`, `MVA` (analogous to **pipe diameter** or **maximum flow rate** in $\text{m}^3/\text{s}$).
  * **Energy (Volume / Commodity):** Total quantity accumulated, stored, or delivered over time—e.g., `MWh`, `kWh`, `GWh`, `GJ` (analogous to **reservoir volume**, **tank size**, or **fuel stockpile**).
* **Key relationship:**
  $$E = \int P(t)\,dt \approx P_{\text{avg}}\cdot t, \qquad \text{Duration (h)} = \frac{E_{\text{usable}}\ (\text{MWh})}{P_{\text{rated}}\ (\text{MW})}$$
* **Hydro / BESS / Thermal parallels:**
  * **Pumped hydro / reservoir:** Head & turbine rating set power capacity (`MW`); live storage volume (`m³` or `acre-ft`) sets energy (`MWh`).
  * **Battery (BESS):** Inverter/cell power rating sets `MW` (or `C`-rate); usable state-of-charge window sets `MWh`.
  * **Fuel-based plants:** Generator rating sets `MW`; fuel tank/coal pile/gas storage sets `MWh` (or `GJ` of chemical energy before heat-rate losses).
* **Gotchas:**
  * **Nameplate vs. usable:** State-of-charge limits, reserve margins, depth-of-discharge, and head/efficiency drops mean *installed* capacity/volume $\neq$ *dispatchable/usable* capacity/energy.
  * **Duration coupling:** Adding more `MWh` does not raise peak `MW` if the inverter/turbine/line is the bottleneck (and vice versa).
  * **Unit trap:** Do not compare `MW` directly to `MWh`—always check the time window (`h`) and conversion factor (`1 MWh = 3.6 GJ`).
* **Micro-example:** A `50 MW / 200 MWh` battery can output `50 MW` for up to `4 h` (`200 / 50 = 4`), or `25 MW` for `8 h` (ignoring losses/reserves).

**Anchor:** `[FUEL-COST-EM]` | **Scope:** Comparing delivered heating cost (`$/GJ`, `$/kWh`) and GHG emissions (`kg CO2e/GJ`, `g CO2e/kWh`) across fuels with different efficiencies (`1 kWh = 0.0036 GJ`, `1 GJ = 277.78 kWh`).

### Part 1: Cost Comparison (Given Problem)
* **Given:** Electricity at `$0.15/kWh` (`η = 100%`) vs. Natural Gas at `$8/GJ` (`η = 90%`).
* **Formula (cost per unit of *delivered* heat):**
  $$\text{Cost}_{\text{delivered}} = \frac{\text{Fuel Price}}{\eta}$$
* **Convert both to `$/GJ` delivered:** * **Electricity:** $$\frac{\$0.15/\text{kWh}}{0.0036\text{ GJ/kWh}} \div 1.00 = \mathbf{\$41.67/\text{GJ}}$$ * **Natural Gas:** $$\frac{\$8.00/\text{GJ}}{0.90} = \mathbf{\$8.89/\text{GJ}}$$ * **Convert both to `$/kWh` delivered (alternate check):**
  * **Electricity:** $\$0.1500 / 1.00 = \mathbf{\$0.1500/\text{kWh}}$
  * **Natural Gas:** $\dfrac{\$8.00}{277.78\text{ kWh}} \div 0.90 = \mathbf{\$0.0320/\text{kWh}}$
* **Result:** **Natural gas is cheaper** by **$\$32.78/\text{GJ}$** (or **$\$0.1180/\text{kWh}$**)—electricity costs **$4.69\times$** as much per unit of delivered heat.

### Part 2: Emissions Comparison (Using Given Emission Factors)
<img width="553" height="78" alt="image" src="https://github.com/user-attachments/assets/2f09bf8c-03ce-4663-b570-4a72de6b36a1" />

* **Formula (emissions per unit of *delivered* heat):**
  $$\text{Emissions}_{\text{delivered}} = \frac{\text{Emission Factor (fuel input)}}{\eta}$$
* **Unit conversion (if given in different units):**
  * From `g CO2e/kWh` to `kg CO2e/GJ`:
    $$\text{kg CO}_2\text{e}/\text{GJ} = \frac{\text{g CO}_2\text{e}/\text{kWh}}{1000} \times 277.78 = \text{g CO}_2\text{e}/\text{kWh} \times 0.2778$$
* **Illustrative Example** *(plug in the exact emission factors given on your exam)*:
  * Assume **Natural Gas** $= 50\text{ kg CO}_2\text{e}/\text{GJ}$ (`η = 90%`) and **Electricity** $= 10\text{ g CO}_2\text{e}/\text{kWh}$ (`η = 100%`, hydro-heavy grid):
  * **Natural Gas (delivered):** $\dfrac{50}{0.90} = \mathbf{55.56\text{ kg CO}_2\text{e}/\text{GJ}}$ (`200.0 g CO2e/kWh`)
  * **Electricity (delivered):** $\dfrac{10 \times 0.2778}{1.00} = \mathbf{2.78\text{ kg CO}_2\text{e}/\text{GJ}}$ (`10.0 g CO2e/kWh`)
  * **Difference:** Natural gas emits **$52.78\text{ kg CO}_2\text{e}/\text{GJ}$** (**$190.0\text{ g CO}_2\text{e}/\text{kWh}$**) more than electricity.

### Gotchas
* **Always divide by efficiency ($\eta$)**—never multiply! Lower efficiency means you need *more* fuel input to get `1 GJ` of delivered heat, raising both cost and emissions.
* **Match units before subtracting:** Convert both fuels to `$/GJ` (or both to `$/kWh`), and both to `kg CO2e/GJ` (or both to `g CO2e/kWh`).
* **Heat pumps:** If the exam gives a heat pump instead of resistance heat, plug its **COP** (e.g., `COP = 3.0` $\rightarrow$ $\eta = 3.0$) into the denominator.

**Anchor:** `[GAS-VS-EV]` | **Scope:** Operating cost comparison (`$/100 km`) between a gasoline vehicle and an EV, plus energy-efficiency sanity check.

* **Gasoline Car (`$1.70/L`, `7 L/100 km`):**
  * Cost = `7 L/100 km × $1.70/L` = **$11.90/100 km**
* **Electric Vehicle (`175 Wh/km`, `$0.14/kWh`):**
  * Consumption = `(175 Wh/km × 100 km) / 1000` = **17.5 kWh/100 km**
  * Cost = `17.5 kWh/100 km × $0.14/kWh` = **$2.45/100 km** * **Comparison:** The **EV is cheaper by $9.45/100 km**—the gasoline car costs **4.86×** as much per `100 km`. * **Gotcha (extra given info):** The `33 MJ/L` and `25\%` efficiency are **not needed** to find `$/100 km` because fuel consumption (`7 L/100 km`) and EV consumption (`175 Wh/km`) are already given directly. (Sanity check: `7 L × 33 MJ/L × 0.25 = 57.75 MJ = 16.04 kWh/100 km` of useful mechanical energy, right in line with the EV's `17.5 kWh/100 km`.)

**Anchor:** `[WATT-VS-VAR]` | **Scope:** Why watts (W) and vars (var) share the same units (`J/s = V × A`), yet only watts perform net physical work over an AC cycle.

* **Core reason (phase angle, not units):** Both `P` (W) and `Q` (var) multiply voltage (`J/C`) by current (`C/s`) to get `J/s`, but the **direction of energy flow** depends on whether `v(t)` and `i(t)` are in phase or shifted in time:
  * **Real power (Watts, `P = V I cos θ`):** Driven by the **in-phase** component of current (`I cos θ`). Because `v(t)` and `i(t)` have the same sign most/all of the time, their product `p(t)` is predominantly positive—meaning energy flows one way (source → load) and is **permanently converted** into heat, light, or mechanical work.
  * **Reactive power (vars, `Q = V I sin θ`):** Driven by the **90°-out-of-phase (quadrature)** component of current (`I sin θ`). Because `v(t)` and `i(t)` swap signs relative to each other every quarter-cycle, energy flows **into** the load for one quarter-cycle (charging an electric field in `C` or a magnetic field in `L`) and **back to the source** on the next quarter-cycle. The average over a full cycle is **zero**.
* **Instantaneous power check:**
  $$p(t) = v(t)i(t) = P[1 - \cos(2\omega t)] - Q\sin(2\omega t)$$
  * Average of `P[1 - cos(2ωt)]` over one cycle = **`P` (non-zero net work)**.
  * Average of `-Q sin(2ωt)` over one cycle = **`0` (zero net work)**.
* **Units vs. naming convention:** Dimensionally, `W`, `var`, and `VA` are all `J/s` (`V × A`). Engineers give them different names specifically to distinguish **net-transfer rate (`W`)**, **oscillating-storage rate (`var`)**, and **total conductor-loading capacity (`VA`)**.
* **Why vars still matter:** Even with zero net energy transfer, the oscillating reactive current still increases total current `|I|`, causing real `I²R` line heating, voltage drops, and using up equipment thermal capacity (`|S| = √(P² + Q²)`).
* **Simple analogy:** **Watts** are drinking the coffee (energy actually consumed); **vars** are the liquid sloshing back and forth in the mug (energy borrowed and returned every cycle without leaving the cup).

**Anchor:** `[LINE-RLC-SHEET]` | **Scope:** Solving a 3-phase transmission line problem (`230 kV`, Falcon conductor, `100 mi`) using the **`Line RLC Calculations`** tab of `Line Characteristic Calculations (2).xlsx`, with exact cell inputs and outputs.
<img width="572" height="186" alt="image" src="https://github.com/user-attachments/assets/9becb0a2-a7d2-4931-a7b3-e1af45ef0e9c" />

### Step 1: Convert Inputs & Enter in Yellow Cells (`Line RLC Calculations` tab)
Use the sheet's own conversion constants (`1 mi = 1609.3 m`, `1 ft = 0.3048 m`, `1 in = 2.54 cm`):

| Cell | Field | Given Value | Value to Enter | Unit |
| :--- | :--- | :--- | :--- | :--- |
| **`B5`** | Line Length | `100 miles` | **`160.93`** | `km` |
| **`B6`** | Line Voltage (P-P) | `230 kV` | **`230`** | `kV` |
| **`B9`** | A-B Phase Spacing | `30 ft` | **`9.144`** | `m` |
| **`B10`** | B-C Phase Spacing | `30 ft` | **`9.144`** | `m` |
| **`B11`** | A-C Phase Spacing | `60 ft` | **`18.288`** | `m` |
| **`B15`** | Resistance | `0.059 Ω/mi` | **`0.059`** *(no conversion)* | `ohms/mi` |
| **`B16`** | Diameter | `1.545 in` | **`3.9243`** | `cm` |
| **`B19`** | GMR *(overwrite `=B18`!)* | `0.0520 ft` | **`0.01585`** *(0.0520 × 0.3048)* | `m` |

### Step 2: Read Calculated Outputs (Blue Cells)
* **Intermediate checks:**
  * `B12` (GMD) = **`11.5204 m`**
  * `B17` (Radius for capacitance) = **`0.01962 m`**
  * `B23` (Inductive Reactance / km) = **`0.4968 Ω/km`**
  * `B24` (Capacitance / km) = **`0.008721 µF/km`** *(labeled `mF/km` in the sheet, but formula uses `10^-6`)*
  * `B25` (Total Line Capacitance) = **`1.4035 µF`**
  * `B26` (Total Capacitive Reactance, `Xc`) = **`1889.97 Ω`**
* **Part (b) — Total Line Parameters (100 miles):**
  * **Inductive Reactance (`B32`):** **`79.95 Ω`** (`0.4968 Ω/km × 160.93 km`)
  * **Resistance (`B29`):** **`5.90 Ω`** (`0.059 Ω/mi × 100 mi`)
  * **Capacitive Admittance (`B27` / `B33`):** **`0.000529 S`** (**`529.11 µS`**)
  * **Series Impedance (`B34`):** **`5.90 + j79.95 Ω`**
* **Part (c) — Line Charging VARs (Energized from One End):**
  * **Read Cell `I34`** (`=B6^2 * B33`): **`27.99 Mvar`** (supplies reactive power to the system)
  * *(Bonus sanity check from sheet: `I32` characteristic impedance `Zc` = **`388.72 Ω`**, `I33` SIL = **`136.09 MW`**—both right inside the sheet's typical `230 kV` range of `365–395 Ω` and `134–145 MW`.)*

### Gotchas
* **Always check `B19` (GMR):** By default `B19 = B18` (an approximation from diameter using `0.7788 × r`). Because the problem gives the exact table GMR (`0.0520 ft`), convert it to meters (`0.01585 m`) and **overwrite `B19`**.
* **Resistance cell `B15` stays in `Ω/mi`:** Do *not* convert `0.059 Ω/mi` to `Ω/km` before typing it in—cell `B28` already divides by `1609.3 / 1000`.
* **Cell `B24` label typo:** The sheet prints `mF/kM` (millifarads) instead of `µF/km` (microfarads), though `B26` properly multiplies by `0.000001`.

**Anchor:** `[FUSE-TCC-T]` | **Scope:** Selecting T-curve expulsion fuses using log-log time-current curves (TCC), cycle-to-time conversions, load margin, miscoordination/oversizing risks, and exam gotchas.

<img width="791" height="1239" alt="image" src="https://github.com/user-attachments/assets/8de9181a-f1ef-4187-bf9f-06e12e3be504" />



### Key Thresholds & Readings (from the Problem)
* **Max load current:** `~35 A`
* **Max fault current:** `~900 A`
* **Max clearing time:** `12 cycles` → at **60 Hz**, $12 / 60 = \mathbf{0.20\text{ s}}$ *(at 50 Hz, $0.24\text{ s}$)*.

### Part (a) — Best Fuse Rating & Clearing Time at 900 A
* **Selected fuse:** **40T** (green curve).
  * **Why not 20T?** It is below the `35 A` continuous load current and would blow/overheat under normal operation.
  * **Why 40T?** It clears `900 A` right around the `12-cycle` (`0.20 s`) limit—pixel-reading the log-log curve gives **~0.20–0.21 s** (roughly **12 cycles** at 60 Hz).

### Part (b) — Additional Load Before Risk of Blowing
* **Simple rating-difference answer:** `40 A - 35 A` = **~5 A** of additional load before exceeding the nominal `40 A` fuse rating.
* **Why that's only a rough ceiling (real-world nuance):**
  * Fuses do **not** blow instantaneously at `40.1 A`—they follow an inverse time-current curve (at slightly above rating, clearing takes tens to hundreds of seconds; near the asymptotic left edge of the curve, it may not melt at all).
  * In practice, utilities apply **continuous-load / loading limits** (e.g., 80%–100% depending on standard, ambient temperature, enclosure/canopy conditions, and cold-load pickup) so thermal fatigue doesn't cause nuisance blowing.

### Part (c) — Next Largest Size (100T) Clearing Time at 900 A
* **Next size up:** **100T** (red curve).
* **Clearing time at 900 A:** **~1.3–1.5 s** (roughly **80–90 cycles** at 60 Hz)—more than **6–7× slower** than the `0.20 s` (`12-cycle`) requirement.

### Extra Things to Consider on Fuse-Curve Exam Questions
* **Log-log interpolation:** Both axes are logarithmic, so read visually along grid subdivisions rather than linear midpoints.
* **Total clearing vs. minimum melt:** T-curve total-clearing plots give the upper bound for fault interruption; coordination studies also check **minimum melt** curves (and upstream/downstream **fuse-to-fuse** or **recloser-fuse** margins).
* **Cold-load pickup & inrush:** Transformer energization inrush and HVAC/motor restarts after an outage can briefly exceed `35 A` without being a fault.
* **Single-phasing risk:** Distribution cutouts are single-phase—if one phase blows on a 3-phase load, the remaining two phases can stay energized and damage motors.
* **Oversizing consequences (Part c):** Replacing `40T` with `100T` loses fault-clearing speed, increasing arc-flash energy, conductor/transformer thermal stress, and risk of **upstream breaker/recloser tripping** (losing coordination).

**Anchor:** `[HP-VS-GAS-HYBRID]` | **Scope:** Heat pump vs. natural gas furnace switchover temperature (break-even COP), delivered heating cost, and CO2e emissions comparison.

<img width="671" height="494" alt="image" src="https://github.com/user-attachments/assets/b463202c-1f5c-42f4-b542-776ee338a733" />
<img width="1200" height="750" alt="image" src="https://github.com/user-attachments/assets/3b3d8116-e9f5-4911-bfe8-ca8ddd75fb2e" />


### Part (a) — Cost-Minimizing Switchover Temperature
* **Convert both fuel prices to `$/GJ` of delivered heat:**
  * **Electricity price (input):** `$0.14/kWh ÷ 0.0036 GJ/kWh` = **`$38.89/GJ`**
  * **Natural gas cost (delivered at 95% efficiency):** `$8.50/GJ ÷ 0.95` = **`$8.95/GJ`**
* **Find break-even `COP`** (where heat pump delivered cost = gas delivered cost):
  * `COP_break-even = $38.89 / $8.95` = **`4.35`**
* **Find switchover temperature** from the linear model (`COP = 3.5` at `18 °C`, `COP = 1.5` at `-20 °C`):
  * Slope: `(3.5 - 1.5) / (18 - (-20)) = 2.0 / 38` = **`0.05263 / °C`**
  * Equation: `COP(T) = 1.5 + 0.05263 × (T + 20)`
  * Solve for `T` at `COP = 4.35`:
    * `T = -20 + (4.35 - 1.5) / 0.05263` = **`34.1 °C`**
* **Conclusion for Part (a):**
  * Because the heat pump never reaches `COP = 4.35` anywhere in its operating range (`18 °C` down to `-20 °C`, max `COP = 3.5`), **natural gas is cheaper at all heating temperatures**.
  * To minimize operating cost, you would **leave the heat pump off and burn 100% natural gas** whenever heating is needed (technically, switch off below `34.1 °C`).

### Part (b) — Emissions Comparison (100% Renewable Electricity, Gas = `52 kg CO2e/GJ` input)
* **i. 100% Natural Gas Use (per GJ of delivered heat):**
  * `Emissions_gas = 52 kg CO2e/GJ ÷ 0.95` = **`54.74 kg CO2e/GJ`** *(delivered heat)*
  * *(Or `0.197 kg CO2e/kWh` of delivered heat)*
* **ii. Optimal-Cost Heating (Gas/Electric Hybrid):**
  * Since **100% natural gas** is already the lowest-cost option at all heating temperatures from Part (a), the optimal-cost hybrid is simply **100% gas** — producing the exact same emissions: **`54.74 kg CO2e/GJ`** *(delivered heat)*.
  * *(By contrast, running the 100%-renewable heat pump would produce **`0 kg CO2e/GJ`**, meaning minimizing cost conflicts directly with minimizing emissions here.)*

### Gotchas
* **Extrapolated switchover above room temperature:** Getting a break-even temperature above `18 °C` (here `34.1 °C`) is a classic exam result—it simply means electricity is too expensive relative to gas for the heat pump to ever break even on operating cost alone.
* **Always divide by efficiency (`η` or `COP`)** for delivered cost and delivered emissions.
* **No total annual load given:** Because no `GJ/year` or heating degree-days are provided, report emissions normalized per unit of delivered heat (**`kg CO2e/GJ`**).

A substation with 2 tranfomers that are 63 to 12kv rating, 2 incoming lines at 63kv arranged in a ring bus and 3 ougoing feeders from a single line bus.
<img width="1169" height="486" alt="image" src="https://github.com/user-attachments/assets/1fdf3434-6b6a-466a-a9cc-78d976c8e7f1" />
<img width="1344" height="756" alt="image" src="https://github.com/user-attachments/assets/378430e9-3623-46c3-a4d5-1f4da61275f6" />

**Anchor:** `[RING-BUS-REARRANGE]` | **Scope:** Rearranging a 4-breaker ring bus (`L1`, `L2`, `T1`, `T2`) so that a single stuck/failed breaker between the two transformers does **not** trip both `T1` and `T2` simultaneously.

### Why the Original Ring Drops Both Transformers
* In the original drawing, the elements are ordered **adjacent by type**:
  `L1` — `[52]` — `T1` — **`[52]`** — `T2` — `[52]` — `L2` — `[52]` — *(back to `L1`)*
* Because `T1` and `T2` share the **same breaker** right between them, if that breaker fails (breaker failure / stuck breaker protection, `50BF`) or there is a fault in that breaker zone, **both adjacent elements must trip to clear it**—wiping out **both `T1` and `T2`** and blacking out the entire 12 kV substation.

### The Best Fix (Zero Extra Breakers): Alternate Sources & Loads Around the Ring
* **Swap the order** so the two incoming lines (`L1`, `L2`) and two transformers (`T1`, `T2`) **alternate around the ring**:
  `L1` — `[52]` — `T1` — `[52]` — `L2` — `[52]` — `T2` — `[52]` — *(back to `L1`)*
* **What happens now if ANY single breaker fails or trips?**
  * You still lose at most **two adjacent elements**—but now those two elements are always **1 incoming line + 1 transformer** (e.g., `L1 + T1`, or `L2 + T2`).
  * The other pair (**`L2` feeding `T2`**, or **`L1` feeding `T1`**) stays **completely energized**, keeping the 12 kV bus and feeders alive (`N-1` survivability).

### Other Adjustments (If You Add Breakers or Bus Hardware)
* **Upgrade to Breaker-and-a-Half (`6` breakers for `4` elements):** Place each line/transformer pair on a 3-breaker bay between two main buses (`Bus A` and `Bus B`). A fault on any bus or breaker never drops both transformers.
* **Keep the 4-breaker ring, add proper isolation:** Always put **disconnect switches (`89`)** on *both sides* of every breaker (`52`) so a breaker can be safely taken out for maintenance while keeping the rest of the ring closed and carrying load.
* **LV-side match:** On the `12 kV` single bus, adding a **normally-closed bus-tie breaker (`52`)** splits it into two bus sections (`FDR1` on one side, `FDR2/3` on the other) so a single 12 kV bus fault doesn't drop all three feeders either.

## Extras

**Anchor:** `[EXTRAS-PACK]` | **Scope:** High-yield supplementary reference entries (protection relays, telemetry/SCADA, IEEE 1547 interconnection, transformer vector groups/grounding, SIL & reactive balance, symmetrical components, and economic dispatch/decarbonization) formatted for `Ctrl+F` lookup.

### ANSI/IEEE Relay Device Numbers & Protection Philosophy (`Ctrl+F` by `relay`, `50/51`, `87`, `50BF`)
* **Common device codes:**
  * `25` — Synchronism check (verifies voltage, frequency, and phase angle before closing a tie/breaker)
  * `27` / `59` — Undervoltage / Overvoltage
  * `32` — Directional power (reverse-power flow detection)
  * `47` — Reverse phase sequence (phase-rotation check)
  * `50` / `51` — Instantaneous / Inverse-time overcurrent
  * `50BF` — Breaker failure (trips upstream/adjacent breakers if a `52` fails to interrupt)
  * `81` — Over/under frequency
  * `87` — Differential protection (current-balance zone; "gold standard" for generators, transformers, and buses)
* **Primary vs. backup:** Primary protection clears faults fast and selectively; backup (local or remote) operates if primary fails or loses DC/CT supply.
* **Zone overlap & CT saturation:** Differential zones overlap at breakers (CTs on opposite sides) to eliminate blind spots. Heavy fault DC offsets can saturate CTs, delaying or blinding overcurrent elements.

### Substation Telemetry, Time-Sync & SCADA Basics (`Ctrl+F` by `IRIG-B`, `DNP3`, `synchrophasor`)
* **Time synchronization:** `IRIG-B` / GPS timecodes align event logs (millisecond resolution) and synchrophasors across substations for accurate fault location and post-mortem analysis.
* **IED / relay diagnostics:** Modern relays (e.g., SEL-751 class) log analog quantities (`V`, `I`, `P`, `Q`), alarms, fault waveform captures (COMTRADE), and circuit-breaker wear/operations counters.
* **Communications:** Serial (`RS-232`/`RS-485`) and Ethernet links using utility protocols such as `DNP3` (and vendor serial/proprietary interfaces).

### Distributed Generation & IPP Interconnection (`Ctrl+F` by `IEEE 1547`, `anti-islanding`)
* **Dual protection goals:** (1) Protect the IPP/DG unit from utility-side faults/abnormals, and (2) protect the utility grid and workers from IPP-induced voltage/frequency excursions or backfeed.
* **Core functions (`IEEE 1547` context):** Over/under voltage (`27`/`59`), over/under frequency (`81`), overcurrent (`50`/`51`), synchronism check (`25`), directional power (`32`), reverse phase sequence (`47`), and anti-islanding controls.
* **Ride-through vs. trip:** Modern DER settings balance brief voltage/frequency ride-through (supporting grid stability) against mandatory trip thresholds during sustained disturbances.

### Transformer Vector Groups & Grounding Trade-Offs (`Ctrl+F` by `Dyn11`, `zero-sequence`, `NGR`)
* **Phase shift & paralleling:** Vector groups like `Dyn11` introduce a `30°` phase shift between HV and LV windings; parallel transformers must have compatible phase shifts and voltage ratios to avoid circulating currents.
* **Zero-sequence paths:** Delta windings trap zero-sequence currents (suppressing 3rd harmonics) without providing a ground-fault path; grounded-wye windings pass zero-sequence current if the neutral path exists.
* **Neutral Grounding Resistors (NGR):** Limit single-line-to-ground fault current to a controlled range (balancing equipment thermal/mechanical stress against ground-fault overvoltages and relay sensitivity).

### Surge Impedance Loading (SIL) & Reactive Power Balance (`Ctrl+F` by `SIL`, `Ferranti`, `Mvar`)
* **Definition:** $Z_c = \sqrt{L/C}$ (lossless), $\text{SIL} = V_{LL}^2 / Z_c$.
* **Operating regimes:**
  * **Below SIL:** Line generates net reactive power (`Q_C > Q_L`); light loads can cause **Ferranti voltage rise** at the receiving end.
  * **Above SIL:** Line absorbs net reactive power (`Q_L > Q_C`), increasing voltage drop and requiring shunt capacitors or synchronous condensers.
  * **At SIL:** Natural reactive balance along a lossless line.

### Symmetrical Components Cheat Sheet (`Ctrl+F` by `sequence`, `LG`, `LLG`, `LLL`)
* **Sequence networks:** Positive (`+`), negative (`-`), and zero (`0`) sequences decouple balanced 3-phase networks for unbalanced fault analysis.
* **Fault severity intuition:** Bolted 3-phase (`LLL`) often sets maximum *current* for breaker interrupting ratings on strong systems, whereas `LG` can exceed `LLL` if source zero-sequence impedance is very low (solidly grounded).
* **Transformer blocking:** Unbonded/isolated Y-Y banks block zero-sequence transfer; grounding and delta paths dictate whether `0`-sequence current flows into a fault.

### Economic Dispatch, Tariffs & Decarbonization Trade-Offs (`Ctrl+F` by `demand charge`, `carbon`, `hybrid`)
* **Bill components:** Energy charge (`$/kWh` or `$/GJ`), demand/capacity charge (`$/kW` peak window), and optional carbon pricing (`$/tCO2e`).
* **Cost vs. emissions divergence:** When electricity is clean (e.g., 100% renewable) but expensive relative to gas, pure cost minimization can pick 100% gas while emissions minimization picks electric/heat-pump operation.
* **Hybrid check:** Always compare **delivered** cost and **delivered** emissions (`input / η` or `input / COP`) at the actual outdoor temperature before concluding which source wins.

**Anchor:** `[STOICH-CO2-EF]` | **Scope:** Calculating stoichiometric `CO2` emission factors (`kg CO2 / kg fuel`) from a hydrocarbon combustion formula (`CxHy`), converting to energy intensity (`kg CO2 / GJ`), and comparing thermal fuels.

### Core Formula & Derivation
* **Balanced complete combustion:**
  $$\text{C}_x\text{H}_y + \left(x + \frac{y}{4}\right)\text{O}_2 \rightarrow x\,\text{CO}_2 + \frac{y}{2}\text{H}_2\text{O}$$
* **Molar masses (approx.):** `C ≈ 12.011 kg/kmol`, `H ≈ 1.008 kg/kmol`, `CO2 ≈ 44.009 kg/kmol` (`12.011 + 2 × 15.999`).
* **Mass-based emission factor (`kg CO2 / kg fuel`):**
  $$\text{EF}_{\text{mass}} = \frac{x \cdot M_{\text{CO}_2}}{x \cdot M_{\text{C}} + y \cdot M_{\text{H}}}$$
  *(Because all carbon in `CxHy` becomes `x` moles of `CO2` under complete combustion.)*
* **Energy-based emission intensity (`kg CO2 / GJ`):**
  $$\text{EF}_{\text{energy}} = \frac{\text{EF}_{\text{mass}}\ (\text{kg CO}_2/\text{kg})}{\text{Energy Content}\ (\text{MJ/kg})} \times 1000$$

### Micro-Example (Comparing Methane vs. Octane)
* **Natural Gas / Methane (`CH4`, `x = 1, y = 4`):**
  * Fuel molar mass: `12.011 + 4(1.008) = 16.043 kg/kmol`
  * `EF_mass = (1 × 44.009) / 16.043` = **`2.74 kg CO2 / kg`** *(slide table: `~2.75`)*[cite: 8]
  * At `54 MJ/kg`: `(2.743 / 54) × 1000` = **`50.8 kg CO2 / GJ`**[cite: 8]
* **Gasoline / Octane proxy (`C8H18`, `x = 8, y = 18`):**
  * Fuel molar mass: `8(12.011) + 18(1.008) = 114.232 kg/kmol`
  * `EF_mass = (8 × 44.009) / 114.232` = **`3.08 kg CO2 / kg`** *(slide table: `~3.30` for commercial gasoline blends/additives)*[cite: 8]
  * At `46.5 MJ/kg`: `(3.082 / 46.5) × 1000` = **`66.3 kg CO2 / GJ`**[cite: 8]
* **Takeaway:** Per kg of fuel, `CH4` is lower than `C8H18` by `~0.34 kg CO2/kg` (stoichiometric), and per unit of energy (`GJ`), its higher heating value (`54` vs. `46.5 MJ/kg`) makes the advantage even larger[cite: 8].

### Gotchas & Exam Traps
* **Mass vs. Energy comparison:** A table of `kg CO2 / kg fuel` is *not* enough on its own to compare heating/transport value—always normalize by `MJ/kg` (or `kWh/kg`) when comparing fuels with different energy densities[cite: 8].
* **Stoichiometric vs. real-world blend factors:** Pure `C8H18` gives `~3.08 kg CO2/kg`, whereas real gasoline/refinery tables often quote slightly higher values (`~3.30`) due to blend composition and reporting conventions[cite: 8].
* **Coal & heteroatoms:** Complex fuels like coal (`C135H96O9NS`) contain oxygen, nitrogen, and sulfur—so you can't use the simple `CxHy` shortcut without adjusting carbon mass and accounting for ash/grade[cite: 8].
* **Complete combustion assumption:** This formula assumes 100% of carbon oxidizes to `CO2` (no `CO` or unburned hydrocarbons) and ignores upstream extraction/transport emissions unless explicitly included in the factor[cite: 8].


**Anchor:** `[COORD-TRIP-ORDER]` | **Scope:** Deciding whether a relay/breaker/recloser (`50/51`, `79`, `52`) or a fuse should trip first based on fault type, outage scope, and equipment cost.

### Rule of Thumb (Selectivity / Coordination)
* **First priority:** Clear the fault as close to the faulted zone as possible to minimize customer minutes interrupted (`CMI`).
* **Margin check:** Keep a coordination time margin (typically `~0.1–0.4 s` depending on curve type, CT/relay timing, and fuse margin) so upstream devices don't race downstream devices.

### When to Trip the Relay / Recloser (`52` / `79`) FIRST
* **Temporary overhead feeder faults (Fuse Saving):** Tree branches, animals, wind slap, or lightning on lateral taps. A fast relay/recloser (`50/51` + `79`) opens and recloses to clear the arc without blowing the lateral fuse—saving a truck roll.
* **Upstream bus, transformer, or main-feeder faults:** High-energy or multi-customer zones where a downstream lateral fuse is either too slow or not rated to interrupt the fault safely.
* **Backup / breaker-failure events (`50BF`):** When a local breaker or fuse fails to clear, upstream relays must trip to protect conductors and transformers from thermal damage.

### When to Blow the Fuse FIRST
* **Permanent lateral faults (Fuse Blowing):** Sustained faults (downed wire, equipment failure, solid short). After a recloser's fast shot(s) fail, the lateral fuse should melt and isolate *only* that branch so the rest of the feeder stays energized.
* **Low-cost, high-volume branch isolation:** Small service laterals or pole-top transformers where selective isolation matters more than avoiding a manual fuse replacement.
* **Current-limiting protection:** Where peak let-through current (`I²t`) must be chopped quickly to protect sensitive equipment.

### Gotchas & Exam Traps
* **Fuse saving vs. DER / inverter generation:** Distributed generation can backfeed a fault or disrupt reclosing coordination, sometimes forcing utilities toward **fuse blowing** or modified reclose logic.
* **Cold-load pickup & load growth:** Switching a feeder back in after an outage can temporarily pull high current; if the recloser's delayed curve sits too close to the fuse curve, nuisance blowing happens.
* **Single-phase fuse on 3-phase loads:** Blowing one fuse can leave 3-phase motors single-phased unless coordinated with upstream 3-phase tripping.

**Anchor:** `[DROOP-GOV]` | **Scope:** Generator governor droop control (frequency-power sharing), isochronous (`0%` droop) vs. droop (`R%`) operation, load-step steady-state math, and common exam scenarios.

### Core Concept & Equations
* **Droop percentage (`R%`):** How much frequency changes (as a `%` of nominal `f_0`) for a `100%` change in rated output (`P_rated`):
  $$R_{\text{Hz/MW}} = \frac{(R/100) \cdot f_0}{P_{\text{rated}}}, \qquad \beta_i = \frac{1}{R_i} = \frac{\Delta P_i}{-\Delta f}\ \text{(MW/Hz)}$$
* **Steady-state droop relation (with fixed load-setpoint / no AGC):**
  $$\Delta P_i = -\beta_i\,\Delta f = -\frac{P_{\text{rated},i}}{(R_i/100)\,f_0}\,\Delta f$$
* **System frequency response to a load step ($\Delta P_L = P_{L,\text{new}} - P_{L,\text{old}}$):**
  $$\Delta f = \frac{-\Delta P_L}{\sum \beta_i + D_{\text{load}}} \quad (\text{typically } D_{\text{load}} = 0 \text{ unless a frequency-sensitive load constant is given})$$
* **Isochronous (`0%` droop) rule:** An isochronous unit holds frequency constant at `f_0` (`Δf = 0` at steady state) and absorbs **100%** of any unscheduled load change—until it hits its MW limit.

### How to Approach Any Droop Exam Scenario
1. **Check for a `0%` droop (isochronous) unit first:** If one generator has `0%` droop and is not saturated, steady-state frequency returns to `f_0` (`Δf = 0`).
2. **Compute `ΔP_i` for every droop unit:** If `Δf = 0`, droop units do **not** change output from their starting/setpoint values (`ΔP_i = 0`).
3. **Assign the remainder to the isochronous unit (or solve `Δf` if all units have `R > 0`):** Enforce `∑ P_i = P_L,new` and check rating limits (`0 ≤ P_i ≤ P_rated,i`).
4. **Watch for saturation / AGC:** If the `0%` droop unit hits `P_max`, it effectively loses frequency control and frequency sags until another action (AGC or droop sharing) restores balance.

### Common Droop Scenarios (`Ctrl+F` by scenario)
* **Scenario A — 1 Droop Unit + 1 Isochronous (`0%` droop) Unit (this problem):** `Δf = 0` at steady state, so the droop unit stays at its starting MW and the `0%` droop unit takes the full load step (subject to its MW cap).
* **Scenario B — Two+ Droop Units (no `0%` unit):** Both units share `ΔP_L` in proportion to their slopes `β_i` (`P_rated,i / R_i`), and steady-state frequency drops (`Δf < 0`).
* **Scenario C — Generator Trip / Outage:** Treat losing a generator as a positive net load increase (`+P_lost`) on the remaining online units; check whether remaining droop/isochronous capacity exceeds `P_L + P_lost`.
* **Scenario D — Load-Setpoint Change (AGC / Raise-Lower):** Shifting a unit's no-load/reference curve moves its `P-f` line vertically, raising system frequency and shifting MW between units even for constant total load.
* **Scenario E — Reactive Power / Voltage Droop (`Q-V`):** Same physical idea as `P-f` droop, except voltage (`V`) trades off with reactive power (`Q`)—and unlike system frequency, voltage is *local* across network impedances.

### Worked Example — Isolated Bus Load Step (`G1` 5% Droop, `G2` 0% Droop)
* **Given:** `f_0 = 60 Hz`, `P_L,old = 70 MW` → `P_L,new = 90 MW` (`ΔP_L = +20 MW`). `G1`: `50 MW`, `5%` droop, starts at `30 MW`. `G2`: `50 MW`, `0%` droop (controls `60 Hz`), starts at `40 MW`[cite: 9].
* **Step 1 (Frequency):** Because `G2` is `0%` droop and has headroom (`90 - 30 = 60 MW > 50 MW`—**wait, check the cap!**):
  * Unconstrained math gives **`f = 60.00 Hz`**, **`P_G1 = 30.00 MW`**, **`P_G2 = 60.00 MW`**.
* **Step 2 (Capacity / Gotcha check):** `G2` is only rated at **`50 MW`**! So in reality it **cannot** supply `60 MW` at `60 Hz`—it saturates at `50 MW`, leaving a `10 MW` deficit that forces `G1` up (to `40 MW`) with a frequency drop:
  * `G1` slope: `β_1 = 50 / (0.05 × 60) = 16.67 MW/Hz` → `Δf = -10 / 16.67 = -0.60 Hz` → **`f = 59.40 Hz`**, **`P_G1 = 40 MW`**, **`P_G2 = 50 MW`**.
* **Exam tip:** Write **both** the textbook `0%`-droop answer (`60 Hz`, `30 MW` / `60 MW`) and the **rating-limit flag** (`G2` exceeds `50 MW`, so it saturates and `G1` picks up the extra `10 MW` at `59.4 Hz`).

### Gotchas
* **Parallel `0%` droop units fight:** Two generators set to `0%` droop on the same isolated bus will hunt/fight over frequency unless one is in droop mode or load-sharing controlled.
* **Different MVA/MW bases:** Always convert `%` droop to `MW/Hz` (using each unit's own `P_rated`) before summing slopes.
