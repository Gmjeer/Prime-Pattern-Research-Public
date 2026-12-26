# Selected findings and limitations

**Public status as of December 26, 2026.** These are limited summaries of documented research, not a disclosure of proprietary models or software.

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

## Research policy

We report observed successes alongside limitations, missed cases, alternate explanations, numerical sensitivity, and failed generalization. Additional implementation details and source datasets are withheld pending disclosure review; this limits public reproducibility.
