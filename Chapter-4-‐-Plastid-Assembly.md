During this session you will learn to:
* Generate a plastome assembly using ptGAUL
* Visualize plastid assembly

## 1. Software
* ptGAUL: https://github.com/Bean061/ptgaul
* QUAST: http://quast.sourceforge.net/

## 2. ptGAUL

You will be using ptGAUL for this task. ptGAUL (plastid Genome Assembly Using Long-read data) is a plastome assembly pipeline for long read data like Oxford Nanopore and PacBio. 

The ptGAUL pipeline includes three major parts: filtering long reads, setting the depth of coverage, and assembling the filtered plastid data. 
![ptGAUL workflow](https://github.com/Bean061/ptgaul/raw/main/ptGAUL_image.png)

Along with the fastq file, other data that ptGAUL will require is the database.  For this purpose, we have selected one thousand random sequences from Refseq plastidDB available at -  https://ftp.ncbi.nlm.nih.gov/refseq/release/plastid/. You can find the downsampled version of the database as part of this GitHub repository.

```
$ cd NERC_EcologicalGenomics/plastid_assembly/

$ ls plastid_DB
```

### 2.1 Run ptGAUL

```
$ ptGAUL.sh -l <FASTQ_FILE_PATH> -t 36 -o ptgaul -r plastid_DB/plastid_db_1K.fna
```
where: <br />
-l &emsp; Input fastq file <br />
-r &emsp; Plastid database <br />
-t &emsp; Number of threads <br />

Don’t panic if you get: <br />
_Oops! Detect a weird result_

Plastome can be linear, branched, or occasionally circular molecules. The circular molecules contain a large, inverted repeat (IR) and large and small single-copy regions (LSC and SSC). For such plastomes, they usually can have IR regions in different directions.  Considering this, if flye produces between 1-3 contigs, ptGAUL attempts to combine these contigs and create a circular genotype with IR given in a different direction.  If flye generates more than 3 contigs, the pipeline suggests manual checks before combining. 

Check the output:
```
$ cd ptgaul/result_3000

$ grep -c ">" flye_cpONT/assembly.fasta

$ quast -o quast_flye -t 36 flye_cpONT/assembly.fasta

$ cd quast_flye

$ google-chrome report.html 

```

We have pregenerated the plastid assemblies for the data across the classes. Let’s see which species/data have given us the best assembly! You can check the quast report for these  as part of this GitHub repository.

```
google-chrome  NERC_training/june_2023/quast_ptgaul_flye/report.html
```

Let’s see if ptGAUL has managed to stitch these contigs and generate a circular plastome

```
$ cd ../ptGAUL_final_assembly/

$ ls
```

Let’s get assembly stats for these paths.

```
$ quast -o quast_ptgaul -t 36 –-labels path1,path2 path1.fasta path2.fasta

$ cd quast_ptgaul

$ google-chrome report.html 
```

Usually, the stats for both paths are the same. <br />
➔	**What does yours look like?**




