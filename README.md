## Aditya Kumar

Software Engineer and Researcher. I build systems that act on evidence, and I care most about measuring whether they are right.

---

### Research

Each repository is one question, with the data, code and the checks behind the answer. Click an arrow for the method, the numbers and the limits.

<details>
<summary><b><a href="https://github.com/Aditya-galaxy/clock-reporting-audit">clock-reporting-audit</a></b>: when a trial measures several epigenetic clocks, does the one that moved reach the abstract?<br>Yes. 77% of significant clock results reach the title or abstract, against 32% of null ones.</summary>

- Meta-epidemiological study of about 54 publications: the unit is a published trial, and the outcome is how it reported each clock.
- Odds ratio 6.35 [2.76, 14.63], p = 1.4e-5. It holds within trial arms, which removes every difference between papers (exact permutation p = 1.5e-6).
- Protocol pre-registered and analysis code frozen before any study was extracted. Two independent corpora; the second is a lower bound by design.
- Limits: one coder, though every code is mechanical and re-derivable from PubMed. Emphasis is not intent, and nothing here is a claim about any author.

</details>

<details>
<summary><b><a href="https://github.com/Aditya-galaxy/openproblems-control-scale">openproblems-control-scale</a></b>: in a CZI-funded single-cell benchmark, can a control that does nothing define the top of the score scale?<br>Pre-registered, analysis not yet run.</summary>

- Open Problems (Luecken et al., <i>Nature Biotechnology</i> 2025) scales every metric between its lowest and highest scoring control, without distinguishing positive controls from negative ones.
- When a negative control scores highest, a procedure that does not do the task defines 1.0, and real methods are scored as a fraction of it. The platform's quality control never checks which control sets the ceiling.
- Protocol frozen 5 Dec 2026, including the three outcomes that would make it come out null. Data pinned to commit SHAs, since the benchmark changes over time.
- The proposed check is upstream as <a href="https://github.com/openproblems-bio/openproblems/pull/958">openproblems#958</a>. Not claimed: that any published ranking is invalid.

</details>

<details>
<summary><b><a href="https://github.com/Aditya-galaxy/gb1-fitness">gb1-fitness</a></b>: can a model trained on simple protein variants predict complex ones, and does it know when it is wrong?<br>It can't, and it doesn't: ensemble uncertainty carries no signal exactly when the model is extrapolating.</summary>

- Small networks on the GB1 landscape (FLIP splits, Wu et al. 2016), with splits that force extrapolation from fewer mutations to more.
- Networks capture interactions between mutations when they have seen combinations, and do no better than an additive model when they have not.
- ESM-2 embeddings lift the model trained on single and double mutants from 0.55 to 0.76 Spearman, but about half of that comes from knowing which amino acids resemble each other. Model size makes no difference.
- In-silico active learning: Expected Improvement found the best variant in 4 of 5 seeds, against 1 of 5 for greedy and 0 of 5 for random. Five seeds is too few to rank strategies firmly.
- Distance between the mutated positions does not predict pairwise epistasis (rank correlation 0.14 over 6 pairs).

</details>

<details>
<summary><b><a href="https://github.com/Aditya-galaxy/epigenetic-clock">epigenetic-clock</a></b>: an epigenetic clock reads an outside cohort six years too old. Is that a transfer failure?<br>No. The same bias appears inside its own training cohort at the young ages the test cohort is made of.</summary>

- Two public blood methylation cohorts: GSE40279 (n = 656) for training and GSE41169 (n = 89) for testing.
- Under 40, the clock over-reads by +6.67 years in its own training cohort and +6.46 in the independent one. Ranking transfers (r 0.892 to 0.920); calibration does not.
- Epigenome-wide Mendelian randomisation calls 51% of clock CpGs causal for adult height, a negative control, so naive EWMR without colocalization looks close to uninformative.
- No evidence of age acceleration in schizophrenia: +1.20 years [-0.37, +2.76], underpowered.

</details>

<details>
<summary><b><a href="https://github.com/Aditya-galaxy/inverse-folding-benchmark">inverse-folding-benchmark</a></b>: how much of a protein's sequence can a network recover from its backbone?<br>31.7% once homologs are kept out. A random split said 64.8%, because the PDB repeats the same protein.</summary>

- A ProteinMPNN-style model trained on 231 X-ray structures from the PDB, split by sequence-similarity cluster and scored once on 60 held-out structures.
- Recovery 31.72% [28.3%, 35.5%], against 5.0% random, 9.4% for always guessing the commonest residue, and 55.7% for the published full-PDB weights.
- Under the earlier random split, 30 of 52 test structures shared more than half their 5-mers with a training structure, and 13 were identical. The cluster split has 0 of 60, and training recounts that leakage on every run.

</details>

<details>
<summary><b><a href="https://github.com/Aditya-galaxy/threat-state-decoding">threat-state-decoding</a></b>: can freezing and flight be decoded from prefrontal calcium activity?<br>Far less well than a naive pipeline reports: random frame splits inflate accuracy by 0.38 in all 7 mice.</summary>

- Public miniscope recordings from mouse prefrontal cortex (Reis et al., Dryad 2026, CC0): 13 sessions from 7 mice.
- Balanced accuracy 0.886 with random frame splits against 0.504 with contiguous time blocks (chance 0.33). Inflation 0.382 [0.331, 0.437], present in every mouse.
- The collapse falls on the states of interest: freezing recall 0.86 to 0.31, flight 0.91 to 0.37, while baseline barely moves.
- Still above a shifted-label null in 7 of 7 mice, so the signal is real but small. Distance to the threat is not linearly decodable here (R² -0.102 [-0.325, 0.104]).

</details>

<details>
<summary><b><a href="https://github.com/Aditya-galaxy/nuclei-shift">nuclei-shift</a></b>: does a cell segmentation model know when an image is unlike its training data?<br>The specialist model does, almost perfectly. The generalist stays confident while scoring zero.</summary>

- Cellpose 3 on BBBC038 (2018 Data Science Bowl, CC0), grouped into fluorescence, stained tissue and brightfield images.
- The nucleus model scores about zero on stained tissue and brightfield, where nuclei are dark on a bright background. Inverting bright images recovers 0.51 and 0.45.
- Its confidence flags its own failures with AUROC 0.996. The generalist cyto3 manages 0.712, and stays at 0.92 confidence on brightfield while scoring 0.004.
- Fine-tuning on up to 50 annotated images, with Cellpose's standard settings, does not catch up with the one-line fix.

</details>

<details>
<summary><b><a href="https://github.com/Aditya-galaxy/openvitals">openvitals</a></b>: do wearable sleep algorithms hold up on people and devices they weren't built on?<br>Kappa halves from 0.51 to 0.24 on a new cohort and wristband. Headline accuracy doesn't transfer.</summary>

- Heart-rate-only sleep staging (wake, light, deep, REM), tested on cohorts never seen in training.
- Kappa 0.51 [0.47, 0.56] on healthy adults with an Apple Watch and lab polysomnography; 0.24 [0.20, 0.27] on 100 sleep-lab patients, most with apnea, wearing an Empatica E4.
- Wrist HRV against ECG: 16% median nightly error, ranks people well (ρ 0.88), but reads about 28% high.
- A pip-installable command stages your own nights from Apple Health, Gadgetbridge or CSV. Not a medical device.

</details>

#### Open source

[openproblems-bio/openproblems#958](https://github.com/openproblems-bio/openproblems/pull/958): report which control defines the top of each metric's scale (open).

#### Work

Software Development Engineer Intern at **Matter** (2026): Built a distributed event streaming system in Rust and Python, peaking above 60K TPS. Contributed to backend product development and auth service, Java spring boot.

#### Tools

Python, Rust, C++, Java, SQL, JavaScript, Shell <br>
PyTorch, scikit-learn, Biopython, PyMOL, NumPy, pandas, matplotlib, SciPy <br>
Kafka, PostgreSQL <br>
Kubernetes, Docker, Azure, AWS, GCP
