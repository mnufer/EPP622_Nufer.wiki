For this new part, I am recieving the the `sorted.filtered.bam` files that have already been aligned to the entire Solenopsis genome and I will be analyzing them using BCFtools. Before I do anything I need to install the right packages onto sphinx(conda and bcftools) to be able to analyze my data
```
mkdir -p ~/miniconda3
wget https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-x86_64.sh -O ~/miniconda3/miniconda.sh
bash ~/miniconda3/miniconda.sh -b -u -p ~/miniconda3
rm ~/miniconda3/miniconda.sh

(then logout and log back in)

source ~/miniconda3/bin/activate
conda create -n bcftools bioconda::bcftools
conda activate bcftools
conda install bioconda::bcftools
conda install bioconda::samtools
conda install anaconda::libopenblas
```
It should display that you are in the `(bcftools)` environment.

Now I must locate the files I am using on ISAAC, `cd/lustre/isaac/proj/UTK0318/raw_data_s_invicta`, if you `ls` you should see all 497 files there. Since I am going to be analyzing them on Sphinx, before I do anything I will need to secure copy them over. I will log into Sphinx and go back into my `final_marissa` folder, `cd/pickett_sphinx/teaching/EPP622_2024/final_marissa`. Once there I will make a new directory for this step and scp them over to their own folder for safe keeping.
```
mkdir SF.bam
cd SF.bam
scp mnufer@login.isaac.tennessee.edu:/lustre/isaac/proj/UTK0318/raw_data_s_invicta/\*.bam .
ls
```
Once I had directory just for these files, I created a new working directory for my analysis and symbolically linked the files into it, and concatenated files into a text file to use bcftools. You must also link the Solenopsis reference genome file.
```
cd ..
mkdir 6_bcftools
cd 6_bcftools
ln -s ../SF.bam/*.bam .
```
We must create one text file of all the bam files in order to run the bcf tools command:
```
for i in *.bam;
do
echo "$i" >> sortedbam.txt
done
```
Now we have to symbolically link the reference genome, however the bcftools code strictly needs fasta files to be labeled as ".fasta" it will not accept ".fa" so when we move them we want to rename them:
```
ln -s ../../raw_data/genome/solenopsis_invicta_genome.fa.fai solenopsis_invicta_genome.fasta.fai
ln -s ../../raw_data/genome/solenopsis_invicta_genome.fa solenopsis_invicta_genome.fasta
```
To run this command in the background since it will take a while I'll be running a screen called `bcftools`
```
screen -S bcftools
```

The base command I was given is 
```
bcftools mpileup -f reference.fa alignments.bam | bcftools call -mv -Ob -o calls.bcf
```
However I'll need to make alterations to this. For my `reference.fa` I'll be using my indexed solenopsis genome file `solenopsis_invicta_genome.fasta` after that and before the alignments file I will need to to use the `-b` flag to indicate my alignments are in list file format. Then I will use my `sortedbam.txt` file as the input alignment file. The flag `-Ob` will need to be changed to `-Ov` to indicate I want a .vcf outfile, and `calls.bcf` will be changed to `AntsBCF.vcf` to indicate a .vcf file output.

I used the code:
```
bcftools mpileup -Ou --threads 48 -f solenopsis_invicta_genome.fasta -b sortedbam.txt | bcftools call -mv -Ov --threads 48 -o AntsBCF.vcf
```
Next I will run stats for the raw reads, and use 'less' to see the total number of SNPs and Indels:
```
bcftools stats AntsBCF.vcf > AntsBCF.stats.txt
less AntsBCF.stats.txt
```
I saw a total of 1456578 SNPs and 87755 Indels.

Next I will filter for a quality score great then (or equal to) 20:
```
bcftools filter -i '%QUAL>=20' AntsBCF.vcf > AntsBCF_Q20.vcf
bcftools stats AntsBCF_Q20.vcf > AntsBCF_Q20.stats.txt
less AntsBCF_Q20.stats.txt
```
Here I saw the filtered number of SNPs, 964626, and Indels, 73620.

Next I will filter for a read depth greater or equal to 5:
```
bcftools filter -i '%MIN(DP)>=5' AntsBCF_Q20.vcf > AntsBCF_Q20_DP5.vcf
bcftools stats AntsBCF_Q20_DP5.vcf > AntsBCF_Q20_DP5.stats.txt
less AntsBCF_Q20_DP5.stats.txt
```
Here I saw the filtered number of SNPs, 709476, and Indels 54567

Next I will filter to remove SNPs with any a minor allele frequency of 0.05:
```
bcftools view -q 0.05:minor AntsBCF_Q20_DP5.vcf -o AntsBCF_Q20_DP5_MAF05.vcf
bcftools stats AntsBCF_Q20_DP5_MAF05.vcf > AntsBCF_Q20_DP5_MAF05.stats.txt
less AntsBCF_Q20_DP5_MAF05.stats.txt
``` 
Here I saw the filtered number of SNPs, 332022, and Indels 32149

Finally I filtered to remove 10% missing genotypes:
```
bcftools view -i 'F_MISSING<0.1' AntsBCF_Q20_DP5_MAF05.vcf > AntsBCF_Q20_DP5_MAF05_MISSING10.vcf
bcftools stats AntsBCF_Q20_DP5_MAF05_MISSING10.vcf > AntsBCF_Q20_DP5_MAF05_MISSING10.stats.txt
less AntsBCF_Q20_DP5_MAF05_MISSING10.stats.txt
```
Here I saw our final filtered numbers, 39531 SNPs and 5573 indels

Note: In the folder there are also files filters for 5% missing genome and 1% missing genome labeles `_MISSING5` and `_MISSING1`

