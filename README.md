# Prime Pattern Research

**Public research journal | Research lead: Shane A. Fortner**  
**Last public update: December 26, 2026**

Prime Pattern Research studies how mathematical relationships can be identified, evaluated, compared, and tested across complex systems. This repository publishes selected findings and high-level research methods. It is **not** the source-code repository for the underlying research software.

We investigate mathematical structure in areas including numerical computation, prime numbers, and physical systems. Our aim is to distinguish useful relationships from coincidence, quantify computational gains where they occur, and test whether findings generalize beyond their original examples.

> **Scientific status:** This is an ongoing experimental research program. We have not established a new fundamental law of physics, a theory of everything, or a new theorem about prime numbers.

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

Numbers above refer to controlled research runs, not independent external replication. See [Findings and limitations](FINDINGS.md).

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

## Research updates

The current emphasis is on numerical stability, missed-relationship analysis, memory/performance benchmarking, stronger reference solvers, and independent data. Longer-term areas include prime-number investigations and the search for relationships that connect behavior across different physical scales.

See the [public research outlook](PUBLIC_ROADMAP.md).

## Publication and intellectual-property policy

This is a **findings-only** repository. It deliberately does not include proprietary algorithms, implementation code, model-generation rules, internal research hypotheses not approved for disclosure, raw internal datasets, development instructions, private repository content, or security information.

The absence of publicly released code or raw data limits independent reproduction and is disclosed rather than concealed. Publication here is not a license to proprietary software or unpublished methods. No automatic mirroring from the private repository is permitted.

For questions and scientific discussion, use the repository's GitHub Issues feature if enabled.

**Research lead:** Shane A. Fortner
