# Thyroid miRNA Single-Cell Validation

## Overview

This repository contains the complete computational workflow for validating prognostic miRNA signatures in papillary thyroid carcinoma (PTC) using single-cell RNA sequencing (scRNA-seq).

The study integrates machine learning-derived miRNA signatures with single-cell transcriptomic data to investigate their downstream biological activity across different cellular populations within the tumor microenvironment.

---

## Objectives

* Validate machine learning-selected prognostic miRNAs.
* Analyze the expression of miRNA target genes in thyroid cancer scRNA-seq data.
* Identify cell populations enriched for each miRNA target signature.
* Quantify signature activity using module score analysis.
* Visualize biological patterns using UMAP, DotPlot, Violin Plot and Heatmap.

---

## Dataset

**GEO Accession:** GSE184362

Dataset characteristics:

* Human papillary thyroid carcinoma
* 11 patients
* 23 tissue samples
* Tumor
* Paratumor
* Lymph node metastasis
* Subcutaneous metastasis
* ~198,000 single cells

---

## Project Structure

```text
data/
notebooks/
src/
results/
figures/
docs/
manuscript/
signatures/
```

---

## Analysis Pipeline

* Data loading
* Quality control
* Normalization
* Highly Variable Gene selection
* PCA
* Neighbor graph construction
* UMAP visualization
* Clustering
* Cell type annotation
* miRNA target gene extraction
* Module score calculation
* Biological interpretation

---

## Current Progress

* ✅ Project structure
* ✅ Dataset downloaded
* ✅ Multi-sample loading
* ✅ Metadata integration
* ✅ AnnData generation
* ⏳ Quality control
* ⏳ Normalization
* ⏳ Clustering
* ⏳ Cell annotation
* ⏳ miRNA signature validation

---

## Tools

* Python
* Scanpy
* AnnData
* NumPy
* Pandas
* Matplotlib

---

## License

MIT License

## Current Progress

- ✅ Project structure
- ✅ Dataset downloaded
- ✅ Multi-sample loading
- ✅ Metadata integration
- ✅ AnnData generation
- ✅ Quality control
- ⏳ Normalization
- ⏳ Highly variable gene selection
- ⏳ Batch correction (Harmony)
- ⏳ Clustering
- ⏳ Cell annotation
- ⏳ miRNA target signature validation

# Notebook 04 – Batch Correction & Clustering

## Objective

This notebook performs batch correction and unsupervised clustering of the integrated thyroid single-cell RNA-seq dataset.

## Workflow

QC-filtered data
↓
Highly Variable Genes
↓
PCA
↓
Harmony Batch Correction
↓
Neighborhood Graph
↓
UMAP
↓
Leiden Clustering

## Methods

Batch correction:
- Harmony

Batch variable:
- sample_id

Dimensionality reduction:
- PCA (30 PCs)

Neighborhood graph:
- n_neighbors = 15

Visualization:
- UMAP

Clustering:
- Leiden algorithm
- Resolution = 0.5

## Output

Processed AnnData object

data/processed/thyroid_clustered.h5ad

## Results

Number of cells:
192,175

Number of genes:
3,000 HVGs

Number of clusters:
12