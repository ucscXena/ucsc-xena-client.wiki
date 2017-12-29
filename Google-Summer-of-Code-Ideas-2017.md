# About Google Summer of Code

[Google Summer of Code](https://summerofcode.withgoogle.com) is a summer program that offers students stipends to develop software for open source projects.

# How to apply
Get familar with the UCSC Xena and it's codebase. Next, develop your project proposal based on one of the ideas. Please feel free to come up with your own project idea. If you are a prospective student interested in doing your Google Summer of Code (GSoC) project with us, please contact us as soon as possible. We will do our best to assist and guide you in the formulation of your GSoC project proposal.

If you have any questions about any of the ideas, please email us at genome-cancer@soe.ucsc.edu.

# Project ideas
_[Web interface to load data into local Xena hub on laptop](https://github.com/ucscXena/ucsc-xena-client/wiki/Google-Summer-of-Code-Ideas#web-interface-to-load-data-into-local-Xena-hub-on-laptop) An improvement project_

_[Transcript-centric view](https://github.com/ucscXena/ucsc-xena-client/wiki/Google-Summer-of-Code-Ideas#transcript-centric-view) A fun project_

_[Pipeline to extract and transform GDC data](https://github.com/ucscXena/ucsc-xena-client/wiki/Google-Summer-of-Code-Ideas#pipeline-to-extract-and-transform-gdc-data) An automation project_

_[Pipeline to extract and transform Toil data](https://github.com/ucscXena/ucsc-xena-client/wiki/Google-Summer-of-Code-Ideas#pipeline-to-extract-and-transform-toil-data) An automation project_

_[Explore new method of visualization pathway perturbation](https://github.com/ucscXena/ucsc-xena-client/wiki/Google-Summer-of-Code-Ideas#explore-new-method-of-visualization-pathway-perturbation) An exploratory project_

***
## Web interface to load data into local Xena hub on laptop
### Background
The way users visualize their own data in Xena is to download a Hub on to their laptop, load their data into the Hub, and then use a web browser pointed at their laptop hub to visualize it. Currently users get a bit confused about loading the data into the Hub on their laptop since they are visualizing using a browser. Additionally we do not have much error handling on loading files.

### Goal
Move the data loading from the java hub into the browser and add in error handling.

![UCSC Xena Logo](https://genome-cancer.ucsc.edu/download/public/get-xena/battle_slug_300.png)

_Logo on our Hub_

### Difficulty: Medium
### Required Skills: Javascript
### Mentors: Brian Craft, Mary Goldman

***
## Transcript-centric view
### Background
While biologists typically think in terms of genes, there are actually different versions ([called transcripts or isoforms](http://biology.stackexchange.com/questions/37002/please-explain-what-a-gene-isoform-is-in-lay-terms)) of each gene, each of which is present in the cell in different amounts. This is important because a change in abundance of an isoform of a gene, but not the total number of isoforms present, can be a signal of, or even drive, cancer. 

### Goal
Currently Xena is designed so that each row is a sample and columns are different data types. Reuse the current code to instead make each row a transcript and continue to have the columns be different data types about this transcript. This will be a new application that will be connected to the current application.

![isoforms](http://www.brain.riken.jp/bsi-news/bsinews31/files/research0101-big.gif)

_Example of gene transcripts/isoforms_

### Difficulty: Hard
### Required Skills: Javascript
### Mentors: Brian Craft, Angela Brooks, Mary Goldman

***
## Pipeline to extract and transform GDC data
### Background
The NCI's Genomic Data Commons (GDC) provides the cancer research community with a unified data repository that enables data sharing across cancer genomic studies in support of precision medicine. The GDC supports several cancer genome programs at the NCI Center for Cancer Genomics (CCG), including The Cancer Genome Atlas (TCGA) and Therapeutically Applicable Research to Generate Effective Treatments (TARGET). The GDC obtains validated datasets from NCI programs in which the strategies for tissue collection couples quantity with high quality. The GDC encourages data sharing in support of precision medicine. Tools are provided to guide data submissions by researchers and institutions.

While we already visualize all the public data in the GDC, they have recently reprocessed the data into different formats and hosted them in different locations. We need to update our pipeline to accommodate these changes.

### Goal
Create a pipeline to download the data from the GDC and transform it so that it can be loaded into Xena. Optional: also download the curated clinical data from the GDC and transform it to be loaded into Xena as well. We have the old ETL that you will be able to reference/change/augment.

![gdc logo](https://pbs.twimg.com/media/CkSy-PYWkAA_J4E.jpg)

### Pointers
GDC data: https://gdc-portal.nci.nih.gov/search/s?facetTab=cases

GDC API: https://gdc.cancer.gov/developers/gdc-application-programming-interface-api

An example Xena-ready genomic matrix: https://xenabrowser.net/datapages/?dataset=tcga_RSEM_gene_tpm&host=https://toil.xenahubs.net

An example of Xena-ready phenotype data matrix: https://xenabrowser.net/datapages/?dataset=TCGA.PANCAN.sampleMap%2FPANCAN_clinicalMatrix&host=https%3A%2F%2Ftcga.xenahubs.net


### Difficulty: Easy
### Required Skills: Python
### Mentors: Jing Zhu
***
## Pipeline to extract and transform Toil data
### Background
[Toil](https://github.com/BD2KGenomics/toil) is a scalable, efficient, cross-platform pipeline management system, written entirely in Python, and designed around the principles of functional programming. It is used within the UCSC Genomics Institute to process raw sequencing data into data types that can be used for querying and visualizing the genome. [Xena already visualizes data from Toil](https://xenabrowser.net/datapages/?host=https://toil.xenahubs.net), but the ETL was done manually. As more data has been processed by Toil, Xena has fallen behind.

### Goal
Create a docker container that can be called by Toil to process the final outputs of Toil into files that can be automatically ingested into Xena.  The steps involved are: taken tens of thousands of individual Toil output, converted into a Xena matrix format Xena can load into its database, performing log transformation of the matrix file, extracting any additional metadata, and converting between different identifiers both on the individuals as well as the genes.

![Toil pipeline](https://toil.xenahubs.net/download/meta/DAG.png)

_Toil pipeline_

### Toil Final Output
Final outputs of Toil for the TCGA data (The Cancer Genome Atlas project) is stored on s3://cgl-rnaseq-recompute-fixed/tcga.  It consists of tens of thousands of individual tarballs, each tarball is Toil final output for each tumor sample. An example tarball is provided here: https://toil.xenahubs.net/download/fffd244f-bd0f-4d09-8ab3-43bc0b20e297.tar.gz .

### Xena Ready Input
An example genomic matrix: https://xenabrowser.net/datapages/?dataset=tcga_RSEM_gene_tpm&host=https://toil.xenahubs.net

An example metadata matrix: https://xenabrowser.net/datapages/?dataset=TCGA.PANCAN.sampleMap%2FPANCAN_clinicalMatrix&host=https%3A%2F%2Ftcga.xenahubs.net

### Difficulty: Medium
### Required Skills: Python, Docker
### Mentors: Jing Zhu, Brian O'Connor, John Vivian

***
## Explore new method of visualization pathway perturbation
### Background
A [pathway](https://en.wikipedia.org/wiki/Biological_pathway) is a set of genes that interact to perform a function within a cell, such as DNA damage repair. Many biologists want to know if a pathway is perturbed in comparison to the background variation. 

### Goal
Implement a statistical method to test if a pathway is perturbed compared to the background variation. This will be for comparing one sample to a group of samples, as well as one group of samples to another. You will test the target group and then compute the background variation. Then you will see how the difference compares to the background. You will also be expected to visualize the results using any method of choice. This can be written in R or Python. Optional: implement an online javascript visualization of the results.

![example cell signaling pathway](http://zniup3zx6m0ydqfpv9y6sgtf.wpengine.netdna-cdn.com/wp-content/uploads/2015/04/150429Cell-signallingV2.png)

_Example cell signaling pathway from [http://scienceblog.cancerresearchuk.org/2015/04/29/our-milestones-the-discovery-of-the-nras-signalling-gene/](http://scienceblog.cancerresearchuk.org/2015/04/29/our-milestones-the-discovery-of-the-nras-signalling-gene/)_

### Difficulty: Hard
### Required Skills: Basic statistical background, R or Python 
### Optional Skills: Javascript
### Mentors: Jing Zhu, 



