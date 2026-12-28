# Prime Pattern Research

**Public research journal | Research lead: Shane A. Fortner**  
**Last public update: December 27, 2026**

Prime Pattern Research studies how mathematical relationships can be identified, evaluated, compared, and tested across complex systems. This repository publishes selected findings and general research standards. It is **not** the source-code repository for the underlying research software.

We investigate mathematical structure in areas including numerical computation, prime numbers, and physical systems. Our aim is to distinguish useful relationships from coincidence, quantify computational gains where they occur, and test whether findings generalize beyond their original examples.

> **Scientific status:** This is an ongoing experimental research program. We have not established a new fundamental law of physics, a theory of everything, or a new theorem about prime numbers.

## Primary research objectives

Our two primary objectives are the search for a unified physical theory and the discovery of underlying prime-number patterns. Computational improvements support these investigations.

Read the [expanded December 27 research findings](RESEARCH_RESULTS_2026_12_27.md), including quantitative results, negative findings and limitations.

## What we are doing

- **Computational research:** Compare alternative ways to evaluate families of mathematical models, recording accuracy and measured resource use.
- **Relationship discovery:** Test whether candidate relationships remain valid on independent observations, and preserve multiple plausible explanations when evidence does not distinguish them.
- **Prime-number research:** Examine patterns and predictive methods using independent number ranges and conventional algorithms as baselines. Any apparent structure must survive out-of-sample and counterexample testing.
- **Cross-domain research:** Investigate whether mathematical findings in one class of systems also apply to other classes. Shared equations alone do not establish a shared physical cause.

Research questions are not presented as proven discoveries.

## Selected experimental results

| Research series | Public result | Qualification |
| --- | --- | --- |
| **Physics 26C2 — competing explanations** | In a 240-case synthetic evaluation, no incorrect unique conclusions were reported by the candidate-retention procedure. | The model class and validation rule were supplied; this is not proof of a calibrated confidence guarantee. |
| **Physics 26D — grouped evaluation** | Controlled synthetic benchmarks reported identical decisions between grouped and individual evaluation and substantial reductions in evaluation time. | Standard numerical linear algebra; hardware, problem size, and baseline selection matter. |
| **Physics 26E — shared calculations** | A local reproduction of 240 synthetic systems matched the original scientific decision rows exactly. All tested methods agreed on decisions; 188 of 192 in-grammar truths were retained; no incorrect unique conclusion was recorded. | Four true relationships were missed. The result does not establish performance in a production application. |
| **Physics 26E — local performance** | On the reproduction computer, the shared-calculation approach was up to **7.18× faster than the tested grouped-QR baseline** over six candidate sizes (10–18,336). | Timings are specific to this benchmark and environment. Not a claim of superiority to all optimized numerical solvers. |
| **Physics 26E — numerical comparison** | Among 720 compared arrays, 479 were exactly equal, 231 passed the stated numerical tolerance, and 10 exceeded it; all scientific decisions remained unchanged. | Numerical discrepancies remain under investigation. |
| **Physics 26E1 — numerical stability** | 64/64 matching decisions; 55/56 in-grammar relationships retained; zero incorrect unique decisions. | Small synthetic pilot; one relationship missed. |
| **Physics 26E2 — imperfect observations** | Alternative evaluation retained 55/56 true relationships versus 41/56 for the ordinary least-squares comparison; zero incorrect unique conclusions for either. | 72 synthetic systems; the alternative took more time and used a different statistical criterion. |
| **Physics 26E3 — numerical comparison** | Six tested approaches agreed on all 142 decisions. At the largest tested workload, the fastest approach was 3.43× and 2.50× faster than the next-fastest tested approach in the two runs. | 102/118 truths retained; reused observations, two systems at the largest size, not full symbolic search. |
| **Physics 26E4 — external observations** | Three selected externally generated benchmark relationships were retained; one of two measured calibration reference models was retained. | Both published reference-model coefficient fits matched certified values; the external-data acceptance gate failed. |
| **Physics 26E4R — uncertainty calibration** | 291/300 matched-noise truths retained; zero wrong unique conclusions; no candidate retained in 200 strong outside-model or changing-relationship cases. | On 100 cases with a calibration mismatch, zero true relationships were retained. Synthetic pilot only; external-data gate remains unresolved. |

Numbers above refer to controlled research runs, including selected externally sourced observations, not independent replication by other researchers. See [Findings and limitations](FINDINGS.md).

## How tests are conducted

We maintain a private authoritative research archive and a separate public summary. Our general evaluation standards include:

1. Record the question, assumptions, candidate explanations, and relevant failure conditions **before interpreting results**.
2. Distinguish training/tuning observations from independent validation or held-out tests.
3. Compare against established baseline methods on the same tasks and inputs.
4. Measure decisions, false definitive claims, retention of plausible explanations, performance, and — where available — memory use.
5. Retain unsuccessful experiments, counterexamples, unresolved ambiguity, and numerical discrepancies.
6. Preserve version information, logs, results, and integrity checks in the private research archive.
7. Publish a limited factual summary only after review for accuracy and disclosure risk.

See [Testing standards](TESTING_METHODS.md). Reproducing our published findings independently may require additional disclosures that have not yet been authorized.

## December 26, 2026 — Advancing Mathematical Relationship Research

**Research lead: Shane A. Fortner**

Recent experiments have expanded our evaluation capabilities to workloads exceeding one million mathematical candidate pairs.

### Latest verified results

- More than 2.2 million candidate evaluations across four physical GPU benchmark runs.
- 100% agreement with reference decisions across those runs.
- Successful repeat testing and research evidence integrity verification.
- Comparative CPU and GPU testing demonstrated that performance depends on workload size and computing resources.

These are controlled benchmarks, not independent external replication. Timing scopes differ, and no universal performance advantage is claimed.

### Our broader research goals

Our goal is not simply to find patterns, but to discover the mathematical relationships that generate patterns, the relationships that govern those relationships, and the fundamental principles from which complex systems emerge.

Continuing research includes mathematical relationship discovery, prime-number patterns and distributions, relationships connecting microscopic and macroscopic systems, computational efficiency and scalability, and independent validation and uncertainty evaluation.

These findings represent controlled experimental progress, not proof of a new mathematical theorem or fundamental physical law. Proprietary software, algorithms, internal architecture and unpublished research methods remain private.


## December 27, 2026 — Relationships, aggregation and measurement uncertainty

**Research lead: Shane A. Fortner**

Recent controlled mathematical experiments produced the following findings:

- Aggregating information can introduce apparent relationships absent from the underlying system. In one synthetic study, 53 of 1,109 tested partitions introduced unsupported comparabilities; 242 produced cyclic aggregate structures. These categories may overlap.
- In a synthetic density-estimation study, mean relative error was 3.73% across 200 systems under calibrated conditions.
- Agreement between measurements is not sufficient to establish accuracy. In a separate stress study, 240 of 240 individual calibration disturbances were detected, but all 120 shared-disturbance cases produced apparently consistent estimates whose uncertainty intervals missed the true value.
- In 64 synthetic overlapping-system cases, mean relative estimation error was 2.05% with overlap accounted for, versus 10.24% when shared observations were double-counted.

These findings concern controlled mathematical models, not newly measured physical phenomena. Physical validation remains unresolved; available published measurements were insufficient to establish the proposed physical quantities. No new fundamental physical law, theory of everything, or prime-number theorem has been established. Research-environment repeat testing is not independent external replication. Proprietary methods, unpublished hypotheses, source code and internal evidence remain private, limiting independent reproduction.

## Research updates

The current emphasis is on resolving missed relationships when measurement conditions change, stronger reference comparisons, and validation with additional externally measured data. Initial resource and scaling studies have been conducted; broader validation remains pending. Longer-term areas include prime-number investigations and the search for relationships that connect behavior across different physical scales.

See the [public research outlook](PUBLIC_ROADMAP.md).

## Publication and intellectual-property policy

This is a **findings-only** repository. It deliberately does not include proprietary algorithms, implementation code, model-generation rules, internal research hypotheses not approved for disclosure, raw internal datasets, development instructions, private repository content, or security information.

The absence of publicly released code or raw data limits independent reproduction and is disclosed rather than concealed. Publication here is not a license to proprietary software or unpublished methods. No automatic mirroring from the private repository is permitted.

For questions and scientific discussion, use the repository's GitHub Issues feature if enabled.

**Research lead:** Shane A. Fortner
