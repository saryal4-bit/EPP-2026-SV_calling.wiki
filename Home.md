# Lab Notebook Wiki — SV Calling

Your Name: - Somnath Aryal

Server: - saryal4@login.isaac.utk.edu

Repository URL: 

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

Already completed and in lab reusing those trimmed files. 

## Step 2: Mapping with Minimap2 using full reference genome

### Commands
Making directories
```bash
cd 02_minimap2
nano minimap2_full
```
sbatch file for slurm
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
Mapping Statistics
```bash
```

## Step 3: Calling structural variants with cuteSV.

### Commands
```bash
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


## Step 4: Statistics on VCF
### Commands

```bash
SURVIVOR stats CherBrave3.vcf -1 -1 -1 CherBrave3.vcf.stats.txt
bcftools stats CherBrave3.vcf > CherBrave3.vcf.stats.txt
```
Processing: 77886
Parsing done: 
Tot     DEL     DUP     INS     INV     TRA
77886   41156   174     33394   334     2828

## Directory structure

From `test2` directory that holds all my analysis, here is the directory structure:

```

> A table comparing chromosome 9 results from lab vs. whole-genome results

>Reflection (~150 words; no minimum, but answer all questions):
Compare your minimap2 mapping stats from the lab (chromosome 9 only) against the whole-genome run. Which stats are red flags now that you have something to compare them to? Cite the actual numbers.
How many SV calls on chromosome 9 did we get in lab, and how many do you get on chromosome 9 when you map to the whole genome? Break the comparison down by SV type. How do you interpret the change?
This result is surprising. We normally map long reads to a complete reference, but can you think of a situation where you would only have a partial reference? Would this level of mismapping lead you to an incorrect conclusion in that situation? There is no single right answer — give a well-reasoned perspective.