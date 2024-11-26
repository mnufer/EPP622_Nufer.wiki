PWD  `cd /pickett_sphinx/teaching/EPP622_2024`
```
mkdir final_marissa
cd final_marissa
mkdir 1_bwa
cd 1_bwa
```
Symbolic link to Allyson's fire ant files that are in `/pickett_sphinx/projects/fire_ant_hybrid_zone_EPP622`
```
ln -s ../../../../projects/fire_ant_hybrid_zone_EPP622/samples/*.fq.gz .

spack load fastqc
```
Perform fastqc on each group at a time:
```
fastqc FU-*.fq.gz
fastqc MS-*.fq.gz
fastqc PMS_*.fq.gz
fastqc ri_*.fq.gz
fastqc TN-*.fq.gz
fastqc US_*.fq.gz
```
Now you should have `fastqc.html` and `fastqc.zip` files for each of the `fq.gz` files

You can view the files by secure copying them into a new terminal and then opening them. Example:
```
scp mnufer@sphinx.ag.utk.edu:/pickett_sphinx/teaching/EPP622_2024/final_marissa/1_fastqc/\*html .
open ri_2011-9-Qt1_fastqc.html
```
Next go back to the final folder and make a new folder for skewer and symbolic link the files again
```
cd ..
mkdir 2_skewer
cd 2_skewer
ln -s ../../../../projects/fire_ant_hybrid_zone_EPP622/samples/*.fq.gz .
```

Run a forloop for each group of samples, for example nano `FU_skewer.sh`
```
for f in FU-*.fq.gz  # Loop through all .fastq files
do
    BASE=$(basename "$f" .fq.gz)
    echo "Processing $BASE"  

    /sphinx_local/software/skewer/skewer \
        -t 2 -l 95 -Q 30 \
        -x AGATCGGAAGAGCGGTTCAGCAGGAATGCCGAGACCGATCTCGTATGCCGTCTTCTGCTTG \
        "$f" -o "$BASE"  
done


bash FU_skewer.sh
```