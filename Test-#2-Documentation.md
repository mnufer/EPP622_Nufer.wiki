# Test #2 Documentation

For this test we will be using four additional data sets: `SRR6922141` `SRR6922185` `SRR6922187` `SRR6922236`


These sets can be found in: 
```
cd /pickett_sphinx/teaching/EPP622_2024/test2/raw_data
```

Go to: 
```
cd /pickett_sphinx/teaching/EPP622_2024/test2/analysis
```
Create your own directory in the analysis folder using:
```
mkdir <your_username>
```
#### Run the essential steps to identify SNPs and indels against the same reference genome we used in class. This includes fastqc, trimming, read mapping, adding read groups, and calling variants per sample using GATK HaplotypeCaller.

### Step 1- Running Fastqc
cd into your name directory and create a new directory
```
mkdir 1_fastqc
```
cd in 1_fastqc, and input all four files using a symbolic link:
```
 ln -s ../../../raw_data/SRR*.fastq .
```
Then you can use ls to check that all four of the SRR files are now into 1_fastqc

Next load fastqc
```
spack load fastqc
```
Run fastqc for each dataset and repeat:
```
fastqc <dataset number>
```
Now if you ls you can see each dataset has its own `.html` and `.zip` file as well. These can't be analyzed on sphinx so we'll have to open them on our own computers. Open up a new terminal, and log in using `scp` instead of `ssh`, and use path to attach all new `.html` files
```
scp mnufer@sphinx.ag.utk.edu:/pickett_sphinx/teaching/EPP622_2024/test2/analysis/mnufer/1_fastqc/\*html .
```
In the same terminal, type `open` to individually open each html file to see their information, including read/sequence length, ex:
```
open SRR6922141_1_fastqc.html 
```
### Step 2- Running Skewer

Go back to your ssh sphinx terminal. `cd ..` back to your personal folder `/pickett_sphinx/teaching/EPP622_2024/test2/analysis/mnufer`. Once in personal folder, make a new directory for skewer and enter it 
```
mkdir 2_skewer
cd 2_skewer
```

Again, symbolic link the original files into the `2_skewer` folder:
```
ln -s ../../../raw_data/SRR*.fastq .
```
If you `ls` all four files should be in your `2_skewer` folder

Next step is to run skewer on all files. In order to run skewer on all files at once you can use the forloop:
```
 for f in *fastq
> do
> BASE=$( basename $f | sed 's/.fastq//g')
> echo $BASE
> /sphinx_local/software/skewer/skewer \
> -t 2 -l 95 -Q 30 \
> -x AGATCGGAAGAGCGGTTCAGCAGGAATGCCGAGACCGATCTCGTATGCCGTCTTCTGCTTG \
> $f -o $BASE 
> done
```
Then if you hit `ls` you should see `-trimmed.log` and `-trimmed.fastq` files for each dataset

Now you can run `fastqc` for each of your `-trimmed.fastq` datasets

Then, return back to your other `scp` terminal and open up all your `trimmed_fastqc.html` files:
```
scp mnufer@sphinx.ag.utk.edu:/pickett_sphinx/teaching/EPP622_2024/test2/analysis/mnufer/2_skewer/\*html .
```
Then `open` each file to see trimmed data

### Step 3- Burrows Wheeler Alignment

Return to `ssh` terminal pwd `/pickett_sphinx/teaching/EPP622_2024/test2/analysis/mnufer`. Make a new directory in mnufer for BWA:
```
mkdir 3_bwa
cd 3_bwa
```
The indexed genome has already been downloaded and can be found at `/pickett_sphinx/teaching/EPP622_2024/raw_data/genome`

Inside `3_bwa` directiory, make a new directory for the *Solenopsis* genome, then enter it, and create a symbolic link to indexed genome for reference
```
mkdir solenopsis_gen_index
cd solenopsis_gen_index
ls -s ../../../../../raw_data/genome/solenopsis_invicta_genome.fa.gz* .
```

Now `cd ..` back to `3_bwa` and symbolically link `trimmed.fastq` files:
```
ln -s ../2_skewer/*-trimmed.fastq .
```
Next load `bwa` and `samtools`
```
spack load bwa
spack load samtools@1.15.1
```
Next set up nano to run a forloop to run all of the samples and to run bwa
```
nano bwa.sh



for file in *.fastq
do
basename=$(echo "$file" | sed 's/-trimmed.fastq//')
echo "$basename"


bwa mem -t 3 solenopsis_gen_index/solenopsis_invicta_genome.fa.gz "$file" | samtools sort -@ 10 -m 4G \
-o "$basename".sorted.bam
done



bash bwa.sh
```
Now extract stats for each of the data sets with `flagstat`
```
samtools flagstat SRR6922187_1.sorted.bam > SRR6922187_1.sorted.bam.stats
```

Now view each `sorted.stats` file using `cat` and you can see the number of reads mapped

Next step is to create an index with `samtools index`, to run this with all four samples create a nano file `bwa_gatk.sh` and run them in a for loop
```
for BAM in *.sorted.bam; do
	SAMPLENAME=$(basename "$BAM" | sed 's/.sorted.bam$//')
	/pickett_shared/software/gatk-4.2.6.1/gatk AddOrReplaceReadGroups \
			--INPUT "$BAM" \
			--OUTPUT "${SAMPLENAME}"_sorted.RG.bam \
			--RGSM "$SAMPLENAME" \
			--RGLB "$SAMPLENAME" \
			--RGPL ILLUMINA \
			--RGPU "$SAMPLENAME"
done
```
```
bash bwa_gatk.sh
```

Now if you do `ls` you should see all your `_sorted.RG.bam` files

Now create `.bai` files from these
```
for file in SRR*_sorted.RG.bam
do 
samtools index "$file"
done
```

### Step 4-GATK Haplotype Caller
`cd ..` back to mnufer folder and make new directory for GATK, then link to your `sorted.RG.bam` files, and link relevant reference genome files
```
mkdir 4_gatk
cd 4_gatk
ln -s $(readlink -e ../3_bwa/*_sorted.RG.*) ./
ln -s /pickett_sphinx/teaching/EPP622_2024/raw_data/genome/solenopsis_invicta_genome.fa.gz 
ln -s /pickett_sphinx/teaching/EPP622_2024/raw_data/genome/solenopsis_invicta_genome.fa.gz.gzi
ln -s /pickett_sphinx/teaching/EPP622_2024/raw_data/genome/solenopsis_invicta_genome.fa.gz.fai . 
ln -s /pickett_sphinx/teaching/EPP622_2024/raw_data/genome/solenopsis_invicta_genome.dict . 
```
Using the Haplotype caller, we can call variants on a sample (or multiple samples using a forloop). Create a nano file to run this command:
```
nano gatk.sh


for BAM in *_sorted.RG.bam; do
        SAMPLENAME=$(basename "$BAM" | sed 's/_sorted.RG.bam$//')

/pickett_shared/software/gatk-4.2.6.1/gatk \
        --java-options "-Xmx4G" \
        HaplotypeCaller \
        -R solenopsis_invicta_genome.fa.gz \
        -I "$BAM" \
        -O "${SAMPLENAME}_NC_052664.1.vcf" \
        -bamout "${SAMPLENAME}_sorted_NC_052664.1.RG.realigned.bam" \
        -L NC_052664.1
done 
```
Next use `bcftools` to get the stats for each `vcf` file to see number of SNP's and Indels
```
spack load bcftools
bcftools stats {filename} > {filename}.stats.txt
```
Finally, secure copy files onto the desktop so they can be opened in the `genome` `local file` tab of IGV. Then use grep to see files to locate SNP's/Indel positions to inspect with IGV
```
scp mnufer@sphinx.ag.utk.edu:/pickett_sphinx/teaching/EPP622_2024/raw_data/genome/solenopsis_invicta_genome.fa .
scp mnufer@sphinx.ag.utk.edu:/pickett_sphinx/teaching/EPP622_2024/raw_data/genome/solenopsis_invicta_genome.fa.fai .
scp mnufer@sphinx.ag.utk.edu:/pickett_sphinx/teaching/EPP622_2024/test2/analysis/mnufer/3_bwa/SRR6922141_1_sorted.RG.bam .    
scp mnufer@sphinx.ag.utk.edu:/pickett_sphinx/teaching/EPP622_2024/test2/analysis/mnufer/3_bwa/SRR6922141_1_sorted.RG.bam.bai .

Example:
 grep -v '^##' SRR6922141_1_NC_052664.1.vcf | head -n 30
```
