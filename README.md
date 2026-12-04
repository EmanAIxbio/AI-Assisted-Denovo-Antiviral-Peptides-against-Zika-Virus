# AI-Assisted De Novo Antiviral Peptide Design Against Zika Virus NS5 RNA-Dependent RNA Polymerase

This repository contains the supporting computational datasets, structural models, designed peptide sequences, molecular docking outputs, molecular dynamics simulation files and associated analysis results of novel antiviral peptides targeting the RNA-dependent RNA polymerase (RdRp) domain of the Zika virus NS5 protein.

## Research Objectives

The study aimed to:

- Generate novel peptide structural designs using RFdiffusion.
- Optimize amino acid sequences using ProteinMPNN.
- Evaluate predicted peptide structures.
- Investigate peptide–protein interactions through molecular docking.
- Examine the structural stability of selected peptide–protein complexes through molecular dynamics simulations.
- Characterize structural fluctuations, solvent accessibility, molecular interactions and binding-related energetic properties.

## Computational Methodology

The computational workflow involved the following stages:

1. Target protein structure preparation using the Zika virus NS5 RdRp structure (PDB ID: 6LD4).
2. AI-assisted peptide backbone generation using RFdiffusion.
3. Peptide sequence design using ProteinMPNN.
4. Structural prediction and evaluation.
5. Molecular docking using ClusPro.
6. Molecular dynamics simulations using GROMACS.
7. Structural stability and binding-energy analysis.

## Repository Structure

### 1. Peptide_Design/

Contains the computational peptide-design outputs, including:

- Eight selected structural design models (`best_design0.pdb` to `best_design7.pdb`).
- ProteinMPNN/RFdiffusion-associated peptide sequence data (`design.fasta`).
- Selected peptide sequences (`Selected_Peptide_Sequences.md`).

### 2. Molecular_Docking/

Contains the molecular docking datasets and interaction visualizations, including:

- `Cluspro_Output/`: Molecular docking output structures and related files.
- `Interaction_Figures/`: Peptide–protein interaction visualizations and pymol sessions of selected complex.
- `input.pdb`: Docking input structure.

### 3. MD_Simulation/

Contains molecular dynamics simulation inputs and supporting results.

- `MD/`: Molecular dynamics simulation files.
- `Results/`: Simulation analysis output figures.

The MD directory includes:

- `Analysis/`: SASA,Rg,Hydrogen bonds,RMSD,RMSF.
- `MMGBSA/`: Binding-energy calculations.
- `complex2/`: Results associated with peptide complex 2.
- `complex3/`: Results associated with peptide complex 3.
- `complex5/`: Results associated with peptide complex 5.
- `ref/`: Results associated with reference structure.

### 4. NS5_RdRp_Docking_Receptor.pdb

Contains the prepared Zika virus NS5 RdRp receptor structure used for Peptide generation and molecular docking.

## Molecular Dynamics Simulation Details

Molecular dynamics simulations were performed using GROMACS with the CHARMM force field and TIP3P water model.

The simulation protocol included:

- Energy minimization.
- NVT equilibration.
- NPT equilibration.
- 100 ns production simulations.

The trajectory analysis included RMSD, RMSF, solvent-accessible surface area (SASA), radius of gyration, hydrogen-bond analysis and MM/PBSA or MM/GBSA calculations, where applicable.

## Software and Computational Tools

- RFdiffusion
- ProteinMPNN
- AlphaFold
- ClusPro
- GROMACS
- PyMOL
- PDB Sum

## Data Availability

The computational datasets supporting the findings of this study are provided in this public repository.

The repository includes designed peptide sequences, selected structural models, molecular docking outputs, peptide–protein interaction figures, molecular dynamics simulation data and associated analysis results.

The original target protein structure was obtained from the Protein Data Bank (PDB accession: 6LD4).

## Reproducibility

The repository provides supporting structural files, computational outputs and simulation-related data to facilitate independent examination and reproducibility of the computational workflow.

## Author Contact Information

Eman Fatima (E.F.): eman.202204127@gcuf.edu.pk

Iqra Muneer (I.M.): iqramuneer05@gmail.com

Muhammad Qasim (M.Q.): qasimawan@gcuf.edu.pk

Muhammad Tahir Ul Qamar (M.T.Q.): tahirulqamar@gcuf.edu.pk

Usman Ali Ashfaq (U.A.A.): ashfaqua@gcuf.edu.pk

Muhammad Shareef Masoud (M.S.M): masoudshareef@gcuf.edu.pk (Correspondence)
## Institutional Affiliation

Department of Bioinformatics and Biotechnology, Government College University Faisalabad (GCUF), Faisalabad 38000, Pakistan.
