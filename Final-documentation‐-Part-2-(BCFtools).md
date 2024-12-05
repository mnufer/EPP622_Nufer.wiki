For this new part, I am recieving the the `sorted.filtered.bam` files that have already been aligned to the entire Solenopsis genome and I will be analyzing them using BCFtools. Before I do anything I need to install the right packages onto sphinx(conda and bcftools) to be able to analyze my data
```
mkdir -p ~/miniconda3
wget https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-x86_64.sh -O ~/miniconda3/miniconda.sh
bash ~/miniconda3/miniconda.sh -b -u -p ~/miniconda3
rm ~/miniconda3/miniconda.sh

(then logout and log back in)

source ~/miniconda3/bin/activate
conda create -n bcftools
conda activate bcftools
conda install bioconda::bcftools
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
cat *.bam > bamfiles.txt
ln -s /pickett_sphinx/teaching/EPP622_2024/raw_data/genome/solenopsis_invicta_genome.fa.gz
ln -s /pickett_sphinx/teaching/EPP622_2024/raw_data/genome/solenopsis_invicta_genome.fa.gz.fai 
```
To run this command in the background since it will take a while I'll be running a screen called `bcftools`
```
screen -S bcftools
```

The base command I was given is 
```
bcftools mpileup -f reference.fa alignments.bam | bcftools call -mv -Ob -o calls.bcf
```
However I'll need to make alterations to this. For my `reference.fa` I'll be using my indexed solenopsis genome file `solenopsis_invicta_genome.fa.gz.fai` after that and before the alignments file I will need to to use the `-b` flag to indicate my alignments are in list file format. Then I will use my `bamfiles.txt` file as the input alignment file. The flag `-Ob` will need to be changed to `-Ov` to indicate I want a .vcf outfile, and `calls.bcf` will be changed to `calls.vcf` to indicate a .vcf file output.