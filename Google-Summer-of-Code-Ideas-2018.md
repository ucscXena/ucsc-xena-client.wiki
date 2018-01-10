# About Google Summer of Code
Google Summer of Code is a summer program that offers students stipends to develop software for open source projects.

# How to apply
Get familar with the UCSC Xena and it's codebase. Next, either develop your project proposal based on one of the ideas or come up with your own. If you are a prospective student interested in doing your Google Summer of Code (GSoC) project with us, please contact us as soon as possible. We will do our best to assist and guide you in the formulation of your GSoC project proposal.

If you have any questions about any of the ideas, please join our [Google Group](https://groups.google.com/forum/#!forum/xena-google-summer-of-code) or send us a [private email](mailto:genome-cancer@soe.ucsc.edu).

# Project ideas
_[Refactor chart view](https://github.com/ucscXena/ucsc-xena-client/wiki/Google-Summer-of-Code-Ideas-2018#refactor-chart-view) An improvement project_

_[Transcript View enhancement](https://github.com/ucscXena/ucsc-xena-client/wiki/Google-Summer-of-Code-Ideas-2018#transcript-view-enhancement) An improvement project_

_[BRCAness View](https://github.com/ucscXena/ucsc-xena-client/wiki/Google-Summer-of-Code-Ideas-2018#brcaness-view) A new functionality project_

_[Implement more extensive Google Analytics coverage ](https://github.com/ucscXena/ucsc-xena-client/wiki/Google-Summer-of-Code-Ideas-2018#implement-more-extensive-google-analytics-coverage) An improvement project_

_[Write file format converters for common genomics files](https://github.com/ucscXena/ucsc-xena-client/wiki/Google-Summer-of-Code-Ideas-2018#write-file-format-converters-for-common-genomics-files) An exploratory project_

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
## BRCAness View
### Background
We have been developing [a new visualization to help clinicians determine what is high BRCAness](http://xena.ucsc.edu/brcaness/). Here is some education about [BRCAness](https://docs.google.com/presentation/d/1BpdvbpvJ3hmHeUyoD5id_fVgK1Up7olbk9hffQh7iDg) and some education about our [visualization](https://docs.google.com/presentation/d/1tY-V9ATz3naI1JS1epappOCHJO-zOwAkH2zTf8v0_jQ).

![](http://xena.ucsc.edu/content/images/2017/11/Presentation1.png)

### Goal
Implement this visualization as a new view, similar to the Transcript View.

### Difficulty: Difficult
### Required Skills: Javascript, React.js, Rx.js
### Mentors: Jing Zhu, Hannah Allegakoen, Brian Craft, Mary Goldman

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
## Write file format converters for common genomics files
### Background
Xena users can easily install their own Xena Hub on their laptop and view data from it in the Xena Browser (http://xena.ucsc.edu/private-hubs/). While installing the hub and loading data into it are relatively easy, a barrier for some users is that their data is not formatted in a way that our Hubs recognize. An example of this is that their data is a list of sampleIDs, geneIDs and values, while the Xena format is a matrix with sampleIDs as one axis, geneIDs as the other axis and the values in the matrix. 

Our users typically do not have the computational skills to convert from their format to ours. We need to convert it for them without making them use the command line.

### Goal
This project will involve:
1) Researching the output formats of one to three RNAseq callers
2) Writing a program in Clojure for our Xena Hub to convert this output format into eithera format that the Xena Hub recognizes or directly into the Xena Hub database itself.
3) Writing a program to detect if the file the user is trying to upload is in one of the formats we convert
4) Writing a new user flow through the Hub that lets users know what formats we accept and if we are converting a file for them

### Difficulty: Medium
### Required Skills: Java, JVM, Clojure, H2 database
### Mentors: Brian Craft, Mary Goldman