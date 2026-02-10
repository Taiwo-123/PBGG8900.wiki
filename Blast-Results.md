```
mkdir Blast_work
cd Blast_work
tea67216@teach-sub1 Blast_work$ curl -o zebrafish.1.protein.faa.gz -L https://osf.io/68mgf/download
gunzip zebrafish.1.protein.faa.gz
```
To make a blast database, load the module
```
module load BLAST+
makeblastdb -in zebrafish.1.protein.faa -dbtype prot -out zebrafish_db
```
Copy your mgProteome.fasta file into this directory
```
cp /work/pbgg8900/instructor_data/mgProteome.fasta .
```
To submit blast job
```
nano blastjob_sh
#!/bin/bash
#SBATCH --job-name=j_BLAST+
#SBATCH --partition=batch
#SBATCH --mail-type=ALL
#SBATCH --mail-user=username@uga.edu
#SBATCH --ntasks=1
#SBATCH --mem=10gb
#SBATCH --time=08:00:00
#SBATCH --output=BLAST+.%j.out
#SBATCH --error=BLAST+.%j.err

module load BLAST+
blastp -query mgProteome.fasta -db zebrafish_db -out blast_results.txt -outfmt 6

sbatch blastjob.sh
```