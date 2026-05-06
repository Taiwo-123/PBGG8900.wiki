![alt](url)1. Copy the data set into new working directory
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

<img width="349" height="179" alt="Screenshot 2026-05-03 151949" src="https://github.com/user-attachments/assets/f3fffd47-5890-4b19-a6ce-bf0309ef07f4" /> 
#most samples demonstrated alignment rates greater than 90%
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

    java -jar $EBROOTPICARD/picard.jar AddOrReplaceReadGroups \
    I="$bam" \
    O="rg_bam/${sample}_rg.bam" \
    RGID="$sample" \
    RGLB="lib1" \
    RGPL="ILLUMINA" \
    RGPU="unit1" \
    RGSM="$sample"
done
```
9. Index the picard output
```
ml SAMtools/1.6-GCC-12.3.0

for bam in rg_bam/*.bam
do
    echo "Indexing $bam"
    samtools index "$bam"
done
```
10. Remove and sort duplicates, then index
```
module load GATK/4.6.0.0-GCCcore-13.2.0-Java-17

mkdir -p dedup_bam metrics

for bam in rg_bam/*.bam
do
    sample=$(basename "$bam" .bam)

    echo "Processing $sample"

    gatk MarkDuplicatesSpark \
        -I "$bam" \
        -O dedup_bam/${sample}_dedup.bam \
        -M metrics/${sample}_dup_metrics.txt \
        --remove-all-duplicates true
done

#index
ml SAMtools/1.6-GCC-12.3.0

for bam in dedup_bam/*.bam
do
    echo "Indexing $bam"
    samtools index "$bam"
done
```
10. Alignment Matrices using Picard and calling variant
```
module load purge_dups/1.2.6-foss-2023b
module load picard/3.3.0-Java-17

mkdir -p alignment_metrics

for bam in dedup_bam/*.bam
do
    sample=$(basename "$bam" .bam)

    echo "Collecting metrics for $sample"

    java -jar $EBROOTPICARD/picard.jar CollectAlignmentSummaryMetrics \
        R=Lst.genome.fasta \
        I="$bam" \
        O=alignment_metrics/${sample}_alignment_metrics.txt
done

module load GATK/4.6.0.0-GCCcore-13.2.0-Java-17
module load SAMtools/1.6-GCC-12.3.0

gatk CreateSequenceDictionary -R Lst.genome.fasta
samtools faidx Lst.genome.fasta

mkdir -p variants

for bam in dedup_bam/*.bam
do
    sample=$(basename "$bam" .bam)

    echo "Calling variants for $sample"

    gatk HaplotypeCaller \
        -R Lst.genome.fasta \
        -I "$bam" \
        -O variants/${sample}.g.vcf \
        -ERC GVCF
done
```
11. Extract SNPs and INDELS, then filter
```
gatk CombineGVCFs \
    -R Lst.genome.fasta \
    $(for f in variants/*.g.vcf; do echo "--variant $f"; done) \
    -O combined.g.vcf

gatk GenotypeGVCFs \
    -R Lst.genome.fasta \
    -V combined.g.vcf \
    -O raw_variants.vcf

gatk SelectVariants \
    -R Lst.genome.fasta \
    -V raw_variants.vcf \
    --select-type-to-include SNP \
    -O raw_snps.vcf

gatk SelectVariants \
    -R Lst.genome.fasta \
    -V raw_variants.vcf \
    --select-type-to-include INDEL \
    -O raw_indels.vcf

gatk VariantFiltration \
    -R Lst.genome.fasta \
    -V raw_snps.vcf \
    -O filtered_snps.vcf \
    -filter-name "QD_filter" -filter "QD < 2.0" \
    -filter-name "FS_filter" -filter "FS > 60.0" \
    -filter-name "MQ_filter" -filter "MQ < 40.0" \
    -filter-name "SOR_filter" -filter "SOR > 4.0"

gatk VariantFiltration \
    -R Lst.genome.fasta \
    -V raw_indels.vcf \
    -O filtered_indels.vcf \
    -filter-name "QD_filter" -filter "QD < 2.0" \
    -filter-name "FS_filter" -filter "FS > 200.0" \
    -filter-name "SOR_filter" -filter "SOR > 10.0"
```
12. Remove filtered variants, base calibration, apply base calibration
```
gatk SelectVariants \
    --exclude-filtered \
    -V filtered_snps.vcf \
    -O re_filtered_snps.vcf

gatk SelectVariants \
    --exclude-filtered \
    -V filtered_indels.vcf \
    -O re_filtered_indels.vcf

mkdir -p Final_BR_reads

for bam in dedup_bam/*.bam
do
    sample=$(basename "$bam" .bam)

    echo "Recalibrating $sample"

    gatk BaseRecalibrator \
        -R Lst.genome.fasta \
        -I "$bam" \
        --known-sites re_filtered_snps.vcf \
        --known-sites re_filtered_indels.vcf \
        -O ${sample}_Recal.table

    gatk ApplyBQSR \
        -R Lst.genome.fasta \
        -I "$bam" \
        -bqsr ${sample}_Recal.table \
        -O Final_BR_reads/${sample}.bam

done
```
12. Variant calling, joint genotyping 
```
#!/bin/bash
#SBATCH --job-name=HC_array
#SBATCH --partition=batch
#SBATCH --mail-type=ALL
#SBATCH --mail-user=tea67216@uga.edu
#SBATCH --ntasks=1
#SBATCH --mem=32gb
#SBATCH --time=12:00:00
#SBATCH --array=1-76
#SBATCH --output=HC_%A_%a.out
#SBATCH --error=HC_%A_%a.err

module load GATK/4.6.0.0-GCCcore-13.2.0-Java-17

# Read the sample name for this array index
sample=$(sed -n "${SLURM_ARRAY_TASK_ID}p" sample_list.txt)

echo "Running HaplotypeCaller for sample: $sample"

mkdir -p new_gvcfs

gatk HaplotypeCaller \
    -R Lst.genome.fasta \
    -I Final_BR_reads/${sample}.bam \
    -O new_gvcfs/${sample}.g.vcf \
    -ERC GVCF

gatk CombineGVCFs \
    -R Lst.genome.fasta \
    $(for f in new_gvcfs/*.g.vcf; do echo "--variant $f"; done) \
    -O combined_BQSR.g.vcf

```
13. Re-extract SNPs and Indels, Re-filter SNPs and Indels
```
gatk SelectVariants \
    -R Lst.genome.fasta \
    -V raw_variants_BQSR.vcf \
    --select-type-to-include SNP \
    -O raw_snps_BQSR.vcf

gatk SelectVariants \
    -R Lst.genome.fasta \
    -V raw_variants_BQSR.vcf \
    --select-type-to-include INDEL \
    -O raw_indels_BQSR.vcf

gatk VariantFiltration \
    -R Lst.genome.fasta \
    -V raw_snps_BQSR.vcf \
    -O filtered_snps_BQSR.vcf \
    -filter-name "QD_filter" -filter "QD < 2.0" \
    -filter-name "FS_filter" -filter "FS > 60.0" \
    -filter-name "MQ_filter" -filter "MQ < 40.0" \
    -filter-name "SOR_filter" -filter "SOR > 4.0"

gatk VariantFiltration \
    -R Lst.genome.fasta \
    -V raw_indels_BQSR.vcf \
    -O filtered_indels_BQSR.vcf \
    -filter-name "QD_filter" -filter "QD < 2.0" \
    -filter-name "FS_filter" -filter "FS > 200.0" \
    -filter-name "SOR_filter" -filter "SOR > 10.0"
```
14. Remove filtered variants
```
module load GATK/4.6.0.0-GCCcore-13.2.0-Java-17

gatk SelectVariants \
    --exclude-filtered \
    -V filtered_snps_BQSR.vcf \
    -O final_snps.vcf

gatk SelectVariants \
    --exclude-filtered \
    -V filtered_indels_BQSR.vcf \
    -O final_indels.vcf
```
15. Filter VCF for Missing data and Minor Allele Frequency
```
module load BCFtools/1.6-foss-2023a

bcftools view \
    -i 'F_MISSING<=0.5 && MAF>=0.05' \
    final_snps.vcf \
    -o final_snps_50_MAF_filtered.vcf
```
16. PCA
```
ml PLINK/2.0.0-a.6.20-gfbf-2024a
plink --vcf final_snps_50_MAF_filtered.vcf --make-bed --out pca_data
plink --bfile pca_data --pca 10 --out pca_results

#Download pca_results.eigenvec and pca_results.eigenval for analysis in R

setwd("C:/Users/ebuna/OneDrive - University of Georgia/PBGG/")
# Load eigenvectors
evec <- read.table("pca_results.eigenvec", header=FALSE)
# Load eigenvalues
eval <- read.table("pca_results.eigenval", header=FALSE)
# Calculate percent variance
variance <- eval$V1 / sum(eval$V1) * 100

png("PCA_plot.png", width=800, height=600)

plot(evec$V3, evec$V4,
     xlab=paste0("PC1 (", round(variance[1], 2), "%)"),
     ylab=paste0("PC2 (", round(variance[2], 2), "%)"),
     pch=19, col="blue")

dev.off()
<img width="800" height="600" alt="PCA_plot" src="https://github.com/user-attachments/assets/a7ca6c4a-02f8-47ff-8955-40e558c0cb85" />

17. Phylogenetic tree; convert vcf to tree compatible alignment
```
module load BCFtools/1.6-foss-2023a

bcftools view -Oz -o final_snps_50_MAF_filtered.vcf.gz final_snps_50_MAF_filtered.vcf
bcftools index final_snps_50_MAF_filtered.vcf.gz

bcftools consensus \
    -f Lst.genome.fasta \
    final_snps_50_MAF_filtered.vcf.gz \
    > final_snps.fasta

#run fasttree
ml FastTree/2.1.11-GCCcore-13.2.0
FastTree -gtr -gamma final_snps.fasta > final_snps.tree

#Export "final_snps.tree" onto local computer and view on iTOL
```