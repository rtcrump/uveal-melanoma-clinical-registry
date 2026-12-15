# Uveal Melanoma Clinical Registry

Version 0.1.0 (beta)

This repository holds the data dictionary and an empty database schema for the Uveal Melanoma Clinical Registry, from the Alberta Ocular Brachytherapy Program (AOBP). Together they describe what we record for each adult patient treated in the program. There's no patient data here.

Further information about the registry is on our lab site, [Ocular Oncology Outcomes Research](https://o3r.ca/uveal-melanoma-clinical-registry/).

We're sharing this because we believe in open science, and because we'd like to see more collaboration between institutions. If you're a clinical researcher who wants to work on the project or link data sets, get in touch. See [Contact](#contact).

## Files

`codebook.csv` is the data dictionary. It has 105 variables across 11 forms, with one variable per row. Each row gives the variable's form, field type, label, codes, validation, identifier flag, and branching logic. The data dictionary comes from the registry's REDCap project.

`schema.sql` is an empty SQLite database with one table per form. Every table is keyed on `studyid`. REDCap stores that key only on the patient form, but we've repeated it on every table so the schema works without REDCap. Coded answers are stored as text, and the codes are in the data dictionary. A checkbox can hold more than one code.

## Create an empty database

1. From this repository's directory, run the command below.

   ```bash
   sqlite3 registry.sqlite < schema.sql
   ```

2. The command creates `registry.sqlite` in the current directory. The database has 11 tables and no rows. The file is only a local database.
3. Don't commit it. `.gitignore` already skips database files.

## Tables

Seven of the 11 tables are one row per patient. Imaging, brachytherapy, enucleation, and metastasis can repeat, for example a second plaque or another set of images, so those tables add `redcap_repeat_instance` to the key.

```mermaid
erDiagram
    patient_information ||--o| participant_information : "one row"
    patient_information ||--o| tumor_location : "one row"
    patient_information ||--o| tumor_characteristics : "one row"
    patient_information ||--o| tfsom : "one row"
    patient_information ||--o| gep : "one row"
    patient_information ||--o| death : "one row"
    patient_information ||--o{ imaging : "repeats"
    patient_information ||--o{ brachytherapy : "repeats"
    patient_information ||--o{ enucleation : "repeats"
    patient_information ||--o{ metastatic : "repeats"

    patient_information {
        TEXT studyid PK
    }
    participant_information {
        TEXT studyid PK, FK
    }
    tumor_location {
        TEXT studyid PK, FK
    }
    tumor_characteristics {
        TEXT studyid PK, FK
    }
    tfsom {
        TEXT studyid PK, FK
    }
    gep {
        TEXT studyid PK, FK
    }
    death {
        TEXT studyid PK, FK
    }
    imaging {
        TEXT studyid PK, FK
        INTEGER redcap_repeat_instance PK
    }
    brachytherapy {
        TEXT studyid PK, FK
        INTEGER redcap_repeat_instance PK
    }
    enucleation {
        TEXT studyid PK, FK
        INTEGER redcap_repeat_instance PK
    }
    metastatic {
        TEXT studyid PK, FK
        INTEGER redcap_repeat_instance PK
    }
```

| Table | Variables |
|---|---|
| `patient_information` | 12 |
| `participant_information` | 4 |
| `tumor_location` | 9 |
| `tumor_characteristics` | 11 |
| `imaging` | 7 |
| `tfsom` | 8 |
| `gep` | 6 |
| `brachytherapy` | 39 |
| `enucleation` | 3 |
| `metastatic` | 3 |
| `death` | 3 |

`studyid` is counted once, on `patient_information`. The copies on the other tables and the `redcap_repeat_instance` column aren't counted.

The data dictionary flags 19 columns as identifiers. They cover names, the health number, date of birth, contact details, the Castle ID, and the dates of imaging, GEP testing, plaque insertion, enucleation, metastasis, and death. They're empty here, and they should stay empty in any public copy.

## Using the data dictionary in REDCap

This data dictionary isn't a [REDCap](https://projectredcap.org/) data dictionary as it stands, but it's close. To import it, follow these steps.

1. Rename the columns to REDCap's data dictionary headers and put them in REDCap's order.
2. Change the identifier flag to `y` and leave it blank for non-identifiers.
3. Drop `instrument_note`.

The field types, choice codes, and branching logic already use REDCap syntax. One validation type, `phn_any`, may not exist on your server, so replace it or leave it blank.

## Using it outside Canada

We built the registry for Canada, and three fields show it. They are the province list, the Canadian postal-code validation, and the provincial Personal Health Number. Change those rows for another jurisdiction, for example a state list, ZIP code validation, and your own health identifier.

1. In `codebook.csv`, find the province row. Replace the province list with the regions for your jurisdiction.
2. Find the postal code row. Replace the Canadian postal-code validation with the validation for your jurisdiction.
3. Find the Personal Health Number row. Replace the provincial Personal Health Number with your own health identifier.

## Patient-reported outcome measures

You choose your own patient-reported outcome measures (PROMs). AOBP uses PROM-UM, EQ-5D-5L, VF-14, and CAHPS. None of them appears in `codebook.csv` or `schema.sql` (not an item, a form, or any wording), because including that text would break the copyright holders' licenses.

## Versions

This release is 0.1.0, and it's a beta. Names and codes may change until 1.0.0. From 1.0.0 on, a renamed or removed variable or a changed code means a major version. A new variable or form means a minor version. A corrected label means a patch. See [CHANGELOG.md](CHANGELOG.md).

## How to cite

Cite this registry in future papers as:

Uveal Melanoma Clinical Registry, Alberta Ocular Brachytherapy Program (AOBP), version 0.1.0, 2026. https://github.com/rtcrump/uveal-melanoma-clinical-registry

## Forks and proposals

1. If you want to use the structure at another centre, fork the repository.
2. If a label is wrong, a code is missing, or a form needs a new field, open an issue or a pull request and tell us what the field is for. See [CONTRIBUTING.md](CONTRIBUTING.md).

Don't put patient information in issues, pull requests, or commits. That means names, health numbers, dates tied to a person, and screenshots of a chart.

## Asking for patient-level data

This repository has no patient data. If you'd like to use our lab's data, send a request through the registry's page (https://o3r.ca/uveal-melanoma-clinical-registry/). We look at the research question, its ethics status, and the fields you've chosen from this data dictionary. Data are released only after that review and a signed data-use agreement. There's a cost-recovery quote for preparing and transferring the data extract.

## Contact

Questions, or ideas for working together? Contact Trafford Crump through his GitHub profile (https://github.com/rtcrump).

## License

Copyright 2026 Alberta Ocular Brachytherapy Program.

The data dictionary (`codebook.csv`) and the empty schema (`schema.sql`) are licensed under [Creative Commons Attribution 4.0 International](https://creativecommons.org/licenses/by/4.0/). Attribute the Alberta Ocular Brachytherapy Program and the Uveal Melanoma Clinical Registry, and link to this repository.

The license doesn't cover any patient data. This repository contains none.
