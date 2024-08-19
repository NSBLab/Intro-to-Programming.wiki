# NSB Pipeline for Diffusion MRI

> The primary method for studying brain connectivity at the macroscale is **diffusion MRI**. As the name implies, diffusion MRI measures the diffusion of water molecules in the brain. In an unconstrained medium, water molecules show _isotropic_ diffusion, meaning that they have an equal probability of diffusing in any direction. When there are barriers to the movement of these molecules, their diffusion becomes _anisotropic_, which in this context means that they are more likely to diffuse in the direction running parallel to the barriers. 
> 
> In neural tissue, axons act as barriers to the diffusion of water molecules and cause the molecules to diffuse preferentially along an axis parallel to the trajectory of the fiber. In diffusion MRI, separate images are acquired to measure the magnitude of water diffusion in different directions oriented around a sphere. The magnitude and direction of water diffusion in any given spatial location (voxel) in the brain is then inferred through a model of the measured signal.
> 
>-- Alex Fornito, Andrew Zalesky, and Edward T Bullmore, [_Fundamentals of Brain Network Analysis_ §2.3.2](https://www.sciencedirect.com/science/article/abs/pii/B9780124079083000029) , 2016


Diffusion MRI is a multi-step procedure with several available options at each step. The total number of possible pipelines numbers well into the thousands, if not millions. For some discussion of the impact of diffusion MRI pipelines, see [here](https://www.sciencedirect.com/science/article/pii/S1053811920307382) or [here](https://direct.mit.edu/netn/article/7/4/1326/116174/Can-hubs-of-the-human-connectome-be-identified) (amongst others). 

Here, we outline the general procedure used by the lab for diffusion tractography of the data released from the Human Connectome Project. You can find all the scripts in the `dMRI` folder of the repo (in particular, `HCP_TRACT.sh`). Note that any given publication will have its individual MRI processing pipeline described in its Methods, and it may differ from what is described here. 

We use a lot of functionality from [MRtrix](https://www.mrtrix.org/documentation/). You can have a look at their documentation and tutorials (e.g. [Andy's Brain Book](https://andysbrainbook.readthedocs.io/en/latest/MRtrix/MRtrix_Introduction.html) or [Marlene Tahedl's BATMAN](https://osf.io/ht7zv)) too. 

## Step 1: Generate masks
- Obtains DW-MRI files and images, and generates masks
- Inputs: `.nii` dwi file with FSL bvec/bvals file OR `.nii` file with MRtrix `dwscheme` file OR `.mif` file

- Steps: 
	- Generate b0 images MRtrix's using `mrconvert` and/or `dwiextract`
	- Convert diffusion-weighted images to mask using MRtrix `dwi2mask` or bet
	- Optionally, create an ACT ([Anatomically Constrained Tractography](https://www.sciencedirect.com/science/article/pii/S1053811912005824)) image for using as a mask in tractography and SIFT using MRtrix `5ttgen` ("5-tissue-type" generator)

## Step 2: Generate the response function for CSD
- Estimate the response function coefficient for use in spherical deconvolution using MRtrix `dwi2response`

## Step 3: Generate tensors and runs CSD 
- Perform non-negativity constrained spherical deconvolution (estimate FODs) using MRtrix `dwi2fod`

## Step 4: Streamline generation 
- Generate streamlines (probabilistic or deterministic tractography i.e. iFOD2 or FACT) using MRtrix `tckgen`
	- Lots of commonly varied user-specified parameters here e.g. number of streamlines, seeding strategy, mask type, number of streamlines, max length

## Step 5: [SIFT](https://www.sciencedirect.com/science/article/pii/S1053811912011615?via%3Dihub) or [SIFT2](https://www.sciencedirect.com/science/article/pii/S1053811915005972) 
- Filter streamlines using MRtrix `tcksift` or `tcksift2`

## Step 6: Output connectomes
- Take streamlines from step 5; count, re-weight, and parcellate the streamlines as desired using MRtrix `tck2connectome`
