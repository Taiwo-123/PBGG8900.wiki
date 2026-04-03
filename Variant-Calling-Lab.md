maka new directory, copy the reference genomes and the trimmed files into this directory, then index (module load bwa)
```
mkdir Mapping
cp /scratch/tea67216/Variant_Calling_lab/SRR7774156/trimmed_R1.fastq .
cp /scratch/tea67216/Variant_Calling_lab/SRR7774156/trimmed_R2.fastq .
cp /work/pbgg8900/instructor_data/Chocolate_Genome/Tcacao_523_v2.Chrom.0.fa .
bwa index Tcacao_523_v2.Chrom.0.fa
```
Submit a batch script, module load bwa and sam tools
```

```