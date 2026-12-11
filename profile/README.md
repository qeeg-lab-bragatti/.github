# qEEG Lab Bragatti

Quantitative EEG research in epilepsy and clinical neurophysiology,
led by José Augusto Bragatti (HCPA / UFRGS, Porto Alegre, Brazil).

Our work asks how brain networks lose — and recover — stability:
functional connectivity, graph topology, signal complexity and the
Network Noise Index (NNI), applied to epileptic discharges, benign
EEG variants and psychiatric comorbidities in epilepsy.

## How we work

Every study in the group runs on the same standardized, versioned
pipeline. Parameters are fixed, explicit in the code and justified —
deviations are declared in the manuscript, never edited silently.
Each analysis cites the exact pipeline version (release tag / Zenodo DOI)
that produced its numbers.

- **bragatti-qeeg** — the standardized qEEG pipeline (preprocessing,
  vigilance control, permutation entropy, debiased wPLI², graph metrics,
  Network Noise Index).

Research code only: no patient data is distributed here, and nothing
in this organization is a medical device or a basis for individual
clinical decisions.
