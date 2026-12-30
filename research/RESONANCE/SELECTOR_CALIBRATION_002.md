# SELECTOR-002 calibration
Seed 87321, LCG as SEL-001. 500 independent synthetic histories per beta, 40 choice sets of 5 uniform scores per history, softmax selection weights exp(beta*score), 999 conditional uniform randomizations per history, one-sided sum statistic, plus-one p <= .05. Results:
[
  {
    "beta": 0,
    "hits": 28,
    "rate": 0.056
  },
  {
    "beta": 0.5,
    "hits": 91,
    "rate": 0.182
  },
  {
    "beta": 1,
    "hits": 251,
    "rate": 0.502
  },
  {
    "beta": 2,
    "hits": 468,
    "rate": 0.936
  },
  {
    "beta": 4,
    "hits": 500,
    "rate": 1
  }
]
Loop order beta, replicate, row-major scores, weighted choices, null draws. This calibrates only ideal independent complete choice sets; not historical missingness, clustered tours or confounding. Historical SEL-003–009 remain gated on source extraction, dated venue alternatives, historical surface/geometry evidence and independent scoring. No inference of Whitefield intent. No tower operations. Remote commit only.