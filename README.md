# Task-02-database-search

## 1. Overview
This repository contains the raw BLAST search output (`blast_results.txt`), recorded search parameters, an annotation table of the top hits, and a biological interpretation for the human **HBB** (Hemoglobin Subunit Beta) nucleotide query sequence (628 bp).

## 2. How to Reproduce (Run) This Search
1. Go to [EMBL-EBI NCBI BLAST](https://www.ebi.ac.uk/jdispatcher/sss/ncbiblast) and select the **Nucleotide** tab (`blastn`).
2. Paste the *HBB* FASTA nucleotide sequence into the query box.
3. Keep the default EMBL-ENA nucleotide database and algorithm parameters listed below, then click **Submit**.

## 3. Search Parameters Recorded
- **Tool:** EMBL-EBI NCBI BLAST (`blastn`)
- **Database:** EMBL-ENA (Standard Nucleotide Database, including Patent sequences)
- **Sequence Type:** Nucleotide (DNA/mRNA)
- **Scoring & Thresholds:** Default EMBL-EBI `blastn` parameters (Expect threshold: `10`, Match/Mismatch scores: `1/-3`, Gap penalties: Existence `5`, Extension `2`)

## 4. Annotation Table (Top 6 Best Matches)
| Rank | DB:ID (Accession) | Description / Source | Length (bp) | Score (Bits) | Identity (%) | Positives (%) | E-value |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | `EM_PAT:OO240293.1` | Sequence 27 from patent US 11344609 | 628 | 1,245.4 | 100.0% | 100.0% | 0 |
| 2 | `EM_PAT:PT692143.1` | Sequence 38 from patent US 12133884 | 628 | 1,245.4 | 100.0% | 100.0% | 0 |
| 3 | `EM_PAT:MY606488.1` | Sequence 27 from patent US 11142760 | 628 | 1,245.4 | 100.0% | 100.0% | 0 |
| 4 | `EM_PAT:GY330930.1` | Sequence 3941 from patent US 7998689 | 753 | 1,245.4 | 100.0% | 100.0% | 0 |
| 5 | `EM_PAT:OT535648.1` | Sequence 27 from patent US 11752202 | 628 | 1,245.4 | 100.0% | 100.0% | 0 |
| 6 | `EM_PAT:OS634923.1` | Sequence 140165 from patent US 11446398 | 628 | 1,245.4 | 100.0% | 100.0% | 0 |

## 5. Interpretation of Hits
- **Exact Sequence Match & Statistical Significance:** All top 6 hits show **100.0% sequence identity**, a high bit score (**1,245.4**), and an **E-value of 0**. An E-value of 0 confirms that these alignments are biologically exact and not the result of random chance.
- **Why Patent Sequences (`EM_PAT`) Dominate:** Every top hit originates from the EMBL Patent division (`EM_PAT`) rather than standard annotated gene entries. Because *HBB* is a major clinical target for gene therapies (such as CRISPR-based treatments for sickle cell disease and beta-thalassemia), its exact cDNA/mRNA sequence appears repeatedly in biotechnology patent filings.
- **Sequence Length Variation (Hit #4):** Five of the top six hits are exactly **628 bp**, matching the full length of the *HBB* query sequence. Hit #4 (`EM_PAT:GY330930.1`) is longer (**753 bp**) while retaining the exact same bit score (1,245.4) and 100% identity, indicating that this patent record contains the complete 628 bp *HBB* sequence along with additional flanking or vector/untranslated region (UTR) nucleotides.
- **Decision / Next Step Note:** While `EM_PAT` confirms the exact identity of the query, a follow-up search restricted to a curated reference database (such as RefSeq or Ensembl) would be used to retrieve standard gene-level annotations (exons, introns, and cross-species orthologs) without patent redundancy.
```[cite: 5, 6]


