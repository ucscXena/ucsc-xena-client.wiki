# Run [GSEA (Gene Set Enrichment Analysis)](https://www.gsea-msigdb.org/gsea/index.jsp)

## Motivation
Xena users want to run GSEA from Xena but we don't know what exactly is involved with running it. Student will be investigating the feasibility of providing this functionality.

## Goal
Read documentation on GSEA, install necessary software, run GSEA stand alone in command line mode, report run time, memory usage, and format of results. Evaluate GSEA on datasets of various sample sizes, e.g. a TCGA BRCA gene expression dataset (~1K samples) between ER+ and ER-, TCGA GBM gene expression (~500 samples) dataset, etc

## Required Skills: Be able to install java 11, run java program on command line, basic command line, basic python

## Skills acquired through mentorship
Able to read documentation and follow examples in documentation, how to download data from Xena, how to format data for GSEA. Become an intermediate user of GSEA

## Resources
* GSEA paper https://www.pnas.org/content/102/43/15545
* GSEA website https://www.gsea-msigdb.org/gsea/index.jsp
* GSEA user guide https://www.gsea-msigdb.org/gsea/doc/GSEAUserGuideFrame.html


***

# Add an option to Xena Differential Gene Expression Analysis Jupyter Notebook Appyter to run the analysis for just TFs, non-coding RNAs.

## Motivation
Xena users like our Differential Gene Expression Analysis (DEA), but want to limit the analysis from genome-wide (all genes) to only Transcription Factors (TF) or non-coding RNAs.

## Goal


## Required Skills: basic command line, basic python, basic molecular biology

## Skills needed to complete the project, could be acquired through mentorship
* Understanding and basic coding in jupyter notebooks
* Understanding of the Appyter tool, how to add widgets to an Appyter app (be able to filter a list of genes, understanding of what are TFs and non-coding RNAs)
* ability to query outside databases to obtain list of TFs and non-coding RNAs, 
* Understand, use, and commit to existing created git repository

## Resources

* Jupyter notebook
* Appyter paper: https://www.sciencedirect.com/science/article/pii/S2666389921000234
* Maayan lab original DEA appyter web site: https://appyters.maayanlab.cloud/#/Bulk_RNA_seq
* Create Appyter documentation: https://appyters.maayanlab.cloud/#/creating-appyters/
* Good tutorial to show you how to create an Appyter app: https://www.youtube.com/watch?v=IWyjxvDg8JQ
* Intro to Appyter: https://appyters.maayanlab.cloud/#/what-is-an-appyter/
* Xena DEA analysis website: http://analysis.xenahubs.net
* Xena DEA code at Github: https://github.com/ucscXena/Xena_DE_Analysis_Pipeline
* TFs
* non-coding RNAs
* Jing will point students to where they can find the list of TFs and non-coding RNAs

***

# Ensure that our dataset probes are displaying correctly.
## Motivation
Some of our probes may not be displaying because they are not included in our probeMaps. Need to understand if this is a problem or not.

## Goal
Write a python program to evaluate all Xena dataset matrices (those that come with probeMaps) to determine the overlap of their probes with their associated probeMaps. Present results in a command line table-format Venn diagram.

## Required Skills: basic command line, basic python