# Perovskite Structural Analysis

Python pipeline for extracting structural geometry parameters from VASP `CONTCAR` files of OA-passivated MAPbI₃ Ruddlesden-Popper (RP) perovskite slabs, across layer thicknesses **n = 1 through n = 4**, for two model types.

## Overview

This workflow supports structural characterization of 2D/3D hybrid perovskite heterostructures relevant to solar cell research. For each RP layer thickness and model type, it parses the relaxed atomic structure and computes key geometric descriptors used to quantify octahedral distortion and organic-inorganic interface contacts.

## Model Types

- **Surface model** — OA (octylammonium) ligand present on both faces of the inorganic slab
- **Bulk-modified model** — a modified bulk-like variant of the same layer thicknesses

## What It Computes

- Pb–I bond distances (equatorial vs. axial, via a bond-vector angle filter relative to the c-axis)
- N···I pocket contacts — nearest-neighbor iodine environment around each ammonium nitrogen
- Pb–I–Pb and I–Pb–I bond angles
- Bond length distortion (BLD) index

## Structure

- `Perovskite_MAPbI3_structural_analysis_refactored.ipynb` — main notebook, organized into two sections (surface model, bulk-modified model), each with shared parsing/geometry functions followed by one analysis block per layer thickness (n = 1–4)
- `data/` — place your own CONTCAR files here, named to match each section (e.g. `n1_surface_CONTCAR`, `n1_bulk_CONTCAR`, etc. — see the notebook for the full list)

## Usage

1. Add your CONTCAR files to `data/`, matching the filenames referenced in each notebook section (or edit the `CONTCAR_PATH` variable at the top of each section to match your own naming)
2. Run the notebook top to bottom
3. Each section exports its results to a multi-sheet Excel file

## Requirements

`numpy`, `pandas`

## Author

Sahar Bayat, PhD Candidate, Risko Lab, University of Kentucky
