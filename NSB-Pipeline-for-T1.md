# NSB Pipeline for T1
1. MRIQC
	- Run MRIQC at the individual level - quantifies various measures of SNR in a T1 according
	- Run MRIQC at the group level - identify outliers across these metrics
	- Run Alex Holmes’ MRIQC PCA - identify the participants who are outliers across the metrics altogether
	- Inspect the outlier data, remove if necessary
2. FreeSurfer recon
	- Run `recon-all`
3. FreeSurfer Euler function (a script for it can be found at `/projects/freesurfer_holmesQC/step1_autoQC/Step1c.euler.sh`)
	- Run the Freesurfer euler function to identify participants with an excessive number of holes in their reconstructed surface mesh. This is used to identify participants where Freesurfer reconstruction is poor.
	- Identify outliers in euler number
	- Inspect outliers and remove data if necessary
4. FreeSurfer recon inspection
	- Depending on the amount and novelty of the data (e.g. maybe the T1 is collected using unusual parameters such as 7T Tesla MP2RAGE), you may want to inspect all/some of the reconstructed data.
	- Inspect the data by loading the pial surfaces into Freesurfer along with the original anatomical data. If reconstruction was accurate, you should see that the tracings follow the grey/white matter boundaries in a predictable manner.

## Notes on MP2RAGE
In the MP2Rage sequence, two T1 measurements are taken at slightly different angles (typically ending in _inv1 and _inv2). These images are combined into one MP2RAGE image (a*_uni image). Combining images this way enhances grey and white matter tissue contrasts as the expense of increasing the image noise in CSF and air around the participants head. If we were to just pass the noisy uni image to Freesurfer, the algorithm would struggle to yield unbiased results because of the level of noise. We thus need to remove this noise using some method. Various methods are available:
* MP2Rage cleaning in SPM
* SUSAN in FSL
* Some github repositories claim to be able to automatically clean by introducing a scrubbing parameter

However, the best method of cleaning we have come across is the _presurfer_ package - this creates a series of masks based on the non-noisy, high contrast inv2 image using AFNI to get a map of the CSF and the air outside of the skull, which is then applied to the unified image (since it is in the same space), thereby cutting out areas affected by problematic noise. The end result of _presurfer_ is a skullstripped image - which the creators say is intended to be passed to Freesurfer for reconstruction. _However_, freesurfer requires a full head for accurate Talairach registration (you will also need intracranial volume estimation). Hence, we just use the full uni image once it has been noise scrubbed (includes brain and skull). 

## Notes on limbic reconstruction
Freesurfer has limbic reconstruction currently available (08/2023) - but we caution that this is still a work in progress. We hope that more research will become available on the accuracy of Freesurfer’s `sclimbic`. 