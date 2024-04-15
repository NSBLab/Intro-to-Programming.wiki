## Introduction

FSL is a library of useful neuroimaging software tools that we often use in our research.
To use FSL on MASSIVE, simply load the module in a terminal with the command:
module load fsl

You can also specify which specific version you wish to load:
module load fsl/6.04

## General Use

The [FSL wiki](https://fsl.fmrib.ox.ac.uk/fsl/fslwiki/) has many tutorials for all the different tools within the library

[Key tools for each modality include:](https://fsl.fmrib.ox.ac.uk/fsl/fslwiki/FslOverview)

* fMRI - FEAT, MELODIC, FABBER, BASIL
* sMRI - BET, FAST, FIRST, FLIRT, FNIRT
* dMRI - FDT, TBSS, EDDY, TOPUP


## Specific tools

### ICA and fMRI de-noising

* [FIX](https://fsl.fmrib.ox.ac.uk/fsl/fslwiki/FIX) and [AROMA](https://github.com/maartenmennes/ICA-AROMA) are two useful tools developed by the FSL team for denoising fMRI data through ICA.

* These aren’t currently included in FSL because they have other dependencies, but they are installed as modules on MASSIVE and can be loaded accordingly

e.g., module load fix

### MSM

* [MSM](https://fsl.fmrib.ox.ac.uk/fsl/fslwiki/MSM) is an important tool used in cortical registration

* MSM is included in FSL, but [MSM_HOCR](https://github.com/ecr05/MSM_HOCR), a revised version of MSM, needs to be loaded as a separate module


### FSLeyes

* [FSLeyes](https://open.win.ox.ac.uk/pages/fsl/fsleyes/fsleyes/userdoc/) is a visualisation software for FSL that can also be used for other neuroimaging data

* Like all visualisation tools on MASSIVE, this will require the addition of 'vglrun' at the start of your commands

* FSLeyes is required when inspecting FEAT/MELODIC ICA components for FSL-FIX


## [HCP pipelines](https://github.com/Washington-University/HCPpipelines)

* A commonly used series of neuroimaging pipelines built around FreeSurfer, FSL and wb_command

* Designed for HCP-like data, good for processing multi-band images

* Steps are explained [here](https://pubmed.ncbi.nlm.nih.gov/23668970/)

### BIDS App

The original HCP Pipeline does not take BIDS as an input, but there is a [BIDS App wrapper](https://github.com/bids-apps/HCPPipelines) to use the HCP Pipeline with data in the BIDS format

* TODO - Docker container on MASSIVE

