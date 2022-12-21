# HoffLab Metagenomics Pipeline Instructions

## 1. Start a screen session from the head node
*(A screen should be started each time you run an analysis, and killed when the analysis is complete)*

`screen -S HoffLab_MGX`

- to detach from the screen use: `Ctrl+A+D`
- to reattach to the screen use: `screen -r HoffLab_MGX`
- to end the screen use when not on it: `screen -X -S HoffLab_MGX kill`

## 2. Request compute node
`salloc -A pedslabs -p compute-hugemem -N 1 -c 1 --mem=10GB --time=48:00:00`

## 3. Make a snakemake mamba environment using following command:
*(This step only needs to be performed once)*

`mamba create -y -n hofflab_mgx -c conda-forge -c bioconda mamba snakemake snakefmt snakedeploy git=2.34.1`

After creating the environment, run:

`mamba activate hofflab_mgx`

## 4. Make a new directory where you want the analysis to take place
*(A new directory should be made for each analysis)*

`mkdir <insert directory name here>`

## 5. Change to the location of the new directory

`cd <insert directory name here>`

## 6. Run the following command to deploy the HoffLab_MGX workflow in the specified directory
*(A new snakemake directory should be deployed for each analysis)*

`snakedeploy deploy-workflow https://github.com/CarsonJM/HoffLab_MGX2.git . --branch master`

*You should see 'config' and 'workflow' directories now*

## 7. Modify the config/config.yaml file so that:
*(The config/config.yaml file will need to be customized for each analysis)*

- the resource directory is where you want to store large downloaded databases
- other workflow parameters are set as desired (Detailed in config.yaml file)

*(Typically, all settings should be run as pre-determined in config.yaml)*
* StrainPhlan and PanPhlan should run after running MetaPhlan *


## 8. Modify the sample.tsv file so that it matches the desired sample names and paths
*(The samples.tsv file will need to be customized for each analysis)*

- the "sample" column should reflect the patient & timepoint of the sample
- the "replicate" column is included so that multiple runs from the same sample can be merged
(i.e. "sample" 1 "replicate" 1 will be merged with "sample" 1 "replicate" 2)
*(If no assembly is required, simply put 1s into this column)*
- the "R1" column should contain file paths to the forward read files
- the "R2" column should contain file paths to the reverse read files


## 9. Run a dry run of the workflow to verify everything is set up correctly

`snakemake --profile config/simple/ -p --dry-run`
  
## 10. Then run the following command to run the workflow:

`snakemake --profile config/simple/ -p`

*This first run will use the checkpoint queue which has a maximum runtime of 4:00, which will not be long enough for certain jobs. These jobs will need to be re-submitted to the peds partition using the following command:

`snakemake --profile config/simple/ -p --default-resources partition="compute-hugemem"`

## 11. Then run the following to generate a report from the workflow:

`snakemake --profile config/simple/ --report <path to desired report location>`

