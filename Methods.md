# Step 1: Downloading the assembled files from ncbi BioProject

#First, create a conda environment
 conda create -n ncbi_datasets
#Then, activate your new environment
conda activate ncbi_datasets
#Finally, install the datasets conda package
conda install -c conda-forge ncbi-datasets-cli
#Downloading the assembled files from ncbi BioProject
datasets download genome accession PRJNA433283 --filename E_coli.zip
