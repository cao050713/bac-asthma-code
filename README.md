# Code for: An MHC-II-anchored seven-gene signature defines putative molecular subgroups of childhood asthma

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24836400.svg)](https://doi.org/10.5281/zenodo.24836400)

This repository contains the analysis code for the above manuscript.

## Workflow

| Script | Content | Corresponds to |
|---|---|---|
| `scripts/01_bulk_pipeline.R` | GEO data processing, batch correction, DEG, KEGG GSEA, WGCNA, machine learning (153 models), consensus clustering | Methods 2.1-2.6 |
| `scripts/02_single_cell.R` | scRNA-seq QC/clustering/annotation, scDEG, bulk∩sc intersection, module scoring, donor-level pseudobulk (limma-voom), CellChat (pooled + per-donor) | Methods 2.8-2.11 |
| `scripts/03_revision_analyses.R` | Reviewer-revision analyses: training-only selection, nested CV, cluster stability (silhouette/bootstrap), GSE27011 replication, sensitivity clustering, MHC-II dual-mode quantification, GSE40888 unstimulated subset, IgE correlation | Revision |

## Data

- Public: GEO GSE65204, GSE103166, GSE19187, GSE27011, GSE40888
- In-house scRNA-seq: available from the corresponding author upon reasonable request (approval 2025062-56)

## Environment

R 4.4.1; key packages: Seurat 5.3.1, CellChat 2.1.2, WGCNA 1.74, limma 3.62.2,
sva 3.54.0, glmnet 5.0, caret 7.0.1, pROC 1.19.1, ConsensusClusterPlus 1.70.0,
GSVA 2.0.7, clusterProfiler 4.14.6, edgeR (see Table S3 for full list).

## Reproducibility notes

- GSEA uses a fixed seed (2026) and gene-list deduplication (max |logFC| per ENTREZ ID)
- Consensus clustering: set.seed(123), PAM, Euclidean, 100 resampling iterations
- CellChat: set.seed(123), trimean, per-cell-type down-sampling to 2000 cells
- Machine-learning filters are pre-specified in the script (AUC 0.7, relaxation to 0.65)

## Citation

Code archive: Xuanang Cao (2026). *Analysis code for the childhood asthma BAC study* (v1.0.0). Zenodo. <https://doi.org/10.5281/zenodo.24836400>

Manuscript: [Manuscript DOI to be added upon publication]
