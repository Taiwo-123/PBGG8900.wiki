1. Copy the data set into new working directory
```
cp -r /work/pbgg8900/instructor_data/Final_Exam_Data_PBGG8900 .
```
2. Download the reference genome
```
wget https://doi.org/10.6084/m9.figshare.26076514 -O Lst.genome.fasta
```
3. Perform fastqc of raw data
```
module load FastQC/0.12.1-Java-11

# Make an output directory
mkdir -p fastqc_out

# Run FastQC on all FASTQ files in the dataset folder
fastqc Final_Exam_Data_PBGG8900/*.fq.gz -o fastqc_out
```
4. Trim using cut adapt
```
ml cutadapt/4.9-GCCcore-13.3.0

for f in Final_Exam_Data_PBGG8900/*.fq.gz
do
    base=$(basename "$f" .fq.gz)

    cutadapt \
        -a AGATCGGAAGAGCACACGTCTGAACTCCAGTCA \
        -q 20 \
        -m 30 \
        -o trimmed_${base}.fastq.gz \
        "$f"
done
```
5. Read alignment and mapping
```
ls trimmed_reads/*.fastq.gz > samples.txt
wc -l samples.txt

#submit as an array job
set -euo pipefail

module purge
module load BWA/0.7.17-GCCcore-12.3.0
module load SAMtools/1.6-GCC-12.3.0

mkdir -p newmapped_bam

fq=$(sed -n "${SLURM_ARRAY_TASK_ID}p" samples.txt)
sample=$(basename "$fq" .fastq.gz)

echo "Processing $sample"

bwa mem Lst.genome.fasta "$fq" \
    | samtools sort -o newmapped_bam/${sample}.bam

samtools index newmapped_bam/${sample}.bam
```
6. Covert ban to sam and find out percentage of reads that mapped correctly
```
module load purge_dups/1.2.6-foss-2023b
module load SAMtools/1.6-GCC-12.3.0

for bam in newmapped_bam/*.bam
do
    sample=$(basename "$bam" .bam)

    echo "Converting $sample"

    samtools view -h -o newmapped_bam/${sample}.sam "$bam"
done


for bam in newmapped_bam/*.bam
do
    sample=$(basename "$bam" .bam)
    samtools flagstat "$bam" > ${sample}_flagstat.txt
done
```
7. Make new directory for GATK, copy the bam files
```
mkdir GATK
 cp -r /scratch/tea67216/Final_Project/Mapping/newmapped_bam/ .
```
8. Run Picard
```
ml picard/3.3.0-Java-17

mkdir -p rg_bam

for bam in newmapped_bam/*.bam
do
    sample=$(basename "$bam" .bam)

    echo "Adding read group to $sample"

    java -jar $EBROOTPICARD/picard.jar \
    picard AddOrReplaceReadGroups \
        I="$bam" \
        O="rg_bam/${sample}_rg.bam" \
        RGID="$sample" \
        RGLB="lib1" \
        RGPL="ILLUMINA" \
        RGPU="unit1" \
        RGSM="$sample"
done
```