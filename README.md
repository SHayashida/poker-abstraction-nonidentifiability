# Abstraction Contracts and Sharp Bounds on Exploitability

Reproduction materials for working paper version 2, dated December 12, 2026. The paper is associated with [SSRN abstract 6842485](https://doi.org/10.2139/ssrn.6842485). The paper cites the versioned GitHub tag `v2`.

## Running the audits

From the root of the checked-out tag, use Python 3.9 or newer for the first four commands.

```sh
python3 -B scripts/verify_exploitability_bounds.py
python3 -B experiments/exploitability_bounds/audit_leduc_river.py
python3 -B experiments/exploitability_bounds/audit_leduc_river.py --matched
python3 -B experiments/exploitability_bounds/audit_leduc_river.py --reverse
```

The results are JSON. Compare them with `exact_checks.json` and the three `*_audit.json` files under `results/exploitability_bounds/`. Those files also record the hashes of the frozen reports used by the evaluator. The `--matched` and `--reverse` options respectively retain the three-chip and two-chip opening.

The auxiliary opening-support checks require NumPy and SciPy. The supplied runs used Python 3.12.5, NumPy 1.26.4, and SciPy 1.13.1.

```sh
python3 -B experiments/exploitability_bounds/audit_leduc_river.py --matched --opening-support
python3 -B experiments/exploitability_bounds/audit_leduc_river.py --reverse --opening-support
```

These checks solve the abstract-game support LPs and verify rational primal and dual certificates. The archived certificates are the two `*_support.json` files. For reproduction, use the supplied frozen reports. The optional `--solve-report` mode generates a report, and different solvers can select different equilibria or certificates.

## Evidence and licensing

- [Claim-to-evidence index](evidence/exploitability_bounds/claims.yml).
- [Proofs and model](papers/exploitability_bounds/core_results.md).
- [Pilot protocol and results](docs/exploitability_bounds/leduc_river_pilot.md).
- [Matched comparison and applicability checks](docs/exploitability_bounds/leduc_river_matched.md).
- [Frozen strategy reports, observed values, and certificates](results/exploitability_bounds/).

Source code is provided under MIT. Paper text, documentation, and reproducibility data are provided under CC BY 4.0. See [LICENSE](LICENSE).
