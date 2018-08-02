## gblaster : Estimate Reference gene copy numbers in draft assembly.

### Requirements:
1. Install Miniconda following the steps the link : https://conda.io/docs/user-guide/install/linux.html.
2. Install Snakemake using command : conda install -c bioconda -c conda-forge snakemake
3. Install BLAST+ Suite : conda install -c bioconda blast 
4. Install bedtools : conda install -c bioconda bedtools 


### Installation:

1. Clone github repository : git clone https://github.com/srividya22/gblaster.git
   ; cd gblaster
2. Fill the config.yaml file with paths to the reference genome, query genomes , output directory , logs directory.
3. Once you are done run ./submit_snakemake.sh 

### Output:
1. report.txt in the output filepath 
### Example output:
https://github.com/srividya22/gblaster/blob/master/test/maize_comparison_stats.txt 

