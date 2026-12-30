# OII-RES-EXT-SEL-001 — SELECTOR synthetic smoke test
Operator approved continuation 2026-12-29.
## Protocol
40 synthetic choice sets of five alternatives each, independent uniform acoustic scores. One neutral history samples uniformly; positive control selects maximum score. 100000 conditional randomizations preserve choice sets. One-sided mean score statistic, plus-one Monte Carlo p. LCG seed 123456, update (1664525*seed+1013904223) mod 2^32, divide by 2^32. Generate scores row-major, then neutral selections, then null histories. Positive uses maxima without RNG.
## Executed results
```json
{
  "seed": 123456,
  "n": 40,
  "k": 5,
  "B": 100000,
  "neutral": 0.4730681684974115,
  "positive": 0.8431206794979517,
  "nullMean": 0.4919813284670292,
  "neutralP": 0.6694133058669414,
  "positiveP": 0.00000999990000099999,
  "ge0": 66941,
  "ge1": 0
}
```
Smoke test only: one neutral realization does not establish calibrated false-positive rate; maximum-choice control is intentionally extreme. No Whitefield data used. No inference about historical intent.
## Historical protocol (proposed)
Freeze eligible alternatives using contemporary records before acoustic scoring; match date, travel route, access, invitation, crowd capacity, church restrictions, terrain and venue type. Record uncertain geolocation and missing alternatives. Blind acoustic scoring where feasible; preregister primary metric and clustered randomization by tour/city; sensitivity to missingness and weighted availability. Compare Wesley only after matching historical constraints. Test career trend separately. Distinguish selection association from intent; seek direct correspondence or journals. Next validate type-I error and power across replicated synthetic histories, then construct historical corpus. No tower operations or local synchronization.