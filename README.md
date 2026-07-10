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
