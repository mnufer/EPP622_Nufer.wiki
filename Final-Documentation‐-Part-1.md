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
You should get two new files for each .fg.gz file: `-trimmed.log` `-trimmed.fastqc`

Then run fastqc on the trimmed files:
```
fastqc FU-*-trimmed.fastq
fastqc MS-*-trimmed.fastq
fastqc PMS_*-trimmed.fastq
fastqc ri_*-trimmed.fastq
fastqc TN-*-trimmed.fastq
```
Then secure copy to desktop in order to open and examine files:
```
scp mnufer@sphinx.ag.utk.edu:/pickett_sphinx/teaching/EPP622_2024/final_marissa/2_skewer/\*html .

open 
```

Go back and create a new folder for bwa, and link the reference genome and trimmed files
```
cd ...
mkdir 3_bwa
cd 3_bwa
mkdir solenopsis_genome_index
cd solenopsis_genome_index
ln -s ../../raw_data/genome/solenopsis_invicta_genome.fa.gz* .
cd ..
ln -s ../2_skewer/*-trimmed.fastq .
```
Load bwa and samtools
```
spack load bwa
spack load samtools@1.15.1
```
Next run bwa on each group of samples using a forloop, ex:
```
nano US.sh


for file in US*.fastq
do
basename=$(echo "$file" | sed 's/-trimmed.fastq//')
echo "$basename"

bwa mem -t 10 solenopsis_genome_index/solenopsis_invicta_genome.fa.gz "$file" | samtools sort -@ 10 -m 10G \
-o "$basename".sorted.bam
done


bash US.sh
```
Next use `flagstat` to get stats for each file:
```
nano US.samtools.sh 


for file in US*.bam
do samtools flagstat "$file" > "$file.stats"
done

bash US.samtools.sh
```

Now create an index with `samtools index`

```
nano US.bwa.sh

for BAM in US*.sorted.bam; do
        SAMPLENAME=$(basename "$BAM" | sed 's/.sorted.bam$//')
        /pickett_shared/software/gatk-4.2.6.1/gatk AddOrReplaceReadGroups \
                        --INPUT "$BAM" \
                        --OUTPUT "${SAMPLENAME}"_sorted.RG.bam \
                        --RGSM "$SAMPLENAME" \
                        --RGLB "$SAMPLENAME" \
                        --RGPL ILLUMINA \
                        --RGPU "$SAMPLENAME"
done

bash US.bwa.sh
```

Now create `.bai` files from the `.sorted.RG.bam` files created from the last step:
```
nano US.bai.sh

for file in US*sorted.RG.bam
do 
samtools index "$file"
done

bash US.bai.sh
```
Go back and make a new folder for GATK and symbolic link the files needed:
```
cd ..
mkdir 4_gatk
cd 4_gatk

ln -s $(readlink -e ../3_bwa/*sorted.RG.*) ./
ln -s /pickett_sphinx/teaching/EPP622_2024/raw_data/genome/solenopsis_invicta_genome.fa.gz 
ln -s /pickett_sphinx/teaching/EPP622_2024/raw_data/genome/solenopsis_invicta_genome.fa.gz.gzi
ln -s /pickett_sphinx/teaching/EPP622_2024/raw_data/genome/solenopsis_invicta_genome.fa.gz.fai . 
ln -s /pickett_sphinx/teaching/EPP622_2024/raw_data/genome/solenopsis_invicta_genome.dict . 
```
Next create a forloop to run each group of files in Haplotype caller, example:
```
nano US.gatk.sh

for BAM in *sorted.RG.bam; do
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

bash US.gatk.sh
```
You should get files labeled as `NC_052664.1.vcf` `NC_052664.1.vcf.idx` `NC_052664.1.RG.realigned.bai` `NC_052664.1.RG.realigned.bam`

Then we can use `bcftools` to get the stats for the vcf files, using a forloop for each group of files:
```
spack load bcftools

nano US.bcf.sh

for file in US*NC*vcf
do
bcftools stats "$file" > "$file".stats.txt
done

bash US.bcf.sh
```
Now make a gvcf file:
```
for file in US*sorted.RG.bam
do

basename=$(echo "$file" | sed 's/_sorted.RG.bam$//')

  /pickett_shared/software/gatk-4.2.6.1/gatk \
        --java-options "-Xmx4G" \
        HaplotypeCaller \
        -R solenopsis_invicta_genome.fa.gz \
        -I "$file" \
        -O "${basename}.g.vcf" \
        -ERC GVCF
done
```
Next make a new directory to combine the files:
```
cd ..
mkdir 5_gatk_combine
cd 5_gatk_combine