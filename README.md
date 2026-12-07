## Aditya Kumar

Software Engineer and Researcher. I build systems that act on evidence, and I care most about measuring whether they are right.

---

### Research

Each repository is one question, with the data, code and the checks behind the answer.

**[clock-reporting-audit](https://github.com/Aditya-galaxy/clock-reporting-audit)**: when a trial measures several epigenetic clocks, does the one that moved reach the abstract?
Yes. Across about 54 publications, 77% of significant clock results reach the title or abstract against 32% of null ones (OR 6.35). Pre-registered.

**[openproblems-control-scale](https://github.com/Aditya-galaxy/openproblems-control-scale)**: in a CZI-funded single-cell benchmark, can a control that does nothing define the top of the score scale?
Pre-registered, analysis not yet run. The platform's quality control never checks which control sets the ceiling; the check is proposed upstream in [openproblems#958](https://github.com/openproblems-bio/openproblems/pull/958).

**[gb1-fitness](https://github.com/Aditya-galaxy/gb1-fitness)**: can a model trained on simple protein variants predict complex ones, and does it know when it is wrong?
It can't, and it doesn't: ensemble uncertainty carries no signal exactly when the model is extrapolating.

**[epigenetic-clock](https://github.com/Aditya-galaxy/epigenetic-clock)**: an epigenetic clock reads an outside cohort six years too old. Is that a transfer failure?
No. The same bias appears inside its own training cohort at the young ages the test cohort is made of.

**[inverse-folding-benchmark](https://github.com/Aditya-galaxy/inverse-folding-benchmark)**: how much of a protein's sequence can a network recover from its backbone?
31.7% once homologs are kept out. A random split said 64.8%, because the PDB repeats the same protein.

**[threat-state-decoding](https://github.com/Aditya-galaxy/threat-state-decoding)**: can freezing and flight be decoded from prefrontal calcium activity?
Far less well than a naive pipeline reports: random frame splits inflate accuracy by 0.38 in all 7 mice.

**[nuclei-shift](https://github.com/Aditya-galaxy/nuclei-shift)**: does a cell segmentation model know when an image is unlike its training data?
The specialist model does, almost perfectly. The generalist stays confident while scoring zero.

**[openvitals](https://github.com/Aditya-galaxy/openvitals)**: do wearable sleep algorithms hold up on people and devices they weren't built on?
Kappa halves from 0.51 to 0.24 on a new cohort and wristband. Headline accuracy doesn't transfer.

#### Open source

[openproblems-bio/openproblems#958](https://github.com/openproblems-bio/openproblems/pull/958): report which control defines the top of each metric's scale (open).

#### Work

Software Development Engineer Intern at **Matter** (2026): Built a distributed event streaming system in Rust and Python, peaking above 60K TPS. Contributed to backend product development and auth service, Java spring boot.

#### Tools

Python, Rust, C++, Java, SQL, JavaScript, Shell <br>
PyTorch, scikit-learn, Biopython, PyMOL, NumPy, pandas, matplotlib, SciPy <br>
Kafka, PostgreSQL <br>
Kubernetes, Docker, Azure, AWS, GCP
