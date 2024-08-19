## [HCP pipelines](https://github.com/Washington-University/HCPpipelines)

* A commonly used series of neuroimaging pipelines built around FreeSurfer, FSL and wb_command

* Designed for HCP-like data, good for processing multi-band images

* Steps are explained [here](https://pubmed.ncbi.nlm.nih.gov/23668970/)

### BIDS App

The original HCP Pipeline does not take BIDS as an input, but there is a [BIDS App wrapper](https://github.com/bids-apps/HCPPipelines) to use the HCP Pipeline with data in the BIDS format

We have a Singularity container for the BIDS App on MASSIVE at `/projects/kg98/Priscila/honours/script/bids-hcppipelines--4.3.0-3.sing`. This runs the HCP Pipline up to ICA-FIX.
A sample script used to run the Singularity on the cluster can be foun at `/projects/kg98/Priscila/honours/script/sbatch_hcp.sh`
