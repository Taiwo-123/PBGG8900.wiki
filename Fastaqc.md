
[SRR7774156_2_fastqc.html](https://github.com/user-attachments/files/26030717/SRR7774156_2_fastqc.html)

````
#!/bin/bash
#SBATCH --job-name=fastqc_job
#SBATCH --partition=batch
#SBATCH --mail-type=ALL
#SBATCH --mail-user=tea67216@uga.edu
#SBATCH --ntasks=1
#SBATCH --mem=4gb
#SBATCH --time=02:00:00
#SBATCH --output=FASTQC_%j.out
#SBATCH --error=FASTQC_%j.err

module load FastQC/0.12.1-Java-11

fastqc SRR7774156_2.fastq

````
The phred scores are below 30 which indicates poor quality. The samples may need to be sequenced again.
