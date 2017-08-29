# Transcript View
## UCSC Xena
### Google Summer of Code, 2017

### Thank you note
I am extremely grateful to my mentors - Angela, Brian and Mary for their constant support and mentorship, and the entire Xena team for giving me this wonderful opportunity for the summer term. Through Google of Summer Code I have learnt a lot. Thanks again!!

### About
The Transcript View shows transcript-specific RSEM TPM expression or isoform percentage from the Toil recompute of TCGA and GTEX. It allows you to compare the distribution of these values between two different groups.

### Usage
Enter the HUGO name of your gene of interest and click 'OK'. Choose your two studies of interest from the two drop down menus. Each row in the visualisation shows the transcript, transcript structure and density plots showing range of expression of that transcript.
Change the units from tpm to isoform percentage using the drop-down near the top. To zoom on a row, click on it. To zoom out, click on the row again.

### More
Know more about the tool at this [helper page](http://xena.ucsc.edu/transcript-view-help/).

### Project Status
List of all my commits are available [here](https://docs.google.com/spreadsheets/d/1NClOCMXm9J54kzQXQgk2aoJENYi7Z1hMwKxOxZ-CpgY/edit?usp=sharing).

#### Completed work:
I started working on the views first with a specific set of data at hand. After the views were done, I started working on data selection.
* Exon-only view of transcripts
* tpm density plot
* Isoform percentage density plot
* Zoom on rows

#### Incomplete work:
* Allow ‘no study’ as an option in Study B
* Remove math exceptions on drawing the `<polyline>`

#### Future work
* Major work - to define your own subgroups, rather than selecting a predefined one from the drop down.
* Show protein domains at top
* Gene level expression as its own row on top, followed by transcript expression
* Change the sort order of the rows and/or add more columns
* your own data - analysis results of over or under expressed transcript

### Screenshots
* _Enter HUGO name of gene_
![screenshot_1](https://github.com/AkhilKamath/ucsc-xena-client/blob/transcript-view/images/transcript_views/options.png)
* _KARS - tpm_
![screenshot_2](https://github.com/AkhilKamath/ucsc-xena-client/blob/transcript-view/images/transcript_views/kars.png)
* _KARS - tpm with zoomed row_
![screenshot_3](https://github.com/AkhilKamath/ucsc-xena-client/blob/transcript-view/images/transcript_views/zoom.png)

### Links
* [Link](https://xenabrowser.net/transcripts/) to the tool. (Production)
* [Link](http://dev.xenabrowser.net/transcripts/) to the tool. (Development)
* [Link](https://github.com/ucscXena/ucsc-xena-client/tree/transcript-view) to the github repository (transcript-view branch)
* [Link](https://docs.google.com/spreadsheets/d/1NClOCMXm9J54kzQXQgk2aoJENYi7Z1hMwKxOxZ-CpgY/edit?usp=sharing) to list of commits.