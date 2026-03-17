# Hap 1
```
mkdir Hap_1
cd Hap_1

mkdir references
mkdir restriction_sites
mkdir fastq
cd references/
cp /scratch/tea67216/Rose_Genome_Assembly/Analysis/01_Hifiasm/Hifiasm_output.bp.hap1.p_ctg.gfa .

#Convert gfa file to fasta format
awk '/^S/ {print ">" $2 "\n" $3}' Hifiasm_output.bp.hap1.p_ctg.gfa > Hifiasm_output.bp.hap1.p_ctg.fasta

#Index the file
ml BWA/0.7.18-GCCcore-13.3.0
bwa index Hifiasm_output.bp.hap1.p_ctg.fasta
cd ..

cd restriction_sites/
ml Python/3.12.3-GCCcore-13.3.0
python /apps/eb/Juicer/1.6-foss-2022a-CUDA-11.7.0-juicebox-1.9.9/misc/generate_site_positions.py DpnII Hifiasm_output.bp.hap1.p_ctg ../references/Hifiasm_output.bp.hap1.p_ctg.fasta
awk 'BEGIN{OFS="\t"}{print $1, $NF}' Hifiasm_output.bp.hap1.p_ctg_DpnII.txt > Hifiasm_output.bp.hap1.p_ctg_DpnII.chrom.sizes
cd ..

cd fastq
cp /scratch/tea67216/Rose_Genome_Assembly/Raw_Data/Hi-C_Data/subset_SRR29288224_* .
#rename files
mv subset_SRR29288224_1.fastq subset_SRR29288224_R1.fastq
mv subset_SRR29288224_1.fastq subset_SRR29288224_R1.fastq
cd ..

#submit a batch job: nano Juicer_hap1.sh
#!/bin/bash
#SBATCH --job-name=Juicer
#SBATCH --partition=batch
#SBATCH --mail-type=ALL
#SBATCH --mail-user=tea67216@uga.edu
#SBATCH --ntasks=1
#SBATCH --mem=64gb
#SBATCH --time=08:00:00
#SBATCH --output=juicer.%j.out
#SBATCH --error=juicer.%j.err

ml Juicer/1.6-foss-2022a-CUDA-11.7.0-juicebox-1.9.9

juicer.sh \
        -g Hifiasm_output.bp.hap1.p_ctg \
        -D /apps/eb/Juicer/1.6-foss-2022a-CUDA-11.7.0-juicebox-1.9.9/CPU/ \
        -z ./references/Hifiasm_output.bp.hap1.p_ctg.fasta \
        -p ./restriction_sites/Hifiasm_output.bp.hap1.p_ctg_DpnII.chrom.sizes \
        -y ./restriction_sites/Hifiasm_output.bp.hap1.p_ctg_DpnII.txt
```
Results are in the aligned folder
cd aligned
Export the "inter.hic" and "merged_nodups.txt" to local computer and upload results to https://aidenlab.org/juicebox/

## Hap 2
```
mkdir Hap_2
cd Hap_2

mkdir references
mkdir restriction_sites
mkdir fastq
cd references/
cp /scratch/tea67216/Rose_Genome_Assembly/Analysis/01_Hifiasm/Hifiasm_output.bp.hap2.p_ctg.gfa .

#Convert gfa file to fasta format
awk '/^S/ {print ">" $2 "\n" $3}' Hifiasm_output.bp.hap2.p_ctg.gfa > Hifiasm_output.bp.hap2.p_ctg.fasta

#Index the file
ml BWA/0.7.18-GCCcore-13.3.0
bwa index Hifiasm_output.bp.hap2.p_ctg.fasta
cd ..

cd restriction_sites/
ml Python/3.12.3-GCCcore-13.3.0
python /apps/eb/Juicer/1.6-foss-2022a-CUDA-11.7.0-juicebox-1.9.9/misc/generate_site_positions.py DpnII Hifiasm_output.bp.hap2.p_ctg ../references/Hifiasm_output.bp.hap2.p_ctg.fasta
awk 'BEGIN{OFS="\t"}{print $1, $NF}' Hifiasm_output.bp.hap2.p_ctg_DpnII.txt > Hifiasm_output.bp.hap2.p_ctg_DpnII.chrom.sizes
cd ..

cd fastq
cp /scratch/tea67216/Rose_Genome_Assembly/Raw_Data/Hi-C_Data/subset_SRR29288224_* .
#rename files
mv subset_SRR29288224_1.fastq subset_SRR29288224_R1.fastq
mv subset_SRR29288224_2.fastq subset_SRR29288224_R2.fastq
cd ..

#submit a batch job: nano Juicer_hap2.sh
#!/bin/bash
#SBATCH --job-name=Juicer
#SBATCH --partition=batch
#SBATCH --mail-type=ALL
#SBATCH --mail-user=tea67216@uga.edu
#SBATCH --ntasks=1
#SBATCH --mem=64gb
#SBATCH --time=08:00:00
#SBATCH --output=juicer.%j.out
#SBATCH --error=juicer.%j.err

ml Juicer/1.6-foss-2022a-CUDA-11.7.0-juicebox-1.9.9

juicer.sh \
        -g Hifiasm_output.bp.hap2.p_ctg \
        -D /apps/eb/Juicer/1.6-foss-2022a-CUDA-11.7.0-juicebox-1.9.9/CPU/ \
        -z ./references/Hifiasm_output.bp.hap2.p_ctg.fasta \
        -p ./restriction_sites/Hifiasm_output.bp.hap2.p_ctg_DpnII.chrom.sizes \
        -y ./restriction_sites/Hifiasm_output.bp.hap2.p_ctg_DpnII.txt
```
Results are in the aligned folder
cd aligned
Export the "inter.hic" and "merged_nodups.txt" to local computer and upload results to https://aidenlab.org/juicebox/