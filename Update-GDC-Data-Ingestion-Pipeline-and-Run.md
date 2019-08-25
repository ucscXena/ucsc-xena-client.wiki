# Update GDC Data Ingestion Pipeline and Run
## UCSC Xena
### Google Summer of Code, 2019

### Thank You Note

It was a pleasure working under my mentors Mary and Yunhai. Thank you for the constant guidance and valuable feedback whenever I was stuck. I express my heartfelt gratitude to Mary, Yunhai, the whole Xena team and Google for making the last four months such a rewarding experience!

### About

GDC (Genomic Data Commons) Hub of Xenabrowser fetches data from the GDC repository: https://portal.gdc.cancer.gov/repository via the GDC API. However, the data on the Xena was not updated. GDC hub data was updated on release 10, roughly 1.5 yrs ago. This project mainly revolved around updating data on xena with the current release (release 18). We also added some new datatypes and new projects into the hub.

Note that, as the time of writing this, the data in the GDC hub is still the old data. It will be replaced by the new data in a few weeks from now.
  
### Usage

A command line interface has been added to the pipeline. One can use the pipeline via this CLI or by importing the module in their project. Examples and detailed instructions can be found in the project [readme page](https://github.com/ucscXena/xena-GDC-ETL/blob/master/README.rst).

### Project Status
<details>
  <summary><b>List of Commits</b></summary>
  <table>
<tr><th>Commit SHA</th><th>Date</th><th>Commit Message</th></tr>
<tr><td>dce8b66</td><td>Thu Aug 22 21:48:26 2019 +0530</td><td>Add DLBCL, ORGANOID-PANCREATIC & MMRF-COMMPASS cohorts (#97)</td></tr>
<tr><td>6433d44</td><td>Mon Aug 19 23:15:16 2019 +0530</td><td>Update docs (#96)</td></tr>
<tr><td>5373a5b</td><td>Mon Aug 19 22:51:30 2019 +0530</td><td>Drop list fields from XML files (#95)</td></tr>
<tr><td>6538ed1</td><td>Mon Aug 19 22:43:45 2019 +0530</td><td>Add Pan-Can phenotype (#94)</td></tr>
<tr><td>d559739</td><td>Mon Aug 19 22:33:25 2019 +0530</td><td>Add GISTIC and CNV Pan-can (#93)</td></tr>
<tr><td>4b97675</td><td>Mon Aug 5 21:53:58 2019 +0530</td><td>Add GDCAPIPhenoset (#91)</td></tr>
<tr><td>5ce4f9b</td><td>Thu Aug 1 00:02:50 2019 +0530</td><td>Update illuminaMethyl probemaps (#92)</td></tr>
<tr><td>674ff02</td><td>Mon Jul 29 21:47:39 2019 +0530</td><td>Reorder merge (#90)</td></tr>
<tr><td>43ed7d8</td><td>Thu Jul 18 23:14:55 2019 +0530</td><td>Rename GDC_Description --> description (#89)</td></tr>
<tr><td>ce3eb0e</td><td>Tue Jul 16 21:48:21 2019 +0530</td><td>Drop samples having no genomic data (#85)</td></tr>
<tr><td>444ea2b</td><td>Fri Jul 12 21:59:30 2019 +0530</td><td>Remove columns having `list` datatype (#82)</td></tr>
<tr><td>b6d1db2</td><td>Thu Jul 11 21:45:22 2019 +0530</td><td>Filter for blood derived samples in CNV data (#67)</td></tr>
<tr><td>f61df68</td><td>Thu Jul 11 09:59:34 2019 +0530</td><td>Remove _EVENT and _TIME_TO_EVENT in the survival data files (#66)</td></tr>
<tr><td>2aed475</td><td>Tue Jul 9 00:05:10 2019 +0530</td><td>Add XLSX file format (#70)</td></tr>
<tr><td>953823c</td><td>Mon Jul 8 22:17:40 2019 +0530</td><td>Change GISTIC name and add note to metadata json (#77)</td></tr>
<tr><td>cabf0c2</td><td>Wed Jul 3 23:05:57 2019 +0530</td><td>template.gistic.meta.json: Add min and max (#65)</td></tr>
<tr><td>58873ce</td><td>Wed Jul 3 04:29:10 2019 +0530</td><td>Add STARCounts data (#58)</td></tr>
<tr><td>1da9adc</td><td>Mon Jul 1 10:29:21 2019 +0530</td><td>Add GISTIC datatype (#50)</td></tr>
<tr><td>ffb5834</td><td>Tue Jun 25 00:20:29 2019 +0530</td><td>Add GDC_Description to metadata json file (#51)</td></tr>
<tr><td>af824a7</td><td>Thu Jun 20 23:30:56 2019 +0530</td><td>Add cnv to valid_dtype (#49)</td></tr>
<tr><td>0e7cbdf</td><td>Thu Jun 20 00:30:51 2019 +0530</td><td>Add a CLI option to delete raw data upon generation of xena_matrix (#47)</td></tr>
<tr><td>073d6f3</td><td>Mon Jun 17 21:46:52 2019 +0530</td><td>Instead of None return file_dict if file_dict empty (#46)</td></tr>
<tr><td>4068101</td><td>Mon Jun 17 21:46:29 2019 +0530</td><td>Improve logging (#44)</td></tr>
<tr><td>eb39c9a</td><td>Fri Jun 14 23:01:06 2019 +0530</td><td>Use read_csv with sep="\t" instead of read_table (#42)</td></tr>
<tr><td>0f607b1</td><td>Thu Jun 13 11:01:23 2019 +0530</td><td>Log a unfinished.json file (#43)</td></tr>
<tr><td>56af720</td><td>Thu Jun 13 10:58:55 2019 +0530</td><td>Add retry functionality in download (#41)</td></tr>
<tr><td>ff886fc</td><td>Fri Jun 7 10:39:34 2019 +0530</td><td>test_gdc.py: Fix test_get_samples_clinical test (#40)</td></tr>
<tr><td>18590a4</td><td>Mon Jun 3 23:41:57 2019 +0530</td><td>Lint fixes (#37)</td></tr>
<tr><td>3eb644e</td><td>Mon Jun 3 21:33:41 2019 +0530</td><td>README: Update CLI docs (#35)</td></tr>
<tr><td>608aec8</td><td>Sat Jun 1 16:47:14 2019 +0530</td><td>Add --version command</td></tr>
<tr><td>9bbd796</td><td>Fri May 31 21:45:09 2019 +0530</td><td>Remove gdc2xena as an entry point</td></tr>
<tr><td>10bf05f</td><td>Fri May 31 20:40:43 2019 +0530</td><td>Add test for subcomm</td></tr>
<tr><td>4350770</td><td>Fri May 31 10:44:29 2019 +0530</td><td>CI: Test for min requirements (#33)</td></tr>
<tr><td>cd664a0</td><td>Wed May 29 01:15:24 2019 +0530</td><td>xena_dataset: Add tests for read_biospecimen(), read_clinical() (#26)</td></tr>
<tr><td>5f407f1</td><td>Wed May 29 01:12:42 2019 +0530</td><td>Update docs for CLI (#30)</td></tr>
<tr><td>1b6e79d</td><td>Mon May 13 21:12:14 2019 +0530</td><td>Add test for `gdc_check_new` (#24)</td></tr>
<tr><td>59682e1</td><td>Mon Apr 29 20:10:38 2019 +0530</td><td>tests: Use pytest.fixture for better readability</td></tr>
<tr><td>4a14dde</td><td>Mon Apr 29 18:03:06 2019 +0530</td><td>merge_xena.py: Move merge_xena into utils</td></tr>
<tr><td>a5efefc</td><td>Mon Apr 29 13:04:37 2019 +0530</td><td>test_metadata: Mock data to fix assertion errors</td></tr>
<tr><td>2baa944</td><td>Mon Apr 29 11:51:17 2019 +0530</td><td>equal_matrices: Fix deprecation error</td></tr>
<tr><td>b4f0b54</td><td>Mon Apr 29 03:11:28 2019 +0530</td><td>Add tests for CLI</td></tr>
<tr><td>8c7f412</td><td>Mon Apr 29 02:53:41 2019 +0530</td><td>Lint fixes</td></tr>
<tr><td>8a16276</td><td>Mon Apr 29 02:44:24 2019 +0530</td><td>Set up parser for gdc_check_new</td></tr>
<tr><td>a63cd8a</td><td>Mon Apr 29 01:33:06 2019 +0530</td><td>Move make_metadata into utils</td></tr>
<tr><td>b07238b</td><td>Sun Apr 28 20:57:32 2019 +0530</td><td>Add tests for equal_matrices</td></tr>
<tr><td>8fcadb3</td><td>Tue Apr 16 19:26:21 2019 +0530</td><td>Remove scripts/__init__.py</td></tr>
<tr><td>fae777e</td><td>Tue Apr 16 19:24:57 2019 +0530</td><td>Add test for exception in search function</td></tr>
<tr><td>22e3460</td><td>Tue Apr 16 01:42:06 2019 +0530</td><td>CI: Enable pip install</td></tr>
<tr><td>1a1f612</td><td>Sun Apr 14 23:20:32 2019 +0530</td><td>Add tests for parsing</td></tr>
<tr><td>c634a8a</td><td>Sat Apr 13 01:01:33 2019 +0530</td><td>Code cleanup: Move equal_matrices into utils</td></tr>
<tr><td>0218f47</td><td>Mon Apr 8 20:53:18 2019 +0530</td><td>tests: Add CI marker and add test for gdc.search(...) method (#22)</td></tr>
<tr><td>9c02adc</td><td>Mon Apr 8 18:39:49 2019 +0530</td><td>setup.cfg: Ignore some linting rules</td></tr>
<tr><td>4c11c57</td><td>Mon Apr 8 18:39:28 2019 +0530</td><td>scripts/: Use METADATA_VARIABLES and METADATA_TEMPLATE as constants</td></tr>
<tr><td>ff691b8</td><td>Mon Apr 8 18:38:19 2019 +0530</td><td>utils.py: Create utils.py and move mkdir_p into it</td></tr>
<tr><td>f178028</td><td>Mon Apr 8 18:32:26 2019 +0530</td><td>Add CONTRIBUTING guide</td></tr>
<tr><td>919c375</td><td>Tue Mar 19 06:41:53 2019 +0530</td><td>Add travis CI and preliminary tests (#12)</td></tr>
<tr><td>7d272b7</td><td>Mon Mar 11 10:51:45 2019 +0530</td><td>Add requirements.txt (#10)</td></tr>
</table>

</details>

The pipeline can be found [here](https://github.com/ucscXena/xena-GDC-ETL).

- **Completed Work**
  - Added a command line interface (CLI)
  - Implemented code so that there are no list fields in the phenotype data (both from XML files and API)
  - Implemented code to get phenotype data from the cases endpoint of GDC API
  - Added `GISTIC` and `CNV` to the PanCan data
  - Added more information to the metadata files so that users know more about the corresponding GDC pipeline
  - Implemented code that will drop samples from phenotype file that have no associated genomic data
  - Updation of `TARGET` and `TCGA` data in the GDC Hub
  - New datatypes `GISTIC`, `STARCounts` and `CNV` have been added
  - New project `CPTAC-3` has been added
  - New projects `NCICCR-DLBCL`, `CTSP-DLBCL1`, `ORGANOID-PANCREATIC` and `MMRF-COMMPASS` have been added (a detailed
  QA is due for them)

- **Incomplete Work**
   - New projects `HCMI` and `CGCI-BLGSP`

- **Future Work**
  - Proper handling of `list` fields
  - Better reporting of error messages
  - Migration to GraphQL API from the current REST API
  
<details>
  <summary><b>Summary of Projects and Datatypes</b></summary>
  <table>
<thead><tr><th>Project</th><th>Existing Datatypes</th><th>New Datatypes</th></tr></thead>
<tbody>
<tr><th colspan=3 align="center">Existing Projects</th></tr>
<tr><td>TCGA</td><td>Masked Copy Number Segment, Illumina Metdyl 450, Illumina Metdyl 27, HTSeq - Counts, HTSeq - FPKM, HTSeq - FPKM-UQ, Phenotype (GDC_phenotype), Survival, MuSE Variant Aggregation and Masking, MuTect2 Variant Aggregation and Masking, SomaticSniper Variant Aggregation and Masking, VarScan2 Variant Aggregation and Masking, miRNA Expression Quantification </td><td> Copy Number Segment, GISTIC - focal score by gene</td></tr>
<tr><td>GDC Pan-Cancer </td><td> Masked Copy Number Segment, Illumina Metdyl 450, Illumina Metdyl 27, HTSeq - Counts, HTSeq - FPKM, HTSeq - FPKM-UQ, Survival, MuSE Variant Aggregation and Masking, MuTect2 Variant Aggregation and Masking, SomaticSniper Variant Aggregation and Masking, VarScan2 Variant Aggregation and Masking, miRNA Expression Quantification </td><td> Copy Number Segment, GISTIC - focal score by gene, Phenotype(Xena_phenotype)</td></tr>
<tr><td>TARGET</td><td>HTSeq - Counts, HTSeq - FPKM, HTSeq - FPKM-UQ, Phenotype(clinical), Survival</td><td> STAR - Counts</tr>
<tr><th colspan=3 align="center"><b>New Projects</b></th></tr>
<tr><td>CPTAC-3</td><td>HTSeq - Counts, HTSeq - FPKM, HTSeq - FPKM-UQ, Survival</td><td>STAR - Counts, Phenotype(Xena_phenotype)</td></tr>
<tr><td>NCICCR-DLBCL </td><td>HTSeq - Counts, HTSeq - FPKM, HTSeq - FPKM-UQ, Survival</td><td>STAR - Counts, Phenotype(Xena_phenotype)</td><tr>
<tr><td>CTSP-DLBCL1</td><td>HTSeq - Counts, HTSeq - FPKM, HTSeq - FPKM-UQ</td><td>STAR - Counts, Phenotype(Xena_phenotype)</td></tr>
<tr><td>ORGANOID-PANCREATIC</td><td>HTSeq - Counts, HTSeq - FPKM, HTSeq - FPKM-UQ</td><td>STAR - Counts, Phenotype(Xena_phenotype)</td></tr>
<tr><td>MMRF-COMMPASS</td><td>HTSeq - Counts, HTSeq - FPKM, HTSeq - FPKM-UQ, Survival</td><td>STAR - Counts, Phenotype(Xena_phenotype)</td></tr>
</tbody>
</table>
</details>

### Links
- [Link](https://github.com/ucscXena/xena-GDC-ETL) to the pipeline
- [Link](https://pypi.org/project/xena-gdc-etl/) to the package in pypi
- [Link](https://xenabrowser.net/datapages/?hub=http://ec2-54-173-27-213.compute-1.amazonaws.com:4444) to the hub (development, if not available anymore, see the link below)
- [Link](https://xenabrowser.net/datapages/?host=https%3A%2F%2Fgdc.xenahubs.net&removeHub=https%3A%2F%2Flocal.xena.ucsc.edu%3A7223) to the hub (production)
- [Link](https://github.com/ucscXena/xena-GDC-ETL/commits?author=ayan-b) to the list of commits
- [Link](https://github.com/ucscXena/xena-GDC-ETL/pulls?utf8=%E2%9C%93&q=is%3Apr+author%3Aayan-b+) to the list of pull requests
