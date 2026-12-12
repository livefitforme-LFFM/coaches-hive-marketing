# Changelog

All notable changes to the Coaches Hive Marketing distribution.

## 1.0.0 - 2026-12-12

- First Coaches Hive release, lesson 4.4 Your AI Marketing Employee. Built from the Hermes Marketing
  Agent 1.1.0 by Taki Wong / TakiGPT AI Inc. (https://github.com/takiw3/hermes-marketing-agent, MIT).
- Unchanged from upstream: the 17 skills in `skills/marketing-core/`, the four
  shared templates (task brief, result handoff, approval request, business
  profile), the 18 behavior evals, the examples, `scripts/validate.py`,
  `scripts/test_install.sh` and `scripts/run_evals.py`. The upstream GitHub
  Actions workflow is not shipped; run `scripts/validate.py` before pushing.
- Coaches Hive wiring: the employee reports to the **Chief of Staff** (Module 2,
  lesson 2.3, profile `chief-of-staff`) with the `REPORT TO CHIEF OF STAFF`
  block; the team roster is Chief of Staff, Executive Assistant, Setter, VA,
  Sales, Marketing; hand-backs name those teammates.
- Reads the coach's second brain (Module 3) at `~/second-brain` first, and
  builds `local/business-profile.md` from it. Added `skills/coaching-hive/`
  (`second-brain-check`, `report-to-chief-of-staff`),
  `templates/report-to-chief-of-staff.md` and `share-brain.sh`.
- `config.yaml` adds `terminal.home_mode: profile` so the profile reads its own
  home, where the second brain is linked.
