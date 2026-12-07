# Hi, I'm Aswini Leela

**Genomics | Bioinformatics**

I develop and maintain bioinformatics pipelines for whole-genome assembly, metagenomics, and clinical genomics using Oxford Nanopore and PacBio HiFi sequencing technologies.

---

## Nextflow DSL2 Pipelines (v3.0.0)

Modular, reproducible pipelines built with [Nextflow](https://www.nextflow.io/). Each supports conda/Singularity and runs on local or SLURM HPC with a single `-profile` flag.

### Genome Assembly & Annotation

| Repository | Description | DOI |
|:-----------|:------------|:---:|
| [genome-assembly-nf](https://github.com/aswinileela/genome-assembly-nf) | Long-read genome assembly and annotation (ONT / PacBio HiFi / Illumina) | [![DOI](https://img.shields.io/badge/DOI-10.5281%2Fzenodo.24908809-blue)](https://doi.org/10.5281/zenodo.24908809) |
| [genome-annotation-nf](https://github.com/aswinileela/genome-annotation-nf) | Gene prediction: Augustus, BRAKER3, Liftoff, EvidenceModeler, InterProScan | [![DOI](https://img.shields.io/badge/DOI-10.5281%2Fzenodo.24908879-blue)](https://doi.org/10.5281/zenodo.24908879) |
| [assembly-qc-nf](https://github.com/aswinileela/assembly-qc-nf) | Assembly QC: QUAST, BUSCO, Merqury k-mer QV, coverage analysis | [![DOI](https://img.shields.io/badge/DOI-10.5281%2Fzenodo.24908897-blue)](https://doi.org/10.5281/zenodo.24908897) |
| [hic-scaffolding-nf](https://github.com/aswinileela/hic-scaffolding-nf) | Hi-C scaffolding with YaHS, Pairtools, and Juicer contact maps | [![DOI](https://img.shields.io/badge/DOI-10.5281%2Fzenodo.24908871-blue)](https://doi.org/10.5281/zenodo.24908871) |
| [haplotype-phasing-nf](https://github.com/aswinileela/haplotype-phasing-nf) | Haplotype phasing with WhatsHap and HapCUT2 | [![DOI](https://img.shields.io/badge/DOI-10.5281%2Fzenodo.24908891-blue)](https://doi.org/10.5281/zenodo.24908891) |
| [repeatome-nf](https://github.com/aswinileela/repeatome-nf) | Repeat annotation: RepeatModeler2, EDTA, RepeatMasker, TE landscapes | [![DOI](https://img.shields.io/badge/DOI-10.5281%2Fzenodo.24908903-blue)](https://doi.org/10.5281/zenodo.24908903) |
| [synteny-nf](https://github.com/aswinileela/synteny-nf) | Genome synteny analysis with SyRI, plotsr, and GENESPACE | [![DOI](https://img.shields.io/badge/DOI-10.5281%2Fzenodo.24908901-blue)](https://doi.org/10.5281/zenodo.24908901) |

### Transcriptomics

| Repository | Description | DOI |
|:-----------|:------------|:---:|
| [rnaseq-nf](https://github.com/aswinileela/rnaseq-nf) | Bulk RNA-seq differential expression with DESeq2 and pathway enrichment | [![DOI](https://img.shields.io/badge/DOI-10.5281%2Fzenodo.24908817-blue)](https://doi.org/10.5281/zenodo.24908817) |
| [scrna-10x-nf](https://github.com/aswinileela/scrna-10x-nf) | 10x scRNA-seq: CellRanger, SoupX, DoubletFinder, Seurat, Harmony | [![DOI](https://img.shields.io/badge/DOI-10.5281%2Fzenodo.24908829-blue)](https://doi.org/10.5281/zenodo.24908829) |
| [isoseq-nf](https://github.com/aswinileela/isoseq-nf) | PacBio Iso-Seq full-length transcriptome with SQANTI3 QC | [![DOI](https://img.shields.io/badge/DOI-10.5281%2Fzenodo.24908839-blue)](https://doi.org/10.5281/zenodo.24908839) |
| [diff-splicing-nf](https://github.com/aswinileela/diff-splicing-nf) | Differential alternative splicing with rMATS and SUPPA2 | [![DOI](https://img.shields.io/badge/DOI-10.5281%2Fzenodo.24908906-blue)](https://doi.org/10.5281/zenodo.24908906) |
| [spatial-transcriptomics-nf](https://github.com/aswinileela/spatial-transcriptomics-nf) | 10x Visium spatial transcriptomics with Space Ranger and Squidpy | [![DOI](https://img.shields.io/badge/DOI-10.5281%2Fzenodo.24908908-blue)](https://doi.org/10.5281/zenodo.24908908) |

### Metagenomics & Microbiome

| Repository | Description | DOI |
|:-----------|:------------|:---:|
| [metagenome-shotgun-nf](https://github.com/aswinileela/metagenome-shotgun-nf) | Whole metagenome shotgun profiling and MAG recovery | [![DOI](https://img.shields.io/badge/DOI-10.5281%2Fzenodo.24908831-blue)](https://doi.org/10.5281/zenodo.24908831) |
| [metaphlan-humann3-nf](https://github.com/aswinileela/metaphlan-humann3-nf) | Functional metagenomics with MetaPhlAn4 and HUMAnN3 | [![DOI](https://img.shields.io/badge/DOI-10.5281%2Fzenodo.24908841-blue)](https://doi.org/10.5281/zenodo.24908841) |
| [amr-profiling-nf](https://github.com/aswinileela/amr-profiling-nf) | AMR gene detection: AMRFinderPlus, RGI/CARD, ResFinder | [![DOI](https://img.shields.io/badge/DOI-10.5281%2Fzenodo.24908844-blue)](https://doi.org/10.5281/zenodo.24908844) |
| [breast-microbiome-nf](https://github.com/aswinileela/breast-microbiome-nf) | Breast cancer microbiome with decontam and ML classifiers | [![DOI](https://img.shields.io/badge/DOI-10.5281%2Fzenodo.24908864-blue)](https://doi.org/10.5281/zenodo.24908864) |

### 16S / Amplicon

| Repository | Description | DOI |
|:-----------|:------------|:---:|
| [16s-qiime2-nf](https://github.com/aswinileela/16s-qiime2-nf) | 16S rRNA amplicon analysis with QIIME2 and DADA2 | [![DOI](https://img.shields.io/badge/DOI-10.5281%2Fzenodo.24908813-blue)](https://doi.org/10.5281/zenodo.24908813) |
| [cancer-microbiome-qiime2-nf](https://github.com/aswinileela/cancer-microbiome-qiime2-nf) | Tumour-associated microbiome amplicon analysis with QIIME2 | [![DOI](https://img.shields.io/badge/DOI-10.5281%2Fzenodo.24908860-blue)](https://doi.org/10.5281/zenodo.24908860) |
| [edna-metabarcoding-nf](https://github.com/aswinileela/edna-metabarcoding-nf) | eDNA metabarcoding: DADA2, BLASTn taxonomy, vegan diversity | [![DOI](https://img.shields.io/badge/DOI-10.5281%2Fzenodo.24908885-blue)](https://doi.org/10.5281/zenodo.24908885) |

### Epigenomics

| Repository | Description | DOI |
|:-----------|:------------|:---:|
| [chipseq-nf](https://github.com/aswinileela/chipseq-nf) | ChIP-seq peak calling with MACS3 and DiffBind | [![DOI](https://img.shields.io/badge/DOI-10.5281%2Fzenodo.24908912-blue)](https://doi.org/10.5281/zenodo.24908912) |
| [methylation-nf](https://github.com/aswinileela/methylation-nf) | ONT DNA methylation analysis with modkit and DSS | [![DOI](https://img.shields.io/badge/DOI-10.5281%2Fzenodo.24908893-blue)](https://doi.org/10.5281/zenodo.24908893) |

### Variant Calling & Clinical Genomics

| Repository | Description | DOI |
|:-----------|:------------|:---:|
| [wes-gatk4-nf](https://github.com/aswinileela/wes-gatk4-nf) | WES/WGS variant calling with GATK4 best practices | [![DOI](https://img.shields.io/badge/DOI-10.5281%2Fzenodo.24908823-blue)](https://doi.org/10.5281/zenodo.24908823) |
| [variant-disease-nf](https://github.com/aswinileela/variant-disease-nf) | Clinical variant annotation with ACMG classification | [![DOI](https://img.shields.io/badge/DOI-10.5281%2Fzenodo.24908858-blue)](https://doi.org/10.5281/zenodo.24908858) |
| [sv-discovery-nf](https://github.com/aswinileela/sv-discovery-nf) | Multi-caller SV discovery: Sniffles2, Manta, DELLY, SURVIVOR | [![DOI](https://img.shields.io/badge/DOI-10.5281%2Fzenodo.24908875-blue)](https://doi.org/10.5281/zenodo.24908875) |
| [cardiometabolic-wgs-nf](https://github.com/aswinileela/cardiometabolic-wgs-nf) | Cardiometabolic WGS with ACMG gene panel filtering | [![DOI](https://img.shields.io/badge/DOI-10.5281%2Fzenodo.24908867-blue)](https://doi.org/10.5281/zenodo.24908867) |

### Cancer Genomics

| Repository | Description | DOI |
|:-----------|:------------|:---:|
| [cancer-somatic-nf](https://github.com/aswinileela/cancer-somatic-nf) | Tumour-normal somatic calling: Mutect2, Strelka2, Manta, CNVkit, SigProfiler | [![DOI](https://img.shields.io/badge/DOI-10.5281%2Fzenodo.24908848-blue)](https://doi.org/10.5281/zenodo.24908848) |
| [scrna-cancer-nf](https://github.com/aswinileela/scrna-cancer-nf) | Cancer scRNA-seq: InferCNV, SCENIC, CellChat, Monocle3 | [![DOI](https://img.shields.io/badge/DOI-10.5281%2Fzenodo.24908850-blue)](https://doi.org/10.5281/zenodo.24908850) |
| [somatic-svcnv-nf](https://github.com/aswinileela/somatic-svcnv-nf) | Somatic SV/CNV: Manta, DELLY, CNVkit, FACETS, SURVIVOR | [![DOI](https://img.shields.io/badge/DOI-10.5281%2Fzenodo.24908914-blue)](https://doi.org/10.5281/zenodo.24908914) |
| [tumour-evolution-nf](https://github.com/aswinileela/tumour-evolution-nf) | Tumour clonal evolution with PyClone-VI and PhyloWGS | [![DOI](https://img.shields.io/badge/DOI-10.5281%2Fzenodo.24908916-blue)](https://doi.org/10.5281/zenodo.24908916) |

### Population Genomics & Phylogenomics

| Repository | Description | DOI |
|:-----------|:------------|:---:|
| [popgen-nf](https://github.com/aswinileela/popgen-nf) | Population genomics: ADMIXTURE, PCA, PSMC, selection scans | [![DOI](https://img.shields.io/badge/DOI-10.5281%2Fzenodo.24908852-blue)](https://doi.org/10.5281/zenodo.24908852) |
| [phylogenomics-nf](https://github.com/aswinileela/phylogenomics-nf) | Multi-species phylogenomics: OrthoFinder, ASTRAL-III, MCMCTree | [![DOI](https://img.shields.io/badge/DOI-10.5281%2Fzenodo.24908856-blue)](https://doi.org/10.5281/zenodo.24908856) |
| [pangenome-nf](https://github.com/aswinileela/pangenome-nf) | Bacterial pangenome analysis with Panaroo and core-genome phylogeny | [![DOI](https://img.shields.io/badge/DOI-10.5281%2Fzenodo.24908835-blue)](https://doi.org/10.5281/zenodo.24908835) |

### Microbial & Viral Genomics

| Repository | Description | DOI |
|:-----------|:------------|:---:|
| [bacterial-wgs-nf](https://github.com/aswinileela/bacterial-wgs-nf) | Bacterial WGS: SPAdes, Prokka, MLST, Snippy, IQ-TREE2 | [![DOI](https://img.shields.io/badge/DOI-10.5281%2Fzenodo.24908821-blue)](https://doi.org/10.5281/zenodo.24908821) |
| [viral-genomics-nf](https://github.com/aswinileela/viral-genomics-nf) | Viral genome assembly, lineage assignment, and phylogenetics | [![DOI](https://img.shields.io/badge/DOI-10.5281%2Fzenodo.24908862-blue)](https://doi.org/10.5281/zenodo.24908862) |

---

## Agent Framework

| Repository | Description | DOI |
|:-----------|:------------|:---:|
| [bioagents](https://github.com/aswinileela/bioagents) | LLM-powered bioinformatics framework — 48 pipelines, local or HPC compute | [![DOI](https://img.shields.io/badge/DOI-10.5281%2Fzenodo.24909849-blue)](https://doi.org/10.5281/zenodo.24909849) |

---

## End-to-End Pipelines

| Repository | Description | DOI |
|:-----------|:------------|:---:|
| [Assembly-End-to-End-Pipeline](https://github.com/aswinileela/Assembly-End-to-End-Pipeline) | Full genome assembly: FASTQ to QC to assembly to polishing to annotation | [![DOI](https://img.shields.io/badge/DOI-10.5281%2Fzenodo.21024356-blue)](https://doi.org/10.5281/zenodo.21024356) |
| [16S-End-to-End-Pipeline](https://github.com/aswinileela/16S-End-to-End-Pipeline) | Full 16S amplicon: FASTQ to QIIME2 to DADA2 to taxonomy to diversity | [![DOI](https://img.shields.io/badge/DOI-10.5281%2Fzenodo.21024294-blue)](https://doi.org/10.5281/zenodo.21024294) |

---

## Standalone Tools

| Repository | Description | DOI |
|:-----------|:------------|:---:|
| [cardioGxE](https://github.com/aswinileela/cardioGxE) | Cardiometabolic gene-environment interaction analysis | [![DOI](https://img.shields.io/badge/DOI-10.5281%2Fzenodo.24484677-blue)](https://doi.org/10.5281/zenodo.24484677) |
| [yDiversity](https://github.com/aswinileela/yDiversity) | Y-chromosome diversity analysis | [![DOI](https://img.shields.io/badge/DOI-10.5281%2Fzenodo.24484681-blue)](https://doi.org/10.5281/zenodo.24484681) |
| [popgenViz](https://github.com/aswinileela/popgenViz) | Population genetics visualisation toolkit | [![DOI](https://img.shields.io/badge/DOI-10.5281%2Fzenodo.24484679-blue)](https://doi.org/10.5281/zenodo.24484679) |
| [assemblyQC](https://github.com/aswinileela/assemblyQC) | Assembly quality control utilities | [![DOI](https://img.shields.io/badge/DOI-10.5281%2Fzenodo.24484673-blue)](https://doi.org/10.5281/zenodo.24484673) |

---

## Workshop

| Repository | Description |
|:-----------|:------------|
| [edna-metabarcoding-workshop](https://github.com/aswinileela/edna-metabarcoding-workshop) | eDNA metabarcoding workshop materials |

---

<details>
<summary><h2>Earlier Pipeline Versions (v2 / v1)</h2></summary>

### Nextflow Conversions (v2.0.0)

| Repository | Description | DOI |
|:-----------|:------------|:---:|
| [Full-PacBio-Assembly-Pipeline_nf](https://github.com/aswinileela/Full-PacBio-Assembly-Pipeline_nf) | QC, Hifiasm, purge_dups, ntLink scaffold, BUSCO/QUAST | [![DOI](https://img.shields.io/badge/DOI-10.5281%2Fzenodo.21024392-blue)](https://doi.org/10.5281/zenodo.21024392) |
| [PacBio-Assembly-Pipeline_nf](https://github.com/aswinileela/PacBio-Assembly-Pipeline_nf) | Jellyfish, Hifiasm, BUSCO, assembly-stats | [![DOI](https://img.shields.io/badge/DOI-10.5281%2Fzenodo.21024455-blue)](https://doi.org/10.5281/zenodo.21024455) |
| [ONT-Assembly_nf](https://github.com/aswinileela/ONT-Assembly_nf) | Porechop, minimap2, FreeBayes + BCFtools | [![DOI](https://img.shields.io/badge/DOI-10.5281%2Fzenodo.21024437-blue)](https://doi.org/10.5281/zenodo.21024437) |
| [Assembly-Polishing-and-Annotation_nf](https://github.com/aswinileela/Assembly-Polishing-and-Annotation_nf) | pbmm2, gcpp polishing, LiftOff, BUSCO | [![DOI](https://img.shields.io/badge/DOI-10.5281%2Fzenodo.21024362-blue)](https://doi.org/10.5281/zenodo.21024362) |
| [verkko_HPC_nf](https://github.com/aswinileela/verkko_HPC_nf) | Verkko T2T assembly (HiFi + ONT) | [![DOI](https://img.shields.io/badge/DOI-10.5281%2Fzenodo.21024525-blue)](https://doi.org/10.5281/zenodo.21024525) |
| [humann3_HPC_nf](https://github.com/aswinileela/humann3_HPC_nf) | FastQC, KneadData, HUMAnN3, renorm, join | [![DOI](https://img.shields.io/badge/DOI-10.5281%2Fzenodo.21024513-blue)](https://doi.org/10.5281/zenodo.21024513) |
| [metaphlan_HPC_nf](https://github.com/aswinileela/metaphlan_HPC_nf) | BWA host removal, MetaPhlAn4, merge tables | [![DOI](https://img.shields.io/badge/DOI-10.5281%2Fzenodo.21024517-blue)](https://doi.org/10.5281/zenodo.21024517) |
| [Metaphlan4-Analysis_nf](https://github.com/aswinileela/Metaphlan4-Analysis_nf) | MetaPhlAn4 + Kraken2 + Bracken | [![DOI](https://img.shields.io/badge/DOI-10.5281%2Fzenodo.21024410-blue)](https://doi.org/10.5281/zenodo.21024410) |
| [OA_Microbiome_nf](https://github.com/aswinileela/OA_Microbiome_nf) | Host removal, MetaPhlAn4, merge | [![DOI](https://img.shields.io/badge/DOI-10.5281%2Fzenodo.21024431-blue)](https://doi.org/10.5281/zenodo.21024431) |
| [ONT_Metagenomics_nf](https://github.com/aswinileela/ONT_Metagenomics_nf) | Filtlong, Porechop, Kraken2, Bracken, DeepARG | [![DOI](https://img.shields.io/badge/DOI-10.5281%2Fzenodo.21024443-blue)](https://doi.org/10.5281/zenodo.21024443) |
| [Shotgun-Metagenomics_nf](https://github.com/aswinileela/Shotgun-Metagenomics_nf) | FastQC, bowtie2, metaSPAdes, MetaBat2, MetaPhlAn4 | [![DOI](https://img.shields.io/badge/DOI-10.5281%2Fzenodo.21024500-blue)](https://doi.org/10.5281/zenodo.21024500) |
| [Shotgun-Metagenomics-Kraken_nf](https://github.com/aswinileela/Shotgun-Metagenomics-Kraken_nf) | MEGAHIT, Kraken2, Bracken, Prokka | [![DOI](https://img.shields.io/badge/DOI-10.5281%2Fzenodo.21024498-blue)](https://doi.org/10.5281/zenodo.21024498) |
| [16s-Qiime2-Analysis_nf](https://github.com/aswinileela/16s-Qiime2-Analysis_nf) | QIIME2, DADA2, phylogeny, taxonomy, diversity | [![DOI](https://img.shields.io/badge/DOI-10.5281%2Fzenodo.21024352-blue)](https://doi.org/10.5281/zenodo.21024352) |
| [16s-Analysis-R_nf](https://github.com/aswinileela/16s-Analysis-R_nf) | R phyloseq + DESeq2 wrapped in Nextflow | [![DOI](https://img.shields.io/badge/DOI-10.5281%2Fzenodo.21024298-blue)](https://doi.org/10.5281/zenodo.21024298) |
| [ONT_Microbiome_nf](https://github.com/aswinileela/ONT_Microbiome_nf) | Cutadapt, QIIME2, DADA2, taxonomy | [![DOI](https://img.shields.io/badge/DOI-10.5281%2Fzenodo.21024451-blue)](https://doi.org/10.5281/zenodo.21024451) |
| [PacBio-Sequel-IIe-Amplicon-Sequencing-Analysis_nf](https://github.com/aswinileela/PacBio-Sequel-IIe-Amplicon-Sequencing-Analysis_nf) | FastQC, Canu, minimap2, GATK + FreeBayes | [![DOI](https://img.shields.io/badge/DOI-10.5281%2Fzenodo.21024463-blue)](https://doi.org/10.5281/zenodo.21024463) |
| [WES-GATK-Analysis_nf](https://github.com/aswinileela/WES-GATK-Analysis_nf) | BWA-MEM, MarkDuplicates, BQSR, HaplotypeCaller | [![DOI](https://img.shields.io/badge/DOI-10.5281%2Fzenodo.21024603-blue)](https://doi.org/10.5281/zenodo.21024603) |
| [nf_grep](https://github.com/aswinileela/nf_grep) | Rare-variant discovery: BWA/minimap2, Freebayes + GATK, VEP | [![DOI](https://img.shields.io/badge/DOI-10.5281%2Fzenodo.21817024-blue)](https://doi.org/10.5281/zenodo.21817024) |
| [GREP_nf](https://github.com/aswinileela/GREP_nf) | FreeBayes, VEP annotation + optional Hifiasm trio assembly | [![DOI](https://img.shields.io/badge/DOI-10.5281%2Fzenodo.21024404-blue)](https://doi.org/10.5281/zenodo.21024404) |
| [Variant-Calling-with-Sniffles_nf](https://github.com/aswinileela/Variant-Calling-with-Sniffles_nf) | Flye, Racon, minimap2, Sniffles structural variants | [![DOI](https://img.shields.io/badge/DOI-10.5281%2Fzenodo.21024509-blue)](https://doi.org/10.5281/zenodo.21024509) |
| [GATK-Mutect2_nf](https://github.com/aswinileela/GATK-Mutect2_nf) | MarkDuplicates, Mutect2, FilterMutectCalls (tumour/normal) | [![DOI](https://img.shields.io/badge/DOI-10.5281%2Fzenodo.21024398-blue)](https://doi.org/10.5281/zenodo.21024398) |
| [Checking-Unmapped-Reads_nf](https://github.com/aswinileela/Checking-Unmapped-Reads_nf) | samtools unmapped extraction, bcftools variant call | [![DOI](https://img.shields.io/badge/DOI-10.5281%2Fzenodo.21024380-blue)](https://doi.org/10.5281/zenodo.21024380) |
| [PopGen_nf](https://github.com/aswinileela/PopGen_nf) | PCA/ADMIXTURE/FST, ROH, burden tests | [![DOI](https://img.shields.io/badge/DOI-10.5281%2Fzenodo.21817078-blue)](https://doi.org/10.5281/zenodo.21817078) |
| [RNASeq-Analysis_nf](https://github.com/aswinileela/RNASeq-Analysis_nf) | FastQC, HISAT2, STAR, MultiQC | [![DOI](https://img.shields.io/badge/DOI-10.5281%2Fzenodo.21024477-blue)](https://doi.org/10.5281/zenodo.21024477) |
| [SARS-CoV-2-Analysis_nf](https://github.com/aswinileela/SARS-CoV-2-Analysis_nf) | Parallel MAFFT alignment for SARS-CoV-2 genomes | [![DOI](https://img.shields.io/badge/DOI-10.5281%2Fzenodo.21024491-blue)](https://doi.org/10.5281/zenodo.21024491) |
| [R-Scatter-Plots_nf](https://github.com/aswinileela/R-Scatter-Plots_nf) | ggplot2 scatter plots wrapped in Nextflow | [![DOI](https://img.shields.io/badge/DOI-10.5281%2Fzenodo.21024471-blue)](https://doi.org/10.5281/zenodo.21024471) |
| [Network-Speed-Info_nf](https://github.com/aswinileela/Network-Speed-Info_nf) | speedtest-cli network monitoring | [![DOI](https://img.shields.io/badge/DOI-10.5281%2Fzenodo.21024425-blue)](https://doi.org/10.5281/zenodo.21024425) |
| [Net_nf](https://github.com/aswinileela/Net_nf) | Network connectivity check | [![DOI](https://img.shields.io/badge/DOI-10.5281%2Fzenodo.21024416-blue)](https://doi.org/10.5281/zenodo.21024416) |
| [Remote-Access-with-VPN_nf](https://github.com/aswinileela/Remote-Access-with-VPN_nf) | Remote access connectivity check | [![DOI](https://img.shields.io/badge/DOI-10.5281%2Fzenodo.21024483-blue)](https://doi.org/10.5281/zenodo.21024483) |
| [Batch-Install-Linux-Packages-MultiplePCs_nf](https://github.com/aswinileela/Batch-Install-Linux-Packages-MultiplePCs_nf) | Parallel SSH Linux package installation | [![DOI](https://img.shields.io/badge/DOI-10.5281%2Fzenodo.21024370-blue)](https://doi.org/10.5281/zenodo.21024370) |

### Original Bash/Snakemake Pipelines (v1.0.0)

| Repository | Description | DOI |
|:-----------|:------------|:---:|
| [Full-PacBio-Assembly-Pipeline](https://github.com/aswinileela/Full-PacBio-Assembly-Pipeline) | PacBio HiFi assembly: Hifiasm, Canu, BUSCO, RagTag, SyRI | [![DOI](https://img.shields.io/badge/DOI-10.5281%2Fzenodo.21024387-blue)](https://doi.org/10.5281/zenodo.21024387) |
| [PacBio-Assembly-Pipeline](https://github.com/aswinileela/PacBio-Assembly-Pipeline) | PacBio HiFi assembly with purge_dups and Merqury QV | [![DOI](https://img.shields.io/badge/DOI-10.5281%2Fzenodo.21024453-blue)](https://doi.org/10.5281/zenodo.21024453) |
| [ONT-Assembly](https://github.com/aswinileela/ONT-Assembly) | ONT assembly with Flye, Racon, and variant calling | [![DOI](https://img.shields.io/badge/DOI-10.5281%2Fzenodo.21024435-blue)](https://doi.org/10.5281/zenodo.21024435) |
| [Assembly-Polishing-and-Annotation](https://github.com/aswinileela/Assembly-Polishing-and-Annotation) | Racon polishing, LiftOver, Exonerate, MAKER, BRAKER2 | [![DOI](https://img.shields.io/badge/DOI-10.5281%2Fzenodo.21024358-blue)](https://doi.org/10.5281/zenodo.21024358) |
| [verkko_HPC](https://github.com/aswinileela/verkko_HPC) | T2T assembly using Verkko (HiFi + ONT) | [![DOI](https://img.shields.io/badge/DOI-10.5281%2Fzenodo.21024521-blue)](https://doi.org/10.5281/zenodo.21024521) |
| [Metaphlan4-Analysis](https://github.com/aswinileela/Metaphlan4-Analysis) | MetaPhlAn4 + HUMAnN3: host removal, assembly, binning, profiling | [![DOI](https://img.shields.io/badge/DOI-10.5281%2Fzenodo.21024408-blue)](https://doi.org/10.5281/zenodo.21024408) |
| [Shotgun-Metagenomics](https://github.com/aswinileela/Shotgun-Metagenomics) | Full shotgun pipeline: metaSPAdes, MetaBat2, MetaPhlAn, HUMAnN | [![DOI](https://img.shields.io/badge/DOI-10.5281%2Fzenodo.21024493-blue)](https://doi.org/10.5281/zenodo.21024493) |
| [Shotgun-Metagenomics-Kraken](https://github.com/aswinileela/Shotgun-Metagenomics-Kraken) | MEGAHIT + Kraken2 + Bracken metagenomics | [![DOI](https://img.shields.io/badge/DOI-10.5281%2Fzenodo.21024495-blue)](https://doi.org/10.5281/zenodo.21024495) |
| [ONT_Metagenomics](https://github.com/aswinileela/ONT_Metagenomics) | ONT shotgun metagenomics with Kraken2 and DeepARG | [![DOI](https://img.shields.io/badge/DOI-10.5281%2Fzenodo.21024441-blue)](https://doi.org/10.5281/zenodo.21024441) |
| [humann3_HPC](https://github.com/aswinileela/humann3_HPC) | HUMAnN3 functional profiling on HPC | [![DOI](https://img.shields.io/badge/DOI-10.5281%2Fzenodo.21024511-blue)](https://doi.org/10.5281/zenodo.21024511) |
| [metaphlan_HPC](https://github.com/aswinileela/metaphlan_HPC) | MetaPhlAn4 HPC pipeline | [![DOI](https://img.shields.io/badge/DOI-10.5281%2Fzenodo.21024515-blue)](https://doi.org/10.5281/zenodo.21024515) |
| [OA_Microbiome](https://github.com/aswinileela/OA_Microbiome) | MetaPhlAn4 direct profiling for microbiome studies | [![DOI](https://img.shields.io/badge/DOI-10.5281%2Fzenodo.21024427-blue)](https://doi.org/10.5281/zenodo.21024427) |
| [16s-Qiime2-Analysis](https://github.com/aswinileela/16s-Qiime2-Analysis) | QIIME2 + DADA2 16S pipeline | [![DOI](https://img.shields.io/badge/DOI-10.5281%2Fzenodo.21024302-blue)](https://doi.org/10.5281/zenodo.21024302) |
| [16s-Analysis-R](https://github.com/aswinileela/16s-Analysis-R) | DADA2 in R with Phyloseq and BLAST validation | [![DOI](https://img.shields.io/badge/DOI-10.5281%2Fzenodo.21024296-blue)](https://doi.org/10.5281/zenodo.21024296) |
| [ONT_Microbiome](https://github.com/aswinileela/ONT_Microbiome) | ONT 16S microbiome pipeline (cutadapt + QIIME2) | [![DOI](https://img.shields.io/badge/DOI-10.5281%2Fzenodo.21024447-blue)](https://doi.org/10.5281/zenodo.21024447) |
| [PacBio-Sequel-IIe-Amplicon-Sequencing-Analysis](https://github.com/aswinileela/PacBio-Sequel-IIe-Amplicon-Sequencing-Analysis) | PacBio amplicon: Canu + GATK + FreeBayes | [![DOI](https://img.shields.io/badge/DOI-10.5281%2Fzenodo.21024457-blue)](https://doi.org/10.5281/zenodo.21024457) |
| [WES-GATK-Analysis](https://github.com/aswinileela/WES-GATK-Analysis) | Snakemake WES pipeline: GATK HaplotypeCaller + joint genotyping | |
| [GREP](https://github.com/aswinileela/GREP) | WGS: BWA, FreeBayes, VEP annotation, trio assembly | [![DOI](https://img.shields.io/badge/DOI-10.5281%2Fzenodo.21024402-blue)](https://doi.org/10.5281/zenodo.21024402) |
| [Variant-Calling-with-Sniffles](https://github.com/aswinileela/Variant-Calling-with-Sniffles) | ONT structural variant calling with Sniffles2 | [![DOI](https://img.shields.io/badge/DOI-10.5281%2Fzenodo.21024505-blue)](https://doi.org/10.5281/zenodo.21024505) |
| [GATK-Mutect2](https://github.com/aswinileela/GATK-Mutect2) | Somatic variant calling for cancer genomics | [![DOI](https://img.shields.io/badge/DOI-10.5281%2Fzenodo.21024394-blue)](https://doi.org/10.5281/zenodo.21024394) |
| [Checking-Unmapped-Reads](https://github.com/aswinileela/Checking-Unmapped-Reads) | Variant calling on unmapped reads | [![DOI](https://img.shields.io/badge/DOI-10.5281%2Fzenodo.21024372-blue)](https://doi.org/10.5281/zenodo.21024372) |
| [RNASeq-Analysis](https://github.com/aswinileela/RNASeq-Analysis) | RNA-Seq alignment: HISAT2, STAR | [![DOI](https://img.shields.io/badge/DOI-10.5281%2Fzenodo.21024475-blue)](https://doi.org/10.5281/zenodo.21024475) |
| [SARS-CoV-2-Analysis](https://github.com/aswinileela/SARS-CoV-2-Analysis) | Large-scale SARS-CoV-2 genome alignment (MAFFT) | [![DOI](https://img.shields.io/badge/DOI-10.5281%2Fzenodo.21024487-blue)](https://doi.org/10.5281/zenodo.21024487) |
| [R-Scatter-Plots](https://github.com/aswinileela/R-Scatter-Plots) | Publication-quality scatter and box plots in R | [![DOI](https://img.shields.io/badge/DOI-10.5281%2Fzenodo.21024467-blue)](https://doi.org/10.5281/zenodo.21024467) |
| [Network-Speed-Info](https://github.com/aswinileela/Network-Speed-Info) | Network speed monitoring scripts | [![DOI](https://img.shields.io/badge/DOI-10.5281%2Fzenodo.21024420-blue)](https://doi.org/10.5281/zenodo.21024420) |

</details>

---

## Citation

If you use any of these pipelines in your research, please cite the relevant repository using the `CITATION.cff` file or the Zenodo DOI.

---

**Contact:** aswinileela7@gmail.com
