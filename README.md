# Calix[4]thiazole–Nanomaterial DFT Screening Library

## What this is
30 Gaussian input files (.gjf) for hypothetical supramolecular complexes of
calix[4]thiazole with 30 different nanomaterial fragments. Each file is a
distinct starting geometry for two-stage DFT optimization.

## What this is NOT
- NOT experimentally synthesized molecules.
- NOT 30 newly discovered nanomaterials (the fragments are known materials).
- NOT a verified novelty claim (manual literature check required).

## Novelty claim (narrow)
The specific HOST-GUEST PAIRING of calix[4]thiazole with each nanomaterial
fragment has not been reported. The base is a 2026 macrocycle
(Chem. Commun. 2026, 62, 15280) with no prior DFT study involving
nanomaterial guests.

## The base
Calix[4]thiazole. Geometry here is a SMILES approximation. Replace with
CIF coordinates (CCDC 2543675–2543680, 1,3-alternate conformation) before
production runs.

## The 30 nanomaterials
01 Antimonene (Sb6)      16 Carbon dot (naphthalene proxy)
02 Bismuthene (Bi6)      17 C3N quantum dot
03 Silicene (Si6)        18 Au6 cluster
04 Germanene (Ge6)       19 Ag6 cluster
05 Stanene (Sn6)         20 Pt6 cluster
06 Phosphorene (P6)      21 Pd6 cluster
07 h-BN (B3N3)           22 Cu6 cluster
08 MoS2 (Mo3S6)          23 Ni6 cluster
09 WS2 (W3S6)            24 C60 fullerene
10 Graphdiyne fragment   25 C70 fullerene (shell)
11 C2N fragment          26 Nanodiamond (adamantane)
12 Black P quantum dot   27 CNT fragment (anthracene)
13 InP quantum dot       28 POSS T8 cage
14 ZnO quantum dot       29 Ti3C2Tx MXene QD
15 CdSe quantum dot      30 Keggin POM (simplified)

## Calculation protocol
Stage 1: B3LYP/3-21G Opt (all 30, fast screen)
Stage 2: B3LYP/def2-SVP Opt (5–10 most stable from Stage 1)
Stage 3: Frequency calc (finalists only)

## Placeholders (replace before production)
- C70: spherical carbon shell, not real C70 cage.
- Keggin POM: W12O36 + P, not full [PW12O40]3-.
- POSS T8: approximate cube geometry.
- Carbon dot / CNT: naphthalene / anthracene proxies.

## Charge and multiplicity
All files: charge 0, multiplicity 1. For open-shell metal clusters, adjust
in GaussView.

## ECPs
B3LYP/def2-SVP includes ECPs for Sb, Bi, Mo, W, In, Cd, Au, Ag, Pt, Pd,
Cu, Ni, Ti in Gaussian 16.
