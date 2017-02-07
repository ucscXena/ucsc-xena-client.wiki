##About Google Summer of Code

Google Summer of Code is a summer program that offers students stipends to develop software for open source projects.

If you have any questions about any of the ideas, please email us at genome-cancer@soe.ucsc.edu

# Project ideas
## Signature View

### Background
In a previous version of Xena, call the [UCSC Cancer Browser](https://genome-cancer.ucsc.edu/), we allowed users to create [genomic signatures](https://genome-cancer.ucsc.edu/proj/site/help/#Genomic_signatures). These essentially are mathematical operations performed on a series of genes for one sample that result in a single value. This value typically helps biologists classify a sample such as a high value meaning that is more like one type of cell and a low value meaning that it is more like a different type of cell.

### Goal
Design and implement a user interface to allow users to create their own signatures as well as view some signatures from the literature. We will provide the signatures from the literature.

### Approach
Start with the interface from the UCSC Cancer Browser and work from there with target users. There will also be some code that can be reused to help parse the mathematical logic needed.

![old signature UI](https://genome-cancer.ucsc.edu/proj/site/image/signatureSettings.png)

Old signature user interface from the UCSC Cancer Browser

### Difficulty: Hard
### Skills Required: Javascript
### Possible Mentors: Jing Zhu, Brian Craft, Mary Goldman

## Transcript-centric view

### Background
While biologists typically think in terms of genes, there are actually different versions (called transcripts or isoforms) of each gene, each of which is present in the cell in different amounts. This is important because a change in abundance of an isoform of a gene, but not the total number of isoforms present, can be a signal of, or even drive, cancer. 

### Goal
Currently Xena is designed so that each row is a sample and columns are different data types. Reuse the current code to instead make each row a transcript and continue to have the columns be different data types about this transcript. This will be a new application that will be connected to the current application.



### Difficulty: Hard
### Skills Required: Javascript
### Possible Mentors: Jing Zhu, Brian Craft, Mary Goldman


## Pipeline to extract and transform GDC data

## Pipeline to extract and transform TOIL data

## Incorporate mutationMapper /lolipop plot from cBioPortal

# How to apply
Get familar with the UCSC Xena and it's codebase. Next, develop your project proposal based on one of the ideas. Please feel free to come up with your own project idea. If you are a prospective student interested in doing your Google Summer of Code (GSoC) project with us, please contact us as soon as possible. We will do our best to assist and guide you in the formulation of your GSoC project proposal.

