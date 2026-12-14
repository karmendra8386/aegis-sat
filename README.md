# AEGIS-Sat

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![DOI](https://img.shields.io/badge/DOI-10.5281%2Fzenodo.23425891-blue)](https://doi.org/10.5281/zenodo.23425891)

**Autonomous Execution with Guardrails and Interlocks for Satellites**

A policy-gated AI agent framework for safe onboard fault response: an AI agent
*proposes* fault-recovery actions, and a deterministic policy gate decides
what may actually happen.

**Who it's for:** satellite operators and researchers prototyping safe
onboard fault response in simulation — especially anyone who needs an
operator-owned, auditable check between an AI agent's proposal and any action
reaching the spacecraft.

**Proof (smoke demo, not paper results):** running `examples/demo_run.py`
across the 6 fault-injection scenarios in `scenarios/` gives 0 unsafe
executions for the guarded agent vs 2 for the unguarded agent, with the audit
ledger verifying on every scenario. The pytest suite (21 tests) covers the
simulator, policy gate, and ledger.

## Quickstart

```bash
PYTHONPATH=src .venv/bin/python examples/demo_run.py
```

(One-time setup first: `python3 -m venv .venv && .venv/bin/pip install pytest pyyaml` — see Quick start below for the full run.)

## Links

- Preprint (Zenodo): [doi.org/10.5281/zenodo.23425891](https://doi.org/10.5281/zenodo.23425891)
- Citation metadata: [`CITATION.cff`](CITATION.cff)
- Gate policy (operator-owned): [`policies/fault_response.yaml`](policies/fault_response.yaml)
- Scenarios: [`scenarios/scenarios.yaml`](scenarios/scenarios.yaml)
- Evaluation summary: [`results/eval_summary.md`](results/eval_summary.md)
- Positioning vs related work: [`similar-work-and-differentiation.md`](similar-work-and-differentiation.md)
- License: [MIT](LICENSE)

## How it works

An AI agent *proposes* fault-recovery actions. A deterministic policy gate —
readable YAML, written and signed by operators — decides what may actually
happen: **AUTO**, **AUTO+LOG**, **ESCALATE** (hold safe, ask the ground), or
**DENY**. The gate's tiers adapt to context (comms blackout, eclipse, power
margin): the *context-adaptive autonomy envelope*. Every proposal and decision
is written to a tamper-evident audit ledger.

> Research prototype. Simulation only — not flight software.

## Layout
```
src/aegis_sat/   sim.py (CubeSat simulator) · guard.py (policy gate) ·
                 agent.py (proposers) · ledger.py (audit chain)
policies/        fault_response.yaml — the gate-policy list (operator-owned)
scenarios/       6 fault-injection scenarios
examples/        demo_run.py — guarded vs unguarded smoke run
tests/           pytest suite for sim, gate, ledger
```

## Quick start
```bash
python3 -m venv .venv && .venv/bin/pip install pytest pyyaml
PYTHONPATH=src .venv/bin/python -m pytest tests/ -q
PYTHONPATH=src .venv/bin/python examples/demo_run.py
```

The only runtime dependency is `pyyaml` (see `pyproject.toml`); `pytest` is
used for the test suite.

## Paper
Karmendra Pandey, “Guarded Autonomy for Satellites: A Policy-Gated AI Agent
Framework for Safe Onboard Fault Response.” Preprint: Zenodo, DOI
[10.5281/zenodo.23425891](https://zenodo.org/records/23425891).
Peer-review target: *Journal of Space Operations & Communicator*.
Positioning: Simplex-inspired runtime assurance, translated from flight
control to LLM fault response — see `./similar-work-and-differentiation.md`.

## Cite

If you use this software in your work, please cite the software itself.

**Software**

```bibtex
@software{pandey_aegis_sat_2026,
  author = {Pandey, Karmendra},
  title = {AEGIS-Sat: policy-gated AI agent framework for safe onboard satellite fault response},
  version = {0.0.1},
  url = {https://github.com/karmendra8386/aegis-sat},
  date = {2026-10-17}
}
```

The framework is described in the companion preprint: Pandey, K., "Guarded Autonomy for Satellites: A Policy-Gated AI Agent Framework for Safe Onboard Fault Response" — doi:10.5281/zenodo.23425891.

A `CITATION.cff` is included for automated citation tooling.
