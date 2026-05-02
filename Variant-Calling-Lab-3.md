Merge VCFs
```
nano merge_vcf.sh

module load GATK/4.6.0.0-GCCcore-13.2.0-Java-17

gatk GenomicsDBImport \
--genomicsdb-workspace-path my_database \
--intervals Chromosome_1 \
--intervals Chromosome_2 \
--intervals Chromosome_3 \
--intervals Chromosome_4 \
--intervals Chromosome_5 \
--intervals Chromosome_6 \
--intervals Chromosome_7 \
--intervals Chromosome_8 \
--intervals Chromosome_9 \
--intervals Chromosome_10 \
--variant Final_SRR7774156_BR_Variant_raw.g.vcf
```
Genotype GVCF
```
nano genotype_GVCF.sh

module load GATK/4.6.0.0-GCCcore-13.2.0-Java-17

gatk GenotypeGVCFs \
-R Tcacao_523_v2.Chrom.0.fa \
-V gendb://my_database \
-O Final_All_sample.vcf
```
Re-extract SNPs and Indels
```
nano re_extract_SNPs_Indels.sh

module load GATK/4.6.0.0-GCCcore-13.2.0-Java-17

gatk SelectVariants \
-R Tcacao_523_v2.Chrom.0.fa \
-V Final_All_sample.vcf \
-select-type SNP \
-O All_sample_final_SNP.vcf

gatk SelectVariants \
-R Tcacao_523_v2.Chrom.0.fa \
-V Final_All_sample.vcf \
-select-type INDEL \
-O All_sample_final_INDEL.vcf
```
Re-filter SNPs and Indels
```
nano re_filter_SNPs_Indels.sh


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

gatk VariantFiltration \
-R Tcacao_523_v2.Chrom.0.fa \
-V Final_All_sample.vcf \
-O All_sample_final_SNP_filtered.vcf \
-filter-name "QD_filter" -filter "QD < 2.0" \
-filter-name "FS_filter" -filter "FS > 60.0" \
-filter-name "MQ_filter" -filter "MQ < 40.0" \
-filter-name "SOR_filter" -filter "SOR > 4.0"

gatk VariantFiltration \
-R Tcacao_523_v2.Chrom.0.fa \
-V Final_All_sample.vcf \
-O All_sample_final_INDEL_filtered.vcf \
-filter-name "QD_filter" -filter "QD < 2.0" \
-filter-name "FS_filter" -filter "FS > 200.0" \
-filter-name "SOR_filter" -filter "SOR > 10.0"
```
Filter VCF for Missing data and Minor Allele Frequency

```
module load BCFTools
bcftools view -i 'F_MISSING<=0.5 && MAF>=0.05' All_sample_final_SNP.vcf -o All_Sample_50_MAF_filtered.vcf
```