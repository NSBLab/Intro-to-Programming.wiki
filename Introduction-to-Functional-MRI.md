This note overviews the fundamentals of fMRI, from physiology to analysis. It is not intended as an exhaustive list of all the classics and does not contain some of the seminal early studies. It provides recent overviews of the key issues and interested readers should consult the original references provided within these articles.

# General references
- [A lay video introduction](https://www.youtube.com/watch?v=Rb_mdzgw-Jc)
- [Video lectures on fMRI fundamentals by Rebecca Saxe](https://cbmm.mit.edu/fmri-bootcamp)
- [Some resources on what it's like to be scanned](http://www.maudsleybrc.nihr.ac.uk/research/precision-psychiatry/neuroimaging/taking-part/)
- [The Huettel et al. book is excellent](https://www.amazon.com/Functional-Magnetic-Resonance-Imaging-Second/dp/0878932860)
- [Another book focused on analysis is by Poldrack et al.](https://www.amazon.com/dp/0521517664/ref=pd_lpo_sbs_dp_ss_2?pf_rd_p=1944687642&pf_rd_s=lpo-top-stripe-1&pf_rd_t=201&pf_rd_i=0878932860&pf_rd_m=ATVPDKIKX0DER&pf_rd_r=XFXHYW53XC5K0KW9ZBN2)
- [A more technical treatment focused on SPM is provided by Friston et al. Here is a link to the free E-version of *Human Brain Function*](http://www.fil.ion.ucl.ac.uk/spm/doc/books/hbf2/)
- [A Coursera course by Wager and Lindquist (Part 1)](https://www.coursera.org/learn/functional-mri)
- [A Coursera course by Wager and Lindquist (Part 2)](https://www.coursera.org/learn/functional-mri-2)
- [A lot of great resources are available on the MRC CBU wiki](http://imaging.mrc-cbu.cam.ac.uk/imaging/CbuImaging)
- [The FSL course is excellent and slides can be found here](http://fsl.fmrib.ox.ac.uk/fslcourse/)
- [An NIH syllabus on fMRI (Main page)](https://fmrif.nimh.nih.gov/public/fmri-course/index_html)
- [An NIH syllabus on fMRI (Summer 2019)](https://fmrif.nimh.nih.gov/public/fmri-course/fmri-course-summer-2019)
- [List of resources for learning about fMRI](http://jonathanpeelle.net/mri-resources-for-beginners/)
- [An SPM course](http://www.sbirc.ed.ac.uk/cyril/SPM-course/SPM_course_2019.html)
- [Introductory lecture for fMRI](https://www.youtube.com/watch?v=RoKt_c08wxQ&feature=youtu.be)
- [A nice reading list as an intro to fMRI](https://www.jonathanpower.net/reading-series.html)
- [54 lectures on different aspects of imaging and cognitive neuroscience](https://www.youtube.com/watch?v=CEufxnvlUS0&list=PLP-_wD_jC1dPidULoDD86a_TSvc0bIQQj&index=1)
- [Nice intro to some basic aspects of MRI](https://miykael.github.io/nipype-beginner-s-guide/neuroimaging.html)
- [A great blog on various aspects of fMRI processing and analysis](https://www.andysbrainblog.com/videos)
- [Nice GitHub repo to help people understand the basis of fMRI signal through code](https://github.com/ofgulban/understanding_fMRI)
- [An edited book by M. Fillipi](https://link.springer.com/book/10.1007/978-1-4939-5611-1)
- [Good overview of physiology, physics, and analysis of fMRI](https://pubmed.ncbi.nlm.nih.gov/27432660/)
- [Guideline on how to read an fMRI paper](https://j0ns1m0ns.blogspot.com/2014/12/journalists-guide-to-fmri-papers.html)
- [Primer on the GLM for MRI](https://www.fmrib.ox.ac.uk/primers/appendices/glm.pdf)


# History of fMRI

This is a series of articles contributed as part of a NeuroImage special issue on 20 years of fMRI that provide great insights into historical developments and the basis of the signal:

| Author            | Journal    | Year | Title                                                                                       |
| ----------------- | ---------- | ---- | ------------------------------------------------------------------------------------------- |
| Bandettini et al. | NeuroImage | 2012 | [Overview of 20 years of fMRI research](http://dx.doi.org/10.1016/j.neuroimage.2012.04.026) |
| Bandettini et al. | NeuroImage | 2012 | [First fMRI experiment](http://dx.doi.org/10.1016/j.neuroimage.2011.10.044)                 |
| Kwong et al.      | NeuroImage | 2012 | [The first fMRI experiment](http://dx.doi.org/10.1016/j.neuroimage.2011.07.089)             |
| Ogawa et al.      | NeuroImage | 2012 | [Discovery of BOLD effect](http://dx.doi.org/10.1016/j.neuroimage.2012.01.091)              |
| Turner et al.     | NeuroImage | 2012 | [History of fMRI developments](http://dx.doi.org/10.1016/j.neuroimage.2011.07.074)          |
| Ugurbil et al.    | NeuroImage | 2012 | [First fMRI experiment](http://dx.doi.org/10.1016/j.neuroimage.2012.01.135)                 |



# Physiological basis of the BOLD signal

Some key articles from Logothetis, who pioneered studies of the neuronal basis of BOLD:
- [A list of physiological processes contributing to the fMRI signal](https://practicalfmri.blogspot.com.au/2014/12/concomitant-physiological-changes-as.html)
- [A list of possible physiological causes of group differences in fMRI](https://thewinnower.com/papers/concomitant-physiologic-changes-as-potential-confounds-for-bold-based-fmri-a-checklist)


Metabolic basis of the BOLD signal:

| Author                 | Journal              | Year | Title                                                                                                                                                                        |
| ---------------------- | -------------------- | ---- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Fox                    | NeuroImage           | 2012 | [The coupling controversy]([http://dx.doi.org/10.1016/j.neuroimage.2012.01.103](http://dx.doi.org/10.1016/j.neuroimage.2012.01.103))                                         |
| Raichle and Mintun     | Annu. Rev. Neurosci. | 2006 | [Brain Work and Brain Imaging]([http://dx.doi.org/10.1146/annurev.neuro.29.051605.112819](http://dx.doi.org/10.1146/annurev.neuro.29.051605.112819))                         |
| Hyder and Rothman      | NeuroImage           | 2012 | [Quantitative fMRI and oxidative neuroenergetics]([http://dx.doi.org/10.1016/j.neuroimage.2012.04.027](http://dx.doi.org/10.1016/j.neuroimage.2012.04.027))                  |
| Magistrett and Allaman | Neuron               | 2015 | [A Cellular Perspective on Brain Energy Metabolism and Functional Imaging]([http://dx.doi.org/10.1016/j.neuron.2015.03.035](http://dx.doi.org/10.1016/j.neuron.2015.03.035)) |


Modelling The HRF: BOLD measures neural activity convolved with a haemodynamic response function. The HRF is fundamental to all fMRI analysis and can be modelled in different ways. Most software packages issue a canonical shape, but it is useful to be aware of the various issues surrounding the HRF.

| Author         | Journal    | Year | Title                                                                                            |
| -------------- | ---------- | ---- | ------------------------------------------------------------------------------------------------ |
| Boynton et al. | NeuroImage | 2012 | [Linear systems analysis of the fMRI signal](http://dx.doi.org/10.1016/j.neuroimage.2012.01.082) |
| Buxton         | NeuroImage | 2012 | [Dynamic models of BOLD contrast](http://dx.doi.org/10.1016/j.neuroimage.2012.01.012)            |
| Aguirre et al. | NeuroImage | 1998 | [The Variability of Human, BOLD Hemodynamic Responses](https://doi.org/10.1006/nimg.1998.0369)   |


- [A list of physiological processes contributing to the fMRI signal](https://practicalfmri.blogspot.com.au/2014/12/concomitant-physiological-changes-as.html)
- [A list of possible physiological causes of group differences in fMRI](https://thewinnower.com/papers/concomitant-physiologic-changes-as-potential-confounds-for-bold-based-fmri-a-checklist)


# Experimental design for task fMRI

When doing task fMRI, experimental design is critical. At a general level, there is a distinction between block-design and event-related designs. There are also various combinations of both and other variants. These articles outline the basics. 
  
Overviews of different aspects of experimental design in fMRI: 

| Author             | Journal    | Year | Title                                                                                                                                                 |
| ------------------ | ---------- | ---- | ----------------------------------------------------------------------------------------------------------------------------------------------------- |
| Clark              | NeuroImage | 2012 | [A history of randomized task designs in fMRI](http://dx.doi.org/10.1016/j.neuroimage.2012.01.010)                                                    |
| Courtney           | NeuroImage | 2012 | [Development of orthogonal task designs in fMRI studies of higher cognition: The NIMH experience](http://dx.doi.org/10.1016/j.neuroimage.2012.01.007) |
| Huettel            | NeuroImage | 2012 | [Event-related fMRI in cognition](http://dx.doi.org/10.1016/j.neuroimage.2011.08.113)                                                                 |
| Liu                | NeuroImage | 2012 | [The development of event-related fMRI designs](http://dx.doi.org/10.1016/j.neuroimage.2011.10.008)                                                   |
| Petersen and Dubis | NeuroImage | 2012 | [The mixed block/event-related design](http://dx.doi.org/10.1016/j.neuroimage.2011.09.084)                                                            |
| Serences           | NeuroImage | 2004 | [A comparison of methods for characterizing the event-related BOLD timeseries in rapid fMRI](https://doi.org/10.1016/j.neuroimage.2003.12.021)        |


Design efficiency for event-related studies: [an SPM book chapter (Henson, Efficient Experimental Design for fMRI, in SPM by Karl Friston 978-0-12-372560-8)](https://www.mrc-cbu.cam.ac.uk/personal/rik.henson/personal/Henson_SPM_06_preprint.pdf)  and [their website](https://imaging.mrc-cbu.cam.ac.uk/imaging/DesignEfficiency)


Optimal task design for fMRI: Durnez et al, bioRxiv 2017, [Neurodesign: Optimal experimental designs for task fMRI](http://dx.doi.org/10.1101/119594)


# Processing and analysis

General Resources
- [Excellent set of video tutorials on various aspects of fMRI design and stats](http://mumfordbrainstats.tumblr.com/archive)
- [Some points on slice-timing correction](https://reproducibility.stanford.edu/slice-timing-correction-in-fmriprep-and-linear-modeling/)

Basic quality control
- [Excellent blog post on understanding image artifacts](https://practicalfmri.blogspot.com.au/2012/09/understanding-fmri-artifacts-contents.html)
- [A talk on fMRI QC](http://www.slideshare.net/chrisfilo1/quality-control-for-structural-and-functional-mri)
- [Some advice on checking for basic artifacts and data diagnostics are provided at the MRC CBU page](http://imaging.mrc-cbu.cam.ac.uk/imaging/AnalysisPrinciples)
- A useful overview of checking for data quality is provided in [this article](https://doi.org/10.1016/j.neuroimage.2016.08.009) (Power, NeuroImage 2017). Although it is focused on resting-state, many of the ideas can apply to task fMRI.

Overviews of the GLM
- Poline and Brett, NeuroImage 2012, [The general linear model and fMRI: Does love last forever?](http://dx.doi.org/10.1016/j.neuroimage.2012.01.133)

 Multiple comparison correction
- Overview of methods: Nichols, NeuroImage 2012, [Multiple testing corrections, nonparametric methods, and random field theory](http://dx.doi.org/10.1016/j.neuroimage.2012.04.014)
- Setting the primary threshold in cluster-based thresholding: Woo et al, NeuroImage 2014, [Cluster-extent based thresholding in fMRI analyses: pitfalls and recommendations](http://dx.doi.org/10.1016/j.neuroimage.2013.12.058)
- Problems with cluster-based thresholding:
    - [Paper](https://www.pnas.org/doi/full/10.1073/pnas.1602413113)
    - [Commentary from OHBM](http://www.ohbmbrainmappingblog.com/blog/keep-calm-and-scan-on)
    - [Commentary from Flandin and Friston](https://doi.org/10.1002/hbm.23839)
    - [Non-parametric FDR as an alternative to Randomize](https://github.com/mangstad/fdr_permutations)
- [Explanation of TFCE (implemented in FSL)](https://benediktehinger.de/blog/science/threshold-free-cluster-enhancement-explained/)


Voodoo correlations and circular inference

| Author              | Journal                           | Year | Title                                                                                                                        |
| ------------------- | --------------------------------- | ---- | ---------------------------------------------------------------------------------------------------------------------------- |
| Vul and Pashler     | NeuroImage                        | 2012 | [Voodoo and circularity errors](http://dx.doi.org/10.1016/j.neuroimage.2012.01.027)                                          |
| Kriegeskorte et al. | Nature Neuro                      | 2009 | [Circular analysis in systems neuroscience: the dangers of double dipping](http://www.nature.com/doifinder/10.1038/nn.2303)  |
| Kriegeskorte et al. | J Cereb Blood Flow and Metabolism | 2010 | [Everything you never wanted to know about circular analysis, but were afraid to ask](https://doi.org/10.1038/jcbfm.2010.86) |


Correlating activation with behaviour
- [Lebreton et al, Nature Human Behaviour 2019, Assessing inter-individual differences with task-related functional neuroimaging](https://www.nature.com/articles/s41562-019-0681-8)

ROI analysis
- [Guide and tools for ROI analysis](http://www.ohbmbrainmappingblog.com/blog/the-methods-circle-an-online-quest-for-more-online-resources-featuring-nitrc)

Batch scripting in SPM
- [SPM12 Matlab scripting tutorial](https://www.fmrwhy.com/2018/06/28/spm12-matlab-scripting-tutorial-1/)



# Interpreting activations

Interpreting activations with fMRI is not always straightforward, and some caveats should be borne in mind.

Issues with cognitive subtraction
- [Friston et al, NeuroImage 1996, The trouble with cognitive subtraction](https://doi.org/10.1006/nimg.1996.0033)

Reverse inference
- [Poldrack, TiCS 2006, Can cognitive processes be inferred from neuroimaging data?](https://doi.org/10.1016/j.tics.2005.12.004)
- [Hutzler, NeuroImage 2014, Reverse inference is not a fallacy per se: Cognitive processes can be inferred from functional imaging data](http://dx.doi.org/10.1016/j.neuroimage.2012.12.075)

Issues with group averages
- [Seghier and Price, TiCS 2018, Interpreting and Utilising Intersubject Variability in Brain Function](https://doi.org/10.1016/j.tics.2018.03.003)

# Resting-state fMRI

General overviews
- [Binder, NeuroIma 2012, Task-induced deactivation and the "resting" state](https://doi.org/10.1016/j.neuroimage.2011.09.026)
- [Biswal, NeuroImag 2012, Resting state fMRI: A personal history](https://doi.org/10.1016/j.neuroimage.2012.01.090)
- [Lowe, NeuroImage 2012, The emergence of doing “nothing” as a viable paradigm design](https://doi.org/10.1016/j.neuroimage.2012.01.014)
- [Snyder and Raichle, NeuroImage 2012, A brief history of the resting state: The Washington University perspective](http://dx.doi.org/10.1016/j.neuroimage.2012.01.044)

[OHBM blog post on considerations when performing a resting-state analysis](https://www.ohbmbrainmappingblog.com/blog/ohbm-ondemand-how-to-resting-state-fmri-analysis)
## Pre-processing
The problem of physiological noise
- [Cordes et al, Neuroardiol 2001, Frequencies Contributing to Functional Connectivity in the Cerebral Cortex in ‘‘Resting-state’’ Data](https://pubmed.ncbi.nlm.nih.gov/11498421/)
- [Birn et al, NeuroImage 2006, Separating respiratory-variation-related fluctuations from neuronal-activity-related fluctuations in fMRI](http://dx.doi.org/10.1016/j.neuroimage.2006.02.048)
- [Birn et al, HBM 2008, The Effect of Respiration Variations on Independent Component Analysis Results of Resting State Functional Connectivity](https://doi.org/10.1002/hbm.20577)

[A list of physiological processes contributing to the fMRI signal](https://practicalfmri.blogspot.com.au/2014/12/concomitant-physiological-changes-as.html)

Global signal correction
- [Fox & Raichle, Nature Reviews Neuroscience, 2007, Spontaneous Fluctuations in Brain Activity Observed with Functional Magnetic Resonance Imaging](https://doi.org/10.1038/nrn2201)
- [Fox et al., Journal of Neurophysiology, 2009, The Global Signal and Observed Anticorrelated Resting State Brain Networks](https://doi.org/10.1152/jn.90777.2008)
- [Glasser et al., NeuroImage, 2018, Using Temporal ICA to Selectively Remove Global Noise While Preserving Global Signal in Functional MRI Data](https://doi.org/10.1016/j.neuroimage.2018.04.076)
- [Murphy et al., NeuroImage, 2009, The Impact of Global Signal Regression on Resting State Correlations: Are Anti-Correlated Networks Introduced?](https://doi.org/10.1016/j.neuroimage.2008.09.036)
- [Murphy & Fox, NeuroImage, 2017, Towards a Consensus Regarding Global Signal Regression for Resting State Functional Connectivity MRI](https://doi.org/10.1016/j.neuroimage.2016.11.052)
- [Power et al., NeuroImage, 2017, Sources and Implications of Whole-Brain fMRI Signals in Humans](https://doi.org/10.1016/j.neuroimage.2016.09.038)
- [Power, NeuroImage, 2019, Temporal ICA Has Not Properly Separated Global fMRI Signals: A Comment on Glasser et al. (2018)](https://doi.org/10.1016/j.neuroimage.2018.12.051)
- [Saad et al., Brain Connectivity, 2012, Trouble at Rest: How Correlation Patterns and Group Differences Become Distorted After Global Signal Regression](https://doi.org/10.1089/brain.2012.0080)
- [Saad et al., Brain Connectivity, 2013, Correcting Brain-Wide Correlation Differences in Resting-State FMRI](https://doi.org/10.1089/brain.2013.0156)
- [Zhang & Northoff, Communications Biology, 2022, Beyond Noise to Function: Reframing the Global Brain Activity and Its Dynamic Topography](https://doi.org/10.1038/s42003-022-04297-6)
- [Aquino et al., NeuroImage, 2020, Identifying and removing widespread signal deflections from fMRI data: Rethinking the global signal regression problem](https://www.sciencedirect.com/science/article/pii/S1053811920301014)

Data-based physiological correction
- [Bezhadi et al, NeuroImage 2007, A component based noise correction method (CompCor) for BOLD and perfusion based fMRI](http://dx.doi.org/10.1016/j.neuroimage.2007.04.042)
- [Prium et al, NeuroImage 2015, ICA-AROMA](http://dx.doi.org/10.1016/j.neuroimage.2015.02.064)
- [Salimi-Khorshidi et al, NeuroImage 2014, Automatic denoising of functional MRI data: Combining independent component analysis and hierarchical fusion of classifiers](http://dx.doi.org/10.1016/j.neuroimage.2013.11.046)
## Head motion
First identification of the problem of micro-movements & commentaries
- [Power et al, NeuroImage 2012, Spurious but systematic correlations in functional connectivity MRI networks arise from subject motion](https://doi.org/10.1016/j.neuroimage.2011.10.018)
- [Carp, NeuroImage 2012, Optimizing the order of operations for movement scrubbing: Comment on Power et al.](http://dx.doi.org/10.1016/j.neuroimage.2011.12.061)
- [Power et al, NeuroImage 2012, Steps toward optimizing motion artifact removal in functional connectivity MRI; a reply to Carp](http://dx.doi.org/10.1016/j.neuroimage.2012.03.017)
- [Power et al, NeuroImage 2015, Recent progress and outstanding issues in motion correction in resting state fMRI](http://dx.doi.org/10.1016/j.neuroimage.2014.10.044)

[Source of head motion in fMRI](https://practicalfmri.blogspot.com.au/2017/04/major-sources-of-apparent-head-motion.html)

[Head motion and physiology in multi band fMRI](https://practicalfmri.blogspot.com.au/2016/10/respiratory-oscillations-in-epi-and-sms.html)

[Good review of issues and corrections](http://dx.doi.org/10.1016/j.neuroimage.2011.10.018)

Various comparisons of methods for addressing micro-movement problem
- [Satterthwaite et al., NeuroImage, 2013, An Improved Framework for Confound Regression and Filtering for Control of Motion Artifact in the Preprocessing of Resting-State Functional Connectivity Data](https://doi.org/10.1016/j.neuroimage.2012.08.052)
- [Satterthwaite et al., NeuroImage, 2012, Impact of In-Scanner Head Motion on Multiple Measures of Functional Connectivity: Relevance for Studies of Neurodevelopment in Youth](https://doi.org/10.1016/j.neuroimage.2011.12.063)
- [Satterthwaite et al., NeuroImage, 2013, Heterogeneous Impact of Motion on Fundamental Patterns of Developmental Changes in Functional Connectivity during Youth](https://doi.org/10.1016/j.neuroimage.2013.06.045)
- [Yan et al., NeuroImage, 2013, A Comprehensive Assessment of Regional Variation in the Impact of Head Micromovements on Functional Connectomics](https://doi.org/10.1016/j.neuroimage.2013.03.004)
- [Ciric et al., NeuroImage, 2017, Benchmarking of Participant-Level Confound Regression Strategies for the Control of Motion Artifact in Studies of Functional Connectivity](https://doi.org/10.1016/j.neuroimage.2017.03.020)
- [Parkes et al., NeuroImage, 2018, An Evaluation of the Efficacy, Reliability, and Sensitivity of Motion Correction Strategies for Resting-State Functional MRI](https://doi.org/10.1016/j.neuroimage.2017.12.073)
- [Pavlovich et al., 2025, Imaging Neuroscience, The efficacy of resting-state fMRI denoising pipelines for motion correction and behavioural prediction ](https://direct.mit.edu/imag/article/doi/10.1162/IMAG.a.97/131866/The-efficacy-of-resting-state-fMRI-denoising)
