# fMRIPrep
fMRIPrep is a powerful, freely available fMRI preprocessing pipeline.

You can activate it on _MASSIVE_ by calling `module load fmriprep`

An example of how to set out your script if you have pre-Freesurfered data and multiecho bold: 

[[https://github.com/BMHLab/Intro-to-Programming/wiki/images/fmriprep.png]] 

Hypothetically, all you really need is [BIDSified](https://bids-specification.readthedocs.io/en/stable/modality-specific-files/magnetic-resonance-imaging-data.html) data for fMRIPrep to work*.

You will need some BOLD data, and ideally some T1 data to register the bold data to. It is intended that fMRIPrep read your directory structure and the kinds of data you have available, and then change the processing steps to suit your particular circumstances. For example, perhaps you have Phase Difference and Magnitude Images in your fieldmap directories in one dataset, and Pepolar fieldmaps in another; the fMRIPrep process will adapt accordingly - and you will receive a boilerplate after the preprocessing which steps through what exactly fMRIPrep has done. 

*A special note here: just because this is how it is _intended_ to work, does not mean that you should treat fMRIPrep like a black box (as many others do!). If you set things out incorrectly and still get output (error free output does not necessarily mean that your results are appropriate!), you will not know that there has been an issue. fMRIPrep may also struggle with certain types of data. For example, fMRIPrep  (as of 07/2023) does not handle multiecho data very well by itself - and you will need to adapt the pipeline using the –me-output-echos flag and then run a script from the tedana website before proceeding with your preprocessing steps: [https://tedana.readthedocs.io/en/stable/faq.html](https://tedana.readthedocs.io/en/stable/faq.html).

fMRIPrep is always being updated. I highly recommend consulting the “What’s new” documentation to ensure that you are using the most up to date version prior to analyses: [https://fmriprep.org/en/stable/changes.html](https://fmriprep.org/en/stable/changes.html). 

Checking the output:

The good thing about fMRIPrep is that it will spit out an intuitive .html doc for your subjects following analyses. You should comb through these documents to ensure that there is nothing out of the ordinary. You should check that, in general, there are not any obvious discrepancies or errors in the:
- Brain mask and brain tissue segmentation of the T1w: just make sure the lines are in general tracing things correctly without going into the skull or space outside the head
- Spatial normalisation of the T1w ref to MNI: just make sure that the images are well aligned in the same space (hover your mouse over the image and it will toggle)
- Surface recon: just make sure the lines are in general tracing things correctly without going into the skull or space outside the head
- T2 map: just make sure the lines are in general tracing things correctly without going into the skull or space outside the head
- Alignment of functional and anatomical MRI data: just make sure the lines are in general tracing things correctly without going into the skull or space outside the head

You should also read through the boilerplate in the Methods section to ensure that it looks like fMRIPrep has executed steps that make sense for your data. For example, if you included fieldmap data for SDC, does fMRIPrep run SDC using that data (per what is desired?).

Finally, scroll to the bottom of the document - and make sure that there are no errors to report in the Errors section.

If you get stuck, it is definitely worth checking out NeuroStars and Github - there may be existing forums which can point you in the right direction.

And also have a look at [Nibabies](https://nibabies.readthedocs.io/en/latest/usage.html): fMRIprep for infant imaging data.

