# Public testing standards

**Scope:** A description of how we assess research claims. This is not a specification of the private research system.

## Evaluation protocol

### 1. Define the question

Each study distinguishes the intended claim from assumptions, known constraints, and possible outcomes that would count against it. A successful fit to constructed examples does not establish a general principle.

### 2. Keep comparisons fair

When comparing methods, use the same task, source observations, acceptance criteria, and test population. Report relevant differences in solver settings and computing environment. Conventional methods are important baselines; faster execution against one unoptimized baseline is not universal superiority.

### 3. Separate development and evaluation data

Design and tuning data must be distinguished from held-out data. Reusing held-out data for method selection weakens its independence; any subsequent claim must say so.

### 4. Evaluate correctness and uncertainty

Document where a method selects a unique answer, retains multiple answers, abstains, or rejects an explanation. False certainty is a separate failure from failure to provide a conclusion. Preserve cases in which the known relationship is not retained.

### 5. Assess performance honestly

Record actual elapsed time, sample sizes, candidate counts, and relevant resource measurements. Where possible, repeat timing tests, vary execution order, and compare memory consumption. Results can change with CPU, dependencies, numerical libraries, problem conditioning, and implementation quality.

### 6. Investigate numerical sensitivity

Compare results under controlled tolerance rules. Log differences even if final conclusions agree. For example, the Physics 26E reproduction yielded 10 of 720 arrays outside its specified comparison tolerance; the cause remains unresolved.

### 7. Retain unfavorable results

Negative findings, counterexamples, ambiguity, out-of-scope tests, and incomplete benchmarks are part of the research record. A no-improvement result can still be useful evidence.

### 8. Preserve and disclose responsibly

The private archive retains working material, research history, versioned outcomes, and checksums. Only non-sensitive summaries approved for public disclosure appear here. Public descriptions cannot by themselves provide full reproducibility when source code and input data are withheld.

## Evidence labels

- **Reported:** Documented in a prior study or research record; not independently rerun in the cited context.
- **Locally reproduced:** Rerun in a controlled computing environment with recorded outcomes.
- **Independently replicated:** Verified by researchers independent of the original development team.
- **Proven:** Established by a mathematical proof that withstands review; empirical tests alone do not qualify.

At present, the findings listed in this public repository should **not** be treated as independently replicated or new mathematical proofs.

## Interpretation of the new public results

External-source observations and independent replication are distinct evidence categories. Public datasets can support an external-data evaluation without their authors endorsing or reproducing our results. A model that fits a full reference dataset may nevertheless be rejected on held-out observations; both outcomes should be reported. Comparisons with different statistical objectives are reported separately from equivalent-task speed comparisons. Locally repeated scientific outputs do not remove the need for independent replication, and a failed acceptance condition remains open until prospectively validated.
