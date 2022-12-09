# LSTrAP-_denovo_
**LSTrAP-_denovo_** is an abreviation for **L**arge-**S**cale (_de novo_) **Tr**anscriptome **A**ssembly **P**ipeline

## What does this pipeline do?
### TLDR: 
**LSTrAP-_denovo_** is an easy-to-use pipeline to assemble and annotate transcripts for species without genome / genomic annotations using publicly available RNA-seq data. 

### Pipeline Features
1. Simplest implementation of pipeline only requires taxonomic identifier ([NCBI Taxid](https://www.ncbi.nlm.nih.gov/Taxonomy/Browser/wwwtax.cgi)) of organism-of-interest as input from user
2. Automated quality control of undesirable RNA-seq data without the need of genomic reference via pseudoalignment of reads using [Kallisto](https://pachterlab.github.io/kallisto/about)
3. Highspeed and parallelized download of RNA-seq data from [European Nucleotide Archive (ENA)](https://www.ebi.ac.uk/ena/browser/) using the [IBM Aspera file transfer framework](https://www.ibm.com/products/aspera). Option to download via FTP using cURL is also provided
4. RNA-seq data representative of distinctive transcriptomes will be automatically downloaded for transcriptome assembly
5. Helper scripts to **(i)** seamlessly feed downloaded data into [Trinity](https://github.com/trinityrnaseq/trinityrnaseq/wiki) for _de novo_ transcriptome assembly, **(ii)** predict coding sequences (CDS) using [TransDecoder](https://github.com/TransDecoder/TransDecoder/wiki) and annotate CDS via hmmsearch for [pfam domains](https://www.ebi.ac.uk/interpro/), and **(iii)** generate a global transcriptome atlas in the form of a gene expression matrix

## Pipeline Architecture 
<img src="https://user-images.githubusercontent.com/100899073/206617160-1179408a-ebf9-4448-b4a6-e45c7c5ac64d.png" alt="simplified_pipeline_v2" width="800"/>

## Contact Us
This pipeline is developed by [Peng Ken Lim](PENGKEN001@e.ntu.edu.sg) from [Mutwil Lab](https://www.plant.tools/), School of Biological Sciences, Nanyang Technological University of Singapore.

## Referencing LSTrAP-_denovo_
**LSTrAP-_denovo_** is currently unpublished. Please cite **https://github.com/pengkenlim/LSTrAP-denovo/**.
