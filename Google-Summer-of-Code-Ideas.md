#About Google Summer of Code

[Google Summer of Code](https://summerofcode.withgoogle.com) is a summer program that offers students stipends to develop software for open source projects.

# How to apply
Get familar with the UCSC Xena and it's codebase. Next, develop your project proposal based on one of the ideas. Please feel free to come up with your own project idea. If you are a prospective student interested in doing your Google Summer of Code (GSoC) project with us, please contact us as soon as possible. We will do our best to assist and guide you in the formulation of your GSoC project proposal.

If you have any questions about any of the ideas, please email us at genome-cancer@soe.ucsc.edu.

# Project ideas
_[Transcript-centric view](https://github.com/ucscXena/ucsc-xena-client/wiki/Google-Summer-of-Code-Ideas#transcript-centric-view)_

_[Pipeline to extract and transform GDC data](https://github.com/ucscXena/ucsc-xena-client/wiki/Google-Summer-of-Code-Ideas#pipeline-to-extract-and-transform-gdc-data)_

_[Pipeline to extract and transform Toil data](https://github.com/ucscXena/ucsc-xena-client/wiki/Google-Summer-of-Code-Ideas#pipeline-to-extract-and-transform-toil-data)_

_Pathways_

_[Extend Xena scatter plot](https://github.com/ucscXena/ucsc-xena-client/wiki/Google-Summer-of-Code-Ideas#extend-xena-scatter-plot)_

***
## Transcript-centric view

### Background
While biologists typically think in terms of genes, there are actually different versions ([called transcripts or isoforms](http://biology.stackexchange.com/questions/37002/please-explain-what-a-gene-isoform-is-in-lay-terms)) of each gene, each of which is present in the cell in different amounts. This is important because a change in abundance of an isoform of a gene, but not the total number of isoforms present, can be a signal of, or even drive, cancer. 

### Goal
Currently Xena is designed so that each row is a sample and columns are different data types. Reuse the current code to instead make each row a transcript and continue to have the columns be different data types about this transcript. This will be a new application that will be connected to the current application.

![isoforms](http://www.brain.riken.jp/bsi-news/bsinews31/files/research0101-big.gif)

Example of what gene transcripts/isoforms are

### Difficulty: Hard
### Required Skills: Javascript
### Possible Mentors: Angela Brooks, Brian Craft, Mary Goldman

***
## Pipeline to extract and transform GDC data
### Background
The NCI's Genomic Data Commons (GDC) provides the cancer research community with a unified data repository that enables data sharing across cancer genomic studies in support of precision medicine. The GDC supports several cancer genome programs at the NCI Center for Cancer Genomics (CCG), including The Cancer Genome Atlas (TCGA) and Therapeutically Applicable Research to Generate Effective Treatments (TARGET). The GDC obtains validated datasets from NCI programs in which the strategies for tissue collection couples quantity with high quality. The GDC encourages data sharing in support of precision medicine. Tools are provided to guide data submissions by researchers and institutions.

While we already visualize all the public data in the GDC, they have recently reprocessed the data into different formats and hosted them in different locations. We need to update our pipeline to accommodate these changes.

### Goal
Create a pipeline to download the data from the GDC and transform it so that it can be loaded into Xena. Optional: also download the curated clinical data from the GDC and transform it to be loaded into Xena as well. We have the old ETL that you will be able to reference/change/augment.

![gdc logo](https://pbs.twimg.com/media/CkSy-PYWkAA_J4E.jpg)

### Difficulty: Easy
### Required Skills: Python
### Possible Mentors: Jing Zhu
***
## Pipeline to extract and transform Toil data
### Background
[Toil](https://github.com/BD2KGenomics/toil) is a scalable, efficient, cross-platform pipeline management system, written entirely in Python, and designed around the principles of functional programming. It is used within the UCSC Genomics Institute to process raw sequencing data into data types that can be used for querying and visualizing the genome. [Xena already visualizes data from Toil](https://xenabrowser.net/datapages/?host=https://toil.xenahubs.net), but the ETL was done manually. As more data has been processed by Toil, Xena has fallen behind.

### Goal
Create a docker container that can be called by Toil to process the final outputs of Toil into files that can be automatically ingested into Xena.

![Toil pipeline](https://toil.xenahubs.net/download/meta/DAG.png)

Toil pipeline

### Difficulty: Medium
### Required Skills: Python, Docker
### Possible Mentors: Jing Zhu, Brian O'Connor

***
## Pathways (placeholder for a better title)

### Difficulty: Hard
### Required Skills: Basic statistical background, R or Python 
### Optional Skills: Javascript
### Possible Mentors: Jing Zhu, 
***
## Extend Xena scatter plot

### Goal
Plot data in 2 dimensions and overlap phenotype data. use plotly.js. stretch goal is to compute similarity matrix. This may require a refactor of the current highcharts code into plotly.js

### Difficulty: Medium
### Required Skills: Javascript
### Possible Mentors: Jing Zhu, Brian Craft


