# tedana

**tedana is a PYTHON BASED package used for preprocessing multi-echo (ME) fMRI data.**
Multi-echo data acquisitions involve collecting multiple 'snapshots' of the data per radio-frequency (RF) pulse (hence the term - multi-echo). Most fMRI acquisitions involve only one 'snapshot' per RF pulse.

There are two main benefits of ME acquisitions - both of which can be achieved using tedana.
**a) Data across echoes can be combined to create an 'optimum-combination' in which signal drop-out is minimised and signal is maximised**

In tedana, a weighted average is applied to combine echoes such that echoes occurring around the 30-60ms post RF pulse are given greater importance over echoes outside this range (given that that that echo range is associated with better data)

**b) One gains access to multi-echo independent component analysis based denoising**

Different tissue types are known to decay at different rates after an RF pulse - and because multiple measurements are taken in ME acquisitions, we can track decay rates between areas (typically, voxels clustered together into independent components - groups of voxels which behave similarly across the timeseries). Based on known decay rates and the decay rates observed, we can then infer probabilistically whether the voxel groups we are looking at are BOLD-like ('signal') or a nuisance and thus not relevant for analyses. tedana can achieve this as well.

tedana works pretty well with fMRIPrep.
As of 19/09/24, one should run fMRIPrep with the --me-output-echos argument such that all echos are preprocessed individually (however, some operations, such as head motion correction, will be estimated using the first echo only, and then applied to all subsequent echos)
I tend to run my analyses by executing .py docs from the command line in bash. All one needs to do is run import argparse and from tedana import workflows - and import any other desired libraries (e.g. import os to make directories), and then run the preprocessing as follows:

![image](https://github.com/user-attachments/assets/363f6a1b-5fa1-44c6-a217-a03a4a72e017)

![image](https://github.com/user-attachments/assets/b057c87a-eb77-45dd-8362-9b27eb6e9d7b)

