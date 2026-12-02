# TLEseq - A unifying neuropathological spectrum underlies medial temporal lobe epilepsy

## Overview and study design

This repository contains R scripts and analysis workflows for investigating the molecular and spatial organization of the human hippocampus in temporal lobe epilepsy.

We use high-resolution, single-cell spatial transcriptomics generated with the 10x Genomics Xenium platform to examine cell-type composition, transcriptional states, and regional organization across hippocampal tissue from individuals with epilepsy and postmortem controls.

The repository is intended to document the computational analyses and support reproducibility of findings in our publication [link publication when available]

<img width="1746" height="433" alt="Fig1_Github" src="https://github.com/user-attachments/assets/414b1950-c8ec-43b0-bf31-d32f516645c7" />



## Repository organization

| Folder | Contents |
| --- | --- |
| `1_MegaData/` | Dataset integration, global cell annotations, quality control, and sample-level analyses |
| `2_domain_analysis/` | Hippocampal domains, regional gene expression, and cell-type composition |
| `3_ExcitatoryNeurons_analysis/` | Excitatory neuron subtypes and related analyses |
| `4_InhibitoryNeurons_analysis/` | Inhibitory neuron subtypes and related analyses |
| `5_Microglia_analysis` | Microglial cell states and associated analyses |
| `6_Patien-level-clustering_analysis/` | Patient-level pseudobulk profiles, PCA, and normalization comparisons |

Individual scripts are numbered where execution order is relevant. Some workflows require outputs from earlier processing steps.

## Data availability
All data is accessible on GEO under accession number GSE312749.
The repository contains raw data (for each sample: cell_boundaries.parquet, cell_feature_matrix.h5, cells.parquet, morphology.ome, nucleus_boundaries.parquet, transcripts.parquet) as well as the annotated dataset 'MegaData_v8_annotated_final.rds' which includes data from all 31 samples. 

## Interactive Website
We have created an interactive website to facilitate exploration of the data.
https://tleseq.med.ubc.ca/

## Cite our work
Kraus et al., Nature Neuroscience (under revision; update citation when available)



