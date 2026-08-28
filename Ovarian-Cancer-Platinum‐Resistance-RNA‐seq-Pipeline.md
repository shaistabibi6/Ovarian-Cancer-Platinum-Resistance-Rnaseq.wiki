## Project Overview

This project investigates transcriptional differences between **platinum-sensitive** and **platinum-resistant** ovarian cancer (OV) patients using RNA sequencing (RNA-seq). Understanding which genes differ between these two groups may help explain why some patients respond to platinum-based chemotherapy while others develop resistance.

- **Organism:** Homo sapiens
- **Compute environment:** Dardel HPC cluster (PDC/NAISS)

## Dataset

- **Source:** [GEO accession GSE160626](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE160626)
- **Title:** Identification of transcriptional differences between platinum-sensitive/resistant OV patients
- **Platform:** Illumina HiSeq 3000, paired-end (~150 bp reads)
- **Samples used in this analysis:** 18 total
  - 10 Platinum-Sensitive
  - 8 Platinum-Resistant
  - (7 Normal samples exist in the original dataset, planned for a later phase)

## Primary Comparison

**Platinum-Sensitive vs Platinum-Resistant**

Two additional comparisons (Normal vs Sensitive, Normal vs Resistant) are planned for a later phase.

---

## Pipeline Summary

Raw FASTQ → FastQC → Trim Galore → FastQC → STAR alignment → featureCounts → DESeq2

| Step | Tool | Purpose |
|---|---|---|
| 1 | prefetch / fasterq-dump | Download raw sequencing data from SRA |
| 2 | FastQC | Quality check on raw reads |
| 3 | Trim Galore | Remove adapter contamination and low-quality bases |
| 4 | FastQC | Confirm cleanup worked |
| 5 | STAR | Align reads to the reference genome |
| 6 | featureCounts | Count reads per gene |
| 7 | DESeq2 (R) | Statistical comparison between groups |

---

## Step-by-Step Details

### 1. Data Download

Samples were downloaded from SRA using prefetch + fasterq-dump, then gzip-compressed. Downloads were run in throttled batches (--array=1-18%3, max 3 concurrent tasks) to manage storage usage.

### 2. Quality Control — FastQC (raw)

FastQC was run on raw reads to assess base quality, adapter content, and overall sequencing quality before any processing.

### 3. Trimming — Trim Galore

Adapter sequences and low-quality bases were removed. Read loss was minimal (e.g. 843 / 27.9M pairs in the test sample).

### 4. Quality Control — FastQC (trimmed) + MultiQC

FastQC was re-run on trimmed reads to confirm cleanup. MultiQC summary reports were generated for both raw and trimmed data across all 18 samples.

### 5. Reference Genome

- **Source:** GENCODE release 50
- **Files:** GRCh38.primary_assembly.genome.fa + gencode.v50.primary_assembly.annotation.gtf
- **Annotation size:** 78,941 genes, 11.2M lines
- **Genome build:** GENCODE/Ensembl GRCh38

### 6. Genome Indexing — STAR

Built once using STAR --runMode genomeGenerate. Final index size: ~30GB.

### 7. Alignment — STAR (2-pass mode)

Reads were aligned using --twopassMode Basic for improved splice-junction detection, with --outSAMtype BAM SortedByCoordinate.

**Result:** ~91.7% uniquely mapped reads on the test sample.

### 8. Gene-Level Counting — featureCounts

Reads per gene were counted across all 18 BAM files simultaneously using the GENCODE GTF annotation, with paired-end and reverse-stranded (-s 2) settings.

### 9. Statistical Analysis — DESeq2

Run in R (via the Rbio module on Dardel, bundling Bioconductor packages including DESeq2). Gene expression was compared between Resistant and Sensitive groups.

**Result:** 25 genes identified as significantly different (adjusted p-value / padj < 0.05) between platinum-Resistant and platinum-Sensitive patients.

Output file: Resistant_vs_Sensitive_results.csv, containing for every gene:
- baseMean — average expression level
- log2FoldChange — direction and magnitude of difference between groups
- padj — adjusted p-value

---

## HPC Environment Notes

- **Cluster:** Dardel (PDC/KTH), storage on Klemming (Lustre filesystem)
- **Job scheduler:** Slurm
- **Key modules used:**
  - bioinfo-tools (prerequisite for STAR, subread/featureCounts)
  - star/2.7.11a
  - subread/2.0.3 (featureCounts)
  - Rbio/3.22-cpeGNU-26.03 (R + Bioconductor incl. DESeq2)
- **Throttling pattern:** --array=1-18%3 used for download, trimming, and alignment stages.

## Folder Structure

Code/Shaista/
- FastQC/
- TrimGalore/
- STAR/
- featureCounts/
- DESeq2/

Data/Shaista/
- GSE160626/ (raw data, sample_list.txt)
- reference_genome/ (genome + STAR index)

Results/Shaista/
- fastqc_output/
- trimgalore_output/
- star_output/
- featurecounts_output/
- DESeq2_output/
- logs/

## Related Work

A preprint by Zhong et al. (2024, Research Square) used this same GSE160626 dataset to identify platinum-resistance-related gene signatures, which they then applied to a larger cohort (TCGA-OV, 377 patients) for survival analysis. From this same dataset, they reported 50 significant genes (narrowed to 26 after filtering).

## Next Steps

- Download and process the 7 Normal samples through the same pipeline
- Run Normal vs Sensitive and Normal vs Resistant comparisons
- Cross-reference significant genes against published literature and pathway databases
```