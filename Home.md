# Lab Notebook Wiki — SV Calling

Your Name: - Somnath Aryal

Server: - saryal4@login.isaac.utk.edu

Repository URL: https://github.com/saryal4-bit/EPP-2026-SV_calling/wiki

## Setup

Creating directories and copying fastplong files from lab directories.

```bash
mkdir test_3
cd test_3
mkdir 02_minimap2
mkdir 03_cutesv
cp -r ../01_fastplong/ .
```
Setting up Conda Environment (which was done previously)

```bash
conda create -n svs -c bioconda fastplong minimap2 cutesv samtools
conda activate svs
conda install bcftools survivor
```
Reference directories
```bash
/lustre/isaac24/proj/UTK0505/test3_option1

test3_option1/
├── genome_assembly
│   ├── AppSpring_1.0.0_Hap1.Chr.fasta
│   ├── AppSpring_1.0.0_Hap1.Chr.fasta.fai
│   ├── AppSpring_1.0.0_Hap1.Chr.genes.gff3
│   ├── AppSpring_1.0.0_Hap1.Chr.mmi
│   └── AppSpring_1.0.0_Hap1.Chr.repeats.gff3
└── raw_hifi_reads
    └── CherBrave3.fq.gz 
```

## Step 1: Quality Control (Fastplong)

Already completed and in lab reusing those trimmed files. Copying the files from lab folder to test3 folder ```/lustre/isaac24/proj/UTK0505/saryal4/module3/test_3/01_fastplong```

```bash

cp -r /lustre/isaac24/proj/UTK0505/saryal4/module3/01_fastplong /lustre/isaac24/proj/UTK0505/saryal4/module3/test_3
01_fastplong
│   ├── AppSpring2.trimmed.fq.gz
│   ├── AppSpring2.trimmed.html
│   ├── CherBrave3.trimmed.fq.gz
│   ├── CherBrave3.trimmed.html
│   ├── fastplong.json
│   ├── fastplong.qsh
│   └── slurm-6583456.out
```
Slurm script that we used to trim the reads in lab
```bash
#!/bin/bash
#SBATCH --job-name fastplong
#SBATCH --nodes=1
#SBATCH --cpus-per-task=10
#SBATCH -A ISAAC-UTK0505
#SBATCH --partition=short
#SBATCH --qos=short
#SBATCH --time=02:00:00
#SBATCH --mail-type=BEGIN,END,FAIL
#SBATCH --mail-user=saryal4@vols.utk.edu

# Activate the conda environment
eval "$(conda shell.bash hook)"
conda activate svs

# Run fastplong on each of two sequence sets
fastplong \
  --in /lustre/isaac24/proj/UTK0505/module3_data/AppSpring2.fq.gz \
  --out AppSpring2.trimmed.fq.gz \
  --html AppSpring2.trimmed.html \
  --thread 10
fastplong \
  --in /lustre/isaac24/proj/UTK0505/module3_data/CherBrave3.fq.gz \
  --out CherBrave3.trimmed.fq.gz \
  --html CherBrave3.trimmed.html \
  --thread 10
```

## Step 2: Mapping with Minimap2 using full reference genome
The trimmed sequences were used to map against full reference genome using minimap2.
### Commands
Creating sbatch file for running minimap2
```bash
cd /lustre/isaac24/proj/UTK0505/saryal4/module3/test_3/02_minimap2
nano minimap2_full.qsh
```
Code from sbatch file for slurm
```bash
#!/bin/bash
#SBATCH --job-name minimap2
#SBATCH --nodes=1
#SBATCH --cpus-per-task=8
#SBATCH -A ISAAC-UTK0505
#SBATCH --partition=campus
#SBATCH --qos=campus
#SBATCH --time=08:00:00
#SBATCH --mem=60G
#SBATCH --mail-type=BEGIN,END,FAIL
#SBATCH --mail-user=saryal4@vols.utk.edu

# Activate the conda environment
eval "$(conda shell.bash hook)"
conda activate svs

# Run minimap2 on two sequence sets
for FASTQ in /lustre/isaac24/proj/UTK0505/saryal4/module3/test_3/01_fastplong/*trimmed.fq.gz
do

  # The */ matches any text ending with a forward slash.
  SAMPLE="${FASTQ##*/}"
  # second, remove trimmed.fq.gz from the file name
  SAMPLE="${SAMPLE%.trimmed.fq.gz}"

  # minimap2 memory is based on index size; samtools is memory per thread

  minimap2 \
  -a -x map-hifi \
  -t 7 \
  /lustre/isaac24/proj/UTK0505/test3_option1/genome_assembly/AppSpring_1.0.0_Hap1.Chr.fasta \
  $FASTQ \
  | samtools sort -@ 7 -m 6G -O BAM \
  -o $SAMPLE.bam

  samtools index $SAMPLE.bam
  samtools stats $SAMPLE.bam > $SAMPLE.stats.txt
  samtools coverage $SAMPLE.bam > $SAMPLE.coverage.txt
done
```
Running sbatch file
```bash
sbatch minimap2_full.qsh
```
Job ID: 6588311
Cluster: isaac
User/Group: saryal4/tug2106
State: COMPLETED (exit code 0)
Nodes: 1
Cores per node: 17
CPU Utilized: 1-04:31:38
CPU Efficiency: 36.74% of 3-05:38:51 core-walltime
Job Wall-clock time: 04:34:03
Memory Utilized: 51.53 GB
Memory Efficiency: 85.88% of 60.00 GB (60.00 GB/node)

## Step 3: Mapping Statistics

Mapping Statistics for CherBrave3 obtained from file ```/lustre/isaac24/proj/UTK0505/saryal4/module3/test_3/02_minimap2/CherBrave3.stats.txt```

| Metric | Value |
|---|---|
| Raw reads | 2,172,689 |
| Reads mapped | 2,170,659 (99.91%) |
| Reads unmapped | 2,030 (0.09%) |
| Reads MQ0 | 2,101 |
| Supplementary alignments | 734,111 |
| Non-primary alignments | 1,255,712 |
| Bases mapped | 32,277,981,506 |
| Bases mapped (cigar) | 32,050,847,037 (99.3% of bases mapped) |
| Mismatches | 1,577,390,090 |
| Error rate | 4.92% |
| Average read length | 14,866 bp |
| Average base quality | 80.7 |
| Chr9 alignments | 221,022 |
| Chr9 mean depth | 25.61x |
| Chr9 breadth of coverage | 97.62% |
| Chr9 mean MAPQ | 52.7 |
| Genome-wide mean depth | about 26x (24.7x to 28.4x per chromosome) |

Coverage Statistics for CherBrave3 obtained from file ```/lustre/isaac24/proj/UTK0505/saryal4/module3/test_3/02_minimap2/CherBrave3.coverage.txt```

| Chr | Start | End (bp) | Reads (alignments) | Covered bases | Coverage (%) | Mean depth | Mean base Q | Mean MAPQ |
|---|---|---|---|---|---|---|---|---|
| AppSpring_1.0.0_Hap1_Chr01 | 1 | 123,763,987 | 283,693 | 115,420,378 | 93.2585 | 24.9907 | 80.8 | 52.3 |
| AppSpring_1.0.0_Hap1_Chr02 | 1 | 114,982,199 | 260,235 | 110,610,969 | 96.1983 | 25.4969 | 80.8 | 52.3 |
| AppSpring_1.0.0_Hap1_Chr03 | 1 | 99,349,575 | 224,658 | 96,316,926 | 96.9475 | 25.3859 | 80.8 | 51.4 |
| AppSpring_1.0.0_Hap1_Chr04 | 1 | 106,839,336 | 248,741 | 102,173,835 | 95.6332 | 25.2717 | 80.8 | 52.0 |
| AppSpring_1.0.0_Hap1_Chr05 | 1 | 118,921,384 | 278,703 | 117,589,625 | 98.8801 | 26.5239 | 80.8 | 52.7 |
| AppSpring_1.0.0_Hap1_Chr06 | 1 | 110,187,965 | 251,252 | 106,749,502 | 96.8795 | 25.3980 | 80.8 | 51.8 |
| AppSpring_1.0.0_Hap1_Chr07 | 1 | 91,384,834 | 230,855 | 85,143,828 | 93.1706 | 24.7469 | 80.7 | 52.6 |
| AppSpring_1.0.0_Hap1_Chr08 | 1 | 100,977,634 | 231,222 | 97,139,688 | 96.1992 | 25.5635 | 80.9 | 52.7 |
| **AppSpring_1.0.0_Hap1_Chr09** | 1 | 96,476,405 | 221,022 | 94,180,792 | 97.6205 | 25.6090 | 80.8 | 52.7 |
| AppSpring_1.0.0_Hap1_Chr10 | 1 | 117,696,505 | 274,958 | 115,818,088 | 98.4040 | 26.6288 | 80.8 | 52.0 |
| AppSpring_1.0.0_Hap1_Chr11 | 1 | 140,745,758 | 399,431 | 137,250,725 | 97.5168 | 28.3680 | 80.8 | 53.8 |

## Step 4: Calling structural variants with cuteSV.

Used cuteSV in the bam file obtained from the previous step to call the structural variants.
### Commands
```bash
cd /lustre/isaac24/proj/UTK0505/saryal4/module3/test_3/03_cutesv
nano cutesv.qsh
```
```bash
#!/bin/bash
#SBATCH --job-name cutesv
#SBATCH --nodes=1
#SBATCH --cpus-per-task=16
#SBATCH -A ISAAC-UTK0505
#SBATCH --partition=campus
#SBATCH --qos=campus
#SBATCH --time=12:00:00
#SBATCH --mail-type=BEGIN,END,FAIL
#SBATCH --mail-user=saryal4@vols.utk.edu

# Activate the conda environment
eval "$(conda shell.bash hook)"
conda activate svs

# Run cutesv on two sequence sets
for BAM in /lustre/isaac24/proj/UTK0505/saryal4/module3/test_3/02_minimap2/*bam
do
 # The */ matches any text ending with a forward slash.
  SAMPLE="${BAM##*/}"
  # second, remove .bam from the file name
  SAMPLE="${SAMPLE%.bam}"

  # We need a working directory, separate for each sample, for cutesv
  mkdir -p ${SAMPLE}_workdir

  cuteSV \
  $BAM \
  /lustre/isaac24/proj/UTK0505/test3_option1/genome_assembly/AppSpring_1.0.0_Hap1.Chr.fasta \
  $SAMPLE.vcf \
  ${SAMPLE}_workdir \
  --max_cluster_bias_INS 1000 \
  --diff_ratio_merging_INS 0.9 \
  --max_cluster_bias_DEL 1000 \
  --diff_ratio_merging_DEL 0.5 \
  --genotype \
  --threads 8
done
```
Running sbatch file
```bash
sbatch sbatch cutesv.qsh
```
Job ID: 6590998
Cluster: isaac
User/Group: saryal4/tug2106
State: COMPLETED (exit code 0)
Nodes: 1
Cores per node: 16
CPU Utilized: 00:03:52
CPU Efficiency: 9.48% of 00:40:48 core-walltime
Job Wall-clock time: 00:02:33
Memory Utilized: 2.19 GB
Memory Efficiency: 3.69% of 59.38 GB (3.71 GB/core)

## Step 5: Statistics on VCF
### Commands
Statistics from variant calling file from previous step was obtained using SURVIVOR

```bash
cd /lustre/isaac24/proj/UTK0505/saryal4/module3/test_3/03_cutesv
SURVIVOR stats CherBrave3.vcf -1 -1 -1 CherBrave3.vcf.survivor.stats.txt
bcftools stats CherBrave3.vcf > CherBrave3.vcf.bcftools.stats.txt
```
Following summary statistics on Structural variants were obatined after running above code.

| Total  | DEL    | DUP | INS    | INV | TRA   |
| ------ | ------ | --- | ------ | --- | ----- |
| 77,886 | 41,156 | 174 | 33,394 | 334 | 2,828 |

| SV type | Count  | % of total |
| ------- | ------ | ---------- |
| DEL     | 41,156 | 52.8%      |
| INS     | 33,394 | 42.9%      |
| TRA     | 2,828  | 3.6%       |
| INV     | 334    | 0.4%       |
| DUP     | 174    | 0.2%       |
| **Total** | **77,886** | **100%** |

Following statistics on Structural variants size distribution were obatined from ```/lustre/isaac24/proj/UTK0505/saryal4/module3/test_3/03_cutesv/CherBrave3.vcf.survivor.stats.txt```

SV size distribution

| SV size       | DEL    | DUP | INV | INS    | TRA   | Total  |
| ------------- | ------ | --- | --- | ------ | ----- | ------ |
| 0-50 bp       | 14,986 | 0   | 0   | 12,933 | 2,828 | 30,747 |
| 50-100 bp     | 9,232  | 0   | 0   | 8,181  | 0     | 17,413 |
| 100-1000 bp   | 9,570  | 8   | 103 | 8,405  | 0     | 18,086 |
| 1000-10000 bp | 5,589  | 79  | 97  | 3,731  | 0     | 9,496  |
| 10000+ bp     | 1,779  | 87  | 134 | 144    | 0     | 2,144  |
| **Total**     | **41,156** | **174** | **334** | **33,394** | **2,828** | **77,886** |

Following statistics on Structural variants were obatined from ```/lustre/isaac24/proj/UTK0505/saryal4/module3/test_3/03_cutesv/CherBrave3.vcf.survivor.stats.txt_CHR```
SV counts per chromosome

| Chr   | DEL    | DUP | INV | INS    | TRA   | Total  |
| ----- | ------ | --- | --- | ------ | ----- | ------ |
| Chr01 | 3,729  | 19  | 23  | 3,158  | 646   | 7,575  |
| Chr02 | 3,996  | 7   | 31  | 3,146  | 507   | 7,687  |
| Chr03 | 3,403  | 12  | 32  | 2,671  | 307   | 6,425  |
| Chr04 | 3,825  | 17  | 47  | 3,140  | 342   | 7,371  |
| Chr05 | 3,808  | 10  | 29  | 3,078  | 294   | 7,219  |
| Chr06 | 3,714  | 12  | 26  | 3,038  | 238   | 7,028  |
| Chr07 | 3,095  | 20  | 33  | 2,381  | 197   | 5,726  |
| Chr08 | 3,782  | 24  | 30  | 3,117  | 161   | 7,114  |
| **Chr09** | **3,349** | **13** | **19** | **2,573** | **84** | **6,038** |
| Chr10 | 3,684  | 13  | 29  | 3,028  | 52    | 6,806  |
| Chr11 | 4,771  | 27  | 35  | 4,064  | 0     | 8,897  |
| **Total** | **41,156** | **174** | **334** | **33,394** | **2,828** | **77,886** |

BCF Tools Statistics

File: `/lustre/isaac24/proj/UTK0505/saryal4/module3/test_3/03_cutesv/CherBrave3.vcf.bcftools.stats.txt`

Summary numbers

| Metric                         | Value  |
| ------------------------------ | ------ |
| Samples                        | 1      |
| Number of records              | 77,886 |
| No-ALTs                        | 0      |
| SNPs                           | 0      |
| MNPs                           | 0      |
| Indels (DEL + INS)             | 74,550 |
| Others (DUP + INV)             | 508    |
| Multiallelic sites             | 0      |
| Ts/Tv                          | 0.00 (no SNPs) |

Indel size distribution (bcftools IDD, SV length in bp)

| Size (bp)     | DEL    | INS    |
| ------------- | ------ | ------ |
| 30-39         | 9,747  | 8,400  |
| 40-49         | 5,239  | 4,533  |
| 50-59         | 3,196  | 2,728  |
| 60 and larger | 22,974 | 17,733 |
| **Total**     | **41,156** | **33,394** |

QUAL distribution (indel records, n = 74,550)

| Metric                    | Value                         |
| ------------------------- | ----------------------------- |
| Min / 25th / median / 75th / max | 0.0 / 55.8 / 95.5 / 219.5 / 954.2 |
| QUAL >= 1                 | 73,060 (98.0%)                |
| QUAL >= 10                | 71,735 (96.2%)                |
| QUAL >= 20                | 70,238 (94.2%)                |
| QUAL >= 30                | 68,071 (91.3%)                |
| QUAL >= 50                | 59,272 (79.5%)                |


## Step 6: Statistics from chromosome 9 results from lab
To compare the statistics from chromosome 9 results from lab and results from whole-genome, first i am listing following stats from files which were generated during lab. 

Mapping Statistics for CherBrave3 (chromosome 9) from file ```/lustre/isaac24/proj/UTK0505/saryal4/module3/02_minimap2/CherBrave3.stats.txt```

| Metric                   | Value                                     |
| ------------------------ | ----------------------------------------- |
| Raw reads                | 2,172,689                                 |
| Reads mapped             | 1,947,086 (89.62%)                        |
| Reads unmapped           | 225,603 (10.38%)                          |
| Reads MQ0                | 10,973                                    |
| Supplementary alignments | 4,331,364                                 |
| Non-primary alignments   | 6,204,293                                 |
| Bases mapped             | 29,656,007,719                            |
| Bases mapped (cigar)     | 17,978,443,922 (60.6% of bases mapped)    |
| Mismatches               | 2,221,073,767                             |
| Error rate               | 12.35%                                    |
| Average read length      | 14,866 bp                                 |
| Average base quality     | 80.7                                      |
| Chr9 alignments          | 6,278,450                                 |
| Chr9 mean depth          | 181.98x                                   |
| Chr9 breadth of coverage | 99.44%                                    |
| Chr9 mean MAPQ           | 36.4                                      |
| Genome-wide mean depth   | not applicable (chr9 was the only reference) |

Coverage Statistics for CherBrave3 (chromosome 9) from file: ```/lustre/isaac24/proj/UTK0505/saryal4/module3/02_minimap2/CherBrave3.coverage.txt```

| Chr                            | Start | End (bp)   | Reads (alignments) | Covered bases | Coverage (%) | Mean depth | Mean base Q | Mean MAPQ |
| ------------------------------ | ----- | ---------- | ------------------ | ------------- | ------------ | ---------- | ----------- | --------- |
| **AppSpring_1.0.0_Hap1_Chr09** | 1     | 96,476,405 | 6,278,450          | 95,934,163    | 99.4380      | 181.9790   | 81.0        | 36.4      |

Summary Statistics for Statistics on VCF for CherBrave3 (chromosome 9) from command

```bash
SURVIVOR stats CherBrave3.vcf -1 -1 -1 CherBrave3.vcf.stats.txt
bcftools stats CherBrave3.vcf > CherBrave3.vcf.bcftools.stats.txt
```
 Total  | DEL    | DUP | INS    | INV | TRA |
| ------ | ------ | --- | ------ | --- | --- |
| 30,095 | 15,608 | 529 | 13,754 | 204 | 0   |

| SV type | Count  | % of total |
| ------- | ------ | ---------- |
| DEL     | 15,608 | 51.9%      |
| INS     | 13,754 | 45.7%      |
| DUP     | 529    | 1.8%       |
| INV     | 204    | 0.7%       |
| TRA     | 0      | 0.0%       |
| **Total** | **30,095** | **100%** |

Statistics on Structural variants size distribution for CherBrave3 (chromosome 9) were obatined from file: ```/lustre/isaac24/proj/UTK0505/saryal4/module3/03_cutesv/CherBrave3.vcf.stats.txt```

SV size distribution

| SV size       | DEL    | DUP | INV | INS    | TRA | Total  |
| ------------- | ------ | --- | --- | ------ | --- | ------ |
| 0-50 bp       | 3,892  | 0   | 3   | 3,836  | 0   | 7,731  |
| 50-100 bp     | 3,110  | 0   | 4   | 3,030  | 0   | 6,144  |
| 100-1000 bp   | 5,529  | 104 | 57  | 4,115  | 0   | 9,805  |
| 1000-10000 bp | 2,411  | 338 | 73  | 2,712  | 0   | 5,534  |
| 10000+ bp     | 666    | 87  | 67  | 61     | 0   | 881    |
| **Total**     | **15,608** | **529** | **204** | **13,754** | **0** | **30,095** |

Following statistics on Structural variants for CherBrave3 (chromosome 9) were obatined from file:```/lustre/isaac24/proj/UTK0505/saryal4/module3/03_cutesv/CherBrave3.vcf.stats.txt_CHR```
SV counts per chromosome
| Chr                            | DEL    | DUP | INV | INS    | TRA | Total  |
| ------------------------------ | ------ | --- | --- | ------ | --- | ------ |
| AppSpring_1.0.0_Hap1_Chr09 | 15,608 | 529 | 204 | 13,754 | 0   | 30,095 |


BCF Tools Statistics for Chr09

File: `/lustre/isaac24/proj/UTK0505/saryal4/module3/03_cutesv/CherBrave3.vcf.bcftools.stats.txt`

Summary numbers

| Metric                         | Value  |
| ------------------------------ | ------ |
| Samples                        | 1      |
| Number of records              | 30,095 |
| No-ALTs                        | 0      |
| SNPs                           | 0      |
| MNPs                           | 0      |
| Indels (DEL + INS)             | 29,362 |
| Others (DUP + INV)             | 733    |
| Multiallelic sites             | 0      |
| Ts/Tv                          | 0.00 (no SNPs) |

Indel size distribution (bcftools IDD, SV length in bp)

| Size (bp)     | DEL    | INS    |
| ------------- | ------ | ------ |
| 30-39         | 2,339  | 2,354  |
| 40-49         | 1,553  | 1,482  |
| 50-59         | 996    | 978    |
| 60 and larger | 10,720 | 8,940  |
| **Total**     | **15,608** | **13,754** |

QUAL distribution (indel records, n = 29,362)

| Metric                    | Value                         |
| ------------------------- | ----------------------------- |
| Min / 25th / median / 75th / max | 0.0 / 0.0 / 76.0 / 353.2 / 954.2 |
| QUAL >= 1                 | 20,683 (70.4%)                |
| QUAL >= 10                | 19,550 (66.6%)                |
| QUAL >= 20                | 18,806 (64.0%)                |
| QUAL >= 30                | 18,055 (61.5%)                |
| QUAL >= 50                | 16,528 (56.3%)                |


## Step 7: Directory
Module3 folder holds all my analysis.

```bash
/lustre/isaac24/proj/UTK0505/saryal4/module3$ tree
.
├── 01_fastplong
│   ├── AppSpring2.trimmed.fq.gz
│   ├── AppSpring2.trimmed.html
│   ├── CherBrave3.trimmed.fq.gz
│   ├── CherBrave3.trimmed.html
│   ├── fastplong.json
│   ├── fastplong.qsh
│   └── slurm-6583456.out
├── 02_minimap2
│   ├── AppSpring2.bam
│   ├── AppSpring2.bam.bai
│   ├── AppSpring2.coverage.txt
│   ├── AppSpring2.stats.txt
│   ├── CherBrave3.Chr9_12Mb.bam
│   ├── CherBrave3.Chr9_12Mb.bam.bai
│   ├── CherBrave3.bam
│   ├── CherBrave3.bam.bai
│   ├── CherBrave3.coverage.txt
│   ├── CherBrave3.stats.txt
│   ├── minimap2.qsh
│   └── slurm-6583726.out
├── 03_cutesv
│   ├── AppSpring2.vcf
│   ├── AppSpring2.vcf.stats.txt
│   ├── AppSpring2.vcf.stats.txt_CHR
│   ├── AppSpring2.vcf.stats.txtsupport
│   ├── AppSpring2_workdir
│   ├── CherBrave3.vcf
│   ├── CherBrave3.vcf.stats.txt
│   ├── CherBrave3.vcf.stats.txt_CHR
│   ├── CherBrave3.vcf.stats.txtsupport
│   ├── CherBrave3_workdir
│   ├── cutesv.qsh
│   └── slurm-6587910.out
└── test_3
    ├── 01_fastplong
    │   ├── AppSpring2.trimmed.fq.gz
    │   ├── AppSpring2.trimmed.html
    │   ├── CherBrave3.trimmed.fq.gz
    │   ├── CherBrave3.trimmed.html
    │   ├── fastplong.json
    │   ├── fastplong.qsh
    │   └── slurm-6583456.out
    ├── 02_minimap2
    │   ├── AppSpring2.bam
    │   ├── AppSpring2.bam.bai
    │   ├── AppSpring2.coverage.txt
    │   ├── AppSpring2.stats.txt
    │   ├── CherBrave3.bam
    │   ├── CherBrave3.bam.bai
    │   ├── CherBrave3.coverage.txt
    │   ├── CherBrave3.stats.txt
    │   ├── minimap2_full.qsh
    │   └── slurm-6588311.out
    └── 03_cutesv
        ├── AppSpring2.vcf
        ├── AppSpring2_workdir
        ├── CherBrave3.vcf
        ├── CherBrave3.vcf.survivor.stats.txt
        ├── CherBrave3.vcf.survivor.stats.txt_CHR
        ├── CherBrave3.vcf.survivor.stats.txtsupport
        ├── CherBrave3_workdir
        ├── cutesv.qsh
        └── slurm-6590998.out

11 directories, 53 files
```

## Step 8: A table comparing chromosome 9 results from lab vs. whole-genome results

## Comparison: Chromosome 9, lab (chr9-only reference) vs whole-genome reference

## Mapping and coverage

| Metric                          | Lab (chr9 only) | Whole genome | Change        |
| ------------------------------- | --------------- | ------------ | ------------- |
| Reads mapped                    | 89.62%          | 99.91%       | +10.3 pts     |
| Reads unmapped                  | 225,603         | 2,030        | -99%          |
| Reads MQ0                       | 10,973          | 2,101        | -81%          |
| Supplementary alignments        | 4,331,364       | 734,111      | -83%          |
| Non-primary alignments          | 6,204,293       | 1,255,712    | -80%          |
| Mismatches                      | 2,221,073,767   | 1,577,390,090| -29%          |
| Error rate                      | 12.35%          | 4.92%        | -7.4 pts      |
| Cigar-aligned / bases mapped    | 60.6%           | 99.3%        | +38.7 pts     |
| Chr9 alignments                 | 6,278,450       | 221,022      | 28.4x fewer   |
| Chr9 mean depth                 | 181.98x         | 25.61x       | 7.1x lower    |
| Chr9 breadth of coverage        | 99.44%          | 97.62%       | -1.8 pts      |
| Chr9 mean MAPQ                  | 36.4            | 52.7         | +16.3         |

## SV calls on chromosome 9 (cuteSV)

| SV type   | Lab (chr9 only) | Whole genome (chr9 calls) | Change  |
| --------- | --------------- | ------------------------- | ------- |
| DEL       | 15,608          | 3,349                     | -78.5%  |
| INS       | 13,754          | 2,573                     | -81.3%  |
| DUP       | 529             | 13                        | -97.5%  |
| INV       | 204             | 19                        | -90.7%  |
| TRA       | 0               | 84                        | new     |
| **Total** | **30,095**      | **6,038**                 | **-80%**|

## Step 9 Reflection




>Reflection (~150 words; no minimum, but answer all questions):
Compare your minimap2 mapping stats from the lab (chromosome 9 only) against the whole-genome run. Which stats are red flags now that you have something to compare them to? Cite the actual numbers.
The lab chromosome 9 only run have mapping statistics like error rate 12.35%, mean MAPQ 36.4, supplementary alignments 4,331,364 which are far worse than whole genome mapping statistics as shown in above table. I can see the depth in chromosome 9 mapping is 182x whereas the whole genome mappin have 25.6x. This means in the chromosome 9 only mapping, the reads were forced to align only to chromosome 9 whereas in the whole genome they were mapped to different part of genome which seems more plausible. 

How many SV calls on chromosome 9 did we get in lab, and how many do you get on chromosome 9 when you map to the whole genome? Break the comparison down by SV type. How do you interpret the change?

**SV calls.** Chr9 SV calls fell from 30,095 to 6,038 (-80%): DEL 15,608 to 3,349, INS 13,754 to 2,573, DUP 529 to 13, INV 204 to 19, while TRA rose from 0 to 84. Most lab calls were mismapping artifacts. DUP and INV, which rely on split alignments, collapsed the most, and TRA can only appear when other chromosomes are in the reference.


This result is surprising. We normally map long reads to a complete reference, but can you think of a situation where you would only have a partial reference? Would this level of mismapping lead you to an incorrect conclusion in that situation? There is no single right answer — give a well-reasoned perspective.


**Partial references.** A partial reference is common for targeted gene regions, draft assemblies, or non-model organisms with incomplete genomes. In those cases this level of mismapping would likely produce false SVs and wrong conclusions, especially in repeat-rich or paralogous regions. I would add decoy sequences, filter by MAPQ, and check supplementary alignments.