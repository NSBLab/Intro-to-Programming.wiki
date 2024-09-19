# tedana

**tedana is a PYTHON BASED package used for preprocessing multi-echo (ME) fMRI data.**
Multi-echo data acquisitions involve collecting multiple 'snapshots' of the data per radio-frequency (RF) pulse (hence the term - multi-echo). Most fMRI acquisitions involve only one 'snapshot' per RF pulse.

There are two main benefits of ME acquisitions - both of which can be achieved using tedana.

**a) Data across echoes can be combined to create an 'optimum-combination' in which signal drop-out is minimised and signal is maximised**

In tedana, a weighted average is applied to combine echoes such that echoes occurring around the 30-60ms post RF pulse are given greater importance over echoes outside this range (given that that that echo range is known to strike a better balance between signal strength/drop-out and tissue contrast)

**b) One gains access to multi-echo independent component analysis based denoising**

Different tissue types are known to decay at different rates after an RF pulse - and because multiple measurements are taken in ME acquisitions, we can track signal decay. Typically, this is not done on each voxel independently - instead, voxels are clustered together into independent components - groups of voxels which behave similarly across the timeseries. Based on known decay rates and the decay rates observed, we can then infer probabilistically whether the voxel groups we are looking at are BOLD-like ('signal') or nuisance and thus not relevant for analyses. tedana can estimate which components are likely BOLD-like, and strip non-BOLD like components from the optimally combined data.

tedana works pretty well with fMRIPrep.

As of 19/09/24, one should run fMRIPrep with the --me-output-echos argument such that all echos are preprocessed individually (however, some operations, such as head motion correction, will be estimated using the first echo only, and then applied to all subsequent echos)
I tend to run my analyses by executing .py docs from the command line in bash. All one needs to do is run _import argparse_ and _from tedana import workflows_ in the .py doc - and import any other desired libraries (e.g. _import os_ to make directories), and then run tedana like so:

![image](https://github.com/user-attachments/assets/363f6a1b-5fa1-44c6-a217-a03a4a72e017)

![image](https://github.com/user-attachments/assets/b057c87a-eb77-45dd-8362-9b27eb6e9d7b)


**SPECIAL NOTES ON USEAGE:**

Unlike for other ICA based denoising methods, _tedana does not recommend smoothing any data prior to analyses_. This can cause issues with combining images. If you only have smoothed data, you can use the PAID method instead of the weighted average method described above - but this is not recommended.

I also prefer to provide my own mask to tedana - while a special mask (a 'good signal') mask will eventually be developed in the tedana workflow, an initial 'guess' mask is needed. The default behaviour is to implement Nilearn’s compute_epi_mask - but I have had some visual QC issues with this previously. fMRIPrep has done a lot of hard work estimating masks etc - why not leverage the work already done? I supply the mask made by fMRIPrep to tedana.

I turn off gscontrol because - at least for now - CSF + WM + GM signal regression tends to be preferred over global signal regression.

I also run with curvefit to estimate the decay rate - it is more computationally expensive, but is meant to be slightly better than performing a linear transform on the decay data before estimating the decay rate with a linear function.
