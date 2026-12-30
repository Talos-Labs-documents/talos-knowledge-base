# OII-RES-001 — RESONANCE preliminary screen
Operator authorization: FULL GO, 2026-12-29.
## Historical evidence
Franklin describes an elevated courthouse speaker, quiet listeners, and masking near Front Street: https://www.gutenberg.org/files/148/148-h/148-h.htm . Yale edition annotation estimates 500 ft and flags audience arithmetic: https://diamondbookclub.com/wp-content/uploads/2024/02/Franklin-Autobiography-Yale-1.pdf#page=179 . No geological mechanism or intentional site selection established.
## Executed analytical screen
Free-field point-source model L(r)=L(1m)-20 log10(r/1m). Assumed source levels 80,90,100 dB SPL, not historical measurements. No atmospheric attenuation, directivity, crowd shielding or reflections. Distances in meters; columns source levels 80/90/100.
```csv
r_m,L80,L90,L100
25,52.04,62.04,72.04
50,46.02,56.02,66.02
100,40,50,60
152.4,36.34,46.34,56.34
200,33.98,43.98,53.98
```
At 152.4 m, ideal equal-amplitude coherent reflection can add 6.02 dB at a single frequency; incoherent equal-energy addition 3.01 dB. Destructive interference also possible. No passive net energy creation. This is a bound/example, not site simulation.
Audience arithmetic: 30,000 at 2 ft²/person requires semicircle radius 195.44 ft; 500 ft yields 196350 people under same unrealistic uniform packing assumption. Historical distance and audience estimate are not mutually consistent under this geometry.
## Reproduction
Python standard library: for r in [25,50,100,152.4,200]: print(r,[round(s-20*math.log10(r),2) for s in [80,90,100]]) (import math first).
## Disposition
Analytical screen complete; historical reconstruction and geological hypothesis unqualified. Next: historical maps, surface materials, source directivity, noise, frequency-dependent ground impedance and matched geometry controls; compare exposed rock, soil and masonry, measure intelligibility and ground vibration separately. No field data or independent replication. No tower operations or WATCHTOWER changes. CPU-only arithmetic; host RAM not measured.