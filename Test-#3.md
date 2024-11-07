# Test #3 Problem #1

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
You can see the number



