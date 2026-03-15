Download the Arabidopsis Genome
```
wget https://www.arabidopsis.org/api/download-files/download?filePath=Genes/TAIR10_genome_release/TAIR10_chromosome_files/TAIR10_chr_all.fas.gz
```
Unzip/Decompress the file
```
gunzip https://www.arabidopsis.org/api/download-files/download?filePath=Genes/TAIR10_genome_release/TAIR10_chromosome_files/TAIR10_chr_all.fas.gz
```
Rename the file 
```
mv https://www.arabidopsis.org/api/download-files/download?filePath=Genes/TAIR10_genome_release/TAIR10_chromosome_files/TAIR10_chr_all.fas.gz Arabipdosis.fa
```
See What the genome looks like
```
less Arabipdosis.fa
```
Count the number of chromosomes
```
grep -c ">" Arabipdosis.fa
```
Count the number of A, T, G & C
```
grep -c "A" Arabipdosis.fa
grep -c "T" Arabipdosis.fa
grep -c "G" Arabipdosis.fa
grep -c "C" Arabipdosis.fa
```