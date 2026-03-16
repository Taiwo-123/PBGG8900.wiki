
<img width="1748" height="844" alt="Screenshot 2026-03-16 160536" src="https://github.com/user-attachments/assets/2b5a10a1-fd97-447d-9066-f3725e22c5ad" />

After logging into scratch directory, make a folder for the data.
````
cd cherokee_data
````
Switch to interactive mode and copy the data set from instructor's path
````
interact -c 4 --mem=40g
cp /work/pbgg8900/instructor_data/Genome_Assembly_Data/Illumina_Data/SRR29286067* .
````
Submit a batch job and run Genomescope on the output
````
nano cherokee.sh
#!/bin/bash
#SBATCH --job-name=cherokee
#SBATCH --partition=batch
#SBATCH --mail-type=ALL
#SBATCH --mail-user=tea67216@uga.edu
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=8
#SBATCH --mem=32gb
#SBATCH --time=08:00:00
#SBATCH --output=cherokee_%j.out
#SBATCH --error=cherokee_%j.err

module load Jellyfish/2.3.1-GCC-13.3.0
jellyfish count -C -m 19 -s 4G -t 8 *.fastq -o reads.jf
jellyfish histo reads.jf > reads.histo

sbatch cherokee.sh
````
Upload the read.histo file to genomescope to view the output

GenomeScope estimates the Cherokee rose genome to be ~358 Mb with ~66% unique sequence, moderate heterozygosity (~0.55%), strong Illumina coverage (~43×), low error (~0.24%), and minimal duplication (~1.25%), indicating clean, high‑quality data suitable for assembly.
