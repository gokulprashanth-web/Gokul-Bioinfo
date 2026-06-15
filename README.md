# Gokul-Bioinfo
# Multi-Omics Integration & Connectivity Mapping Analysis for LUAD

## Overview

This project aims to identify potential therapeutic compounds and molecular targets for Lung Adenocarcinoma (LUAD) using a multi-omics and Connectivity Mapping (CMap) approach.

## Objectives

* Identify differentially expressed genes in TCGA-LUAD.
* Map genes to the LINCS L1000 database.
* Perform Connectivity Mapping analysis.
* Extract drug targets from negatively correlated compounds.
* Conduct KEGG pathway enrichment analysis.
* Construct Drug–Target–Pathway networks.

## Methodology

1. TCGA-LUAD Differential Expression Analysis
2. L1000 Gene Mapping
3. Connectivity Mapping (CMap)
4. Drug Target Extraction
5. KEGG Pathway Enrichment
6. Drug–Target–Pathway Network Construction

## Results

| Analysis            | Result |
| ------------------- | ------ |
| Input Genes         | 300    |
| L1000 Mapped Genes  | 255    |
| Candidate Compounds | 3056   |
| Drug Targets        | 738    |
| Drugs in Network    | 1123   |
| Targets in Network  | 635    |
| Enriched Pathways   | 203    |
| Relationships       | 42100  |

### Important Enriched Pathways

* Non-small Cell Lung Cancer
* EGFR Tyrosine Kinase Inhibitor Resistance
* Ras Signaling Pathway
* PD-L1 Expression and PD-1 Checkpoint Pathway
* PI3K-Akt Signaling Pathway
* MAPK Signaling Pathway

## Key Findings

* Identified 3056 candidate compounds with negative connectivity scores.
* Extracted 738 unique drug targets.
* Revealed 203 significantly enriched KEGG pathways.
* Constructed a comprehensive Drug–Target–Pathway network consisting of 42,100 relationships.

## Conclusion

The integration of transcriptomic analysis, Connectivity Mapping, and pathway enrichment successfully identified potential therapeutic targets and candidate drugs for LUAD. These findings provide insights into the molecular mechanisms of lung adenocarcinoma and support future drug repurposing studies.

## Tools and Databases

* R Programming
* TCGA
* LINCS L1000
* iLINCS
* clusterProfiler
* Cytoscape
