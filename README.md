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

## Cell Type Annotation

Cell type annotation was performed using canonical marker genes visualized in a Scanpy DotPlot. Marker expression patterns identified the major cellular populations present in the dataset.

### Annotated Cell Populations

| Leiden Cluster | Predicted Cell Type | Representative Marker Genes |
|----------------|---------------------|-----------------------------|
| 0 | T cells | CD3D, CD3E, TRBC1, IL7R |
| 1 | Tumor epithelial cells | TG, PAX8, EPCAM, KRT19 |
| 2 | Cytotoxic T / NK-like cells | CD3D, CD3E, TRBC1, NKG7, GNLY, PRF1 |
| 3 | B cells | MS4A1, CD79A, CD74 |
| 4 | Macrophages | LST1, TYROBP, FCER1G |
| 5 | Activated T cells | CD3D, CD3E, TRBC1 |
| 6 | Fibroblasts | COL1A1, COL1A2, DCN, LUM |
| 7 | Endothelial cells | PECAM1, VWF, KDR |
| 8 | Unassigned / Transitional cells | Weak expression of TYROBP, MZB1, IGKC |
| 9 | Tumor epithelial subpopulation | TG, TPO, PAX8, EPCAM |
| 10 | Plasma cells | MZB1, JCHAIN, IGKC |
| 11 | Tumor epithelial subpopulation | TG, PAX8, EPCAM, KRT19 |

### Summary

The dataset contains multiple cell populations representing both malignant epithelial cells and components of the tumor microenvironment. Three epithelial tumor subpopulations (clusters 1, 9, and 11) were identified based on thyroid epithelial markers (**TG, PAX8, EPCAM,** and **KRT19**), suggesting transcriptional heterogeneity among tumor cells.

Immune cell populations include conventional **T cells**, **activated/cytotoxic T cells**, **B cells**, **plasma cells**, and **macrophages**. In addition, **fibroblasts** and **endothelial cells** were identified as major stromal populations. Cluster 8 exhibited weak and mixed marker expression and remains provisionally annotated as an unassigned/transitional population pending further marker gene analysis.

> **Note:** Cell type annotations are preliminary and were assigned based on canonical marker gene expression. Final annotation should be validated using differential expression analysis (e.g., `sc.tl.rank_genes_groups`) and, where appropriate, automated annotation tools such as SingleR, CellTypist, or Azimuth.