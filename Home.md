## gblaster : Estimate Reference gene copy numbers in draft assembly.

### Requirements:
1. Install Miniconda following the steps the link : https://conda.io/docs/user-guide/install/linux.html.
2. Install Miniconda following the steps the link : https://conda.io/docs/user-guide/install/linux.html. ( optional if you already have conda )
3. Clone github repository : git clone https://github.com/srividya22/gblaster.git ; cd gblaster
4. Run ./setup.sh 


### Run pipeline:

1. Fill the config.yaml file with paths to the reference genome, query genomes , output directory , logs directory.
2. Once you are done run ./submit_snakemake.sh 

### Output:
1. report.txt in the output filepath 
### Example output:
https://github.com/srividya22/gblaster/blob/master/test/maize_comparison_stats.txt 

