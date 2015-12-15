## Welcome to the protocol for Trinity RNA-seq Analysis in Galaxy  

Here we have put together the stepwise protocol for trinity RNA-seq analysis in Galaxy instance. The steps are as follows:

#### To install the tool in local galaxy:
Go to your local galaxy instance (or https://toolshed.g2.bx.psu.edu/) and log in as the admin. Under the 'Tool sheds' option on the right side, click on the 'Search and browse tool sheds' and search for ‘trinityrnaseq_protocol’. 

![Figure 1_Search_toolshed](https://raw.githubusercontent.com/wiki/trinityrnaseq/GalaxyTrinityProtocol/images/Search_toolshed.jpg)

Install the tool by clicking 'Install to Galaxy'.

![Figure 2](https://cloud.githubusercontent.com/assets/10853956/11124895/3311f372-8935-11e5-8958-3c7781c8bd18.jpg)

Put 'trinityrnaseq_protocol' in 'Add new tool panel selection'

![Figure 3](https://cloud.githubusercontent.com/assets/10853956/11125040/c3b5054a-8935-11e5-8a81-3b5ae8260631.jpg)

This should install the 'trinityrnaseq_protocol' in your local galaxy instance. You can see it in your galaxy instance with all the tools inside of this package.

![Figure 4](https://cloud.githubusercontent.com/assets/10853956/11125186/7a6d4ebe-8936-11e5-9754-6afa6417bde8.jpg)

#### Trinity RNA-seq analysis:

##### Upload the data:
To analyze the data, first you have to upload the data. This can be done by going under the Get data option> add the data using Upload file. 

![Figure 5](https://github-cloud.s3.amazonaws.com/assets%2F10853956%2F10957985%2F788c1012-8337-11e5-9e7c-708ee73061a5.png)

##### Join the data:
To generate a reference assembly that we can later use for analyzing differential expression, first combine the read data sets for the different conditions together into a single target for Trinity assembly.  Combine the left reads and the right reads of the paired ends separately like so:

Under the ‘trinityrnaseq_protocol’ tool> use ‘Concatenate Datasets’ to join the datasets as shown below:
Join Sp_ds.left.fq, Sp_hs.left.fq, Sp_log.left.fq, Sp_plat.left.fq, by hitting 'add new dataset' and then hitting execute.

![Figure 5](https://cloud.githubusercontent.com/assets/10853956/11131297/08c213cc-8958-11e5-80bc-fd794f1aec2f.jpg)

Now, rename the file to All_left.fq by clicking the edit attribute (pencil) in the output in history tab. 

![figure 6](https://cloud.githubusercontent.com/assets/10853956/11131491/efd2c9c8-8958-11e5-875a-d55e5bd175a7.jpg) 

Do the same for Right datasets as well. 

##### De novo assembly of reads using Trinity:
To run the trinity, use All_left.fq as Left reads and All_Right.fq as Right reads and then execute

![figure 7](https://cloud.githubusercontent.com/assets/10853956/11133354/5e64f3a2-8963-11e5-8efd-9cb59aa036b1.jpg)

This will generate two files: 
1) Trinity on data: Assembled transcripts
2) Trinity on data: log

To view the top few lines of the assembled transcript fasta file, you can click on the view panel (eye) in the output in history tab

![figure 8](https://cloud.githubusercontent.com/assets/10853956/11134211/0e65d5fa-8969-11e5-8489-7b806ec3966f.jpg)

##### RSEM abundance estimation:
This step uses the trinity assembly generated in the last step 'Assembled transcripts' to generate the transcript quantification for genes and isoforms. In the step, use 'Assembled transcripts' in 'transcripts_fasta' option and use the left and right reads in the strand reads option.

Once finished, RSEM will have generated two files: Gene counts and isoform counts. Now, rename the file to  'RSEM_abundance_estimation_LeftRight_DS: Gene counts' by clicking the edit attribute (pencil) in the output in history tab.

Run RSEM on each of the remaining three samples.

![figure 9](https://cloud.githubusercontent.com/assets/10853956/11340955/5ef604fa-91ce-11e5-92bb-38f28ee5beb0.jpg)

##### Abundance Estimation to Matrix:
This step will join the RSEM-computed gene or isoform fragment counts into a matrix file, which will be used to run edgeR and identify differentially expressed transcripts in next few steps. We can join the RSEM-computed genes like so:

![figure 10](https://cloud.githubusercontent.com/assets/10853956/11344099/5e978c9a-91dd-11e5-9780-eb14820b5d94.jpg)

Execution of this will generate a counts matrix file with a name 'abundance_estimation_to_matrix: counts_matrix'. Rename the file to 'abundance estimation to matrix_DS_HS_log_Plat: Counts_matrix'

Examine the contents by clicking the view panel.

##### Differential Expression Using EdgeR:
To run edgeR and identify differentially expressed transcripts, we need to use the 'abundance_estimation_to_matrix: counts_matrix' file in the 'Matrix of RNA-Seq fragment counts for transcripts per condition' input. Use 'Trinity_leftRight_Assembled transcripts' in 'Transcripts fasta file corresponding to matrix' input. We can keep the 'dispersion value' as such.

![figure 11](https://cloud.githubusercontent.com/assets/10853956/11344469/74ba85d4-91df-11e5-8833-e42b83ba8859.jpg)

Now, we can run differential expression using EdgeR. This will generate a 'EdgeR_tar.gz' file containing volcano plots for the reads and .Rscripts for the next step of the analysis. 

Download 'EdgeR_tar.gz' file, which has 'EdgeR_results' folder containing the volcano plots. 

##### Extracting differentially expressed transcripts and generating heatmaps:
This step will extract those differentially expressed (DE) transcripts that are at least 4-fold differentially expressed at a significance of <= 0.001 in any of the pairwise sample comparisons.

Here, use 'EdgeR_tar.gz' file as a input to 'EdgeR tar gz file' and 'abundance estimation to matrix_DS_HS_log_Plat: Counts_matrix' file as a input to 'TMM Normalized FPKM matrix' option. Use 0.001 in 'P-value' option and 2 in 'C-value' option, as shown below: 

![Figure 12](https://cloud.githubusercontent.com/assets/10853956/11345593/13119758-91e6-11e5-813e-5d6c746faacb.jpg)

This will generate four files, ‘matrix file’, ‘sample_correlation_matrix’, ‘sample_correlation_matrix_pdf’, and ‘heatmap’. To view them, click on the view panel, this will download the file into your local drive.
