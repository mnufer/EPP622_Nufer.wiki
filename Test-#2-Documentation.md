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

### Step 1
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
### Variant Calling Pipeline

#### Step 1:
#### Step 2:

1. first item
2. second item
    * sub bullet
3. third item

* bullet list one
+ bullet list two
- bullet list three

#### Italics

* *Solenopsis invicta*
* _Solenopsis invicta_

#### Bold

* **Solenopsis invicta**
* __Solenopsis invicta__

#### Combine

* **_Solenopsis invicta_**

### How to create a code block

```
Insert Code
```

`fastqc`

For first step i used `insert program here`
```
code to run said program
```