# AI-Assisted De Novo Antiviral Peptide Design Against Zika Virus NS5 RNA-Dependent RNA Polymerase

This repository contains the supporting computational datasets, structural models, designed peptide sequences, molecular docking outputs, molecular dynamics simulation files, and associated analysis results of novel antiviral peptides targeting the RNA-dependent RNA polymerase (RdRp) domain of the Zika virus NS5 protein.

## Repository Structure

### 1. Peptide_Design

Contains the computational peptide-design outputs, including:

- Eight selected structural design models (`best_design0.pdb` to `best_design7.pdb`).
- ProteinMPNN/RFdiffusion-associated peptide sequence data (`design.fasta`).
- Selected peptide sequences (`Selected_Peptide_Sequences.md`).

### 2. Molecular_Docking

Contains the molecular docking datasets and interaction visualizations, including:

- `Cluspro_Output/`: Molecular docking output structures and related files.
- `Interaction_Figures/`: Peptide–protein interaction visualizations and pymol sessions of selected complex.
- `input.pdb`: Docking input structure.

### 3. MD_Simulation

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

## Author Contact Information

Ms. Eman Fatima: eman.202204127@gcuf.edu.pk

Ms. Iqra Muneer: iqramuneer05@gmail.com

Dr. Muhammad Tahir Ul Qamar: tahirulqamar@gcuf.edu.pk

## Citation 

Manuscript under reviw.
