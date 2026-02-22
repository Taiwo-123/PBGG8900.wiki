After logging into scratch directory, make a folder for the data.
````
cd cherokee_data
````
Switch to interactive mode and copy the data set from instructor's path
````
interact -c 4 --mem=40g
cp /work/pbgg8900/instructor_data/Genome_Assembly_Data/Illumina_Data/SRR29286067* .
````
Submit a batch job and run genomescope on the output
````
nano cherokee.sh


````