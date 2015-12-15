## Welcome to the protocol for Trinity RNA-seq Analysis in Galaxy  

Here we have put together the stepwise protocol for trinity RNA-seq analysis in Galaxy instance. The steps are as follows:

#### To install the tool in local galaxy:
Go to your local galaxy instance (or https://toolshed.g2.bx.psu.edu/) and log in as the admin. Under the 'Tool sheds' option on the right side, click on the 'Search and browse tool sheds' and search for ‘trinityrnaseq_protocol’. 

![Figure 1_Search_toolshed](https://raw.githubusercontent.com/wiki/trinityrnaseq/GalaxyTrinityProtocol/images/Search_toolshed.jpg)

Install the tool by clicking 'Install to Galaxy'.

![Figure 2_Search_toolshed2](https://raw.githubusercontent.com/wiki/trinityrnaseq/GalaxyTrinityProtocol/images/Search_toolshed2.jpg)

Put 'trinityrnaseq_protocol' in 'Add new tool panel selection'

![Figure 3_Upload_tool](https://raw.githubusercontent.com/wiki/trinityrnaseq/GalaxyTrinityProtocol/images/Upload_tool.jpg)

This should install the 'trinityrnaseq_protocol' in your local galaxy instance. You can see it in your galaxy instance with all the tools inside of this package.

![Figure 4_Galaxy_interface](https://raw.githubusercontent.com/wiki/trinityrnaseq/GalaxyTrinityProtocol/images/Galaxy_interface.jpg)

#### Trinity RNA-seq analysis:

##### Upload the data:
To analyze the data, first you have to upload the data. This can be done by going under the Get data option> add the data using Upload file. 

![Figure 5_upload_data](https://raw.githubusercontent.com/wiki/trinityrnaseq/GalaxyTrinityProtocol/images/Upload_data.png)

##### Join the data:
To generate a reference assembly that we can later use for analyzing differential expression, first combine the read data sets for the different conditions together into a single target for Trinity assembly.  Combine the left reads and the right reads of the paired ends separately like so:

Under the ‘trinityrnaseq_protocol’ tool> use ‘Concatenate Datasets’ to join the datasets as shown below:
Join Sp_ds.left.fq, Sp_hs.left.fq, Sp_log.left.fq, Sp_plat.left.fq, by hitting 'add new dataset' and then hitting execute.

![Figure 6_Join_data](https://raw.githubusercontent.com/wiki/trinityrnaseq/GalaxyTrinityProtocol/images/Join_data.jpg)

Now, rename the file to All_left.fq by clicking the edit attribute (pencil) in the output in history tab. 

![figure 7_renaming](https://raw.githubusercontent.com/wiki/trinityrnaseq/GalaxyTrinityProtocol/images/renaming.jpg) 

Do the same for Right datasets as well. 

##### De novo assembly of reads using Trinity:
To run the trinity, use All_left.fq as Left reads and All_Right.fq as Right reads and then execute

![figure 8_Trinity](https://raw.githubusercontent.com/wiki/trinityrnaseq/GalaxyTrinityProtocol/images/Trinity.jpg)

This will generate two files: 
1) Trinity on data: Assembled transcripts
2) Trinity on data: log

To view the top few lines of the assembled transcript fasta file, you can click on the view panel (eye) in the output in history tab

![figure 9_view_results](https://raw.githubusercontent.com/wiki/trinityrnaseq/GalaxyTrinityProtocol/images/trinity_results.jpg)

##### RSEM abundance estimation:
This step uses the trinity assembly generated in the last step 'Assembled transcripts' to generate the transcript quantification for genes and isoforms. In the step, use 'Assembled transcripts' in 'transcripts_fasta' option and use the left and right reads in the strand reads option.

Once finished, RSEM will have generated two files: Gene counts and isoform counts. Now, rename the file to  'RSEM_abundance_estimation_LeftRight_DS: Gene counts' by clicking the edit attribute (pencil) in the output in history tab.

Run RSEM on each of the remaining three samples.

![figure 10_RSEM](https://raw.githubusercontent.com/wiki/trinityrnaseq/GalaxyTrinityProtocol/images/RSEM.jpg)

##### Abundance Estimation to Matrix:
This step will join the RSEM-computed gene or isoform fragment counts into a matrix file, which will be used to run edgeR and identify differentially expressed transcripts in next few steps. We can join the RSEM-computed genes like so:

![figure 11_abundance_estimates](https://raw.githubusercontent.com/wiki/trinityrnaseq/GalaxyTrinityProtocol/images/Abundance_estimates.jpg)

Execution of this will generate a counts matrix file with a name 'abundance_estimation_to_matrix: counts_matrix'. Rename the file to 'abundance estimation to matrix_DS_HS_log_Plat: Counts_matrix'

Examine the contents by clicking the view panel.

##### Differential Expression Using EdgeR:
To run edgeR and identify differentially expressed transcripts, we need to use the 'abundance_estimation_to_matrix: counts_matrix' file in the 'Matrix of RNA-Seq fragment counts for transcripts per condition' input. Use 'Trinity_leftRight_Assembled transcripts' in 'Transcripts fasta file corresponding to matrix' input. We can keep the 'dispersion value' as such.

![figure 12_DE_edgeR](https://raw.githubusercontent.com/wiki/trinityrnaseq/GalaxyTrinityProtocol/images/Differential_expression_edgeR.jpg)

Now, we can run differential expression using EdgeR. This will generate a 'EdgeR_tar.gz' file containing volcano plots for the reads and .Rscripts for the next step of the analysis. 

Download 'EdgeR_tar.gz' file, which has 'EdgeR_results' folder containing the volcano plots. 

##### Extracting differentially expressed transcripts and generating heatmaps:
This step will extract those differentially expressed (DE) transcripts that are at least 4-fold differentially expressed at a significance of <= 0.001 in any of the pairwise sample comparisons.

Here, use 'EdgeR_tar.gz' file as a input to 'EdgeR tar gz file' and 'abundance estimation to matrix_DS_HS_log_Plat: Counts_matrix' file as a input to 'TMM Normalized FPKM matrix' option. Use 0.001 in 'P-value' option and 2 in 'C-value' option, as shown below: 

![Figure 13_DE_transcripts](https://raw.githubusercontent.com/wiki/trinityrnaseq/GalaxyTrinityProtocol/images/DE_transcripts.jpg)

This will generate four files, ‘matrix file’, ‘sample_correlation_matrix’, ‘sample_correlation_matrix_pdf’, and ‘heatmap’. To view them, click on the view panel, this will download the file into your local drive.
