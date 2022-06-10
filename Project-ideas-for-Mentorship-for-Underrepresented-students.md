# Develop a Xena Gene Set Enrichment Analysis Appyter for the Xena Browser

## Motivation

Xena users want to run Gene Set Enrichment Analysis (GSEA) from Xena. We have evaluated a new python implementation called [blitzGSEA](https://pubmed.ncbi.nlm.nih.gov/35143610/) as a much faster, memory efficient, and consistent alternative to the widely-used [java GSEA implementation](https://www.gsea-msigdb.org/gsea/index.jsp) developed by the Broad Institute. The detailed evaluation is [here](https://github.com/callylin/xena_blitzGSEA).

The Xena team has recently developed an approach to add genome-wide analysis capability to the Xena Browser. We leveraged the [Appyter](https://appyters.maayanlab.cloud) framework developed by the Ma'ayan lab. Using this approach, we enabled Xena users to run genome-wide difference gene expression (DE) analysis on any user-defined subgroups of samples they build using the Xena Browser.

The goal of this project is to develop a Gene Set Enrichment Analysis Appyer for the Xena Browser, using the same approach as the Xena DE analysis Appyter. A similar user interface, user experience, and a similar way users initiate blitzGSEA from the Xena Browser are expected. 

## Background on Appyter and the Xena extension
Appyter is sometimes referred to the software framework (i.e. code) that enable users to execute bioinformatics workflows without coding.  Appyters extend the Jupyter Notebook language to support external, end-user configurable variables, which permit constructing output Python code with jinja2, declaration of injectable variables by means of pre-defined, or extendable "fields", and a mechanism to turn the Jupyter Notebook language into full-stack web-based applications. Such Appyter web-based applications facilitate users to submit their data via the web-based form, satisfying the defined fields followed by rendering and execution of a standard Jupyter Notebook given that input.  

We further extended this framework to connect it with Xena. In addition to users submitting their data (data file, or parameter configuration) only via the web-based form, we developed the capability to submit data through another program (here the other program is the Xena Browser). With this, we can initiate an Appyter webform with pre-filled parameters, such as the location of the data file, or choices of parameters such as user-defined subgroups of samples. This is key to connect the Xena Browser with a Appyter analysis tool (here appyter means the specific bioinformatic tool such as DE analysis appyter, not the appyter framework).

Appyter sometimes also means an Appyter analysis tool, such as the "Bulk RNA-seq analysis pipeline" Appyter, the "Xena DE analysis" Appyter, etc. These are the individual tools built using the Appyter framework. To create an analysis Appyter, you use the framework, but you don't need to develop the framework, don't need to be an developer for the framework.  This project is to create a new analysis Appyter to run blitzGSEA, which needs to be initiated from the Xena Browser, on any user-defined subgroups of samples. 

## Goals and Tasks

**1. Learn the Appyter framework**
* > Go to Appyter main site https://appyters.maayanlab.cloud, and check out the "Bulk RNA-seq analysis pipeline" Appyter and a couple of others to see get a sense of how Appyter looks like, how people run it.
* > Go to the "create appyter" site https://appyters.maayanlab.cloud/#/creating-appyters/, go through the video tutorial. Hint: watch the video first before read the writeup section on the page, it will make it easier to understand and follow the write up. The first parts of the tutorial are background. Starting "set up section" on 18:10 (https://www.youtube.com/watch?v=IWyjxvDg8JQ&t=1090s), the instructor starts to teach you step by step how to create an appyter, so you need to really pay attention start here.
* > Follow the video tutorial, build your own toy Appyter, and run the Appyter it on your computer localhost.  

**2. Understand a real-world Appyter example "Bulk RNA-seq analysis pipeline"** 
It is important to understand this Appyter because the Xene DE Appyter is derived from this, a typical bread-and-butter Appyter with no Xena extension. You will see the overall code, file, and directory structure needed to build a standard Appyter.
* > Git clone the Appyter catalog code repo, https://github.com/MaayanLab/appyter-catalog. The "Bulk RNA-seq analysis pipeline" Appyter is part of the repo in directory appyters/Bulk_RNA_seq, also at https://github.com/MaayanLab/appyter-catalog/tree/main/appyters/Bulk_RNA_seq
* > Deploy "Bulk RNA-seq analysis pipeline" Appyter on your laptop. You should rely on the skills you learn earlier building your toy Appyter, such as how to run the command line to start the Appyter, set up your environment etc.
* > Since this Appyter uses some R based tools, you will need to install R, and install the few R based tools. Some of these could be tricky especially if you need to compile it. set.R file has the list of R based tools needed.
* > Once you have your new "toy" Appyter deployed, take a look of the code in "appyters/Bulk_RNA_seq", 
make sure you understand the relationship between the web form and the code, understand the overall structure of the code, functions of different files, file directory structure. For example, "requirements.txt" is for required python libraries, the "set.R" file is for the needed R libraries. The main file is RNA_seq_Analysis_Pipeline.ipynb. util.py file has a lot of python code for support functions. Try to understand as much of the code as possible. 

**3. Deploy your own Xena Browser on localhost**
To build a Appyter with Xena Browser connection, you need to slightly modify the Xena Browser code, so you need to have your own Xena Browser on localhost on your own computer for testing out your code change. Mentor might need to walk student through this. 
* > Git clone the Xena-client (i.e. Xena Browser) code repo: https://github.com/ucscXena/ucsc-xena-client
* > You need have "node" and "npm" installed: https://nodejs.org/en/download/, follow build instruction (except for the brew install part since you already installed node and npm. If successful, the browser should be at http://localhost:8080

**4. Learn the Xena DE Appyter**
It is important to understand this Appyter because you will learn how to connect the Xena Browser with an Appyter. Mentor most likely need to walk student through this. 
* > Git clone the Xena DE Appyter code repo: https://github.com/ucscXena/Xena_DE_Analysis_Pipeline
* > On the side of the Appyter, an example of the code that receives event message from the Xena Browser is here: https://github.com/ucscXena/Xena_DE_Analysis_Pipeline/blob/master/templates/fields/CategoryMultiChoiceField.j2#L21 . These are all in the javascript section (the script tag) in the customized field definitions. The key variable to look for is "event", "event.data".
* > On the Xena Browser side, the code that opens a new window for the Appyter form, and send an event payload to that window through the "postMessage" across-window/tab communication mechanism is in the onDiff function: https://github.com/ucscXena/ucsc-xena-client/blob/master/js/views/Column.js#L725. The key variables to look for are "payload" and "notebook".

**5. Develop XenaBlitzGSEA Appyter**
In order to run blitzGSEA, you need to first get the differential gene expression signature, which is the first part of the current Xena DE Appyter. In addition, XenaBlitzGSEA and Xena DE Appyters should have the same parameters posted from the Xena Browser. Therefore the most efficient strategy to develop the XenaBlitzGSEA Appyter is to start with the existing Xena DE Appyter, and modify it. In this way, you already have the overall code and directory structure.

There are a few main things to modify:
* > Minor modification in the Xena Browser code, replace the new window website from analysis.xenahubs.net to your localhost where you run your  XenaBlitzGSEA Appyter, such as http://localhost:5000 .  After this project, more work are needed to modify the Xena Browser code to add a new menu item for GSEA (so people can run GSEA in addition to DE). Here you simply just use the existing DE menu item to run the new xenaBlitzGSEA appyter. 
* > The second part of the Xena DE Appyter main .ipynb file are pathway analysis using enrichr method. Replace this with blitzGSEA. I think the output include the top table, a way to download the top table (use the same method user download full differential gene expression data in the earlier section of the .ipynb file. A more challenging part is to allow user to select from one of the top table geneset, then dynamically display the detailed information of that gene set (running sum figure, the genes in the geneset sorted by DE signature score, and if they are part core (the most significant DE genes). 
* > Most of the form will stay the same. Simplify the "Advanced Parameters for Differential Gene Expression Analysis" by removing the Enrichr analysis and L1000 small molecule analysis parameters. You will still keep the differential gene expression analysis parameters in this section. You should add a new section called "GSEA libraries", to provide users the ability to select which library to run GSEA on. You can model this section using the "Enrichr Libraries" dropdown selection.
* > At the end, you need to clean up the code, removing the code that are not longer needed (since you start off by duplicating the original Xena DE Appyter, there will be some unused code) 

## Resources
* Create your Appyter doc and video tutorial: https://appyters.maayanlab.cloud/#/creating-appyters/
* Appyter paper: Appyters: turning Jupyter Notebooks into data-driven web apps. https://doi.org/10.1016/j.patter.2021.100213
* Appyters developed by the Ma'ayan lab: https://github.com/MaayanLab/appyter-catalog
* Appyter framework code, this is the actual engineering framework code repo, which is different from the analysis Appyters code repo: https://github.com/MaayanLab/appyter
* Xena DE Appyter code repo: https://github.com/ucscXena/Xena_DE_Analysis_Pipeline
* Xena Browser code repo: https://github.com/ucscXena/ucsc-xena-client


# Evaluate [blitzGSEA (Gene Set Enrichment Analysis)](https://pubmed.ncbi.nlm.nih.gov/35143610/)

## Motivation

Xena users want to run GSEA from Xena. We are currently investigating running GSEA for Xena users by collecting run time and memory usage statistics. To compare, the student will be investigating running blitzGSEA, which is touted as being much faster than [original GSEA](https://www.gsea-msigdb.org/gsea/index.jsp). Student will test if this is so, and record runtime and memory usage. Since blitzGSEA is a different tool, we also need to evaluate the results produced by blitzGSEA, to help us to determine whether we can use the results it produces, whether they make biological sense. Student will run blitzGSEA, investigate what types of results can be generated, and present the results. Student will work with mentor together to evaluate if the results make biology sense.

## Goals and Tasks

**1.  Read blitzGSEA documentation, install blitzGSEA module, run blitzGSEA using the documentation example. Present to the mentor:**
* > How to run blitzGSEA, what function call to use to run the analysis, hint: result = blitz.gsea(signature, library)
* > What inputs are needed to run blitz.gsea, show the file format for signature data file (e.g.  "ageing_muscle_gtex.tsv"), and show the "library" data format
* > What type of results are available.  Hint: The doc shows a few plots, any non-graphically results that can be generated? Check out the object "result", maybe the even the code, to see what you can find out about "result". In the original GSEA, there is a [table of statistics](#TOS) for all the genesets in a given library, can you get this full table? If so, write a script to generate the full table result. In the original GSEA, for each of the most significant genesets, there is a [detailed output](#Detail), is something like this available? If not, can you write a script to generate a similar output, for a single geneset? 
 
**2. Evaluate blitzGSEA results on TCGA Breast Cancer differential gene expression dataset (500 samples) between ER+ and ER-, between basal and luminal subtypes**
* > Mentor provides [two differential gene expression signature files](https://drive.google.com/drive/u/1/folders/13OerQH38lJ-0A7Hd_QYnC7nI5PE0opPA). Hint: check to see if reformat is needed.
* > Mentor provides [three genesets library files](https://drive.google.com/drive/u/1/folders/15SWKrd_CRgsIxLreQdiyu-aD9ibCe04a) which all need to be reformatted according to blitzGSEA input requirement.
* > Run total of six analyses ( 2 signatures x 3 genesets libraries) using the script you create above and provide mentor the 6 sets of results. 
* > Record run time and memory usage of the 6 runs. Hint: use [GNU time](https://www.gnu.org/software/time/) command line tool, -v option will print out the memory usage and various timing parameters 
* > Mentor and mentee evaluate the results together to check if they are biologically sound.

**3. Investigate enrichr libraries**
* >In the doc, blitz.enrichr.print_libraries() function list available gene set libraries in Enrichr. Present to the mentor the list of libraries. Check out blitz.enrichr.get_library("KEGG_2021_Human") function to see what info you can get regarding each of the libraries, such as any descriptive name of the library, number of genesets in each library.

## Resources to get started

* blitzGSEA paper: https://pubmed.ncbi.nlm.nih.gov/35143610/
* blitzGSEA github: https://github.com/MaayanLab/blitzgsea

## Example of the original GSEA output
https://drive.google.com/drive/u/1/folders/1WWDIgOm69K8mnX5cwfOronVJYuJl_aEm Download the folder "**example GSEA pre-ranked output**" to you laptop
<div name="TOS"></div>
Table of statistics: in the folder, open the file "index.html" in your web browser, click on the link labeled "enrichment results in html" (there are 2), and you will see this table. There is also a tsv output for the table.

![image](https://user-images.githubusercontent.com/999493/159811956-55a17248-6259-434d-a893-08de3aa1e08f.png)

<div name="Detail"></div>
A detailed output for a single geneset: from the full html table above, click on one of links labeled "Details..." (there are 20). There are two parts in the geneset detail that are important: the first (left screenshot) is the graphical output; the second (right screenshot) is the list of genes and their associated differential gene expression scores, sorted by the score. Scores are from the input differential gene expression signature file.

<img src="https://user-images.githubusercontent.com/999493/159812226-4659f7e5-27cc-4814-91ef-3fe9cefedb03.png" width="45%"/> <img src="https://user-images.githubusercontent.com/999493/159812247-f5ec1c31-3ced-4b3f-b282-629308f0fa48.png" width="45%"/> 


## Required Skills
* Be able to run a python program, basic command line, basic python scripting
* Intermediate python fluency, have the ability to read the [blitzGSEA code](https://github.com/MaayanLab/blitzgsea)
* Able to read documentation and follow examples in documentation
* Able to read blitzGSEA paper and understand most of it, ask questions for the part that don't understand.

## Skills needed to complete the project, either acquired during mentorship or from previous experience
* How to download data from MsigDB and other geneset databases
* How to format download geneset data as input for blitzGSEA
* Become an intermediate user of blitzGSEA
* Measure cpu and memory usage



***

# Add an option to Xena's Differential Gene Expression Analysis Jupyter notebook appyter to run the analysis for just TFs or non-coding RNAs, in addition to the current option of all genes.

## Motivation

Xena users like our Differential Gene Expression Analysis (DEA), but want to limit the analysis from genome-wide (all genes) to only Transcription Factors (TF) or non-coding RNAs.

## Goal

Add a new dropdown option under the "Advanced Parameters for Differential Gene Expression Analysis" section of the appyter to allow user to limit the analysis to just TFs or non-coding RNAs. The default selection is "all genes".

Student will need to build both the front-end UI element and the backend functions. Student will become comfortable with appyters, jupyter notebooks. They will clone the existing Xena DEA appyter git code repo, deploy it on their own computer (their sandbox), modify the code with additional functionality, and test in their own sandbox within a test version of the Xena Browser code.

## Required Skills: basic command line, basic python, basic molecular biology

## Skills needed to complete the project, either acquired during mentorship or from previous experience

* Basic coding in jupyter notebooks
* Understand the Appyter tool. Be able to deploy Appyter and add widgets to an existing Appyter app (to filter from a list of genes)
* Understand what are TFs and non-coding RNAs
* Ability to dynamically obtain the list of TFs and non-coding RNAs stored in files
* Understand and use a Git code repository
* Install node, npm, and run your own Xena Browser sandbox 

## Resources to get started

* Appyter paper: https://www.sciencedirect.com/science/article/pii/S2666389921000234
* Maayan lab original DEA appyter web site: https://appyters.maayanlab.cloud/#/Bulk_RNA_seq
* Create Appyter documentation: https://appyters.maayanlab.cloud/#/creating-appyters/
* Good tutorial to show you how to create an Appyter app: https://www.youtube.com/watch?v=IWyjxvDg8JQ
* Intro to Appyter: https://appyters.maayanlab.cloud/#/what-is-an-appyter/
* Xena DEA analysis website: http://analysis.xenahubs.net
* Xena DEA code at Github: https://github.com/ucscXena/Xena_DE_Analysis_Pipeline
* TFs: coming
* non-coding RNAs: coming
* Xena Browser git repo: https://github.com/ucscXena/ucsc-xena-client

***

# Survey the overlap between Xena data matrices and their associated probeMaps 

## Motivation

Many of Xena's datasets are data matrix of probes by samples, e.g. exon expression, gene expression.  Often these matrices have an associated probeMap that specifies the probe to gene mapping, and where the probes are on the genome. Ideally the data matrix and its probeMap has a 100% match. But that's often not the case.  But we don't have know the extend of the mismatch. If there is a mismatch, those probes may not be displaying on the browser because they are not included in the probeMaps. In addition, large mismatch indicates the associated probeMap is wrong and may need to be updated. Therefore, we need to have a clear picture of the overlap status between data matrix and the probeMap for all Xena data matrixes.

## Goal

Write a command line python program to evaluate all Xena dataset matrices with probeMaps to determine the overlap of their probes with their associated probeMaps. Present results in a table-format, saved as an output file with the following columns:
* Name of the data matrix
* Data hub of the data matrix
* Name of the probeMap
* % data matrix probe found in probeMap
* % probe in probeMap found in data matrix

Student may optionally convert the python program into a Google Colab Jupyter Notebook program, so that the Xena team can run it periodically through Colab 

## Required Skills: basic command line, basic python

## Skills needed to complete the project, either acquired during mentorship or from previous experience

* Advanced python
* Query Xena database using xenaPython API
* Understand Xena data formats
* Jupyter Notebook
* Google Colab
 
## Resources to get started

* Xena paper: https://www.nature.com/articles/s41587-020-0546-8
* xenaPython: https://github.com/ucscXena/xenaPython
* Xena data format: https://ucsc-xena.gitbook.io/project/local-xena-hub/data-format-specifications
* Xena probeMap: https://ucsc-xena.gitbook.io/project/local-xena-hub/loading-data-from-the-command-line#probemap
* Google Colaboratory (Colab): https://colab.research.google.com

# Build linkout from Xena mutation data tooltip to [oncoKB](https://www.oncokb.org/about)
