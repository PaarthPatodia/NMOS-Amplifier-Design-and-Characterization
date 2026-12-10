# NMOS Amplifier Design and Characterization

**Paarth Patodia | November–December 2026**

Course lab projects from ECE 310 (Circuits & Electronics II), University of Massachusetts Amherst.

Two breadboarded CD4007 NMOS common-source amplifier designs, covering DC bias, large-signal behavior, capacitive loading, frequency response and input resistance. This project combines hand calculations, LTspice/ngspice simulations and measurements using ADALM2000 with Scopy and a digital multimeter.

## Lab 3: Biasing and large-signal behavior

Designed and built a source-degenerated common-source amplifier with an AC bypass capacitor. Compared DC operating points, gain compression and harmonic spectra against simulation and device-parameter corners.

| Result | Measured | Simulated under lab conditions |
|---|---:|---:|
| Small-signal gain magnitude at 10 kHz | 3.067 V/V | 3.094 V/V |
| Input at 3 dB gain compression | 1.362 Vpp | 1.293 Vpp |
| THD at approximately 1.36 Vpp input | 11.5% | 12.9% |

The report examines cutoff/triode clipping, DMM loading and low-amplitude signal-generator/measurement limitations. The 20 mVpp distortion result is not treated as intrinsic amplifier THD. Prelab simulations used 1 kHz and a 500 kΩ load; the lab comparison was rerun at 10 kHz with the scope's 1 MΩ input load.

- [Prelab design and simulations](reports/Lab_3_Prelab.pdf)
- [Measurement report, scope captures and comparisons](reports/Lab_3_Measurement_Report.pdf)

## Lab 4: Frequency response and input resistance

Designed and built a drain-to-gate feedback-biased common-source amplifier driving a **10 nF capacitive load** from a **5 V supply**. Recalculated and re-simulated the circuit after substituting available bench resistor values. Swept frequency from 10 Hz to 40 kHz and measured input resistance with a series test resistor.

| Result | Measured | Simulation / hand calculation |
|---|---:|---:|
| Midband gain magnitude | 4.560 V/V | 4.858 V/V, simulation |
| Upper −3 dB cutoff | 3.220 kHz | 2.902 kHz, simulation |
| Input resistance | 50.7 kΩ | 54.2 kΩ, hand calculation |
| Output swing at 200 Hz | 1.286 Vpp | Target ≥1.2 Vpp |
| Output swing at 4 kHz | 1.126 Vpp | Target ≥1.0 Vpp |

The input-resistance measurement illustrates the feedback resistor's Miller effect. Large-signal scope captures show the output swing at each test frequency. The reported simulated DC power is approximately 1.97 mW; measured supply and drain-resistor current imply approximately 2.05 mW. Hardware compliance with the 2.0 mW target is therefore not established. Measured and simulated large-signal runs use different input amplitudes and should not be interpreted as a matched-input error comparison.

**Open item:** the Problem 4 reference reading (484.4 mVpp output for a 100 mVpp input at 200 Hz) implies a gain of about 4.84 V/V, while the network-analyzer sweep gives 4.56 V/V at the same frequency. This difference has not been resolved yet, so treat the measured midband gain as 4.56–4.84 V/V until it is rechecked.

- [Prelab design, transfer-function analysis and simulations](reports/Lab_4_Prelab.pdf)
- [Measurement report, breadboard photo and frequency response](reports/Lab_4_Measurement_Report.pdf)

## Tools and methods

CD4007 NMOS, breadboard prototyping, LTspice, ngspice, ADALM2000/Scopy, oscilloscope, network analyzer, spectrum analyzer, digital multimeter, DC biasing, small-signal analysis, device-parameter corner sweeps, Bode plots, compression, harmonic distortion and simulation-to-measurement comparison.

## Repository contents

The four PDFs contain the schematics, calculations, simulation results, measurement tables and instrument captures. Original editable simulation files and raw instrument exports are not included in this package. Student ID information has been removed from the public PDF copies.
