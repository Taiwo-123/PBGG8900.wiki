Make a new folder for GATK and copy the .bam file in it.
```
mkdir 5_GATK
cp /work/pbgg8900/instructor_data/mapped_SRR7774156_sorted.bam
```
Lets look at the percentage of mapped reads
```
samtools flagstat mapped_SRR7774156_sorted.bam > mapped_SRR7774156_sorted.stats
```
Generate header for picard tool
```
head -n1 /trimmed_R1.fastq | cut -f 1 -d ' '
```
Run picard
```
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

ml picard/3.3.0-Java-17
java -jar $EBROOTPICARD/picard.jar \
AddOrReplaceReadGroups \
I=mapped_SRR7774156_sorted.bam \
O=Final_SRR7774156_sorted_read_groups.bam \
RGSM=SRR7774156 \
RGLB=SRR7774156 \
RGPL=illumina \
RGPU=@SRR7774156.1
```
 Index the picard output
```
samtools index Final_SRR7774156_sorted_read_groups.bam
```
Remove and Sort Duplicates
```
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

module load GATK/4.6.0.0-GCCcore-13.2.0-Java-17

gatk MarkDuplicatesSpark \
-I Final_SRR7774156_sorted_read_groups.bam \
-M Final_SRR7774156_metrics_dup.txt \
-O Final_SRR7774156_sorted_dup_reads.bam
```
Alignment Matrices using Picard and calling variant
```
ml SAMtools/0.1.20-GCC-11.3.0
ml picard/3.3.0-Java-17

java -jar $EBROOTPICARD/picard.jar CollectAlignmentSummaryMetrics \
R= Tcacao_523_v2.Chrom.0.fa \
INPUT=Final_SRR7774156_sorted_dup_reads.bam \
OUTPUT=Final_SRR7774156_Alignment_metrics.txt

ml GATK/4.6.0.0-GCCcore-13.2.0-Java-17
ml SAMtools/0.1.20-GCC-11.3.0

# Prepare Reference for GATK
gatk CreateSequenceDictionary -R Tcacao_523_v2.Chrom.0.fa
samtools faidx Tcacao_523_v2.Chrom.0.fa

# Call variant for base callibaration
gatk HaplotypeCaller \
-R Tcacao_523_v2.Chrom.0.fa \
-I Final_SRR7774156_sorted_dup_reads.bam \
-O Final_SRR7774156_Variant_raw.vcf
```
Extracting SNPs and Indels
```
module load GATK/4.6.0.0-GCCcore-13.2.0-Java-17

gatk SelectVariants \
-R Tcacao_523_v2.Chrom.0.fa \
-V Final_SRR7774156_Variant_raw.vcf \
-select-type SNP \
-O Final_SRR7774156_SNP_raw.vcf

gatk SelectVariants \
-R Tcacao_523_v2.Chrom.0.fa \
-V Final_SRR7774156_Variant_raw.vcf \
-select-type INDEL \
-O Final_SRR7774156_INDEL_raw.vcf
```
Filter SNPs and Indels
```
module load GATK/4.6.0.0-GCCcore-13.2.0-Java-17

gatk VariantFiltration \
-R Tcacao_523_v2.Chrom.0.fa \
-V Final_SRR7774156_SNP_raw.vcf \
-O Final_SRR7774156_SNP_filtered.vcf \
-filter-name "QD_filter" -filter "QD < 2.0" \
-filter-name "FS_filter" -filter "FS > 60.0" \
-filter-name "MQ_filter" -filter "MQ < 40.0" \
-filter-name "SOR_filter" -filter "SOR > 4.0"

gatk VariantFiltration \
-R Tcacao_523_v2.Chrom.0.fa \
-V Final_SRR7774156_INDEL_raw.vcf \
-O Final_SRR7774156_INDEL_filtered.vcf \
-filter-name "QD_filter" -filter "QD < 2.0" \
-filter-name "FS_filter" -filter "FS > 200.0" \
-filter-name "SOR_filter" -filter "SOR > 10.0"
```
Remove Filtered Variants
```
module load GATK/4.6.0.0-GCCcore-13.2.0-Java-17

gatk SelectVariants \
--exclude-filtered \
-V Final_SRR7774156_SNP_filtered.vcf \
-O Final_SRR7774156_BR_SNP_filtered.vcf

gatk SelectVariants \
--exclude-filtered \
-V Final_SRR7774156_INDEL_filtered.vcf \
-O Final_SRR7774156_BR_INDEL_filtered.vcf
```
Base Recalibration
```
module load GATK/4.6.0.0-GCCcore-13.2.0-Java-17
gatk BaseRecalibrator \
-R Tcacao_523_v2.Chrom.0.fa \
-I Final_SRR7774156_sorted_dup_reads.bam \
--known-sites Final_SRR7774156_BR_SNP_filtered.vcf \
--known-sites Final_SRR7774156_BR_INDEL_filtered.vcf \
-O Final_SRR7774156_Recalibration_data.table
```
Apply base recaliberation
```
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

module load GATK/4.6.0.0-GCCcore-13.2.0-Java-17

gatk ApplyBQSR \
-R Tcacao_523_v2.Chrom.0.fa \
-I Final_SRR7774156_sorted_dup_reads.bam \
-bqsr Final_SRR7774156_Recalibration_data.table \
-O Final_SRR7774156_BR_reads.bam
```
Variant calling
```
gatk HaplotypeCaller \
-R Tcacao_523_v2.Chrom.0.fa \
-I Final_SRR7774156_BR_reads.bam \
-O Final_SRR7774156_BR_Variant_raw.g.vcf \
-ERC GVCF
```