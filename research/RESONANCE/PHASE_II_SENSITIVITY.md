# RESONANCE — Phase II analytical sensitivity screen
Authorized 2026-12-29. RES-003/004 preparation, not qualification.
Model: direct unit amplitude plus delayed reflection amplitude 0.8; gain=10 log10(1+a²+2a cos(2πfτ)). Speed assumed 343 m/s. Frequencies Hz: 250, 500, 1000, 2000, 4000. Delays ms: first column. Results dB:
```csv
1,2.148,-13.979,5.105,5.105,5.105
5,2.148,-13.979,5.105,5.105,5.105
20,5.105,5.105,5.105,5.105,5.105
50,-13.979,5.105,5.105,5.105,5.105
100,5.105,5.105,5.105,5.105,5.105
```
Analytical extrema: +5.105 dB and -13.979 dB. A 1 ms delay corresponds to 0.343 m excess path; 100 ms to 34.3 m. Frequency-dependent interference can degrade spectral clarity even with increased total energy. No speech intelligibility score inferred. Delays and amplitudes are synthetic, not material measurements. Integer frequency grid aliases some delays; next use dense frequency sampling and broadband speech/impulse response. No historical site geometry or material properties verified. No tower operation. Reproduce with Python math: 10*math.log10(1+0.8**2+1.6*math.cos(2*math.pi*f*t)). Next gate: primary historical map and measured surface impedance, matched geometry, broadband impulse response and STI validation.