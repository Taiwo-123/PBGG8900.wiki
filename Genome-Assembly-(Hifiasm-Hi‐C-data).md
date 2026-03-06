Softlink datasets into new working directory (/scratch/tea67216/Rose_Genome_Assembly/Analysis/01_Hi_C
)
```
ln -s /scratch/tea67216/Rose_Genome_Assembly/Raw_Data/Hi-C_Data/subset_SRR29288224_* .
ln -s /scratch/tea67216/Rose_Genome_Assembly/Raw_Data/Pacbio_Hifi_Data/subset_SRR29286022.fastq .
```
Submit a batch jon
```
nano Hi_C.sh
```
```
#!/bin/bash
#SBATCH --job-name=Hi_C
#SBATCH --partition=batch
#SBATCH --mail-type=ALL
#SBATCH --mail-user=tea67216@uga.edu
#SBATCH --ntasks=1
#SBATCH --mem=64gb
#SBATCH --time=08:00:00
#SBATCH --output=01_HiC.%j.out
#SBATCH --error=HiC.%j.err

ml hifiasm/0.25.0
hifiasm -o Hifiasm_output_Hi_C \
  --hg-size 50m \
  --h1 subset_SRR29288224_1.fastq \
  --h2 subset_SRR29288224_2.fastq \
  subset_SRR29286022.fastq

sbatch Hifi_Hi_C.sh
```
Convert gfa file to fasta file 
```
awk '/^S/{print ">"$2;print $3}' Hifiasm_output_Hi_C.hic.p_ctg.gfa > Hifiasm_output_Hi_C.hic.p_ctg.fasta
```
Assess the assembly statistics
```
#!/bin/bash
#SBATCH --job-name=Hi_C
#SBATCH --partition=batch
#SBATCH --mail-type=ALL
#SBATCH --mail-user=tea67216@uga.edu
#SBATCH --ntasks=1
#SBATCH --mem=64gb
#SBATCH --time=08:00:00
#SBATCH --output=01_HiC.%j.out
#SBATCH --error=HiC.%j.err

ml BBMap/39.19-GCC-13.3.0
stats.sh Hifiasm_output_Hi_C.hic.p_ctg.fasta > Hifiasm_output_Hi_C.hic.p_ctg.stats.txt
```
To view the text file
```
less Hifiasm_output_Hi_C.hic.p_ctg.stats.txt
```
<img width="1091" height="656" alt="Screenshot 2026-03-06 123501" src="https://github.com/user-attachments/assets/88cc504b-19e9-4984-be63-8335597c4751" />

This assembly is very small (≈1.19 Mb) and highly contiguous, with no gaps and only 19 scaffolds/contigs total. The GC content is around 40%, which is typical for many plant organellar genomes or small microbial genomes. This is a clean, compact assembly with good contiguity for its size. The absence of gaps and the relatively high N50 indicate that the sequencing and assembly process worked well. The small genome size suggests this is not a nuclear genome, but likely a bacterial genome, organelle genome, or a small subset test assembly.

