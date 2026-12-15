# Changelog

This project uses [semantic versioning](https://semver.org/).

## Unreleased

- Rewrote the README in plainer sentences, with the import and setup steps numbered. The facts are unchanged.

## 0.1.0 (beta) — 15 December 2026

First public release of the data dictionary and empty database schema for the Uveal Melanoma Clinical Registry, from the Alberta Ocular Brachytherapy Program (AOBP). No patient data is included.

- `codebook.csv` has 105 variables across 11 forms. Variable names carry a form prefix (e.g., `patient_`, `brachy_`, `imaging_`).
- No patient-reported outcome measure is included. Users choose their own measures. `codebook.csv` and `schema.sql` contain no PROM or survey item, form, or wording. PROM-UM, EQ-5D-5L, VF-14, and CAHPS are not in this release.
- `schema.sql` defines 11 empty tables. Imaging, brachytherapy, enucleation, and metastasis are repeating tables.
- Corrected data dictionary labels: "Address", "positive", and the smoking-status text ("daily, Weekly").
- `LICENSE` is the Creative Commons Attribution 4.0 International legal text. Copyright stays in the README so the license file remains the standard text: Alberta Ocular Brachytherapy Program.
- The README adds a `sqlite3` example for loading the empty schema, a citation, and the AOBP contact and data-request links.
- Added `CONTRIBUTING.md`, `SECURITY.md`, and a GitHub issue template. The template warns contributors never to post patient data.
- Data files other than `codebook.csv` are ignored.
