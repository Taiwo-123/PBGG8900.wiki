To download SRA files, make a text file, then submit a batch job to get the SRR file
```
#!/bin/bash
#SBATCH --job-name=SRA_downloadscript
#SBATCH --partition=batch
#SBATCH --mail-type=ALL
#SBATCH --mail-user=tea67216@uga.edu
#SBATCH --ntasks=1
#SBATCH --mem=64gb
#SBATCH --time=08:00:00
#SBATCH --output=SRA+.%j.out
#SBATCH --error=SRA+.%j.err

module load SRA-Toolkit/3.2.0-gompi-2024a
prefetch --option-file SRAfile.txt

```
Perform fastqc on downloaded files
```
#!/bin/bash
#SBATCH --job-name=fastqc_job
#SBATCH --partition=batch
#SBATCH --mail-type=ALL
#SBATCH --mail-user=tea67216@uga.edu
#SBATCH --ntasks=1
#SBATCH --mem=64gb
#SBATCH --time=02:00:00
#SBATCH --output=FASTQC_%j.out
#SBATCH --error=FASTQC_%j.err

module load FastQC/0.12.1-Java-11

fastqc SRR7774156_1.fastq
fastqc SRR7774156_2.fastq
```
Depending on the qc report (phred scores lower than 30), trim the files
```
cutadapt -a AGATCGGAAGAGCACACGTCTGAACTCCAGTCA -A AGATCGGAAGAGCGTCGTGTAGGGAAAGAGTGT -q 20,20 -m 30 -o trimmed_R1.fastq -p trimmed_R2.fastq SRR7774156_1.fastq  SRR7774156_2.fastq
```
Perform fastqc on trimmed data
```

#!/bin/bash
#SBATCH --job-name=fastqc_job
#SBATCH --partition=batch
#SBATCH --mail-type=ALL
#SBATCH --mail-user=tea67216@uga.edu
#SBATCH --ntasks=1
#SBATCH --mem=64gb
#SBATCH --time=02:00:00
#SBATCH --output=FASTQC_%j.out
#SBATCH --error=FASTQC_%j.err

module load FastQC/0.12.1-Java-11

fastqc trimmed_R1.fastq
fastqc trimmed_R2.fastq

```
Copy / Download the reference genome
```
cp Tcacao_523_v2.Chrom.0.fa /work/pbgg8900/instructor_data/Chocolate_Genome
```
make new directory, copy the reference genomes and the trimmed files into this directory, then index (module load bwa)
```
mkdir Mapping
cp /scratch/tea67216/Variant_Calling_lab/SRR7774156/trimmed_R1.fastq .
cp /scratch/tea67216/Variant_Calling_lab/SRR7774156/trimmed_R2.fastq .
cp /work/pbgg8900/instructor_data/Chocolate_Genome/Tcacao_523_v2.Chrom.0.fa .
bwa index Tcacao_523_v2.Chrom.0.fa
```
For read alignment and mapping, Submit a batch script, module load bwa and sam tools
```
#!/bin/bash
#SBATCH --job-name=mapping_theobroma
#SBATCH --partition=batch
#SBATCH --mail-type=ALL
#SBATCH --mail-user=tea67216@uga.edu
#SBATCH --ntasks=1
#SBATCH --mem=64gb
#SBATCH --time=08:00:00
#SBATCH --output=map.%j.out
#SBATCH --error=map.%j.err

module load BWA/0.7.18-GCCcore-13.3.0
module load SAMtools/1.6-GCC-12.3.0

bwa mem Tcacao_523_v2.Chrom.0.fa trimmed_R1.fastq trimmed_R2.fastq \
  | samtools sort -o SRR7774156_sorted.bam

# Index the BAM
samtools index SRR7774156_sorted.bam
```
Convert the bam file to sam file
```
  GNU nano 5.6.1                                           bam2samfile.sh
#!/bin/bash
#SBATCH --job-name=bam2sam_reads
#SBATCH --partition=batch
#SBATCH --mail-type=ALL
#SBATCH --mail-user=tea67216@uga.edu
#SBATCH --ntasks=1
#SBATCH --mem=64gb
#SBATCH --time=08:00:00
#SBATCH --output=map.%j.out
#SBATCH --error=map.%j.err

module load purge_dups/1.2.6-foss-2023b
module load SAMtools/0.1.20-GCC-11.3.0

samtools view -h -o SRR7774156_sorted.sam SRR7774156_sorted.bam

samtools flagstat SRR7774156_sorted.bam > SRR7774156_flagstat.txt

```
find out what percentage of your reads mapped
```
less SRR7774156_flagstat.txt
```
<img width="695" height="321" alt="Screenshot 2026-04-08 121527" src="https://github.com/user-attachments/assets/7ca7624f-4122-434d-ae88-db12e948d131" />

- Total reads:
37646796 + 0 in total
- Mapped reads:
14173930 + 0 mapped
- Percentage mapped:
37.65%

