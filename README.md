# AI for Hydrogen Storage: Organic Molecules That Store and Release H₂

**Summer 2026 Research Project — Alvin Xin**  
**Advisor: Prof. Hongliang Xin, Virginia Tech**

## Overview

Hydrogen gas (H₂) is a clean energy carrier, but storing and transporting it is hard. A **liquid organic hydrogen carrier (LOHC)** works like a rechargeable molecular sponge: hydrogenation loads it with H₂, and dehydrogenation releases H₂ when needed.

This project uses machine learning and cheminformatics to answer: **What makes a molecule a good hydrogen sponge, and can we compute, predict, and visualize the trade-off between high capacity and easy release?**

## Project Structure

```
├── data/               # Raw and curated LOHC datasets
├── notebooks/          # Jupyter notebooks (analysis, modeling, screening)
├── app/                # Hydrogen Sponge Playground web app
├── scripts/            # Utility scripts
├── environment.yml     # Conda environment
└── README.md
```

## Setup

```bash
conda env create -f environment.yml
conda activate lohc
```

## Deliverables

- [ ] Curated LOHC dataset (QM9-LOHC + real-world carriers)
- [ ] Capacity calculator notebook (target: <0.05 wt% error vs. reported values)
- [ ] Full analysis notebook: data → visualization → ML model → screening
- [ ] "Hydrogen Sponge Playground" interactive web app
- [ ] Final 10-minute talk

## Key Concepts

| Term | Meaning |
|------|---------|
| H-lean / H-rich | The discharged / charged forms of the carrier molecule |
| Gravimetric capacity | Mass of H₂ stored per total mass of carrier (wt%) |
| Dehydrogenation enthalpy | Energy needed to release H₂ (target: 40–70 kJ/mol-H₂) |
| Sweet spot | ≥5.5 wt% capacity **and** 40–70 kJ/mol-H₂ release enthalpy |

## Starter Data

- [QM9-LOHC dataset on Zenodo](https://zenodo.org/records/10926772)

## Tools

Python · pandas · RDKit · scikit-learn · matplotlib · Jupyter · Git/GitHub · Vercel
