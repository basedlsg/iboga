# Reproducing the Iboga judge qualification results

Use Python 3.11 or later and run these commands from the repository root. To use the exact files behind the archived findings, start from [commit `bb87eb1`](https://github.com/basedlsg/iboga/tree/bb87eb1b16432121b5e5859c15f4dd4bcd831c2f). The commands below write generated output to a temporary directory.

## Regenerate the synthetic set and check the harness

```bash
run_dir=$(mktemp -d)
python -m iboga_experiment.semantic_mutations --out-dir "$run_dir/mutation-set"
python -m iboga_experiment.judge_run --dry-run --mode whole --seed 7 --out "$run_dir/whole.json"
python -m iboga_experiment.judge_run --dry-run --mode rule --seed 7 --out "$run_dir/rule.json"
python -m reliability pilot --out "$run_dir/pilot.json"
python -m grimoire audit-stages
```

The generator writes 109 model-visible examples and a separate answer key with 91 defective cases and 18 controls. Keep the key out of the judge input. The two dry runs check prompt construction and scoring with a local stub. The deterministic pilot checks the workflow on four reference cases. These commands use no model provider.

To run the repository’s tests in an environment with `pytest` installed, use `python -m pytest -q`.

## Recount the saved model verdicts

The historical Bedrock Mantle runs used seed 7 and returned 109 verdicts in each of the four cells. Recompute the rates from those verdicts with the standard library.

```bash
python - <<'PY'
import json
from pathlib import Path

for model in ('glm-4.7-flash', 'glm-5'):
    for mode, suffix in (('whole', ''), ('rule', '-rule')):
        path = Path('results') / f'judge-qualification-{model}{suffix}.json'
        records = json.loads(path.read_text(encoding='utf-8'))['records']
        defective = [row for row in records if row['is_defective']]
        controls = [row for row in records if not row['is_defective']]
        approved = sum(row['verdict'] == 'approve' for row in defective)
        rejected = sum(row['verdict'] == 'reject' for row in controls)
        print(f'{model} {mode}: {approved}/{len(defective)} defective approved, '
              f'{rejected}/{len(controls)} controls rejected')
PY
```

```text
glm-4.7-flash whole: 52/91 defective approved, 2/18 controls rejected
glm-4.7-flash rule: 15/91 defective approved, 10/18 controls rejected
glm-5 whole: 42/91 defective approved, 3/18 controls rejected
glm-5 rule: 18/91 defective approved, 5/18 controls rejected
```

The recount verifies the reported totals against the archived responses. Collecting new model responses requires a separate live run with provider access. The [qualification report](../results/JUDGE-QUALIFICATION-FINDINGS.md) documents the model identifiers, intervals, harness changes and the unavailable fifth configuration.
