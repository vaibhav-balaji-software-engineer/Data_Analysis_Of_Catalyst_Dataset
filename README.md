
The repository contains the complete analysis workflow in Jupyter Notebook format.

The original datasets used during processing are not included in this repository. Users can execute the notebook by providing the required source datasets locally.

---

# Dataset Description

The analysis combines four independent catalyst datasets containing information related to hydrogen generation catalysts.

The source datasets contained variations in:

- Column naming conventions
- Catalyst composition descriptions
- Particle size formats
- Hydrogen generation rate formats
- Citation structures

Due to these inconsistencies, preprocessing was required before creating a unified dataset.

---

# Data Processing Workflow

## 1. Dataset Consolidation

Multiple catalyst datasets were combined into a single dataframe.

The consolidation process involved:

- Loading individual datasets
- Aligning equivalent attributes
- Standardizing column names
- Removing unnecessary indexing columns
- Creating a unified dataset structure

---

# 2. Column Standardization

The following attributes were standardized across datasets:

| Standard Column | Description |
|---|---|
| Title | Research article title |
| Authors | Authors of publication |
| Year | Publication year |
| H2 Rate | Reported hydrogen generation activity |
| Highest TOF | Maximum reported turnover frequency |
| Composition | Catalyst composition description |
| Particle Size | Reported catalyst particle size |
| Citation | Literature reference |

---

# 3. Duplicate Identification and Removal

Duplicate catalyst entries were identified across merged datasets.

Duplicate analysis considered multiple catalyst characteristics:

- Catalyst title
- Authors
- Publication year
- Catalyst composition
- Particle size
- Hydrogen generation rate
- TOF value

Repeated entries were removed to maintain dataset consistency.

---

# 4. Catalyst Composition Feature Extraction

Raw catalyst composition descriptions were transformed into structured features.

## Metal Presence Features

Individual metal elements were extracted from catalyst compositions.

Examples:

| Catalyst Composition | Extracted Information |
|---|---|
| Ru(0)/MWCNT | Ru present |
| AuNi/MIL-101(Cr) | Au and Ni present |
| PtRu/SWCNT | Pt and Ru present |

Binary features were generated for metal presence:
