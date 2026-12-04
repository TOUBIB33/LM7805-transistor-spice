# Transistor-Level SPICE Model — +5 V Linear Voltage Regulator (LM7805-type)
[Version française](READNE.md)
A full transistor-level SPICE model (BJTs and JFET) of a **+5.00 V** positive linear regulator (**LM7805** type), designed and validated for **DC, thermal, AC (loop stability), and transient analyses** (start-up, load steps, and current limiting).

Unlike behavioral macromodels, this component-level implementation reproduces real silicon behavior: internal bandgap start-up, power-stage saturation under current limit, and sensitivity to output capacitor ESR.
### Visual Simulation Results (TINA 9)

**AC Loop Stability Analysis (Middlebrook Injection Method):**
![Bode Plot - LM7805 Phase Margin](PHASE%20MARGING.JPG)

**Transient Load-Step & Current-Limiting Response:**
![Transient Simulation LM7805](TRANSIENT.JPG)

---

## Repository Contents

* **`LM7805.LIB`**: Main 3-pin SPICE subcircuit (`1=IN`, `2=GND`, `3=OUT`).
* **`LM7805.TSM`**: Ready-to-use TINA 9 / TINA-TI macro generated via the *New Macro Wizard* from `LM7805.LIB`.
* **`LM7805_power_test.lib`** *(AC validation example)*: 5-pin variant exposing the power stage and feedback divider to measure closed-loop phase margin via Middlebrook's injection method (Bode plot).

---

## Pinout

### Main Model (`LM7805.LIB` / `LM7805.TSM`)
```text
          +------------+
  1 (IN) -|            |- 3 (OUT +5.00V)

          |   LM7805   |
          +------------+
                |
             2 (GND)
```
* **`1` (`IN`)**: Unregulated DC input (`+7.5 V` to `+35 V`, nominal `+12 V`)
* **`2` (`GND`)**: Ground reference (`0 V`)
* **`3` (`OUT`)**: Regulated output (`+5.00 V`)

### AC Validation Variant (`LM7805_power_test.lib`)
Isolates the regulation loop (error amplifier, Miller gain stage, Darlington output, and `403 Ω / 400 Ω` feedback divider) by replacing the internal bandgap with an external fixed reference (`2.4900 V`), allowing clean loop breaking for **Middlebrook voltage/current injection**:
* **`1` (`IN`)**: Unregulated input (`+12 V`)
* **`2` (`GND`)**: Ground reference (`0 V`)
* **`3` (`OUT`)**: Power output
* **`4` (`VREF_IN`)**: External reference voltage input (`2.4900 V`)
* **`5` (`FB_TOP`)**: Top of internal feedback divider (`5.000 V` nominal) for AC loop injection

---

## Internal Architecture

1. **Cascoded 2:1 Brokaw Bandgap Reference**: Calibrated to `2.4896 V` at `27 °C` (`Eg=1.205`, `Xti=3`) with a 2:1 PNP current mirror, Beta-Helper, and internal compensation (`22 pF`).
2. **JFET Start-Up Circuit (`J_STARTUP`)**: Injects start-up current at power-on and automatically turns off once the reference exceeds `~1.35 V`.
3. **Wilson-Loaded Error Amplifier**: Degenerated differential pair (`1.5 kΩ`) with a Wilson active load for high open-loop gain and strong line rejection.
4. **Miller-Compensated PNP Gain Stage**: Series RC compensation (`1 kΩ` + `47 pF`) and DC convergence resistor (`R_conv = 2 MΩ`).
5. **Darlington Power Stage & Current Limiting**: Foldback/current limiting around **`1.35 A` – `1.45 A`** via sense resistor `R_lim = 0.48 Ω`.
6. **Output Divider & HF Output Impedance**: Quiescent current `~6.2 mA`, `2 mΩ` series resistance, `50 nH` bondwire inductance, and reverse-bias protection diode (`OUT > IN`).

---

## Verified Simulation Performance

Measured in **TINA 9** at $V_{IN} = 12\text{ V}$:

| Parameter | Test Condition | Measured Result |
| :--- | :--- | :--- |
| **Nominal Output Voltage** | $T = 27\text{ °C}$, $25\ \Omega$ load (`200 mA`) | **`5.00 V`** |
| **Temperature Drift** | $-40\text{ °C}$ to $+60\text{ °C}$ (`200 mA`) | **`4.62 ppm/°C`** (`2.31 mV` pk-pk) |
| **Open-Loop DC Gain** | $25\ \Omega$ to $25\text{ k}\Omega$ load | **`~60 dB`** |
| **Bandwidth / Phase Margin** | $25\text{ k}\Omega$ load (light load), $C_{out} = 10\ \mu\text{F}$ | **`60 kHz` / `53°`** |
| **Bandwidth / Phase Margin** | $25\ \Omega$ load (`200 mA`), $C_{out} = 10\ \mu\text{F}$ + `0.3 Ω` ESR | **`272–322 kHz` / `80–81°`** |
| **Transient Recovery Time** | Load steps `23.5 mA`, `214 mA`, `1.35 A` ($100\text{ nF} // 10\ \mu\text{F}$, ESR `0.3 Ω`) | **`~4.6 µs`** (monotone Bessel-like response) |
| **Current Limit** | Overload / short-circuit | **`~1.35 A` – `1.45 A`** |

---

## Usage

### In TINA 9 / TINA-TI
1. Insert **`LM7805.TSM`** directly (*Insert > Macro...*) or import **`LM7805.LIB`** via *Tools > New Macro Wizard* onto a standard 3-pin symbol (`1=IN`, `2=GND`, `3=OUT`).
2. Use realistic output decoupling (`100 nF` ceramic + `10 µF` to `220 µF` electrolytic with explicit **ESR** of `0.1 Ω` to `0.5 Ω`).
3. For power-up simulations (`0 V -> 12 V`), check **Zero initial values** under *Analysis > Transient*.
4. To reproduce the closed-loop Bode stability measurement (Middlebrook method), use the 5-pin subcircuit from **`LM7805_power_test.lib`**.

### In a SPICE Netlist (LTspice, ngspice, PSpice)
```spice
.INCLUDE LM7805.LIB

VIN  in  0  PULSE(0 12 50u 100u 100u 50m 100m)
CIN  in  0  10u Rser=50m
XU1  in  0  out LM7805
COUT out 0  10u Rser=0.3
CBYP out 0  100n
RL   out 0  25

.TRAN 500n 5m UIC
.END
```

---

## License

Released under the **MIT License** — free to use, modify, and share for educational, hobbyist, or commercial projects.
