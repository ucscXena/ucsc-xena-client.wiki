UCSC Xena is a tool for biologists to view and explore public and their private cancer genomics data using a web browser. If you have questions or feedback about this roadmap, please submit an issue (https://github.com/ucscXena/ucsc-xena-client/issues) on GitHub. Please note: this roadmap is subject to change.
 
_Last updated: January 31, 2019_

# Single-cell genomics
Our vision is to make Xena Browser a single website for both single cell and bulk sample data visualization. Production Xena is currently supporting bulk sample data, so supporting single-cell is a priority. This will require significant performance upgrades for viewing matrix data. Our goal is to handle at least 1 million cells per dataset. 

## Performance improvement
* Use compressed data representation (finished)
* Use binary data transfer (finished)
* Use radix sort (finished)
* Use web assembly (nearly finished)
* Use sparse matrix data representation in both hub and browser
* Add testing code for the new single cell branch client code (ongoing)
* Add sample/cell search and filter, subgroup, chart, pdf, and bookmark functionalities to the single-cell branch (ongoing)
* Browser backward compatible with existing hubs (v1)
* Upgrade production Xena Browser with single-cell branch client
* Upgrade production public hubs with new hub software (v2)
* Release new installable Xena hub software (v2)

## Single-cell data ingestion
* Update data from [HCA Data Portal](https://prod.data.humancellatlas.org/) (finished)
    * Supported data type: gene expression estimates and meta-data
    * In anticipation of HCA major data release in the later part of 2019 or early 2020 generated using new secondary analysis, we need to build new data ingestion pipeline
* Add cancer scRNA-seq data from publications
    * focus on CNS tumors scRNA-seq data from Broad Institute

# Connect to analysis tools
We plan to build utilities to directly connect Xena with popular genomics data analysis tools. Right now it is tedious to visualize users' analysis results because they need to 1) reformat their data 2) start a private Xena hub 3) load data into hub before they can view their results. Steps 2 and 3 were recently simplified (see use case: https://ucsc-xena.gitbook.io/project/local-xena-hub), but step 1 remains difficult for non-computational users to convert output of analysis tools to Xena compatible data files. We aim to ease the problem by directly connecting Xena with a few popular analysis tools.  

## scRNA-seq data analysis tools
We will start with focusing on integrating with scRNA-seq analysis tools: 
* [Scanpy](https://github.com/theislab/scanpy) (Wolf et al. 2018)
* [Seurat](https://github.com/satijalab/seurat) (Butler et al. 2018)
* [Cell Ranger](https://support.10xgenomics.com/single-cell-gene-expression/software/pipelines/latest/what-is-cell-ranger) (10x Genomics) 

We will build a python tool whose input will be the HDF5 based result file from Scanpy, Seurat or Cell Ranger, and output is a live interactive Xena Browser visualization, all with just a single command.

We will subsequently develop a Scanpy Xena function call to access Xena from within Scanpy. The code will be submitted to Scanpy repository as a pull request. We will subsequently develop a similar R function call for Seurat.

## Bulk-tumor data analysis tools
We will focus on integrating with transcriptome analysis tools:
* [Salmon](http://combine-lab.github.io/salmon/) (Patro et al. 2017)
* [Sailfish](http://www.cs.cmu.edu/~ckingsf/software/sailfish/) (Patro, Mount, and Kingsford 2014)
* [kallisto](https://pachterlab.github.io/kallisto/about.html) (Bray et al. 2016)
* [RSEM](http://deweylab.github.io/RSEM/) (Li and Dewey 2011)
* [HTSeq](https://htseq.readthedocs.io/en/release_0.11.1/) (Anders 2015)


# Improve the usability and expansion of browser functionality
These usability improvements and expansions are in response to user research and feedback.

## Chart user interface
Through user feedback and usability studies we have highlighted our Chart user interface as needing extensive refactoring. In particular, users do not understand how the controls correspond with the visualization, making it difficult to know which control to manipulate to achieve the desired state. Wireframes are still in development.

Related github issues:
* https://github.com/ucscXena/ucsc-xena-client/issues/368
* https://github.com/ucscXena/ucsc-xena-client/issues/377
* https://github.com/ucscXena/ucsc-xena-client/issues/389
* https://github.com/ucscXena/ucsc-xena-client/issues/440
* https://github.com/ucscXena/ucsc-xena-client/issues/276
* https://github.com/ucscXena/ucsc-xena-client/issues/193

## Multi-panel KM plot
Currently users are able to run and generate one Kaplan Meier analysis and graft at a time. Through user research we have found that users frequently want to run multiple analyses at a time, such as on multiple genes or across multiple cancer types. We currently have a prototype of this functionality that has passed User Acceptance testing. It is ready for implementation.

Related github issues: 
* https://github.com/ucscXena/ucsc-xena-client/issues/356
* https://github.com/ucscXena/ucsc-xena-client/issues/396
* https://github.com/ucscXena/ucsc-xena-client/issues/414
* https://github.com/ucscXena/ucsc-xena-client/issues/278
* https://github.com/ucscXena/ucsc-xena-client/issues/274

## Cluster in the sample/cell dimension
Currently we cluster genes/probes for our data matrix view. This allows users to see how different groups of genes/probes are regulated similarly. We want to expand this code functionality to also be able to cluster samples/cells. This will allow users to perform 2D hierarchical clustering of samples/cells and genes based on genomic data in a Xena column. The time and compute needed to perform the clustering will increase with the sample or cell number. Thus, the functionality is likely only available under certain sample/cell number threshold and work together with sample/cell search and filtering functionality.

## Add gene annotations to PDF download
Our PDF downloads are great for users looking to user our visualizations in publications or presentations. Currently we only allow users to download the canvas, or the 'spreadsheet' part of the visualization. We want to expand this to include the SVG graphics at the top of a column that help give genomic context to the visualization.
https://github.com/ucscXena/ucsc-xena-client/issues/142

## Sample/cell search and filter user interface
Through user feedback and usability studies we have highlighted our search and filter interface as needing extensive refactoring. In particular, users do not find this feature and also do not realize the power of this functionality and where it would fit within their analysis. Wireframes have been developed and are awaiting user acceptance testing.

# Support new longitudinal GDC datasets
Many of the newest GDC datasets have longitudinal data on patients. Our goal is to support this data, allowing users to fully explore this data.

## New visualization
Develop a new visualization for this type of data. Will likely be a new tab on our browser (as opposed to attempting to integrate it into the current Visual Spreadsheet paradigm)

## GDC longitudinal data ingestion
* HCMI
    * https://github.com/ucscXena/xena-GDC-ETL/issues/71
    * https://ocg.cancer.gov/programs/hcmi/research
* MMRF-COMMPASS
    * https://github.com/ucscXena/xena-GDC-ETL/issues/88
    * https://www.ncbi.nlm.nih.gov/projects/gap/cgi-bin/study.cgi?study_id=phs000748.v7.p4

# Public data resource updates
We are continually updating and adding new datasets to our portal. Below is our current priorities:

* Add data from [KidsFirst](https://kidsfirstdrc.org/about/)
    * open-access data
    * enable ability to compare to GTEx and TCGA
* Continually update data from [GDC Data Portal](https://gdc.cancer.gov/)
    * open-access data
    * explore possibility of viewing controlled-access data through NCI CRDC authentication mechanism 
* Add data from [CPTAC Data Portal](https://proteomics.cancer.gov/data-portal) (mass spec)
    * protein abundance
    * phosphoprotein abundance
    * ensure that can be visualized next to GDC data from the same cohort
* Add data from [TCPA Data Portal](https://tcpaportal.org/tcpa/index.html) (reverse phase protein array) 
    * protein abundance
    * phosphoprotein abundance
* Release PCAWG data after marker paper publication
* Update data from [GTEx Data Portal](https://gtexportal.org/home/)
* Update data from [CCLE Data Portal](https://portals.broadinstitute.org/ccle)
* Add [Sanger Cell Line data](https://cancer.sanger.ac.uk/cell_lines)