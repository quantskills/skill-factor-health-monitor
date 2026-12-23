[简体中文](README.md) | English

> **LiangShuYuan (量枢院) Community Contribution** · Contributor: **Duzey** · Program: Cohort 3 (LSY-03) (`TS-LSY03-008`)  
> [LiangShuYuan](https://lsy.quant789.com/) is an AI quantitative research co-creation community in the PandaAI ecosystem (independent of and not subordinate to QuantSkills). Full community showcase: [quantskills/LiangShuYuan](https://github.com/quantskills/LiangShuYuan).

# Factor Health Monitor & Dynamic Rebalance Skill

A calendar-time quantitative factor monitoring toolkit that tracks 20-, 60-, and 120-day cross-sectional IC/IR alongside negative CUSUM change-point detection and Kalman-filtered posterior IC estimates. It produces factor health scores, decay probabilities, green/yellow/red alert flags, and suggested weight-scaling factors.

## Key Highlights

- Combines multi-horizon rolling IC/IR with negative CUSUM and Kalman state-space estimation (`scripts/factor_health.py`).
- Produces structured health scores, traffic-light alerts, and conservative weight-scaling multipliers.
- Ships with synthetic demo generator (`scripts/make_demo_data.py`), methodology docs, real validation notes, and pytest tests.

## Entrypoint & Repository Layout

- **Canonical Declaration**: [`SKILL.md`](SKILL.md)
- **Primary Chinese Documentation**: [`README.md`](README.md)

### Top-Level Files & Directories

- `agents/`
- `references/`
- `scripts/`
- `tests/`
- `.gitignore`
- `LICENSE`
- `pyproject.toml`
- `README.en.md`
- `README.md`
- `requirements.txt`
- `SKILL.md`

## Multi-Runtime Compatibility

| Runtime | Entrypoint | Notes |
|---|---|---|
| Claude Code | `SKILL.md` | Load the root declaration and inspect local docs/scripts |
| Codex | `SKILL.md` | Use root declaration and scripts for reproducible execution |
| Cursor | `SKILL.md` | Reference root declaration alongside repository workflows |
| Hermes | `SKILL.md` | Portable root declaration with explicit risk boundaries |
| OpenClaw | `SKILL.md` | Invoked by declared catalog category and workflow stage |

## Quant Risk & Methodological Boundaries

- **Data Source**: Caller-provided long-format cross-sectional factor and forward-return panels (`references/data-contract.md`); synthetic demo generator included.
- **Assumptions**: Cross-sectional rank IC sequences exhibit locally smooth mean shifts detectable via Kalman state dynamics and CUSUM statistics.
- **Parameters**: Rolling IC windows (20/60/120 trading days), CUSUM drift/threshold settings, Kalman process/observation noise, and alert cutoffs.
- **Limitations**: A red alert indicates statistical evidence favoring temporary down-weighting review, not mathematical proof of permanent alpha extinction.
- **Risk Boundary**: Monitoring signals do not directly execute portfolio trades; false alarms during cyclical factor drawdowns can cause whipsaw if automated blindly.

## Community Project Status & Disclaimer

- **Research & Education Only**: This repository is published strictly for quantitative research and education. It **does not constitute investment advice**, a solicitation, or a guarantee of future returns.
- **Community Project**: This is an independent community contribution from LiangShuYuan member **Duzey** to the QuantSkills catalog (`maintainer_type: community`, `validation_level: listed`). It does not claim official QuantSkills verification or endorsement.
- **Third-Party Data**: Any external data accessed via PandaData or public sources remains subject to the respective provider's terms of use.

## License

This repository is licensed under the [GNU General Public License v3.0 only (GPL-3.0-only)](LICENSE).
