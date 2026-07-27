# Data_Analysis_Of_Catalyst_Dataset

# Hydrogen Catalyst Dataset Analysis and Feature Engineering

## Overview

This repository contains the data processing pipeline developed for preparing a structured catalyst dataset related to hydrogen generation from ammonia borane hydrolysis.

The objective of this work is to consolidate multiple research datasets, standardize inconsistent information, remove redundancy, and transform raw catalyst descriptions into a clean analytical dataset suitable for further scientific analysis.

The final dataset integrates catalyst composition, support characteristics, particle size information, and metal distribution features extracted from published research data.

---

# Dataset Sources

The dataset was compiled from four independent Excel files:

```
1.data.xlsx
2.data.xlsx
3.data.xlsx
4.data.xlsx
```

Each dataset contained variations in:

- Column naming conventions
- Catalyst descriptions
- Particle size formats
- Hydrogen generation rate representation
- Citation formats
- Composition descriptions

These differences required standardization before combining the datasets.

---

# Data Processing Workflow

## 1. Dataset Consolidation

The four individual datasets were merged into a single unified dataframe.

During this process:

- Column names were standardized
- Equivalent attributes were mapped together
- Redundant indexing columns were removed
- Dataset structures were aligned

---

# 2. Column Standardization

The following attributes were normalized across all datasets:

| Standard Column | Description |
|---|---|
| Title | Research article title |
| Authors | Authors of the publication |
| Year | Publication year |
| H2 Rate | Reported hydrogen generation activity |
| Highest TOF | Maximum reported turnover frequency |
| Composition | Catalyst composition |
| Particle Size | Reported catalyst particle size |
| Citation | Source reference |

---

# 3. Duplicate Removal

Duplicate catalyst entries were identified and removed.

Duplicate detection considered multiple catalyst attributes including:

- Catalyst title
- Authors
- Year
- Composition
- Particle size
- Hydrogen generation rate
- TOF value

This ensured repeated entries from different datasets did not bias the final dataset.

---

# 4. Feature Extraction

Raw catalyst descriptions were transformed into structured analytical features.

## Metal Presence Features

Individual metal indicators were extracted from catalyst compositions.

Examples:

| Catalyst | Extracted Features |
|---|---|
| Ru(0)/MWCNT | Ru present |
| AuNi/MIL-101(Cr) | Au present, Ni present |
| PtRu/SWCNT | Pt present, Ru present |

Binary variables were generated:

```
Ru_present
Ni_present
Pt_present
Au_present
Co_present
Fe_present
Cu_present
Pd_present
Ag_present
```

---

# Support Classification

Catalyst support information was extracted from composition descriptions.

Generated support categories:

```
Carbon_support
Graphene_support
MOF_support
Oxide_support
Silica_support
MXene_support
Nitride_support
```

These features represent the catalyst environment and material support characteristics.

---

# 6. Metal Count Extraction

The total number of metals present in each catalyst system was calculated.

Feature generated:

```
Number_of_metals
```

Examples:

| Catalyst | Number of Metals |
|---|---:|
| Ru(0)/MWCNT | 1 |
| AuNi/MIL-101(Cr) | 2 |
| PtRu/SWCNT | 2 |

---

# 7. Particle Size Processing

Particle size information was standardized into numerical form.

Generated feature:

```
Particle_Size_nm
```

Reported ranges were converted into representative numerical values.

Example:

```
1.4–3.0 nm → 2.2 nm
```

For qualitative descriptions:

- Nanoconfined
- Nanodisperse
- Atomic scale
- Nano-range

approximate nanoscale representations were assigned.

A separate indicator was maintained:

```
Particle_Size_missing
```

to identify entries where particle size information was unavailable.

---

# Final Dataset Structure

The final processed dataset contains:

```
TOF_numeric

Particle_Size_nm
Particle_Size_missing

Ru_present
Ni_present
Pt_present
Au_present
Co_present
Fe_present
Cu_present
Pd_present
Ag_present

Carbon_support
Graphene_support
MOF_support
Oxide_support
Silica_support
MXene_support
Nitride_support

Number_of_metals
```

---

# Final Dataset Statistics

Number of catalyst samples:

```
116
```

Number of processed features:

```
19 input attributes
```

The final cleaned dataset is stored as:

```
hydrogen_catalyst_ML_final.xlsx
```

---

# Data Integrity Checks

The following validation steps were performed:

- Column consistency verification
- Duplicate inspection
- Missing value analysis
- Feature extraction validation
- Metal identification verification
- Support classification verification
- Particle size conversion verification

---

# Repository Structure

```
.
│
├── 1.data.xlsx
├── 2.data.xlsx
├── 3.data.xlsx
├── 4.data.xlsx
│
├── hydrogen_catalyst_ML_final.xlsx
│
└── README.md
```

---

# Summary

This repository documents the preparation of a standardized hydrogen catalyst dataset by integrating multiple research sources, cleaning inconsistencies, and converting unstructured catalyst descriptions into structured analytical features.

The resulting dataset provides a consistent representation of catalyst composition, support characteristics, particle size information, and metal distribution for further scientific investigation.
