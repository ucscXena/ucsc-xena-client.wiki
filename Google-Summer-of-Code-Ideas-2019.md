# About Google Summer of Code
Google Summer of Code is a summer program that offers students stipends to develop software for open source projects.

# How to apply
Get familar with the UCSC Xena and it's codebase. Next, either develop your project proposal based on one of the ideas or come up with your own. If you are a prospective student interested in doing your Google Summer of Code (GSoC) project with us, please contact us as soon as possible. We will do our best to assist and guide you in the formulation of your GSoC project proposal.

If you have any questions about any of the ideas, please join our [Google Group](https://groups.google.com/forum/#!forum/xena-google-summer-of-code) or send us a [private email](mailto:genome-cancer@soe.ucsc.edu).

# Project ideas
_[Refactor chart view](https://github.com/ucscXena/ucsc-xena-client/wiki/Google-Summer-of-Code-Ideas-2019#refactor-chart-view) An improvement project_

_[Implement more extensive Google Analytics coverage ](https://github.com/ucscXena/ucsc-xena-client/wiki/Google-Summer-of-Code-Ideas-2019#implement-more-extensive-google-analytics-coverage) An improvement project_

_[Update GDC data ingestion pipeline and run](https://github.com/ucscXena/ucsc-xena-client/wiki/Google-Summer-of-Code-Ideas-2019#Update-GDC-data-ingestion-pipeline-and-run) An improvement project_

_Modify Xena Hub to be able to accept Microsoft Excel Files_

***
## Refactor chart view
### Background
We have two main visualizations: our primary Visual Spreadsheet and the charts view which draws bar charts, [box plots](https://xenabrowser.net/heatmap/?bookmark=3b4dd2fb39fab70324c5cda834abcbba) and [scatter plots](https://xenabrowser.net/heatmap/?bookmark=9103f57b048c31785504fcec5d2e29ae). Users select columns of data in the Visual Spreadsheet, which become options for the x- and y-axis in the chart view.

Currently we use highcharts.js and bootstrap css for our chart view, which does not follow the architecture of the rest of our site. Maintaining these differences takes time and energy from our team.

![](https://drive.google.com/uc?id=1JPZcBZ9o2XSXUEUwcP684Q3XgYj_B0lg)

### Goal
Refactor this code to instead use a react-based library and the Material Design CSS. The functionality will remain exactly the same. 

An additional goal, if there is time, would be to add a violin plot to our current chart. This would likely require the incorporation of another library which would need to be veted. This [github issue](https://github.com/ucscXena/ucsc-xena-client/issues/136) has some leads on libraries.

### Difficulty: Difficult
### Required Skills: Javascript, React.js, Rx.js, CSS Material Design
### Mentors: Brian Craft, Mary Goldman

***
## Transcript View enhancement
### Background
For GSoC 2017, Akhil Kamath coded the [Transcript View](https://github.com/ucscXena/ucsc-xena-client/wiki/Google-Summer-of-Code-2017---Transcript-View). This new visualization has been very well received and users are now requesting enhancements. Specifically, users want to be able to define their own subgroups such as patients with a certain mutation vs patients without this mutation. They also want to see protein domain annotations on the transcripts.

![](https://drive.google.com/uc?id=1K7u7A1fiC9NDLdIAXzR7jvZfezLM2-QY)

### Goal
1) Allow users to define their own subgroups. This will most likely require integration with the Visual Spreadsheet and our [filter capability](http://xena.ucsc.edu/highlighting-samples/). 
2) Display protein domain annotations. This will require loading the data, most likely from [Uniprot](http://www.uniprot.org/) into our Xena Hub and then developing an API to call this data and display it.
3) Calculate statistical significance between two groups for each transcript, display the stats results.

### Difficulty: Difficult
### Required Skills: Javascript, React.js, Rx.js, H2 database
### Mentors: Angela Brooks, Brian Craft

***
## Implement more extensive Google Analytics coverage 
### Background
While we have some general knowledge of how users move through our application, we need some more specifics. In particular, we need to determine which features and datasets users typically use to know where to focus our future development efforts and to give more detailed reports to grant agencies.

![](https://d1avok0lzls2w.cloudfront.net/uploads/blog/5582cdf1d150f8.39876085.jpg)

### Goal
Implement more extensive Google Analytics coverage, including more functionality and determining which datasets are being viewed. 

### Difficulty: Easy
### Required Skills: Javascript
### Mentors: Brian Craft, Mary Goldman

***
## Update GDC data ingestion pipeline and run
### Background
The NCI's Genomic Data Commons (GDC) provides the cancer research community with a unified data repository that enables data sharing across cancer genomic studies in support of precision medicine. The GDC supports several cancer genome programs at the NCI Center for Cancer Genomics (CCG), including The Cancer Genome Atlas (TCGA) and Therapeutically Applicable Research to Generate Effective Treatments (TARGET). The GDC obtains validated datasets from NCI programs in which the strategies for tissue collection couples quantity with high quality. The GDC encourages data sharing in support of precision medicine. Tools are provided to guide data submissions by researchers and institutions.

While we already visualize all the public data in the GDC, it is from approximately a year ago and their APIs have changed. We need to update our pipeline to accommodate these changes.

### Goal
Update our pipeline to download the data from the GDC and transform it so that it can be loaded into Xena. 

![gdc logo](https://pbs.twimg.com/media/CkSy-PYWkAA_J4E.jpg)

### Pointers
GDC data: https://gdc-portal.nci.nih.gov/search/s?facetTab=cases

GDC API: https://gdc.cancer.gov/developers/gdc-application-programming-interface-api

Our current GDC pipeline: XXX

### Difficulty: Easy
### Required Skills: Python
### Mentors: Jing Zhu