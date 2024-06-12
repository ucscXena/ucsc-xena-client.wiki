# Automated GDC Data ETL Pipeline Testing: Detect Missing Datasets in Xena Beta Release  

## Motivation
The automated Xena GDC Data ETL pipeline testing have two parts. The first is to test the data accuracy of the automatically built Xena data files.  However it does not identify if any data files are missing. 

ETL data flow: GDC data portal -> We build Xena data files -> Load files to beta release Xena data hub -> View data on the Xena Browser

Therefore we would like to build a second testing suite to independently verify between the beta release Xena data hub and GDC portal, in terms of **1)** Whether any data files are missing; **2)** The number of samples in each data file is correct. 

In addition to testing the ETL pipeline, once the new data is released to public, this testing script will be used routinely to monitor 1) whether any new dataset or new samples are added to the GDC 2) the divergence between Xena and GDC. The result will inform us if a new GDC data update are needed.

Note: a Xena data file equates a dataset in Xena Data Hub

## Expected Output
A .tsv file consists of seven columns, sorted by the #_missing_datasets, #_datasets_with_wrong_sampleN, GDC_Project_ID columns

Example .tsv file

| GDC_Project_ID   | #_missing_datasets | missing_datasets | #_datasets_with_wrong_sampleN | datasets_with_wrong_sampleN | #_missing_datatypes | missing_datatypes
| ---------------- | -------------------| ---------------- | ----------------------------- | --------------------------- | ----------------------------- | ------------------------ |
| TCGA-BRCA    | 0       |                          | 0| | 1 | Copy Number Variation/Allele-specific Copy Number Segment/ascat3
| CPTAC-3      | 0       |                          | 1| CPTAC-3.segment_cnv_ascat-ngs.tsv |
| CTSP-DLBCL1            | 1       | CTSP-DLBCL1.star_fpkm.tsv| 0| CTSP-DLBCL1.star_fpkm.tsv |
| BEATAML1.0-COHORT      | 2       | BEATAML1.0-COHORT.somaticmutation_targeted.tsv, BEATAML1.0-COHORT.star_tpm.tsv| 0 | BEATAML1.0-COHORT.somaticmutation_targeted.tsv, BEATAML1.0-COHORT.star_tpm.tsv|


## Resources
Xena GDC Beta Release Data Hub: https://gdcbetarelease.xenahubs.net

Xena Data Hub API: https://github.com/ucscXena/xenaPython

GDC API:
https://gdc.cancer.gov/developers/gdc-application-programming-interface-api https://docs.gdc.cancer.gov/API/Users_Guide/Search_and_Retrieval/

Xena GDC Data ETL pipeline automated testing code: https://github.com/ucscXena/Xena-GDC-auto-test/tree/development (development branch)


# Deploy Xena Gene Set Enrichment Analysis Appyter on the Xena Browser

## Motivation

Xena Gene Set Enrichment Analysis Appyter (Xena GSEA Appyter) has been successfully developed. We now want to deploy the appyter on the production Xena Browser.  The approach we will use is to use Docker to deploy the appyter on a AWS EC2 server. Once deployed, we will connect the production Xena Browser to the appyter running on AWS.

## Goals and Tasks
**1. Learn the basics of Docker**

Download docker to your laptop: for Mac, you can use and download the docker desktop 
https://www.docker.com/. I am not really sure to use the intel chip version or apple chip version. I am thinking it is probably safer to use the Intel chip version because of the R bioinformatics libraries (such as limma_voom) the DEA part of the appyter needs.

Play with it and use the Quick Start Guide and other online tutorials to learn how to:
* Start and shutdown docker daemon (on mac, docker desktop) on your system
* What is a docker image. What is a docker container.  Use command line to list you docker images on your system, your docker containers on your system.  Build a docker image if you have the code ready.   Run/Start a docker container if you have the docker image. Remove an image.
* Understand how to "Persist the DB" (https://docs.docker.com/get-started/05_persisting_data/)

**2. Work on AWS EC2**

With the help of the mentor, start to get familiar with working on AWS EC2. Get set up with tools you need such as a text editor you need. Install and set up docker on EC2, and do the similar things you just did on you laptop, list docker images, containers, start and stop a container. Build and remove an image. 

**3. Work with mentor to build the Xena GSEA appyter image on AWS EC2**


## Resources
https://www.docker.com/blog/getting-started-with-docker-desktop/
https://docs.docker.com/get-started/
https://docs.docker.com/get-started/05_persisting_data/

# Develop a Xena Gene Set Enrichment Analysis Appyter for the Xena Browser

## Motivation

Xena users want to run Gene Set Enrichment Analysis (GSEA) from Xena. We have evaluated a new python implementation called [blitzGSEA](https://pubmed.ncbi.nlm.nih.gov/35143610/) that is much faster and memory efficient to the widely-used [java GSEA implementation](https://www.gsea-msigdb.org/gsea/index.jsp) developed by the Broad Institute. Having a faster and more memory efficient implementation is an advantage for our users because they expect web applications to produce results quickly. Importantly, the results are biologically consistent between the two implementations. The detailed evaluation is [here](https://github.com/callylin/xena_blitzGSEA).

Xena visualizes both public and private data. It maintains private data privacy by sending data only from a distributed set of data hubs to the browser (where each hub does not know about other hubs), and then doing all computation and drawing in the browser. This paradigm works for most computations, however it fails for analyses that require more computation, such as genome-wide analyses. To get around this, the Xena team has recently developed an approach to add genome-wide analysis capability to the Xena Browser. We leverage the [Appyter](https://appyters.maayanlab.cloud) framework developed by the Ma'ayan lab to do large computational analyses on public data only. Using this approach, we enabled Xena users to run genome-wide difference gene expression (DE) analysis on any user-defined subgroups of samples they build using the Xena Browser.

The goal of this project is to develop a Gene Set Enrichment Analysis Appyer for the Xena Browser, using the same approach as the Xena DE analysis Appyter. A similar user interface, user experience, and a similar mechanism for users to initiate blitzGSEA from the Xena Browser are expected. 

## Background on Appyter and the Xena extension
Appyter is sometimes referred to the software framework (i.e. code) that enable users to execute bioinformatics workflows without coding.  The Appyter framework extends the Jupyter Notebook language to support external, end-user configurable variables, which permit constructing output Python code with jinja2, declaration of injectable variables by means of pre-defined, or extendable "fields", and a mechanism to turn the Jupyter Notebook language into full-stack web-based applications. Such Appyter web-based applications enable users with no coding experience to submit their data via the web-based form as well as chose or enter options for the defined fields. The Appyter then renders and executes a standard Jupyter Notebook that has the users options as the given input.  

We further extended the Appyter framework to connect it with Xena. In addition to users submitting their data (data file, or parameter configuration) via the web-based form, we developed the capability to submit data through another program (here the other program is the Xena Browser), rather than having the user upload via a web form. With this, we can initiate an Appyter webform with pre-filled parameters, such as the location of the data file, or choices of parameters such as user-defined subgroups of samples. This is key to connect the Xena Browser with a Appyter analysis tool (here Appyter means the specific bioinformatic tool such as DE analysis Appyter, not the Appyter framework).

To clarify, Appyter sometimes also means an Appyter analysis tool, such as the "Bulk RNA-seq analysis pipeline" Appyter, the "Xena DE analysis" Appyter, etc. These are the individual tools built using the Appyter framework. To create an analysis Appyter, you use the framework. Analysis Appyters take advantage of the exisiting Appyter framework, enabling developers such as us to develop an analysis pipeline without having to also develop a framework.  

This project is to create a new analysis Appyter to run blitzGSEA that will be initiated from the Xena Browser on any user-defined subgroups of samples. 

## Goals and Tasks

**1. Understand the Appyter framework**
* > Go to Appyter main site https://appyters.maayanlab.cloud, and check out the "Bulk RNA-seq analysis pipeline" Appyter and a couple of others to get a sense of how an Appyter looks like, how people run it.
* > Go to the "create appyter" site https://appyters.maayanlab.cloud/#/creating-appyters/, go through the video tutorial. Hint: watch the video first before read the writeup section on the page, it will make it easier to understand and follow the write up. The first parts of the tutorial are background. Starting "set up section" on 18:10 (https://www.youtube.com/watch?v=IWyjxvDg8JQ&t=1090s), the instructor starts to teach you step by step how to create an appyter, so you need to really pay attention start here.
* > Follow the video tutorial, build your own toy Appyter, and run the Appyter on your computer localhost.  

**2. Understand a real-world Appyter example "Bulk RNA-seq analysis pipeline"** 
It is important to understand this Appyter because the Xene DE Appyter is derived from this. Note that the "Bulk RNA-seq analysis pipeline" Appyter is a typical bread-and-butter Appyter with no Xena extension (i.e. you upload your own data to it, rather than having the Xena Browser set the location of the data file and data subgroups). You will see the overall code, file, and directory structure needed to build a standard Appyter.
* > Git clone the Appyter catalog code repo, https://github.com/MaayanLab/appyter-catalog. The "Bulk RNA-seq analysis pipeline" Appyter is part of the repo in directory appyters/Bulk_RNA_seq, also at https://github.com/MaayanLab/appyter-catalog/tree/main/appyters/Bulk_RNA_seq
* > Deploy "Bulk RNA-seq analysis pipeline" Appyter on your laptop. You should rely on the skills you learn earlier building your toy Appyter, such as how to run the command line to start the Appyter, set up your environment etc.
* > Since this Appyter uses some R based tools, you will need to install R (https://www.r-project.org/), and install the few R based bioinformatics tools. Some of these bioinformatics tools could be tricky especially if you need to compile it. set.R file has the list of R based tools needed.
* > Once you have your new "toy" Appyter deployed, take a look of the code in "appyters/Bulk_RNA_seq", 
make sure you understand the relationship between the web form and the code, understand the overall structure of the code, functions of different files, file directory structure. For example, "requirements.txt" is for required python libraries, the "set.R" file is for the needed R libraries. The main file is RNA_seq_Analysis_Pipeline.ipynb. util.py file has a lot of python code for support functions. Try to understand as much of the code as possible. 

**3. Deploy your own Xena Browser on localhost**
To build a Appyter with Xena Browser connection, you need to slightly modify the Xena Browser code, so you need to have your own Xena Browser on localhost on your own computer for testing out your code change. Mentor might need to walk student through this. 
* > Git clone the Xena-client (i.e. Xena Browser) code repo: https://github.com/ucscXena/ucsc-xena-client
* > You need have "node" and "npm" installed: https://nodejs.org/en/download/ first. Hint type "node -v" to see the installed version or check if you already have npm and node installed
* > Follow Xena Browser build instruction on the code depo (except for the brew install part since you already installed node and npm). If successful, the browser should be at http://localhost:8080

**4. Understand the Xena DE Appyter**
It is important to understand this Appyter because it is an example of how to connect Appyter to the Xena Browser. This is quite complicated and we anticipate that the mentor most likely need to walk the student through this. 
* > Git clone the Xena DE Appyter code repo: https://github.com/ucscXena/Xena_DE_Analysis_Pipeline
* > On the Appyter side, an example of the Appyter code that receives posted event message from the Xena Browser is here: https://github.com/ucscXena/Xena_DE_Analysis_Pipeline/blob/master/templates/fields/CategoryMultiChoiceField.j2#L21 . These are all in the javascript section (the script tag) in the customized field definitions. The key variable to look for is "event", "event.data".
* > On the Xena Browser side, the code that opens a new window for the Appyter form, and send an event payload to that window through the "postMessage" across-window/tab communication mechanism, which is in the onDiff function: https://github.com/ucscXena/ucsc-xena-client/blob/master/js/views/Column.js#L711. The key variables to look for are "payload" and "notebook".

**5. Develop XenaBlitzGSEA Appyter**
In order to run blitzGSEA, you need to first get the differential gene expression signature, which is the first part of the current Xena DE Appyter. In addition, XenaBlitzGSEA and Xena DE Appyters should have the same parameters posted from the Xena Browser. Therefore the most efficient strategy to develop the XenaBlitzGSEA Appyter is to start with the existing Xena DE Appyter, and modify it. In this way, you already have the overall code and directory structure.

To start this you will first create a wireframe design of the UI the user will see when they submit the form. See the section below "Appyter form modification" for detail.  This can be done in Google Slides or something similar. Note that this is focused on functionality, not looks. Focus on the text, the drop downs, etc. You can see an example of what we are expecting here: https://docs.google.com/presentation/d/1Cg82ENDRdfvW70efywNuT_lBJ52GiMCsKnWC8fEvAR8/edit?usp=sharing

There are a few main things to modify:
* > Minor modification in the Xena Browser code, replace the new window website from analysis.xenahubs.net to your localhost where you run your  XenaBlitzGSEA Appyter, such as http://localhost:5000 .  After this project, more work are needed to modify the Xena Browser code to add a new menu item for GSEA (so people can run GSEA in addition to DE). Here you simply just use the existing DE menu item to run the new xenaBlitzGSEA appyter. 
* > The second part of the Xena DE Appyter main .ipynb file are pathway analysis using enrichr method. Replace this with blitzGSEA. I think the output should include the top table, a way to download the full table (Hint: use the same method user download full differential gene expression data in the earlier section of the .ipynb file). A more challenging part is to allow user to select from one of the top table geneset, then dynamically display the detailed information of that gene set (running sum figure, the genes in the geneset sorted by DE signature score, and if they are part core (the most significant DE genes). 
* > Appyter form modification: most of the form will stay the same. Simplify the "Advanced Parameters for Differential Gene Expression Analysis" by removing the Enrichr analysis and L1000 small molecule analysis parameters. You will still keep the differential gene expression analysis parameters in this section. You should add a new section called "GSEA libraries", to provide users the ability to select which library to run GSEA on. You can model this section using the "Enrichr Libraries" dropdown selection.
* > At the end, you need to clean up the code, removing the code that are not longer needed (since you start off by duplicating the original Xena DE Appyter, there will be some unused code) 

## Resources
* Create your Appyter doc and video tutorial: https://appyters.maayanlab.cloud/#/creating-appyters/
* Appyter paper: Appyters: turning Jupyter Notebooks into data-driven web apps. https://doi.org/10.1016/j.patter.2021.100213
* Appyters developed by the Ma'ayan lab: https://github.com/MaayanLab/appyter-catalog
* Appyter framework code, this is the actual engineering framework code repo, which is different from the analysis Appyters code repo: https://github.com/MaayanLab/appyter
* Xena DE Appyter code repo: https://github.com/ucscXena/Xena_DE_Analysis_Pipeline
* Xena Browser code repo: https://github.com/ucscXena/ucsc-xena-client
* R : https://www.r-project.org/
* node and npm: https://nodejs.org/en/download/


