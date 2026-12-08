# 3.Design-implement-of-Schmitt-trigger-circuit-using-Op-amp

**Name:** Sivacharan S  |  **Register No.:** 212225060267  |  **Course:** 19EC537 – Analog Integrated Circuits

## AIM
To design and implement a Schmitt trigger circuit using an op-amp.

## APPARATUS REQUIRED
| S.No | Name of the Apparatus | Range | Quantity |
|---|---|---|---|
| 1 | Function Generator | 3 MHz | 1 |
| 2 | DSO | 30 MHz | 1 |
| 3 | Dual RPS | (0–30) V | 2 |
| 4 | Op-Amp | µA741 | 1 |
| 5 | Bread Board | – | 1 |
| 6 | Resistors | 1K, 27K, 39K, 33K | 1 |
| 7 | Connecting wires and probes | As required | – |

## THEORY
The circuit is an inverting comparator with positive feedback. It converts irregularly shaped waveforms to a square wave or pulse, and is known as the Schmitt trigger (or squaring circuit). The input voltage Vin changes the state of the output Vo every time it exceeds certain voltage levels, called the upper threshold voltage VUT and the lower threshold voltage VLT.

When Vo = −Vsat, the voltage across R1 is the lower threshold voltage VLT. When Vo = +Vsat, the voltage across R1 is the upper threshold voltage VUT. A comparator with positive feedback is said to exhibit hysteresis, a dead-band condition.

## DESIGN
1. Select the desired values of VUT and VLT with the same magnitude and opposite polarity. Let VUT = 0.3 V and VLT = −0.3 V.
2. For op-amp 741C, ±Vsat ≈ ±12 V. Assume Vref = 0, since the other end of R1 is grounded.
3. If Vo = +Vsat, the voltage at the positive terminal is the voltage from the potential divider R1 and R2:
   VUT = [R1 / (R1 + R2)] (+Vsat) and VLT = [R1 / (R1 + R2)] (−Vsat)
   0.3 = [R1 / (R1 + R2)] × 12, so 0.3/12 = R1/(R1 + R2)
   0.025 (R1 + R2) = R1, so R2 = (0.975 / 0.025) R1 = 39 R1
   Assume R1 = 1 kΩ, then R2 = 39 kΩ.

## PROCEDURE
1. Design the values of the circuit components and select VUT and VLT as given in the design procedure.
2. Connect the circuit as shown in the circuit diagram.
3. Apply the input signal to the input terminal of the op-amp and set the VUT and VLT values.
4. Note down the readings from the output waveform.
5. Plot the graph and show the relationship between the input sine wave and the output.

---

# LAB RECORD PAGES

## AIM, APPARATUS AND DESIGN
![Aim, apparatus and design](https://raw.githubusercontent.com/SIVACHARAN-S-212225060267/AIC-LR---EXP-03/main/page-01.jpg)

## CIRCUIT DIAGRAM AND TABULATION
![Circuit diagram and tabulation](https://raw.githubusercontent.com/SIVACHARAN-S-212225060267/AIC-LR---EXP-03/main/page-02.jpg)

## DESIGN (CONTINUED) AND GRAPH
![Design continued and graph](https://raw.githubusercontent.com/SIVACHARAN-S-212225060267/AIC-LR---EXP-03/main/page-03.jpg)

## MODEL GRAPH
![Model graph](https://raw.githubusercontent.com/SIVACHARAN-S-212225060267/AIC-LR---EXP-03/main/page-04.jpg)

## LT SPICE – CIRCUIT
![LT Spice circuit](https://raw.githubusercontent.com/SIVACHARAN-S-212225060267/AIC-LR---EXP-03/main/page-06.jpg)

## LT SPICE – WAVEFORM AND RESULT
![LT Spice output and result](https://raw.githubusercontent.com/SIVACHARAN-S-212225060267/AIC-LR---EXP-03/main/page-05.jpg)

## RESULT
Thus a Schmitt trigger was designed and tested using op-amp IC 741.
