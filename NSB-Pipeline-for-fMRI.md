# NSB Pipeline for fMRI
1. BIDSify your data
2. fMRIPrep your data
	- Include fieldmaps or reverse phase-encoded images where possible
3. Melodic (FSL)
	- BBR is ideal
   	- Ensure many of the preprocessing steps that would have already been done by fMRIPrep is not run again by Melodic
4. ICA Fix
	- Train the model on a subset of your specific data rather than rely on the weights available
5. Quality Control
	- Look at your data and go through quality conrol metrics

- Notes on multiecho data: If your data are multi echo, you will need to run fMRIPrep on each echo separately using the `–me-output-echos` argument, and use tedana to denoise and combine the echos into one representation.
- Notes on multiband data: Ensure slice timing correction _is **off**_. Leaving this on can cause issues. We do not need slice timing if the TR is under 1 sec.



