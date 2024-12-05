For this new part, I am recieving the the `sorted.filtered.bam` files that have already been aligned to the entire Solenopsis genome and I will be analyzing them using BCFtools. Before I do anything I need to install the right packages (conda and bcftools) to be able to analyze my data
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
Once I had directory just for these files, I created a new working directory for my analysis and symbolically linked the files into it, and concatenate files into a text file to use bcftools.
```
cd ..
mkdir 6_bcftools
cd 6_bcftools
ln -s ../SF.bam/*.bam .
cat *.bam > bamfiles.txt
```
