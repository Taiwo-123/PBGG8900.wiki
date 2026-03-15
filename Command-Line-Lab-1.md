Step 1: Change into scratch directory
```
cd /scratch/tea67216/
```

Step 2: Create a new directory named "Commandline_Lab"
```
mkdir Commandline_Lab
```

Step 3: Change into the directory you just created.
```
cd Commandline_Lab
```

Step 4: Check the contents of the directory
```
ls -l
```
Step 5: Make a text file named "Text_1.txt" and write "Welcome to Emerging Topics Spring 2026" into it
```
nano Text_1.txt
```

Step 6: Save the file: Control X + Y to save
Step 7: Rename the file to "Myfile_1.txt"
```
mv Text_1.txt Myfile_1.txt
```

Step 8: Export the file from Teaching Cluster to your Local computer.
- Open up a new terminal and change into to the directory or path on your computer
cd Desktop/Course work/PBGG 8900/
- Use scp command to transfer file
```
scp tea67216@teach.gacrc.uga.edu:/scratch/tea67216/Commandline_lab/Myfile_1.txt .
```
Step 9: Delete the file "Myfile_1.txt"
```
rm -r Myfile_1.txt
```

Step 10: Import the file "Myfile_1.txt" from local to Sphinx.
```
scp Myfile_1.txt tea67216@teach.gacrc.uga.edu:/scratch/tea67216/Commandline_lab/
```

Step 11: Download the data onto your computer.
Step 12: Import the file to the current working directory.
```
cp /work/pbgg8900/instructor_data/mgGenes.txt .
```

Step 13:  Give read write and execute permission to the file
```
chmod 777 mgGenes.txt
```

Step 14: Peek into the file named "mgGenes.txt"
```
less mgGenes.txt
```

Step 15: Count the number of genes in the file "mgGenes.txt".
```
grep "MG" mgGenes.txt | wc -l
```

Step 16: List the first 10 and last 10 lines of file "mgGenes.txt".
-head and tail function will provide the first ten
```
head mgGenes.txt
tail mgGenes.txt
```
-For numbers more than 10
```
head n -15 mgGenes.txt
```

Step 17: Count the no. of genes on positive strand in "mgGenes.txt"
```
grep -c "+" mgGenes.txt 
```

Step 18: Count the no. of genes on negative strand in "mgGenes.txt"
```
grep -c "-" mgGenes.txt 
```

Step 19. Compare it to the number of genes
Step 20: Find the flaw.
-526 instead of 525. There are some + and - signs that need to be deleted
```
nano mgGenes.txt
```

Step 21: Edit the file "mgGenes.txt". in the text editor and repeat step 17 & 18 and count the number of genes again.
-After adding up the number of + and -, it is now 525

Step 22: Extract the "+" genes excluding the gene names into new file "Plus_genes.txt".
```
grep -c "+" mgGenes.txt > Plus_genes.txt
```

Step 23: Extract the "-" genes excluding the gene names into new file "Minus_genes.txt".
```
grep -c "-" mgGenes.txt > Minus_genes.txt
```

Step 24: Count the number of genes again in both the files.
```
grep "MG" Plus_genes.txt | wc -l
grep "MG" Minus_genes.txt | wc -l
```

Step 25: Extract line 250 from the file "mgGenes.txt".
```
sed -n "250p" mgGenes.txt
```

Step 26: Go to your home directory and Exit.