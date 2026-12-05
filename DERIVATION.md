# LM675 motor driver current derivation

This note derives the DC relationship between the analog command at J2 pin 2 and the current through the motor connected to J3. Component designators follow the **Analog Motor Driver** schematic.

## 1. Define the voltages and current direction

All voltages are measured relative to the circuit's midpoint labeled **0**.

| Symbol | Meaning |
|---|---|
| $V_{\mathrm{in}}$ | Analog command at J2 pin 2 |
| $-V_0$ | Negative reference feeding R4. For a reference of −1.60 V, $V_0=1.60\,\mathrm{V}$ |
| $V_{\mathrm{sense}}$ | Voltage at J3 pin 1, the top of the 0.5 Ω shunt R9 |
| $I_{\mathrm{motor}}$ | Positive for current flowing from J3 pin 2 through the motor to J3 pin 1 |

At DC, C4 is open, so the R5–C4 feedback branch carries no current. The noninverting input of U3 is tied to **0**. While U3 is regulating, negative feedback holds its inverting input close to 0 V, and we neglect the op-amp input current.

## 2. Apply Kirchhoff's current law at the inverting input

Take each resistor current as positive toward the summing node. With the summing node at approximately 0 V, their signed sum is zero.

$$
\frac{V_{\mathrm{in}}}{R_3}
+\frac{-V_0}{R_4}
+\frac{V_{\mathrm{sense}}}{R_6}
\approx 0
$$

Because $R_3=R_4=4.7\,\mathrm{k\Omega}$ and $R_6=680\,\Omega$,

$$
V_{\mathrm{sense}}
\approx \frac{R_6}{R_3}(V_0-V_{\mathrm{in}})
= \frac{680}{4700}(V_0-V_{\mathrm{in}}).
$$

## 3. Convert the shunt voltage to motor current

Almost all of the motor current flows through R9 because $R_9=0.5\,\Omega$ and $R_6=680\,\Omega$. Applying Ohm's law gives

$$
I_{\mathrm{motor}}
\approx \frac{V_{\mathrm{sense}}}{R_9}
\approx \frac{680}{4700(0.5)}(V_0-V_{\mathrm{in}}).
$$

$$
\boxed{I_{\mathrm{motor}}\approx
(0.289\,\mathrm{A/V})\,(V_0-V_{\mathrm{in}})}
$$

Including the small current through R6 gives $I_{\mathrm{motor}}\approx V_{\mathrm{sense}}(1/R_9+1/R_6)$. The resulting gain is $0.28957\,\mathrm{A/V}$, about 0.074% higher than the shunt-only calculation.

## 4. Check the polarity with an example

With $V_0=1.60\,\mathrm{V}$ and $V_{\mathrm{in}}=1.25\,\mathrm{V}$, the command is 0.35 V below neutral. The expected shunt voltage is **+50.6 mV**, giving about **+101 mA**. At $V_{\mathrm{in}}=1.60\,\mathrm{V}$ the ideal current is zero. At $V_{\mathrm{in}}=1.95\,\mathrm{V}$ the expected current is about **−101 mA**.

Use the **measured** magnitude of the negative reference for $V_0$. The relationship applies while U3 has enough output voltage and current available to keep the feedback loop in regulation.
