# Hi, I'm Aswini Leela 👋

**Genomics | Bioinformatics**

I develop and maintain bioinformatics pipelines for whole-genome assembly, metagenomics, and clinical genomics using Oxford Nanopore and PacBio HiFi sequencing technologies.

📧 aswinileela7@gmail.com

---

## Research Areas

- Long-read genome assembly (PacBio HiFi, Oxford Nanopore)
- Metagenomics and microbiome analysis
- Clinical genomics and variant calling
- Comparative genomics and synteny analysis
- Cancer genomics and tumour evolution
- Spatial and single-cell transcriptomics
- Population genomics and phylogenomics

---

## End-to-End Pipelines

| Repository | Description | DOI |
|---|---|---|
| [Assembly-End-to-End-Pipeline](https://github.com/aswinileela/Assembly-End-to-End-Pipeline) | Full genome assembly pipeline: FASTQ → QC → assembly → polishing → annotation → report | [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.21024356.svg)](https://doi.org/10.5281/zenodo.21024356) |
| [16S-End-to-End-Pipeline](https://github.com/aswinileela/16S-End-to-End-Pipeline) | Full 16S amplicon pipeline: FASTQ → QIIME2 → DADA2 → taxonomy → diversity → report | [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.21024294.svg)](https://doi.org/10.5281/zenodo.21024294) |

---

## Nextflow DSL2 Pipelines (v3.0.0)

Modular, reproducible pipelines using [Nextflow](https://www.nextflow.io/) with conda, Singularity, and SLURM support.

### Genome Assembly & QC
| Repository | Description | DOI |
|---|---|---|
| [genome-assembly-nf](https://github.com/aswinileela/genome-assembly-nf) | Long-read genome assembly and annotation (ONT/PacBio HiFi/Illumina) | [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24908809.svg)](https://doi.org/10.5281/zenodo.24908809) |
| [assembly-qc-nf](https://github.com/aswinileela/assembly-qc-nf) | Assembly QC: QUAST, BUSCO, Merqury k-mer QV, coverage analysis | [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24908897.svg)](https://doi.org/10.5281/zenodo.24908897) |
| [genome-annotation-nf](https://github.com/aswinileela/genome-annotation-nf) | Genome annotation: Augustus, BRAKER3, Liftoff, EvidenceModeler, InterProScan | [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24908879.svg)](https://doi.org/10.5281/zenodo.24908879) |
| [hic-scaffolding-nf](https://github.com/aswinileela/hic-scaffolding-nf) | Hi-C scaffolding with YaHS, Pairtools, and Juicer contact maps | [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24908871.svg)](https://doi.org/10.5281/zenodo.24908871) |
| [haplotype-phasing-nf](https://github.com/aswinileela/haplotype-phasing-nf) | Haplotype phasing with WhatsHap and HapCUT2 | [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24908891.svg)](https://doi.org/10.5281/zenodo.24908891) |
| [repeatome-nf](https://github.com/aswinileela/repeatome-nf) | Repeat annotation: RepeatModeler2, EDTA, RepeatMasker, TE landscapes | [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24908903.svg)](https://doi.org/10.5281/zenodo.24908903) |
| [synteny-nf](https://github.com/aswinileela/synteny-nf) | Genome synteny analysis with SyRI, plotsr, and GENESPACE | [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24908901.svg)](https://doi.org/10.5281/zenodo.24908901) |

### Metagenomics & Microbiome
| Repository | Description | DOI |
|---|---|---|
| [metagenome-shotgun-nf](https://github.com/aswinileela/metagenome-shotgun-nf) | Whole metagenome shotgun profiling and MAG recovery | [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24908831.svg)](https://doi.org/10.5281/zenodo.24908831) |
| [metaphlan-humann3-nf](https://github.com/aswinileela/metaphlan-humann3-nf) | Functional metagenomics with MetaPhlAn4 and HUMAnN3 | [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24908841.svg)](https://doi.org/10.5281/zenodo.24908841) |
| [amr-profiling-nf](https://github.com/aswinileela/amr-profiling-nf) | AMR gene detection: AMRFinderPlus, RGI/CARD, ResFinder | [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24908844.svg)](https://doi.org/10.5281/zenodo.24908844) |
| [breast-microbiome-nf](https://github.com/aswinileela/breast-microbiome-nf) | Breast cancer microbiome with decontam, ML classifiers | [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24908864.svg)](https://doi.org/10.5281/zenodo.24908864) |

### 16S / Amplicon
| Repository | Description | DOI |
|---|---|---|
| [16s-qiime2-nf](https://github.com/aswinileela/16s-qiime2-nf) | 16S rRNA amplicon analysis with QIIME2 and DADA2 | [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24908813.svg)](https://doi.org/10.5281/zenodo.24908813) |
| [cancer-microbiome-qiime2-nf](https://github.com/aswinileela/cancer-microbiome-qiime2-nf) | Tumor-associated microbiome amplicon analysis with QIIME2 | [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24908860.svg)](https://doi.org/10.5281/zenodo.24908860) |
| [edna-metabarcoding-nf](https://github.com/aswinileela/edna-metabarcoding-nf) | eDNA metabarcoding: DADA2, BLASTn taxonomy, vegan diversity | [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24908885.svg)](https://doi.org/10.5281/zenodo.24908885) |

### Transcriptomics
| Repository | Description | DOI |
|---|---|---|
| [rnaseq-nf](https://github.com/aswinileela/rnaseq-nf) | Bulk RNA-seq differential expression with DESeq2 and pathway enrichment | [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24908817.svg)](https://doi.org/10.5281/zenodo.24908817) |
| [scrna-10x-nf](https://github.com/aswinileela/scrna-10x-nf) | 10x scRNA-seq: CellRanger, SoupX, DoubletFinder, Seurat, Harmony | [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24908829.svg)](https://doi.org/10.5281/zenodo.24908829) |
| [isoseq-nf](https://github.com/aswinileela/isoseq-nf) | PacBio Iso-Seq full-length transcriptome with SQANTI3 QC | [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24908839.svg)](https://doi.org/10.5281/zenodo.24908839) |
| [diff-splicing-nf](https://github.com/aswinileela/diff-splicing-nf) | Differential alternative splicing with rMATS and SUPPA2 | [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24908906.svg)](https://doi.org/10.5281/zenodo.24908906) |
| [spatial-transcriptomics-nf](https://github.com/aswinileela/spatial-transcriptomics-nf) | 10x Visium spatial transcriptomics with Space Ranger and Squidpy | [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24908908.svg)](https://doi.org/10.5281/zenodo.24908908) |

### Epigenomics
| Repository | Description | DOI |
|---|---|---|
| [chipseq-nf](https://github.com/aswinileela/chipseq-nf) | ChIP-seq peak calling with MACS3 and DiffBind | [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24908912.svg)](https://doi.org/10.5281/zenodo.24908912) |
| [methylation-nf](https://github.com/aswinileela/methylation-nf) | ONT DNA methylation analysis with modkit and DSS | [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24908893.svg)](https://doi.org/10.5281/zenodo.24908893) |

### Variant Calling & Clinical Genomics
| Repository | Description | DOI |
|---|---|---|
| [wes-gatk4-nf](https://github.com/aswinileela/wes-gatk4-nf) | Whole exome/genome variant calling with GATK4 best practices | [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24908823.svg)](https://doi.org/10.5281/zenodo.24908823) |
| [variant-disease-nf](https://github.com/aswinileela/variant-disease-nf) | Clinical variant annotation with ACMG classification | [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24908858.svg)](https://doi.org/10.5281/zenodo.24908858) |
| [sv-discovery-nf](https://github.com/aswinileela/sv-discovery-nf) | Multi-caller SV discovery: Sniffles2, Manta, DELLY, SURVIVOR | [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24908875.svg)](https://doi.org/10.5281/zenodo.24908875) |
| [cardiometabolic-wgs-nf](https://github.com/aswinileela/cardiometabolic-wgs-nf) | Cardiometabolic WGS with ACMG gene panel filtering | [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24908867.svg)](https://doi.org/10.5281/zenodo.24908867) |

### Cancer Genomics
| Repository | Description | DOI |
|---|---|---|
| [cancer-somatic-nf](https://github.com/aswinileela/cancer-somatic-nf) | Tumor-normal somatic calling: Mutect2, Strelka2, Manta, CNVkit, SigProfiler | [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24908848.svg)](https://doi.org/10.5281/zenodo.24908848) |
| [scrna-cancer-nf](https://github.com/aswinileela/scrna-cancer-nf) | Cancer scRNA-seq: InferCNV, SCENIC, CellChat, Monocle3 | [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24908850.svg)](https://doi.org/10.5281/zenodo.24908850) |
| [somatic-svcnv-nf](https://github.com/aswinileela/somatic-svcnv-nf) | Somatic SV/CNV: Manta, DELLY, CNVkit, FACETS, SURVIVOR | [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24908914.svg)](https://doi.org/10.5281/zenodo.24908914) |
| [tumour-evolution-nf](https://github.com/aswinileela/tumour-evolution-nf) | Tumour clonal evolution with PyClone-VI and PhyloWGS | [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24908916.svg)](https://doi.org/10.5281/zenodo.24908916) |

### Population Genomics & Phylogenomics
| Repository | Description | DOI |
|---|---|---|
| [popgen-nf](https://github.com/aswinileela/popgen-nf) | Population genomics: ADMIXTURE, PCA, PSMC, selection scans | [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24908852.svg)](https://doi.org/10.5281/zenodo.24908852) |
| [phylogenomics-nf](https://github.com/aswinileela/phylogenomics-nf) | Multi-species phylogenomics: OrthoFinder, ASTRAL-III, MCMCTree | [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24908856.svg)](https://doi.org/10.5281/zenodo.24908856) |
| [pangenome-nf](https://github.com/aswinileela/pangenome-nf) | Bacterial pangenome analysis with Panaroo and core-genome phylogeny | [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24908835.svg)](https://doi.org/10.5281/zenodo.24908835) |

### Microbial & Bacterial Genomics
| Repository | Description | DOI |
|---|---|---|
| [bacterial-wgs-nf](https://github.com/aswinileela/bacterial-wgs-nf) | Bacterial WGS: SPAdes, Prokka, MLST, Snippy, IQ-TREE2 | [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24908821.svg)](https://doi.org/10.5281/zenodo.24908821) |
| [viral-genomics-nf](https://github.com/aswinileela/viral-genomics-nf) | Viral genome assembly, lineage assignment, and phylogenetics | [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24908862.svg)](https://doi.org/10.5281/zenodo.24908862) |

---

## Nextflow DSL2 Pipelines (v2.0.0)

Earlier Nextflow conversions of individual analysis pipelines.

### Genome Assembly
| Repository | Description | DOI |
|---|---|---|
| [Full-PacBio-Assembly-Pipeline_nf](https://github.com/aswinileela/Full-PacBio-Assembly-Pipeline_nf) | QC → Hifiasm → purge_dups → ntLink scaffold → BUSCO/QUAST | [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.21024392.svg)](https://doi.org/10.5281/zenodo.21024392) |
| [PacBio-Assembly-Pipeline_nf](https://github.com/aswinileela/PacBio-Assembly-Pipeline_nf) | Jellyfish → Hifiasm → BUSCO → assembly-stats | [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.21024455.svg)](https://doi.org/10.5281/zenodo.21024455) |
| [ONT-Assembly_nf](https://github.com/aswinileela/ONT-Assembly_nf) | Porechop → minimap2 → FreeBayes + BCFtools variant calling | [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.21024437.svg)](https://doi.org/10.5281/zenodo.21024437) |
| [Assembly-Polishing-and-Annotation_nf](https://github.com/aswinileela/Assembly-Polishing-and-Annotation_nf) | pbmm2 → gcpp polishing → LiftOff annotation → BUSCO | [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.21024362.svg)](https://doi.org/10.5281/zenodo.21024362) |
| [verkko_HPC_nf](https://github.com/aswinileela/verkko_HPC_nf) | Verkko T2T assembly (HiFi + ONT) | [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.21024525.svg)](https://doi.org/10.5281/zenodo.21024525) |

### Metagenomics
| Repository | Description | DOI |
|---|---|---|
| [humann3_HPC_nf](https://github.com/aswinileela/humann3_HPC_nf) | FastQC → KneadData → HUMAnN3 → renorm → join | [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.21024513.svg)](https://doi.org/10.5281/zenodo.21024513) |
| [metaphlan_HPC_nf](https://github.com/aswinileela/metaphlan_HPC_nf) | BWA host removal → MetaPhlAn4 → merge tables | [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.21024517.svg)](https://doi.org/10.5281/zenodo.21024517) |
| [Metaphlan4-Analysis_nf](https://github.com/aswinileela/Metaphlan4-Analysis_nf) | MetaPhlAn4 + Kraken2 + Bracken | [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.21024410.svg)](https://doi.org/10.5281/zenodo.21024410) |
| [OA_Microbiome_nf](https://github.com/aswinileela/OA_Microbiome_nf) | Host removal → MetaPhlAn4 → merge | [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.21024431.svg)](https://doi.org/10.5281/zenodo.21024431) |
| [ONT_Metagenomics_nf](https://github.com/aswinileela/ONT_Metagenomics_nf) | Filtlong → Porechop → Kraken2 → Bracken → DeepARG | [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.21024443.svg)](https://doi.org/10.5281/zenodo.21024443) |
| [Shotgun-Metagenomics_nf](https://github.com/aswinileela/Shotgun-Metagenomics_nf) | FastQC → bowtie2 → metaSPAdes → MetaBat2 → MetaPhlAn4 | [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.21024500.svg)](https://doi.org/10.5281/zenodo.21024500) |
| [Shotgun-Metagenomics-Kraken_nf](https://github.com/aswinileela/Shotgun-Metagenomics-Kraken_nf) | MEGAHIT → Kraken2 → Bracken → Prokka | [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.21024498.svg)](https://doi.org/10.5281/zenodo.21024498) |

### 16S / Amplicon
| Repository | Description | DOI |
|---|---|---|
| [16s-Qiime2-Analysis_nf](https://github.com/aswinileela/16s-Qiime2-Analysis_nf) | QIIME2 → DADA2 → phylogeny → taxonomy → diversity | [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.21024352.svg)](https://doi.org/10.5281/zenodo.21024352) |
| [16s-Analysis-R_nf](https://github.com/aswinileela/16s-Analysis-R_nf) | R phyloseq + DESeq2 wrapped in Nextflow | [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.21024298.svg)](https://doi.org/10.5281/zenodo.21024298) |
| [ONT_Microbiome_nf](https://github.com/aswinileela/ONT_Microbiome_nf) | Cutadapt → QIIME2 → DADA2 → taxonomy → barplot | [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.21024451.svg)](https://doi.org/10.5281/zenodo.21024451) |
| [PacBio-Sequel-IIe-Amplicon-Sequencing-Analysis_nf](https://github.com/aswinileela/PacBio-Sequel-IIe-Amplicon-Sequencing-Analysis_nf) | FastQC → Canu → minimap2 → GATK + FreeBayes | [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.21024463.svg)](https://doi.org/10.5281/zenodo.21024463) |

### Variant Calling & Clinical Genomics
| Repository | Description | DOI |
|---|---|---|
| [WES-GATK-Analysis_nf](https://github.com/aswinileela/WES-GATK-Analysis_nf) | BWA-MEM → MarkDuplicates → BQSR → HaplotypeCaller → GenotypeGVCFs | [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.21024603.svg)](https://doi.org/10.5281/zenodo.21024603) |
| [nf_grep](https://github.com/aswinileela/nf_grep) | Rare-variant discovery: BWA/minimap2 → Freebayes + GATK → VEP | [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.21817024.svg)](https://doi.org/10.5281/zenodo.21817024) |
| [GREP_nf](https://github.com/aswinileela/GREP_nf) | FreeBayes → VEP annotation + optional Hifiasm trio assembly | [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.21024404.svg)](https://doi.org/10.5281/zenodo.21024404) |
| [Variant-Calling-with-Sniffles_nf](https://github.com/aswinileela/Variant-Calling-with-Sniffles_nf) | Flye → Racon → minimap2 → Sniffles structural variants | [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.21024509.svg)](https://doi.org/10.5281/zenodo.21024509) |
| [GATK-Mutect2_nf](https://github.com/aswinileela/GATK-Mutect2_nf) | MarkDuplicates → Mutect2 → FilterMutectCalls (tumour/normal) | [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.21024398.svg)](https://doi.org/10.5281/zenodo.21024398) |
| [Checking-Unmapped-Reads_nf](https://github.com/aswinileela/Checking-Unmapped-Reads_nf) | samtools unmapped extraction → bcftools variant call | [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.21024380.svg)](https://doi.org/10.5281/zenodo.21024380) |

### Population Genomics
| Repository | Description | DOI |
|---|---|---|
| [PopGen_nf](https://github.com/aswinileela/PopGen_nf) | Population-scale variant analysis: PCA/ADMIXTURE/FST → ROH → burden tests | [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.21817078.svg)](https://doi.org/10.5281/zenodo.21817078) |

### Other
| Repository | Description | DOI |
|---|---|---|
| [RNASeq-Analysis_nf](https://github.com/aswinileela/RNASeq-Analysis_nf) | FastQC → HISAT2 → STAR → MultiQC | [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.21024477.svg)](https://doi.org/10.5281/zenodo.21024477) |
| [SARS-CoV-2-Analysis_nf](https://github.com/aswinileela/SARS-CoV-2-Analysis_nf) | Split FASTA → parallel MAFFT → merge alignments | [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.21024491.svg)](https://doi.org/10.5281/zenodo.21024491) |
| [R-Scatter-Plots_nf](https://github.com/aswinileela/R-Scatter-Plots_nf) | ggplot2 scatter plots wrapped in Nextflow | [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.21024471.svg)](https://doi.org/10.5281/zenodo.21024471) |
| [Network-Speed-Info_nf](https://github.com/aswinileela/Network-Speed-Info_nf) | speedtest-cli network monitoring | [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.21024425.svg)](https://doi.org/10.5281/zenodo.21024425) |
| [Net_nf](https://github.com/aswinileela/Net_nf) | Network connectivity check | [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.21024416.svg)](https://doi.org/10.5281/zenodo.21024416) |
| [Remote-Access-with-VPN_nf](https://github.com/aswinileela/Remote-Access-with-VPN_nf) | Remote access connectivity check | [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.21024483.svg)](https://doi.org/10.5281/zenodo.21024483) |
| [Batch-Install-Linux-Packages-MultiplePCs_nf](https://github.com/aswinileela/Batch-Install-Linux-Packages-MultiplePCs_nf) | Parallel SSH Linux package installation | [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.21024370.svg)](https://doi.org/10.5281/zenodo.21024370) |

---

## Original Pipelines (v1.0.0)

### Genome Assembly
| Repository | Description | DOI |
|---|---|---|
| [Full-PacBio-Assembly-Pipeline](https://github.com/aswinileela/Full-PacBio-Assembly-Pipeline) | End-to-end PacBio HiFi assembly: Hifiasm, Canu, BUSCO, RagTag, SyRI | [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.21024387.svg)](https://doi.org/10.5281/zenodo.21024387) |
| [PacBio-Assembly-Pipeline](https://github.com/aswinileela/PacBio-Assembly-Pipeline) | PacBio HiFi assembly with purge_dups and Merqury QV | [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.21024453.svg)](https://doi.org/10.5281/zenodo.21024453) |
| [ONT-Assembly](https://github.com/aswinileela/ONT-Assembly) | ONT assembly with Flye, Racon, and variant calling | [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.21024435.svg)](https://doi.org/10.5281/zenodo.21024435) |
| [Assembly-Polishing-and-Annotation](https://github.com/aswinileela/Assembly-Polishing-and-Annotation) | Racon polishing, LiftOver, Exonerate, MAKER, BRAKER2 | [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.21024358.svg)](https://doi.org/10.5281/zenodo.21024358) |
| [verkko_HPC](https://github.com/aswinileela/verkko_HPC) | T2T assembly using Verkko (HiFi + ONT) | [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.21024521.svg)](https://doi.org/10.5281/zenodo.21024521) |

### Metagenomics
| Repository | Description | DOI |
|---|---|---|
| [Metaphlan4-Analysis](https://github.com/aswinileela/Metaphlan4-Analysis) | MetaPhlAn4 + HUMAnN3: host removal, assembly, binning, profiling | [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.21024408.svg)](https://doi.org/10.5281/zenodo.21024408) |
| [Shotgun-Metagenomics](https://github.com/aswinileela/Shotgun-Metagenomics) | Full shotgun pipeline: metaSPAdes, MetaBat2, MetaPhlAn, HUMAnN | [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.21024493.svg)](https://doi.org/10.5281/zenodo.21024493) |
| [Shotgun-Metagenomics-Kraken](https://github.com/aswinileela/Shotgun-Metagenomics-Kraken) | MEGAHIT + Kraken2 + Bracken metagenomics pipeline | [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.21024495.svg)](https://doi.org/10.5281/zenodo.21024495) |
| [ONT_Metagenomics](https://github.com/aswinileela/ONT_Metagenomics) | ONT shotgun metagenomics with Kraken2 and DeepARG | [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.21024441.svg)](https://doi.org/10.5281/zenodo.21024441) |
| [humann3_HPC](https://github.com/aswinileela/humann3_HPC) | HUMAnN3 functional profiling on HPC (SLURM) | [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.21024511.svg)](https://doi.org/10.5281/zenodo.21024511) |
| [metaphlan_HPC](https://github.com/aswinileela/metaphlan_HPC) | MetaPhlAn4 HPC pipeline with checkpoint support | [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.21024515.svg)](https://doi.org/10.5281/zenodo.21024515) |
| [OA_Microbiome](https://github.com/aswinileela/OA_Microbiome) | MetaPhlAn4 direct profiling for microbiome studies | [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.21024427.svg)](https://doi.org/10.5281/zenodo.21024427) |

### 16S / Amplicon
| Repository | Description | DOI |
|---|---|---|
| [16s-Qiime2-Analysis](https://github.com/aswinileela/16s-Qiime2-Analysis) | QIIME2 + DADA2 16S pipeline with example dataset | [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.21024302.svg)](https://doi.org/10.5281/zenodo.21024302) |
| [16s-Analysis-R](https://github.com/aswinileela/16s-Analysis-R) | DADA2 in R with Phyloseq and BLAST validation | [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.21024296.svg)](https://doi.org/10.5281/zenodo.21024296) |
| [ONT_Microbiome](https://github.com/aswinileela/ONT_Microbiome) | ONT 16S microbiome pipeline (cutadapt + QIIME2) | [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.21024447.svg)](https://doi.org/10.5281/zenodo.21024447) |
| [PacBio-Sequel-IIe-Amplicon-Sequencing-Analysis](https://github.com/aswinileela/PacBio-Sequel-IIe-Amplicon-Sequencing-Analysis) | PacBio amplicon: Canu + GATK + FreeBayes | [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.21024457.svg)](https://doi.org/10.5281/zenodo.21024457) |

### Variant Calling & Clinical Genomics
| Repository | Description | DOI |
|---|---|---|
| [WES-GATK-Analysis](https://github.com/aswinileela/WES-GATK-Analysis) | Snakemake WES pipeline: GATK HaplotypeCaller + joint genotyping | — |
| [GREP](https://github.com/aswinileela/GREP) | WGS pipeline: BWA, FreeBayes, VEP annotation, trio assembly | [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.21024402.svg)](https://doi.org/10.5281/zenodo.21024402) |
| [Variant-Calling-with-Sniffles](https://github.com/aswinileela/Variant-Calling-with-Sniffles) | ONT structural variant calling with Sniffles2 | [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.21024505.svg)](https://doi.org/10.5281/zenodo.21024505) |
| [GATK-Mutect2](https://github.com/aswinileela/GATK-Mutect2) | Somatic variant calling for cancer genomics | [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.21024394.svg)](https://doi.org/10.5281/zenodo.21024394) |
| [Checking-Unmapped-Reads](https://github.com/aswinileela/Checking-Unmapped-Reads) | Variant calling on unmapped reads | [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.21024372.svg)](https://doi.org/10.5281/zenodo.21024372) |

### Other
| Repository | Description | DOI |
|---|---|---|
| [RNASeq-Analysis](https://github.com/aswinileela/RNASeq-Analysis) | RNA-Seq alignment: HISAT2, STAR | [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.21024475.svg)](https://doi.org/10.5281/zenodo.21024475) |
| [SARS-CoV-2-Analysis](https://github.com/aswinileela/SARS-CoV-2-Analysis) | Large-scale SARS-CoV-2 genome alignment (MAFFT) | [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.21024487.svg)](https://doi.org/10.5281/zenodo.21024487) |
| [R-Scatter-Plots](https://github.com/aswinileela/R-Scatter-Plots) | Publication-quality scatter and box plots in R | [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.21024467.svg)](https://doi.org/10.5281/zenodo.21024467) |
| [Network-Speed-Info](https://github.com/aswinileela/Network-Speed-Info) | Network speed monitoring scripts | [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.21024420.svg)](https://doi.org/10.5281/zenodo.21024420) |

---

## Standalone Repositories

| Repository | Description | DOI |
|---|---|---|
| [edna-metabarcoding-workshop](https://github.com/aswinileela/edna-metabarcoding-workshop) | eDNA metabarcoding workshop materials | — |
| [cardioGxE](https://github.com/aswinileela/cardioGxE) | Cardiometabolic gene-environment interaction analysis | [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24484677.svg)](https://doi.org/10.5281/zenodo.24484677) |
| [yDiversity](https://github.com/aswinileela/yDiversity) | Y-chromosome diversity analysis | [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24484681.svg)](https://doi.org/10.5281/zenodo.24484681) |
| [popgenViz](https://github.com/aswinileela/popgenViz) | Population genetics visualisation toolkit | [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24484679.svg)](https://doi.org/10.5281/zenodo.24484679) |
| [assemblyQC](https://github.com/aswinileela/assemblyQC) | Assembly quality control utilities | [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24484673.svg)](https://doi.org/10.5281/zenodo.24484673) |

---

## Citation

If you use any of these pipelines in your research, please cite the relevant repository using the `CITATION.cff` file in each repo, or use the Zenodo DOI badge links above.

---

## Connect

- Email: aswinileela7@gmail.com
