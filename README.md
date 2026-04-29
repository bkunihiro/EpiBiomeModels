# EpiBiomeModels

## EpiBiome

**EpiBiome** is a machine learning framework for predicting epigenetic aging metrics from 16S rRNA gut microbiome data. This repository serves as a citable placeholder pending public code release following completion of a patent review process.

### Overview

EpiBiome predicts epigenetic pace of aging (DunedinPACE) and epigenetic clock acceleration metrics (Horvath, Levine/PhenoAge, GrimAge2) from gut microbiome taxonomic profiles generated via 16S rRNA amplicon sequencing (Ion Torrent platform). The framework was developed using paired DNA methylation data (Illumina EPIC array, monocyte-enriched) from 123 participants in the HI-SEED cohort (Oahu, Hawaiʻi).

### Citation

> Kunihiro B, et al. *Machine learning reveals specific taxonomic signatures associated with the epigenetic pace of aging (DunedinPACE)*. *Scientific Reports* (in review).

This entry will be updated with a full citation and DOI upon acceptance.

## Pipeline Summary

The EpiBiome pipeline consists of five sequential stages:

1. **Rarefaction and OTU preprocessing**: rarefaction of raw OTU counts, CLR transformation (pseudocount of 1 applied to rarefied counts prior to proportions and CLR)
2. **Epigenetic clock computation**: DunedinPACE, Horvath, Levine (PhenoAge), and GrimAge2 (BasedOnRealAge) computed from EPIC array beta values; age-acceleration residuals computed for clock-based outcomes
3. **Model training and evaluation**: multi-algorithm regression framework including ElasticNet, XGBoost, SVM (RBF kernel), and a 3-layer MLP; Bayesian hyperparameter optimization via `scikit-optimize` with stratified k-fold cross-validation; SHAP feature importance computed on held-out test sets
4. **Downstream analysis**: Spearman correlation heatmaps, PERMANOVA, and metabolic association analyses

## Algorithmic Details

- **Taxonomic levels:** Genus and Species
- **Feature input:** CLR-transformed taxon abundances ± chronological age
- **Target outcomes:** DunedinPACE (primary); HorvathResidual, LevineResidual, GrimAge2Residual (secondary)
- **Train/test split:** 70/30, age-bin stratified
- **Hyperparameter optimization:** Bayesian search (`BayesSearchCV`), 5-fold stratified CV, scoring = negative MAE
- **Model selection:** Best algorithm per target selected by test-set R²
- **SHAP analysis:** Restricted to DunedinPACE species-level ElasticNet model; permutation SHAP for linear models, TreeExplainer for XGBoost; top-250 features by coefficient magnitude used for computational tractability

**Primary dependencies:** Python 3.x, scikit-learn, scikit-optimize, XGBoost, Keras (standalone), SHAP, pandas, numpy

## Data Availability

The OTU tables used to train EpiBiome models are available as supplementary data accompanying the published manuscript. Primary clinical metadata is derived from the HI-SEED cohort; requests for additional data should be directed to the corresponding author.

## Code Availability and IP Status

The EpiBiome source code is currently undergoing institutional patent review. Researchers requiring access to the code prior to public release for scientific purposes may contact the corresponding author directly.

## Contact

For code access requests or scientific inquiries:
[amaunake@hawaii.edu] *(update with preferred contact)*

---

*Repository created to establish a citable URL at manuscript acceptance per open science best practices. Code release timeline is contingent on completion of patent review.*
