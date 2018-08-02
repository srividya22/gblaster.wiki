## gblaster : Estimate Reference gene copy numbers in draft assembly.

### Requirements:
1. Install the Python 3 version of Miniconda.
2. Install Snakemake using command : conda install -c bioconda -c conda-forge snakemake
3. BLAST+ Suite : conda install -c bioconda blast 
4. bedtools : conda install -c bioconda bedtools 


### Installation:

1. Clone github repository : git clone https://github.com/srividya22/gblaster.git
   ; cd gblaster
2. Fill the config.yaml file with paths to the reference genome, query genomes , output directory , logs directory.
3. Once you are done run ./submit_snakemake.sh 
   