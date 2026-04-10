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