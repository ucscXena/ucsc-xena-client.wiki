# About Google Summer of Code

Google Summer of Code is a summer program that offers students stipends to develop software for open source projects.

# How to apply
Get familar with the UCSC Xena and it's codebase. Next, develop your project proposal based on one of the ideas. Please feel free to come up with your own project idea. If you are a prospective student interested in doing your Google Summer of Code (GSoC) project with us, please contact us as soon as possible. We will do our best to assist and guide you in the formulation of your GSoC project proposal.

If you have any questions about any of the ideas, please join our [Google Group](https://groups.google.com/forum/#!forum/xena-google-summer-of-code).

# Project ideas
_[Refactor chart view](https://github.com/ucscXena/ucsc-xena-client/wiki/Google-Summer-of-Code-Ideas-2018#refactor-chart-view) An improvement project_

***
## Refactor chart view
### Background
We have two main visualizations: our primary Visual Spreadsheet and the charts view which draws bar charts, box plots and scatter plots. Users select columns of data in the Visual Spreadsheet, which become options for the x- and y-axis in the chart view.

Currently we use highcharts.js and bootstrap css for our chart view, which does not follow the main architecture of the rest of our site. Maintaining these differences takes time and energy from our team.

### Goal
Refactor this code to instead use a react-based library and the Material Design CSS. The functionality will remain exactly the same. 

A goal would be to add a violin plot to our current chart. This would likely require the incorporation of another library which would need to be veted. This [github issue](https://github.com/ucscXena/ucsc-xena-client/issues/136) has some leads on libraries.

### Difficulty: Difficult
### Required Skills: Javascript, React.js, Rx.js, CSS Material Design
### Mentors: Brian Craft, Mary Goldman