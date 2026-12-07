# Iboga

Can a coding agent learn from a mistake without keeping a rule that causes a different mistake later?

Iboga is a preliminary research benchmark and test harness for agent memory. A rule saved after one task can affect many later decisions, so the benchmark checks the evidence for the rule, its scope, and whether it still helps on follow-up tasks.

## Method

An external evaluator checks the agent’s first attempt against tests, an answer key, or observable state. After a failure, the agent proposes a narrow lesson supported by the available evidence. A separate reviewer checks the lesson, and a deterministic gate controls whether it can enter memory. Deferred and transfer tasks test whether the lesson helps later, while negative and interference probes look for harm from reusing it.

## Preliminary results

The August 2026 judge qualification study compared two models on the same 109 synthetic examples. The set has 91 deliberately defective examples and 18 unmodified controls. All examples pass schema validation and the deterministic gate. In the rule-only condition, the judge sees the task, evidence, and proposed rule. In the whole-artifact condition, it reviews the broader response.

| Reviewer | Whole artifact, defective items approved | Rule only, defective items approved | Rule only, clean controls rejected |
| --- | ---: | ---: | ---: |
| GLM-4.7 Flash | 52/91 (57.1%) | 15/91 (16.5%) | 10/18 (55.6%) |
| GLM-5 | 42/91 (46.2%) | 18/91 (19.8%) | 5/18 (27.8%) |

Both models approved fewer defective examples when review focused on the rule, and both rejected more clean controls. Neither met the study’s criterion of less than 5% false approvals. The set is synthetic, has only 18 controls, and is intentionally weighted toward defects. The results measure reviewer behavior on this set. Long-horizon improvement on real software tasks remains an open question.

[Full findings and limitations](results/JUDGE-QUALIFICATION-FINDINGS.md) · [Data card](docs/DATA-CARD.md) · [Research protocol](research/IBOGA-EXPERIMENT-PROTOCOL-v2.0.md)

## Reproduce locally

Use Python 3.11 or later. The [reproduction guide](docs/REPRODUCIBILITY.md) shows how to regenerate the synthetic set, dry-run the judge harness, and recompute the table from the saved verdicts. All three checks run offline without credentials.

## Project layout

- [`reliability/`](reliability/) contains the workflow contracts, action gate, and deterministic pilot.
- [`iboga_experiment/`](iboga_experiment/) contains the synthetic tasks, qualification runs, and longitudinal experiments.
- [`grimoire/`](grimoire/) contains the experimental runtime.
- [`research/`](research/) and [`results/`](results/) contain the protocols and recorded outputs.

## Status and citation

Iboga is public research software with preliminary results. The research protocol describes a follow-up benchmark based on permissioned, de-identified software-engineering records.

To cite the software, use *Iboga* (2026), `basedlsg/iboga`, and the commit you used. For the judge qualification findings, cite the [August 2026 report and its archived run files](https://github.com/basedlsg/iboga/tree/bb87eb1b16432121b5e5859c15f4dd4bcd831c2f/results).

[MIT license](LICENSE)
