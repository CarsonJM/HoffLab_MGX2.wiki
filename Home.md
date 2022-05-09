# HoffLab Metagenomics Pipeline Instructions

## 1. Start a screen session from the head node
*(A screen should be started each time you run an analysis, and killed when the analysis is complete)*

`screen -S HoffLab_MGX`

- to detach from the screen use: `Ctrl+A+D`
- to reattach to the screen use: `screen -r HoffLab_MGX`
- to end the screen use when not on it: `screen -X -S HoffLab_MGX kill`

## 2. Make a snakemake conda environment using following command:
*(This step only needs to be performed once)*

`conda create -y -n HoffLab_MGX -c conda-forge -c bioconda mamba=0.17.0 snakemake=7.2.1 snakefmt=0.4.4 snakedeploy=0.3.0 git=2.34.1`

After creating the environment, run:

`conda activate HoffLab_MGX`

## 3. Make a new directory where you want the analysis to take place
*(A new directory should be made for each analysis)*

`mkdir <insert directory name here>`

## 4. Change to the location of the new directory

`cd <insert directory name here>`

## 5. Run the following command to deploy the HoffLab_MGX workflow in the specified directory
*(A new snakemake directory should be deployed for each analysis)*

`snakedeploy deploy-workflow https://github.com/CarsonJM/HoffLab_MGX.git . --branch master`

`sed -i 's/master/"master"/g' workflow/Snakefile`

*You should see 'config' and 'workflow' directories now*

## 6. Modify the config/config.yaml file so that:
*(The config/config.yaml file will need to be customized for each analysis)*

- the resource directory is where you want to store large downloaded databases
- other workflow parameters are set as desired (Detailed in config.yaml file)

*(Typically, all settings should be run as pre-determined in config.yaml)*


## 7. Modify the sample.tsv file so that it matches the desired sample names and paths
*(The samples.tsv file will need to be customized for each analysis)*

- the "sample" column should reflect the patient & timepoint of the sample
- the "replicate" column is included so that multiple runs from the same sample can be merged
(i.e. "sample" 1 "replicate" 1 will be merged with "sample" 1 "replicate" 2)
- the "assembly" column should reflect samples that you want to be co-assembled together
(i.e. "sample" 1 "assembly" 1 will be co-assembled with "sample" 2 "assembly" 1)
*(If no assembly is required, simply put 1s into this column)*
- the "R1" column should contain file paths to the forward read files
- the "R2" column should contain file paths to the reverse read files
- the "contig" column should contain file paths to the contig files (only if assembly was performed first)

## 8. Set up a cruncher profile to use the qsub system
*(This step will only need to be performed once)*

*Copy and paste the following text into a file at /home/<your_username>/.config/snakemake/cruncher/config.yaml*

`cluster: "qsub -V -cwd -q new.q -j y -o config/cluster_logs/{rulename}.{jobid}.log"`

`jobs: 10`

`latency-wait: 60`

`use-conda: True`


## 9. Run the following command to generate a pdf preview of the workflow

`snakemake --dag | dot -Tpdf > dag.pdf`

## 10. Run a dry run of the workflow to verify everything is set up correctly

`snakemake --dry-run`
  
## 11. Then run the following command to run the workflow:

`snakemake --profile cruncher`

## 12. Then run the following to generate a report from the workflow:

`snakemake --profile cruncher --report <path to desired report location>`

