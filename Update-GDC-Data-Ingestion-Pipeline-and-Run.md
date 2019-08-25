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
<tr><td><a href=https://github.com/ucscXena/Xena-GDC-ETL/commit/dce8b6607b4aae6de3dc48c34695c0667979e673>dce8b66</a></td><td>Aug 22</td><td>Add DLBCL, ORGANOID-PANCREATIC & MMRF-COMMPASS cohorts (#97)</td></tr>
<tr><td><a href=https://github.com/ucscXena/Xena-GDC-ETL/commit/6433d442a34492f92347f64d17582696033a4700>6433d44</a></td><td>Aug 19</td><td>Update docs (#96)</td></tr>
<tr><td><a href=https://github.com/ucscXena/Xena-GDC-ETL/commit/5373a5b821e5cb04fa432c3687195cb3a831fea7>5373a5b</a></td><td>Aug 19</td><td>Drop list fields from XML files (#95)</td></tr>
<tr><td><a href=https://github.com/ucscXena/Xena-GDC-ETL/commit/6538ed18c61f9fc76f0d91ae95f6965f2e59f080>6538ed1</a></td><td>Aug 19</td><td>Add Pan-Can phenotype (#94)</td></tr>
<tr><td><a href=https://github.com/ucscXena/Xena-GDC-ETL/commit/d559739e4b2b4c1177adaaaf876bc8d3e7a4ef43>d559739</a></td><td>Aug 19</td><td>Add GISTIC and CNV Pan-can (#93)</td></tr>
<tr><td><a href=https://github.com/ucscXena/Xena-GDC-ETL/commit/4b976754b38ebb1837b04a926798de1417063111>4b97675</a></td><td>Aug 05</td><td>Add GDCAPIPhenoset (#91)</td></tr>
<tr><td><a href=https://github.com/ucscXena/Xena-GDC-ETL/commit/5ce4f9bf9d34f61641b5c1c5359c1f577faa7be1>5ce4f9b</a></td><td>Aug 01</td><td>Update illuminaMethyl probemaps (#92)</td></tr>
<tr><td><a href=https://github.com/ucscXena/Xena-GDC-ETL/commit/674ff023b9c639176d94d6d8136d9e20ac959df8>674ff02</a></td><td>Jul 29</td><td>Reorder merge (#90)</td></tr>
<tr><td><a href=https://github.com/ucscXena/Xena-GDC-ETL/commit/43ed7d81370411b92360f774cbb75daf75e25dd8>43ed7d8</a></td><td>Jul 18</td><td>Rename GDC_Description --> description (#89)</td></tr>
<tr><td><a href=https://github.com/ucscXena/Xena-GDC-ETL/commit/ce3eb0e1917d31d96d39a806078e4b3b50b761ce>ce3eb0e</a></td><td>Jul 16</td><td>Drop samples having no genomic data (#85)</td></tr>
<tr><td><a href=https://github.com/ucscXena/Xena-GDC-ETL/commit/444ea2b0bc9326a1a4a4250c5b8e23c9e2c5d0ff>444ea2b</a></td><td>Jul 12</td><td>Remove columns having `list` datatype (#82)</td></tr>
<tr><td><a href=https://github.com/ucscXena/Xena-GDC-ETL/commit/b6d1db21faa8da1e16bd8db8a14c6a7c084cf2d7>b6d1db2</a></td><td>Jul 11</td><td>Filter for blood derived samples in CNV data (#67)</td></tr>
<tr><td><a href=https://github.com/ucscXena/Xena-GDC-ETL/commit/f61df68a008f1ba2bf36ad4f88c4a6c570802bf8>f61df68</a></td><td>Jul 11</td><td>Remove _EVENT and _TIME_TO_EVENT in the survival data files (#66)</td></tr>
<tr><td><a href=https://github.com/ucscXena/Xena-GDC-ETL/commit/2aed475736fb16e1d7377aeeed5eaa60a5f6c523>2aed475</a></td><td>Jul 09</td><td>Add XLSX file format (#70)</td></tr>
<tr><td><a href=https://github.com/ucscXena/Xena-GDC-ETL/commit/953823c747f28f4d91f25066d015ba676ae884de>953823c</a></td><td>Jul 08</td><td>Change GISTIC name and add note to metadata json (#77)</td></tr>
<tr><td><a href=https://github.com/ucscXena/Xena-GDC-ETL/commit/cabf0c226902cbda5f010828a43c9285a197b12f>cabf0c2</a></td><td>Jul 03</td><td>template.gistic.meta.json: Add min and max (#65)</td></tr>
<tr><td><a href=https://github.com/ucscXena/Xena-GDC-ETL/commit/58873ce30a57fd5a0a237311c419d4ba06774592>58873ce</a></td><td>Jul 03</td><td>Add STARCounts data (#58)</td></tr>
<tr><td><a href=https://github.com/ucscXena/Xena-GDC-ETL/commit/1da9adcf092f341f82c2d6fcad0d689c16786a4c>1da9adc</a></td><td>Jul 01</td><td>Add GISTIC datatype (#50)</td></tr>
<tr><td><a href=https://github.com/ucscXena/Xena-GDC-ETL/commit/ffb583487022d440d556b3bc2547b716ea273a4f>ffb5834</a></td><td>Jun 25</td><td>Add GDC_Description to metadata json file (#51)</td></tr>
<tr><td><a href=https://github.com/ucscXena/Xena-GDC-ETL/commit/af824a7f70bc55b5ea26cdfd6ba07e7bccec6729>af824a7</a></td><td>Jun 20</td><td>Add cnv to valid_dtype (#49)</td></tr>
<tr><td><a href=https://github.com/ucscXena/Xena-GDC-ETL/commit/0e7cbdfb64f60612cbf9c78683b8ae611188d7f4>0e7cbdf</a></td><td>Jun 20</td><td>Add a CLI option to delete raw data upon generation of xena_matrix (#47)</td></tr>
<tr><td><a href=https://github.com/ucscXena/Xena-GDC-ETL/commit/073d6f3c30b77cef85c76e8d9073b80d6d189937>073d6f3</a></td><td>Jun 17</td><td>Instead of None return file_dict if file_dict empty (#46)</td></tr>
<tr><td><a href=https://github.com/ucscXena/Xena-GDC-ETL/commit/40681017c0a170bf32701b580e4da2a063a8606a>4068101</a></td><td>Jun 17</td><td>Improve logging (#44)</td></tr>
<tr><td><a href=https://github.com/ucscXena/Xena-GDC-ETL/commit/eb39c9ac2551e72e74cc8e59f4c7f6b818e1e018>eb39c9a</a></td><td>Jun 14</td><td>Use read_csv with sep="\t" instead of read_table (#42)</td></tr>
<tr><td><a href=https://github.com/ucscXena/Xena-GDC-ETL/commit/0f607b1e2a47c7f2515f824dc78ccec2b529ab63>0f607b1</a></td><td>Jun 13</td><td>Log a unfinished.json file (#43)</td></tr>
<tr><td><a href=https://github.com/ucscXena/Xena-GDC-ETL/commit/56af7202223c528275ec45eda8bf18b8263989a7>56af720</a></td><td>Jun 13</td><td>Add retry functionality in download (#41)</td></tr>
<tr><td><a href=https://github.com/ucscXena/Xena-GDC-ETL/commit/ff886fc6c971524649784c5ba4ed63b5d9210757>ff886fc</a></td><td>Jun 07</td><td>test_gdc.py: Fix test_get_samples_clinical test (#40)</td></tr>
<tr><td><a href=https://github.com/ucscXena/Xena-GDC-ETL/commit/18590a42d4b618b4064366dc6f1e44984b37f9b5>18590a4</a></td><td>Jun 03</td><td>Lint fixes (#37)</td></tr>
<tr><td><a href=https://github.com/ucscXena/Xena-GDC-ETL/commit/3eb644ea29381b4116258770e3f41aa24adbf8fe>3eb644e</a></td><td>Jun 03</td><td>README: Update CLI docs (#35)</td></tr>
<tr><td><a href=https://github.com/ucscXena/Xena-GDC-ETL/commit/608aec893dd183a859360688781c51f62bc06811>608aec8</a></td><td>Jun 01</td><td>Add --version command</td></tr>
<tr><td><a href=https://github.com/ucscXena/Xena-GDC-ETL/commit/9bbd7968fada38bbe26b735bf90a88bc428b8548>9bbd796</a></td><td>May 31</td><td>Remove gdc2xena as an entry point</td></tr>
<tr><td><a href=https://github.com/ucscXena/Xena-GDC-ETL/commit/10bf05fda2d88eae9946d8ce70a1b1b87557dbbd>10bf05f</a></td><td>May 31</td><td>Add test for subcomm</td></tr>
<tr><td><a href=https://github.com/ucscXena/Xena-GDC-ETL/commit/4350770d76f950292a0d04c2e80fb9fd35ade434>4350770</a></td><td>May 31</td><td>CI: Test for min requirements (#33)</td></tr>
<tr><td><a href=https://github.com/ucscXena/Xena-GDC-ETL/commit/cd664a0a5da5385a4b0efbeeccfb55e3e755571f>cd664a0</a></td><td>May 29</td><td>xena_dataset: Add tests for read_biospecimen(), read_clinical() (#26)</td></tr>
<tr><td><a href=https://github.com/ucscXena/Xena-GDC-ETL/commit/5f407f1d35322eef6b9bb4cc09cfdb87f7cae9fa>5f407f1</a></td><td>May 29</td><td>Update docs for CLI (#30)</td></tr>
<tr><td><a href=https://github.com/ucscXena/Xena-GDC-ETL/commit/1b6e79d7af6923243a65824092fa1e1ef4facd30>1b6e79d</a></td><td>May 13</td><td>Add test for `gdc_check_new` (#24)</td></tr>
<tr><td><a href=https://github.com/ucscXena/Xena-GDC-ETL/commit/59682e1450ea91f3c1f74402520ca8df51e558dd>59682e1</a></td><td>Apr 29</td><td>tests: Use pytest.fixture for better readability</td></tr>
<tr><td><a href=https://github.com/ucscXena/Xena-GDC-ETL/commit/4a14dde4f4c861fb51c15bfd3e7ca1b4daf016c8>4a14dde</a></td><td>Apr 29</td><td>merge_xena.py: Move merge_xena into utils</td></tr>
<tr><td><a href=https://github.com/ucscXena/Xena-GDC-ETL/commit/a5efefc946a22ae96739449339c1e94aebb7fc4e>a5efefc</a></td><td>Apr 29</td><td>test_metadata: Mock data to fix assertion errors</td></tr>
<tr><td><a href=https://github.com/ucscXena/Xena-GDC-ETL/commit/2baa94444f5c96380e9f620d2f0d7e33283b174c>2baa944</a></td><td>Apr 29</td><td>equal_matrices: Fix deprecation error</td></tr>
<tr><td><a href=https://github.com/ucscXena/Xena-GDC-ETL/commit/b4f0b548b5e84daf86872f285fba3e34829ce574>b4f0b54</a></td><td>Apr 29</td><td>Add tests for CLI</td></tr>
<tr><td><a href=https://github.com/ucscXena/Xena-GDC-ETL/commit/8c7f412c0eadaa99f8b9c637c6984c27f2078b82>8c7f412</a></td><td>Apr 29</td><td>Lint fixes</td></tr>
<tr><td><a href=https://github.com/ucscXena/Xena-GDC-ETL/commit/8a162767c3fba65db44041c35d4c376ccaf255ef>8a16276</a></td><td>Apr 29</td><td>Set up parser for gdc_check_new</td></tr>
<tr><td><a href=https://github.com/ucscXena/Xena-GDC-ETL/commit/a63cd8a78827067d810b8b484ae7c4be1a0abc29>a63cd8a</a></td><td>Apr 29</td><td>Move make_metadata into utils</td></tr>
<tr><td><a href=https://github.com/ucscXena/Xena-GDC-ETL/commit/b07238b31101ffc801f08ab1d5a2e8cd9770b8a4>b07238b</a></td><td>Apr 28</td><td>Add tests for equal_matrices</td></tr>
<tr><td><a href=https://github.com/ucscXena/Xena-GDC-ETL/commit/8fcadb3eea6262035245929d486c798406c4b21c>8fcadb3</a></td><td>Apr 16</td><td>Remove scripts/__init__.py</td></tr>
<tr><td><a href=https://github.com/ucscXena/Xena-GDC-ETL/commit/fae777e82a5caa4452dd43afce6fc06f1c3f2ece>fae777e</a></td><td>Apr 16</td><td>Add test for exception in search function</td></tr>
<tr><td><a href=https://github.com/ucscXena/Xena-GDC-ETL/commit/22e34609c5abfe5f821320c576844062e53dc8e8>22e3460</a></td><td>Apr 16</td><td>CI: Enable pip install</td></tr>
<tr><td><a href=https://github.com/ucscXena/Xena-GDC-ETL/commit/1a1f612f7373e01da0b6a517aa020c64acd1f0f9>1a1f612</a></td><td>Apr 14</td><td>Add tests for parsing</td></tr>
<tr><td><a href=https://github.com/ucscXena/Xena-GDC-ETL/commit/c634a8a4fdf8e12f55c5c745a739353a1701858d>c634a8a</a></td><td>Apr 13</td><td>Code cleanup: Move equal_matrices into utils</td></tr>
<tr><td><a href=https://github.com/ucscXena/Xena-GDC-ETL/commit/0218f47479297e153a34375804ec07fca4138161>0218f47</a></td><td>Apr 08</td><td>tests: Add CI marker and add test for gdc.search(...) method (#22)</td></tr>
<tr><td><a href=https://github.com/ucscXena/Xena-GDC-ETL/commit/9c02adcf226b98c1933dafba9c3ea62b0b3acff8>9c02adc</a></td><td>Apr 08</td><td>setup.cfg: Ignore some linting rules</td></tr>
<tr><td><a href=https://github.com/ucscXena/Xena-GDC-ETL/commit/4c11c573b6f37ecf420bbf6b3d4f0061fa7e106a>4c11c57</a></td><td>Apr 08</td><td>scripts/: Use METADATA_VARIABLES and METADATA_TEMPLATE as constants</td></tr>
<tr><td><a href=https://github.com/ucscXena/Xena-GDC-ETL/commit/ff691b833daf0a540a652814666e3f6f56e40b33>ff691b8</a></td><td>Apr 08</td><td>utils.py: Create utils.py and move mkdir_p into it</td></tr>
<tr><td><a href=https://github.com/ucscXena/Xena-GDC-ETL/commit/f178028cb56950855a7ab016bf19d0185c660306>f178028</a></td><td>Apr 08</td><td>Add CONTRIBUTING guide</td></tr>
<tr><td><a href=https://github.com/ucscXena/Xena-GDC-ETL/commit/919c375a402b08e0ec9a22831820ad152d553a54>919c375</a></td><td>Mar 19</td><td>Add travis CI and preliminary tests (#12)</td></tr>
<tr><td><a href=https://github.com/ucscXena/Xena-GDC-ETL/commit/7d272b783854478cff5a11ec2b9d4705fadb1726>7d272b7</a></td><td>Mar 11</td><td>Add requirements.txt (#10)</td></tr>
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
