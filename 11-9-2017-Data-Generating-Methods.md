## 11/9/2017
Methods to generate data  from the experiment. Control parameters so we can do very controlled experiments, and can know if the algorithm works because we already know the answer when we generate the data.

#### Method 1: Develop code that generates random protein sequences.
* Name: randomSeq
* Input: (20 amino acids, length of sequence [# amino acids 300 - 1500])
* Output: protein sequence

#### Method 2: Cuts protein sequence from method one (randomSeq) into random peptides
* Name: cutter
* Input: (Protein sequence, maximum length of peptide [0<x<=50], # of peptides [500-5000])
* Output: FASTA File

#### FASTA File Format:
* \>Seq1_ProteinRed
* \>QQRSTQYYYYQRSEFECC
* \>Seq2_ProteinRed
* \>QQRSTQYLLYYQRSEFECC

![](https://www.peptidesciences.com/glossary/wp-content/uploads/2016/05/peptides-vs-proteins-1.png)
