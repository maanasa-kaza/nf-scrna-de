# nf-scrna-de

A containerised, tested Nextflow pipeline that takes raw 10x single-cell RNA-seq FASTQ files to one analysis-ready `.h5ad` file, plus Jupyter notebooks that take that file through QC, integration, annotation and pseudobulk differential expression.

> Work in progress. Full documentation coming soon.

## Overview

**Part A: the pipeline** (`main.nf`, `workflows/`, `modules/`)

1. Validate the samplesheet
2. Read QC (FastQC, MultiQC)
3. Align and count with Cell Ranger
4. Remove ambient RNA (SoupX)
5. Detect doublets (scDblFinder)
6. Assign donors and add QC metrics
7. Merge into one `.h5ad` file and write a MultiQC report

**Part B: the analysis notebooks** (`analysis/`)

QC filtering, integration and clustering, annotation, and pseudobulk DESeq2 with pathway analysis.

Example data: the Kang et al. 2018 interferon-β PBMC dataset (GEO GSE96583).

## Setup

See [SETUP.md](SETUP.md) for preparing a Mac (and an AWS virtual machine for full-size runs).

## Progress

Daily notes are in [LOG.md](LOG.md).
