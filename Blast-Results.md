Change into the scratch directory and create a new directory to run the blast program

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
#SBATCH --job-name=blast_job
#SBATCH --partition=batch
#SBATCH --mail-type=ALL
#SBATCH --mail-user=tea67216@uga.edu
#SBATCH --ntasks=1
#SBATCH --mem=10gb
#SBATCH --time=08:00:00
#SBATCH --output=BLAST+.%j.out
#SBATCH --error=BLAST+.%j.err

module load BLAST+
blastp -query mgProteome.fasta -db zebrafish_db -out blast_results.txt -outfmt 6

sbatch blastjob.sh
```
To compare results
```
head blast_results.txt
sort -k12,12g blast_results.txt | head
```
The BLASTP search identified significant but moderate‑strength matches between the mgProteome peptides and zebrafish proteins. The strongest hits showed 40–50% identity over ~60 amino acids with e‑values around 1e‑09, indicating conserved domains rather than full‑length homology. Many zebrafish proteins appeared as hits for the same query sequence, further supporting the idea that the microbial peptides share short conserved motifs with diverse vertebrate proteins. Lower‑scoring hits (e‑values >1, short alignments) were considered non‑informative. Overall, the BLAST results suggest distant evolutionary relationships at the domain level rather than direct orthology. (reference: Copilot)
