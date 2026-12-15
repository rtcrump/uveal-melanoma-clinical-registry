# Contributing

This repository is the data dictionary and empty database schema for the Uveal Melanoma Clinical Registry. It contains no patient data.

## Propose a field change

Open an issue or a pull request.

- Name the field, code, or table, and say what it should say instead.
- Say what the field is for.
- Change `codebook.csv` and `schema.sql` together when a field is added, renamed, or removed. The empty schema should match the data dictionary.
- A corrected label is a patch, a new variable or form is a minor version, and a renamed or removed variable (or a changed code) is a major version once the registry reaches 1.0.0. Until then, names and codes may still change. See the versioning notes in the README.

## Never post patient data

Do not put patient data in issues, pull requests, commits, or comments. That includes names, health numbers, dates tied to a person, contact details, free-text clinical notes, and screenshots or exports of a chart.

If you are unsure whether something is patient data, leave it out.
