We know what we are working with, but how does our sequence compare to others? For this we are going to make a phylogenetic tree, using different methods. We will use a multiple sequence alignment and a k-mer based approach. We will take a look at IQ-Tree as well.


## 1. Software

* Ugene: https://ugene.net/
* MAFFT: https://github.com/GSLBiotech/mafft
* SANS serif: https://gitlab.ub.uni-bielefeld.de/gi/sans
* IQ-tree: https://github.com/iqtree/iqtree2

## 2. Multiple Sequence Alignment

```
$ cd NERC_EcologicalGenomics/phylogenetics
```

We will start with the multiple sequence alignment. We have taken sequences from the public domain and created an alignment to save time. We can take a look at this alignment without adding our sequences first. 

To visualise the multi sequence we can open the file using UGENE. 
At the bottom of the visualisation you will see an overview of how many sequences have a nucleotide per position. This means we can see highly conserved regions and regions which are more specific to a group or family. 

Open the alignment in UGENE: _NERC_EcologicalGenomics/demo_data/multiple_sequence_alignment_

[[https://github.com/EdinburghGenomics/NERC_EcologicalGenomics/blob/main/Images/ugene.png|alt=ugene]]

You will see a list of sequences annotated with their species name, at the bottom of the screen you will see how many sequences have a base per position. 

➔	**Are there regions which are only present in a few species?**

If needed you can zoom out by right clicking → Appearance →  Zoom Out

For our comparison, we will only look at sequences which are within the family. For each family a file is available at _NERC_EcologicalGenomics/phylogenetics/family_alignments_

You can take a look at the alignment file once again, however now we will add our own sequence to this. To be able to do this, we need to use the path which is most similar to the reference sequence.  We took a look at this before, if you do not remember, take a look at the end of day2 of bioinformatics.  

For the multiple sequence alignment we will use mafft. 
```
$ mafft --add <YOUR_PATH_FILE> <FAMILY.aln> > FamilyPlusPath.aln
```

Once we have added our sequence, open up your alignment file and take a look using UGENE. Everyone's alignment will look different at this point. 

We can make this multiple sequence alignment into a tree using UGENE. Right click the alignment, go to Tree → Build Tree. Different methods for tree building are available. For now we will use standard settings. Click Build. 

➔	**Does your sequence cluster close to the species we found using BOLD?**

➔	**Have you changed your mind on the species you are working on?**

## 3. Kmer based approach

If your sequence might not have had the same orientation as the reference file, your tree might have not looked completely right. Multiple sequence alignments assume that your sequences are in the same order and have the same structure. This could cause issues, however there is a solution for that. We can use a kmer based approach. 

```
$ cp -R NERC_EcologicalGenomics/phylogenetics/kmer_references/ ./kmer_references_sequences
$ ls kmer_references_sequences
```

In this folder there should be a file named ListOfSequences.txt. This file contains a list of all the files in the folder. If we want to add our sequence to this list, we need to copy the fasta(!) files for one of both of our paths into this folder and add the name of the file to the ListOfSequences.txt file. Use what you have learned about Linux to do this on the command line, or use the graphical interface that this VM has to do this. 

```
$ cp  NERC_EcologicalGenomics/plastid_assembly/ptgaul/result_3000/ptGAUL_final_assembly/*.fasta ./kmer_references/
```

Once you have added your paths to the folder and the list, run the following command to create a kmer based tree: 

```
$ SANS -f strict -i kmer_references/ListOfSequences.txt -N kmertree.nwk
```
where,<br />
-f &ensp;&emsp; filter, this needs to be strict if we want a tree <br />
-i &ensp;&emsp; is the input file with a list of one genome per line <br />
-N &emsp; Output Newick file (the tree file) <br />

We can open this tree using UGENE or the interactive tree of life (https://itol.embl.de/). 
 
➔	**Which species is your sequence closest to?**

➔	**Is this in line with what you found using BOLD?**

➔	**Have you changed your mind on the species you are working on?**

## 4. IQ-TREE

For the creation of trees, many different models could be used. These models have assumptions,  assumptions on the type of data you are working with and the relationships between sequences. When working with our data, we want the best fit, but not spend many hours going through different models and evaluating every model, seeing which would fit best. IQ-TREE tests a large number of different models on a multiple sequence alignment to determine which model would work best for the dataset. In this case we are working with DNA sequences, which means that IQ-TREE will test 286 different models, and tell us which one fits best with our data. 

To run IQ-tree there are two options, using the web version: http://iqtree.cibiv.univie.ac.at/ or the command line version. It is recommended to use the command line version, as the online version has limitations.
```
$ iqtree --help
$ iqtree -s FamilyPlusPath.aln -alrt 1000 -bb 1000
```

where,<br />
-s 	&ensp;&ensp;&ensp;&emsp; Input alignment <br />
-alrt 	&emsp; Do the parametric aLRT test x times <br />
-bb	&ensp;&emsp; Do ultrafast bootstrapping x times <br />

IQ-TREE will report the different models it is testing and the results of the test. The screen should look like the image below. 

[[https://github.com/EdinburghGenomics/NERC_EcologicalGenomics/blob/main/Images/iqtree.png|alt=iqtree]]

As output, IQ-TREE generates 9 different files.

The FamilyPlusPath.aln.log contains output that has also been printed to our screen, this can be helpful if later on we want to check what happened. In FamilyPlusPath.aln.iqtree we will find the results for the model testing and the most likely tree. At the top of the ModelFinder chapter we find the model which best fits the data we are working with. 

[[https://github.com/EdinburghGenomics/NERC_EcologicalGenomics/blob/main/Images/modeltest.png|alt=modeltest]]

Using http://www.iqtree.org/doc/Substitution-Models we can check what the code means and if the assumptions which were made fit with our data. At the end of the file we can see a ASCII representation of our tree, but if we want to take a look and play around with the tree, we can also open FamilyPlusPath.aln.bionj, FamilyPlusPath.aln.contree or FamilyPlusPath.aln.treefile in UGENE or the interactive tree of life (https://itol.embl.de/).  There might be a slight difference between the trees, the file which contains the tree we would be most certain about is the FamilyPlusPath.aln.contree. This file contains the consensus tree, which has been bootstrapped and tested. 
The last file which might be of interest is the FamilyPlusPath.aln.mldist file, this contains the distances between sequences and can be used if we would want to go for a different method of tree building.

➔	**Compare the tree generated by IQ-TREE to the one created using UGene. Has using IQ-TREE changed your tree?**

➔	**Has using IQ-TREE changed your thoughts on the species you are working on?**

➔	**After all these different steps, what is your final prediction on the species you are working on?**

## Extra assignment

If you want and have time, try to find the chloroplast of your favourite plant or flower. You need to find the Latin name of the plant, go to ncbi and find the sequence (https://www.ncbi.nlm.nih.gov/nuccore/), make sure to add chloroplast to your search. The size of the sequence should be around 150.000bp. Add the sequence to the folder and the name of the file to the file with the list of species. Rerun the SANS.

➔	**How related is your favourite species to the plant you sequenced?**

