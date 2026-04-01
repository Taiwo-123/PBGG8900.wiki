Create a text file first (.txt), then submit a batch job (.sh)
```
#!/bin/bash
#SBATCH --job-name=SRA_downloadscript
#SBATCH --partition=batch
#SBATCH --mail-type=ALL
#SBATCH --mail-user=tea67216@uga.edu
#SBATCH --ntasks=1
#SBATCH --mem=10gb
#SBATCH --time=08:00:00
#SBATCH --output=BLAST+.%j.out
#SBATCH --error=BLAST+.%j.err

module load SRA-Toolkit/3.2.0-gompi-2024a
prefetch --option-file rose_data.txt


fasterq-dump --split-files SRR7774156.sra #to convert to fastq, then run fastqc
```