# Selected findings and limitations

**Public status as of December 27, 2026.** These are limited summaries of documented research, not a disclosure of proprietary models or software.

## Physics 26E: shared numerical evaluation

A controlled synthetic benchmark compared three approaches for evaluating candidate mathematical explanations. The original research package was preserved, then executed in a second local environment.

### Reproduction summary

| Measurement | Reproduction |
| --- | ---: |
| Synthetic systems | 240 |
| Agreement on scientific decisions | 240/240 |
| True in-grammar relationships retained | 188/192 |
| Incorrect unique conclusions observed | 0 |
| Peak speedup vs tested grouped-QR implementation | 7.18× |
| Array comparisons exactly equal | 479/720 |
| Additional arrays within set tolerance | 231/720 |
| Arrays outside set tolerance | 10/720 |

Across six candidate populations from 10 to 18,336, the shared-calculation implementation used less measured evaluation time than the two comparator implementations. At the largest population it took approximately 215 milliseconds versus 1,403 milliseconds for the tested grouped-QR implementation. These figures are specific to the local single-threaded benchmark and exclude any broader application overhead not included in that timing procedure.

The scientific decision rows matched the original run despite a change in NumPy version. Some underlying floating-point arrays differed; 10 exceeded the selected tolerance. Four true relationships were not retained. Neither discrepancy is hidden or treated as solved.

**What this establishes:** A useful local demonstration of computational reuse with unchanged decisions on this synthetic task.

**What it does not establish:** A new law of nature; general-purpose discovery of unknown physical principles; superiority to all optimized solvers; accuracy on real-world observational data; independence from experimental design; or integration gains in unrelated software.

## Physics 26D: grouped evaluation

Reported controlled synthetic comparisons retained the same decision outcomes while reducing time spent evaluating collections of mathematical candidates. The method used established numerical mathematics. Performance results depend on the selected implementation, task and computational environment. This is a computational-method finding, not a physical theory.

## Physics 26C2: uncertainty and competing explanations

A synthetic research stage emphasized retaining multiple candidate explanations when observations were insufficient for a unique conclusion. The procedure reported zero incorrect unique conclusions in its 240-case evaluation. This is an empirical result under specified simulated conditions, not a universal guarantee or formal statistical coverage theorem.

## Prime-number investigations

Earlier experiments tested modular restrictions, grouping, and wave-related descriptions of arithmetic structure. Grouping certain calculations improved selected timings, but did not introduce new information that improved individual prime predictions in those tests. These results must not be portrayed as a discovered prime-generating law. Further testing against strong established prime algorithms and independent ranges remains necessary.

## Cross-scale and unification investigations

An exploratory synthetic experiment recovered a **previously known** governing mathematical constraint from constructed data. It showed that a constrained search can recover an imposed relationship; it did not demonstrate a new law of physics or a unification of micro- and macroscopic phenomena.


## Physics 26E1: numerical stability

| Measurement | Result |
| --- | ---: |
| Synthetic systems | 64 |
| Matching decisions | 64/64 |
| In-grammar true relationships retained | 55/56 |
| Incorrect unique conclusions | 0 |
| Numerical solver failures in tested approach | 0 |
| Evaluation speedup vs individual reference, first run / replay | 7.26× / 6.79× |

Both research-environment executions yielded matching scientific outputs. One true relationship was not retained. Timing excludes data generation and input/output. This was a bounded synthetic pilot, not a claim about all numerical solvers.

## Physics 26E2: noise, outliers and missing observations

72 synthetic systems, 56 with a specified true candidate relationship.

| Measurement | Ordinary least-squares comparison | Alternative statistical evaluation |
| --- | ---: | ---: |
| True relationships retained | 41/56 | 55/56 |
| Incorrect unique conclusions | 0 | 0 |
| Unique conclusions supported by holdout | 38 | 46 |
| Outlier-only cases retaining truth | 1/8 | 8/8 |
| Combined outliers and missing observations retaining truth | 1/8 | 7/8 |
| Candidate retained in 16 changing-relationship or outside-model cases | 0/16 | 0/16 |

The alternative evaluation was substantially slower, and the statistical criteria differ; the results are not an equivalent-objective speed comparison. One true relationship remained unrecovered. Scientific outputs matched across two executions in the research environment.

## Physics 26E3: matched-task numerical comparison

Six tested numerical approaches agreed on all 142 system-level decisions; each retained 102/118 in-grammar truths, recorded zero incorrect unique conclusions and had zero solver failures. This was a re-analysis of preserved observations, not a newly held-out test.

For two systems with 4,560 candidate equations each:

| Measurement | First execution | Replay |
| --- | ---: | ---: |
| Fastest tested approach | 4.10 ms | 5.33 ms |
| Next-fastest tested approach | 14.06 ms | 13.33 ms |
| Individual least-squares reference | 125.62 ms | 116.12 ms |
| Speedup vs next-fastest tested approach | 3.43× | 2.50× |

The reported elapsed time covers candidate fitting, validation and decisions on prepared observations; it excludes loading data and generating candidates. Sixteen specified true relationships were not retained. Larger-size cases were few. This is not an end-to-end symbolic-discovery result, nor a comparison against every optimized solver. Broader symbolic-regression comparisons and memory benchmarks remain pending.

## Physics 26E4: externally sourced scientific observations

| Source | Observations tested | Result |
| --- | ---: | --- |
| Selected AI Feynman published synthetic examples | 3 × 256 | 3/3 published relationships retained and supported on holdout |
| NIST Pontius load-cell calibration | 40 measured observations | Published reference model retained |
| NIST Norris ozone-monitor calibration | 36 measured observations | Published reference model not retained; both tested approaches abstained |

Both measured datasets' published reference-model coefficients were reproduced within the predetermined numerical tolerance in a separate full-data fit. In the Norris evaluation, validation mean squared error was 1.28175 against the predetermined acceptance threshold of 1.08414; the held-out mean squared error was 0.56424. This is a failed reference-retention test, not an incorrect unique conclusion. No retrospective threshold alteration was made to the original experiment.

The external-data acceptance gate **did not pass** (1/2 measured reference models retained). The three equation datasets are small, selected synthetic examples from the public AI Feynman research program, not the entire benchmark, and the known relationships were represented within the test's bounded candidate space. The measured observations are from public NIST reference datasets. These are external sources, not independent replication of our research by their authors.

Public source references: [AI Feynman publication](https://doi.org/10.1126/sciadv.aay2631); NIST Statistical Reference Datasets [Pontius](https://itl.nist.gov/div898/strd/lls/data/Pontius.shtml) and [Norris](https://itl.nist.gov/div898/strd/lls/data/Norris.shtml).

## Physics 26E4R: prospective uncertainty-calibration pilot

600 new synthetic systems were evaluated. Selected aggregate outcomes:

| Measurement | Earlier comparison | Alternative evaluation |
| --- | ---: | ---: |
| True relationships retained, 300 matched-noise systems | 277/300 | 291/300 |
| Incorrect unique conclusions, matched-noise systems | 6 | 0 |
| Strong outside-model/changing-relationship cases retaining any viable candidate | 98/200 | 0/200 |
| True relationships retained, 100 calibration-mismatch systems | 0/100 | 0/100 |

The alternative passed the prespecified matched-noise synthetic acceptance criteria, but the calibration-mismatch condition produced abstention rather than true-relationship retention. The original external-data failure has not been cleared. Further externally measured validation is necessary. The result is conditional on the test assumptions; it does not establish general robustness or universal statistical guarantees.

## Verification status for the December 2026 additions

The new experimental results were each executed twice in the research environment, and their preserved scientific outputs and data integrity were verified. These are local reproductions, not independent replication by outside researchers. Independent reproduction on a separate owner computer is still pending for these additions. Source code, internal datasets and implementation details remain private.

## Research policy

We report observed successes alongside limitations, missed cases, alternate explanations, numerical sensitivity, and failed generalization. Additional implementation details and source datasets are withheld pending disclosure review; this limits public reproducibility.


## December 27, 2026 — Relationships, aggregation and measurement uncertainty

**Research lead: Shane A. Fortner**

Recent controlled mathematical experiments produced the following findings:

- Aggregating information can introduce apparent relationships absent from the underlying system. In one synthetic study, 53 of 1,109 tested partitions introduced unsupported comparabilities; 242 produced cyclic aggregate structures. These categories may overlap.
- In a synthetic density-estimation study, mean relative error was 3.73% across 200 systems under calibrated conditions.
- Agreement between measurements is not sufficient to establish accuracy. In a separate stress study, 240 of 240 individual calibration disturbances were detected, but all 120 shared-disturbance cases produced apparently consistent estimates whose uncertainty intervals missed the true value.
- In 64 synthetic overlapping-system cases, mean relative estimation error was 2.05% with overlap accounted for, versus 10.24% when shared observations were double-counted.

These findings concern controlled mathematical models, not newly measured physical phenomena. Physical validation remains unresolved; available published measurements were insufficient to establish the proposed physical quantities. No new fundamental physical law, theory of everything, or prime-number theorem has been established. Research-environment repeat testing is not independent external replication. Proprietary methods, unpublished hypotheses, source code and internal evidence remain private, limiting independent reproduction.
