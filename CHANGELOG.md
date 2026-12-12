# Changelog

All notable changes to the Coaches Hive Marketing distribution.

## 1.2.0 - 2026-12-12

- New teammate: **Social Media** (`social-media`, lesson 4.6, repository
  `coaches-hive-social-media`). Added to the roster, the team tables and the
  `hand to a teammate` line. Marketing hands organic social ideation, scripts,
  hooks, filming briefs, video editing, platform packaging, social performance
  analysis and creator coaching to Social Media, and keeps campaign themes,
  positioning and the approved claims list.

## 1.1.0 - 2026-12-12

- New teammate: **Developer** (`developer`, lesson 4.5, repository
  `coaches-hive-developer`). Added to the roster, the team tables and the
  `hand to a teammate` line. Marketing hands website changes, tracking
  implementation, landing-page builds and tools to the Developer.

## 1.0.0 - 2026-12-12

- First Coaches Hive release, lesson 4.4 Your AI Marketing Employee.
- 17 marketing skills in `skills/marketing-core/`, four shared templates (task
  brief, result handoff, approval request, business profile), 18 behavior
  evals, examples, `scripts/validate.py`, `scripts/test_install.sh` and
  `scripts/run_evals.py`. Run `scripts/validate.py` before pushing.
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
