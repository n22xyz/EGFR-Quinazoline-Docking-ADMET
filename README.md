# EGFR Tyrosine Kinase (1M17) — Molecular Docking, SAR & ADMET Profiling of 2,4-Diarylquinazoline Derivatives

![Target](https://img.shields.io/badge/Target-EGFR%20(PDB%3A%201M17)-1f4e79)
![Library](https://img.shields.io/badge/Ligands-14%20Quinazolines%20(Q01--Q14)-2e7d32)
![Docking](https://img.shields.io/badge/Docking-AutoDock%20Vina-4a148c)
![ADMET](https://img.shields.io/badge/ADMET-SwissADME-e65100)
![Visualization](https://img.shields.io/badge/2D%20Mapping-BIOVIA%20Discovery%20Studio-00695c)
![License](https://img.shields.io/badge/License-MIT-blue)

## Overview

This repository presents a structure-based drug discovery (SBDD) and multi-parameter optimization (MPO) study of **14 synthetic 2,4-diarylquinazoline derivatives (`Q01`–`Q14`)** targeting the ATP-binding catalytic cleft of the **Epidermal Growth Factor Receptor (EGFR) tyrosine kinase domain (PDB ID: `1M17`)**.

Rather than ranking candidates solely by raw docking scores—which frequently favors overly lipophilic false positives (*lipophilic collapse*)—this workflow integrates **binding free energy ($\Delta G$)**, **Ligand Efficiency (LE)**, **Lipophilic Efficiency (LLE)**, **Lipinski's Rule of Five (Ro5)**, **PAINS/Brenk filters**, and **Synthetic Accessibility (SA)** to prioritize genuine drug-like lead candidates.

### Key Highlights
* All 14 analogues exhibit strong binding affinities spanning **-9.208 to -10.450 kcal/mol** ($pK_i = 6.74\text{–}7.65$).
* Top raw-scoring analogues (`Q08`, `Q13`, `Q14`, `Q07`) violate Lipinski's Rule of Five due to excessive lipophilicity ($\text{Consensus LogP} > 5.0$).
* Multi-parameter filtering identifies **`Q06`**, **`Q02`**, and **`Q12`** as the premier drug-like leads (`0` Ro5 violations, `0` PAINS alerts, High GI absorption, and favorable synthetic accessibility).

---

## Repository Structure

```text
EGFR-Quinazoline-Docking-ADMET/
├── README.md
├── LICENSE
├── .gitignore
├── data/
│   ├── ligands/
│   │   ├── ligands.smi                        # SMILES strings for Q01–Q14
│   │   └── iupac_names.txt                    # IUPAC nomenclature
│   └── results/
│       ├── docking_results.txt                # Raw Vina affinity summary
│       ├── swissadme.csv                      # Full SwissADME descriptor export
│       ├── drug_candidates_ranked.csv         # Ranked screening output
│       ├── master_docking_admet_results.csv   # Merged docking + LE/LLE + ADMET dataset
│       └── interactions/                      # Per-compound CSV interaction tables (Q01–Q14)
├── docking/
│   ├── receptor/
│   │   ├── 1M17.pdb                           # Raw crystal structure (EGFR kinase domain)
│   │   ├── receptor_clean.pdb                 # Prepared receptor
│   │   ├── receptor.pdbqt                     # Dock-ready receptor
│   │   └── config.txt                         # Grid box center, dimensions, and search settings
│   ├── validation/
│   │   ├── native_ligand.pdb                  # Co-crystallized native ligand (Erlotinib)
│   │   ├── docked_out.pdbqt                   # Re-docked native ligand poses
│   │   └── docking.log                        # Validation run log
│   └── outputs/
│       ├── logs/                              # Individual docking logs (Q01_log.txt – Q14_log.txt)
│       ├── pdb/                               # Docked 3D complexes (Q01_complex.pdb – Q14_complex.pdb)
│       └── pdbqt/                             # Docked 3D ligand poses (Q01_out.pdbqt – Q14_out.pdbqt)
├── figures/
│   ├── 2d_interactions/                       # BIOVIA Discovery Studio 2D maps (Q01_2D.png – Q14_2D.png)
│   └── 2d_structures/                         # 2D chemical structures (Q01_structure.png – Q14_structure.png)
└── reports/
    └── EGFR_1M17_Docking_ADMET_Report.pdf     # Complete formal project report
```

---

## Premier Lead Candidates (Multi-Parameter Optimized)

| Parameter | **Q06** (Potency Lead) | **Q02** (Efficiency & Safety Lead) | **Q12** (Hinge & Synthesis Lead) |
| :--- | :---: | :---: | :---: |
| **Binding Affinity ($\Delta G$)** | **-9.882 kcal/mol** | -9.716 kcal/mol | -9.701 kcal/mol |
| **Predicted $pK_i$** | **7.23** | 7.11 | 7.10 |
| **Ligand Efficiency (LE)** | 0.380 kcal/mol/HA | 0.389 kcal/mol/HA | **0.422 kcal/mol/HA** |
| **Lipophilic Efficiency (LLE)** | 2.65 | **3.33** *(Series Max)* | 2.95 |
| **Consensus LogP** | 4.58 | **3.78** *(Series Min)* | 4.15 |
| **TPSA ($\text{\AA}^2$)** | 55.24 | 71.60 | 38.67 |
| **GI Absorption / BBB / P-gp** | High / Yes / Yes | High / **No** / **No** | High / Yes / Yes |
| **Lipinski Violations / PAINS** | 0 / 0 | 0 / 0 | 0 / 0 |
| **Synthetic Accessibility (SA)** | 2.59 | 2.54 | **2.29** *(Easiest)* |
| **Key Binding Feature** | Directional polar & $\pi$ contacts with `Asp831`, `Thr766`, `Phe699` | Strong polar anchor to `Lys721` & `Asp831`; CNS-sparing profile | Canonical ATP-mimetic hinge H-bond with `Met769` |

### 2D Structures & Binding Interaction Maps of Top Leads

| Lead | 2D Chemical Structure | 2D Interaction Map (EGFR `1M17`) |
| :---: | :---: | :---: |
| **Q06** | <img src="figures/2d_structures/Q06_structure.png" width="220"/> | <img src="figures/2d_interactions/Q06_2D.png" width="380"/> |
| **Q02** | <img src="figures/2d_structures/Q02_structure.png" width="220"/> | <img src="figures/2d_interactions/Q02_2D.png" width="380"/> |
| **Q12** | <img src="figures/2d_structures/Q12_structure.png" width="220"/> | <img src="figures/2d_interactions/Q12_2D.png" width="380"/> |

> *3D docked complexes for all 14 compounds are available in [`docking/outputs/pdb/`](docking/outputs/pdb/) alongside [`docking/receptor/receptor_clean.pdb`](docking/receptor/receptor_clean.pdb) for interactive inspection in PyMOL, UCSF ChimeraX, or BIOVIA Discovery Studio.*

---

## Complete Screening Results (`Q01`–`Q14`)

| Code | $\Delta G$ (kcal/mol) | $pK_i$ | LE | LLE | MW (g/mol) | LogP | TPSA ($\text{\AA}^2$) | GI Abs. | BBB | Ro5 Viol. | SA | Status |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| Q08 | -10.450 | 7.65 | 0.435 | 2.44 | 330.81 | 5.21 | 25.78 | High | No | 1 | 2.45 | Excluded (LogP > 5) |
| Q13 | -10.420 | 7.63 | 0.417 | 1.58 | 385.67 | 6.05 | 25.78 | Low | No | 1 | 2.49 | Excluded (Lipophilic collapse) |
| Q14 | -10.390 | 7.61 | 0.433 | 2.38 | 330.81 | 5.23 | 25.78 | High | No | 1 | 2.50 | Excluded (LogP > 5) |
| Q07 | -10.290 | 7.53 | 0.429 | 1.93 | 395.68 | 5.60 | 25.78 | High | No | 1 | 2.50 | Excluded (LogP > 5) |
| Q05 | -10.000 | 7.32 | 0.385 | 2.36 | 359.85 | 4.96 | 29.02 | High | Yes | 1 | 2.57 | Excluded (Ro5 violation) |
| Q01 | -9.986 | 7.31 | 0.434 | 2.40 | 316.78 | 4.91 | 25.78 | High | Yes | 1 | 2.31 | Excluded (Ro5 violation) |
| Q04 | -9.959 | 7.29 | 0.433 | 2.59 | 300.33 | 4.70 | 25.78 | High | Yes | 1 | 2.30 | Excluded (Ro5 violation) |
| **Q06** | **-9.882** | **7.23** | **0.380** | **2.65** | **362.81** | **4.58** | **55.24** | **High** | **Yes** | **0** | **2.59** | **Primary Lead #1** |
| **Q02** | **-9.716** | **7.11** | **0.389** | **3.33** | **327.34** | **3.78** | **71.60** | **High** | **No** | **0** | **2.54** | **Primary Lead #2** |
| **Q12** | **-9.701** | **7.10** | **0.422** | **2.95** | **317.77** | **4.15** | **38.67** | **High** | **Yes** | **0** | **2.29** | **Primary Lead #3** |
| Q03 | -9.643 | 7.06 | 0.402 | 2.72 | 312.36 | 4.34 | 35.01 | High | Yes | 0 | 2.33 | Backup Lead |
| Q11 | -9.536 | 6.98 | 0.433 | 2.68 | 306.75 | 4.30 | 38.92 | High | Yes | 0 | 2.59 | Backup Lead |
| Q10 | -9.381 | 6.87 | 0.426 | 1.88 | 322.81 | 4.99 | 54.02 | High | Yes | 0 | 2.62 | Borderline LogP |
| Q09 | -9.208 | 6.74 | 0.318 | 1.83 | 406.86 | 4.91 | 53.47 | High | Yes | 0 | 2.84 | Sterically hindered |

Full descriptors are available in [`data/results/master_docking_admet_results.csv`](data/results/master_docking_admet_results.csv), and per-compound contacts are archived in [`data/results/interactions/`](data/results/interactions/).

---

## Summary of Structure–Activity Relationships (SAR)

1. **Quinazoline Core:** The planar bicyclic scaffold anchors between the hydrophobic floor (`Leu820`) and ceiling (`Val702`, `Ala719`) of the EGFR ATP-binding cleft.
2. **C-6 Chloro Substitution (`Q05`–`Q14`):** Enhances back-pocket hydrophobic packing relative to C-6 unsubstituted congeners (`Q01`–`Q04`).
3. **C-2 Aryl Modulation:**
   * *Lipophilic substituents* (`p`-tolyl in `Q08`, 2,4-dichlorophenyl in `Q13`, 3-bromophenyl in `Q07`) inflate raw affinity via non-specific van der Waals contacts at the expense of aqueous solubility and Lipinski compliance.
   * *Polar/heteroaromatic substituents* (2-hydroxy-3-methoxyphenyl in `Q06`, `p`-nitrophenyl in `Q02`, 4-pyridyl in `Q12`) deliver directional interactions with key catalytic residues (`Met769`, `Thr766`, `Lys721`, `Asp831`) and superior LLE.
   * *Bulky poly-alkoxy substitution* (3,4,5-trimethoxyphenyl in `Q09`) causes steric hindrance at the pocket entrance, resulting in the weakest affinity and lowest atom economy ($\text{LE} = 0.318$).

---

## Methodology & Reproducibility

1. **Receptor Preparation:** EGFR tyrosine kinase (`PDB: 1M17`) was cleaned of waters and co-crystallized ligands, protonated with polar hydrogens, and converted to `PDBQT` ([`docking/receptor/receptor.pdbqt`](docking/receptor/receptor.pdbqt)).
2. **Protocol Validation:** Re-docking of the native ligand ([`docking/validation/`](docking/validation/)) verified active-site reproduction prior to virtual screening.
3. **Molecular Docking:** Rigid-receptor, flexible-ligand docking was performed using AutoDock Vina with [`docking/receptor/config.txt`](docking/receptor/config.txt).
4. **Interaction & ADMET Analysis:** 2D contact maps were generated in **BIOVIA Discovery Studio Visualizer**; ADMET descriptors were calculated via **SwissADME**.

```bash
vina --receptor docking/receptor/receptor.pdbqt \
     --ligand <prepared_ligand.pdbqt> \
     --config docking/receptor/config.txt \
     --out docked_output.pdbqt
```

---

## Full Report

📄 [`reports/EGFR_1M17_Docking_ADMET_Report.pdf`](reports/EGFR_1M17_Docking_ADMET_Report.pdf)

---

## Author

**Nima Payam**  
Pharm.D. Candidate | Computational Drug Design & Cheminformatics  
Mazandaran University of Medical Sciences (MazUMS)  
[![GitHub](https://img.shields.io/badge/GitHub-n22xyz-181717?logo=github)](https://github.com/n22xyz)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Nima%20Payam-0A66C2?logo=linkedin)](https://www.linkedin.com/in/nima-payam)
