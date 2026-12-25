![Series resonance • Circuit analysis](./cover.svg)

**Multisim · Series RLC · Capacitance sweep**

At a fixed frequency, what capacitance produces the largest current? This exercise varies the capacitor from 0.1 to 20 µF with a 2.7 mH inductor and a 1 kHz, 5 V peak-to-peak source.

[Open the circuit](Design1.ms14) · [Read the PDF](Cap.pdf)

## Predict the peak

Resonance occurs where the inductive and capacitive reactances cancel. The ideal reference value is

$$C=\frac{1}{(2\pi f)^2L}\approx 9.38\,\mu\mathrm{F}.$$

## Compare with Multisim

1. Plot current against capacitance. Take smaller steps near 9.38 µF and mark the peak.
2. Plot resistor power against capacitance using the RMS current.
3. Hold capacitance fixed at resonance and sweep frequency separately. The difference between the two half-power frequencies gives the bandwidth in hertz.

---

[**Sabbir Ahmed**](https://github.com/SabbirLab)　/　[Portfolio](https://sabbirlab.github.io/portfolio/)　/　[Interactive lab](https://sabbirlab.github.io/portfolio/#lab)
