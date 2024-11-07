# Test #3 Problem #1

### Part #1- Flye
Log into issac and cd into `/lustre/isaac/proj/UTK0318/test3/raw_data/citrus`
When you ls you should see the file `microcitrus_australasica_nanopore.4.fastq`

Then go back to the test3 folder, cd into analysis folder, and create your own directory, and one for Flye
```
mkdir mnufer
mkdir 1_flye
```
Enter the `1_flye` directory, symbolically link back to the data (raw reads), and download and create a `flye` environment
```
ln -s /lustre/isaac/proj/UTK0318/test3/raw_data/citrus/*
conda create -n flye bioconda::flye
conda activate flye
```
Create a shell to run flye
```
nano flye.qsh

#!/bin/bash
#SBATCH -J flye
#SBATCH --nodes=1
#SBATCH --cpus-per-task=48
#SBATCH -A ISAAC-UTK0318
#SBATCH -p short
#SBATCH -q short
#SBATCH -t 03:00:00
#SBATCH --mem=300G
#SBATCH --mail-type=END,FAIL
#SBATCH --mail-user=mnufer@vols.utk.edu
#SBATCH --output=R-%x.%j.out
#SBATCH --error=R-%x.%j.err

eval "$(conda shell.bash hook)"
conda activate flye


flye --nano-raw microcitrus_australasica_nanopore.4.fastq --out-dir 1_flye --genome-size 335m --threads 48
```
```
sbatch flye.qsh
```

After this has run, you should get the files `00-assembly` `10-consensus` `20-repeat` `30-contigger` `40-polishing` `assembly.fasta` `assembly_graph.gfa` `assembly_graph.gv` `assembly_info.txt` `flye.log` and `params.json` 
You can see the number of input reads using the command:
```
grep -c '^@' microcitrus_australasica_nanopore.4.fastq
```
The number is 253652

### Part 2- bbmap

Staying in the `1_flye` folder, create a bbmap environment and activate it, then run stats on the `assembly.fasta` file
```
conda create -n bbmap bioconda::bbmap
conda activate bbmap
stats.sh in=assembly.fasta > assembly.stats
```
Then, doing `head -15 assembly.stats` we can look at the scaffold/contig stats
```
output
A	C	G	T	N	IUPAC	Other	GC	GC_stdev
0.3247	0.1757	0.1752	0.3244	0.0000	0.0000	0.0000	0.3509	0.0562

Main genome scaffold total:         	556
Main genome contig total:           	556
Main genome scaffold sequence total:	35.908 MB
Main genome contig sequence total:  	35.908 MB  	0.000% gap
Main genome scaffold N/L50:         	41/190.842 KB
Main genome contig N/L50:           	41/190.842 KB
Main genome scaffold N/L90:         	234/28.416 KB
Main genome contig N/L90:           	234/28.416 KB
Max scaffold length:                	2.051 MB
Max contig length:                  	2.051 MB
Number of scaffolds > 50 KB:        	151
% main genome in scaffolds > 50 KB: 	81.45%
```

### Part 3- Compleasm
cd back to mnufer directory, then make new directory 2_compleasm, and symbollically link back to `assembly.fasta` file (note: mine is nested in an extra 1_flye directory inside the 1_flye directory)
```
mkdir 2_compleasm
cd 2_ compleasm
ln -s ../1_flye/1_flye/assembly.fasta .
```
Then create a shell to run compleasm
```
nano compleasm.qsh

#!/bin/bash
#SBATCH -J compleasm
#SBATCH --nodes=1
#SBATCH --cpus-per-task=10
#SBATCH -A ISAAC-UTK0318
#SBATCH -p short
#SBATCH -q short
#SBATCH -t 03:00:00
#SBATCH --mail-type=END,FAIL
#SBATCH --mail-user=mnufer@utk.edu

eval "$(conda shell.bash hook)"
conda activate compleasm
compleasm download embryophyta
compleasm \
           	run \
                -a assembly.fasta \
                -o assembly.compleasm \
                -t 10 \
                -l embryophyta

sbatch compleasm.qsh
```

Enter into output `assembly.compleasm` folder
```
cat summary.txt
```
Results:
```
## lineage: embryophyta_odb10
S:11.59%, 187
D:0.43%, 7
F:0.74%, 12
I:0.00%, 0
M:87.24%, 1408
N:1614
```


