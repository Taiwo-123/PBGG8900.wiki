1. Copy the data set into new working directory
```
cp -r /work/pbgg8900/instructor_data/Final_Exam_Data_PBGG8900 .
```
2. Download the reference genome
```
wget https://doi.org/10.6084/m9.figshare.26076514 -O Lst.genome.fasta
```
3. Perform fastqc of raw data
```
module load FastQC/0.12.1-Java-11

# Make an output directory
mkdir -p fastqc_out

# Run FastQC on all FASTQ files in the dataset folder
fastqc Final_Exam_Data_PBGG8900/*.fq.gz -o fastqc_out
```
4. 