Functional connectivity can be measured either during rest or during a task. During rest, things are fairly straightforward - provided that we have adequately controlled for physiological noise, head motion etc (see “fMRI fundamentals” note), we can measure it using e.g., a correlation of fMRI signals.

During task its a little more complex. Typically we want to isolate the aspect of functional connectivity that is task-dependent. This can be done in different ways. This note outlines some of the issue in measuring functional connectivity under different circumstances.

# Electrophysiological concepts of functional coupling
Most of fMRI focuses on correlations in BOLD signals and stops there. If we really want to understand neuronal communication, we need to understand what is happening at the physiological level. This is best accessed with (invasive and non-invasive) electrophysiological recording techniques that have the spatial resolution required to measure neural activity at appropriate time scales (i.e., fMRI is too slow). These articles provide some overviews of current models of how neurons synchronise their activity. That is, they explain what we should be actually thinking about when considering communication in brain networks.
 
### Synchronisation and communication through coherence
- [Wolf Singer 2013 - Cortical dynamics revisited](https://doi.org/10.1016/j.tics.2013.09.006)
- [Wolf Singer 1999 - Neuronal Synchrony: A Versatile Code for the Definition of Relations?](https://doi.org/10.1016/S0896-6273(00)80821-1)
- [Pascal Fries 2005 - A mechanism for cognitive dynamics:
neuronal communication through
neuronal coherence](https://doi.org/10.1016/j.tics.2005.08.011)
- [Pascal Fries 2005 - Rhythms for Cognition:
Communication through Coherence](https://doi.org/10.1016/j.neuron.2015.09.034)

### Dominant coupling modes
- [Engel *et al.* 2013 - Intrinsic Coupling Modes: Multiscale Interactions
in Ongoing Brain Activity](https://doi.org/10.1016/j.neuron.2013.09.038)
- [Siegel *et al.* 2012 - Spectral fingerprints of large-scale
neuronal interactions](https://doi.org/10.1038/nrn3137)

### Cross-frequency coupling
- [Canolty and Knight 2010 - The functional role of cross-frequency
coupling](https://doi.org/10.1016/j.tics.2010.09.001)

### Neuronal oscillations
- [Gyorgy Buzsaki 2006 - Rhythms of the Brain](https://doi.org/10.1093/acprof:oso/9780195301069.001.0001)
- [Buzsaki and Draguhn 2004 - Neuronal Oscillations in Cortical Networks](https://doi.org/10.1126/science.1099745)
- [Buzsaki *et al.* 2013 - Scaling Brain Size, Keeping Timing:
Evolutionary Preservation of Brain Rhythms](https://doi.org/10.1016/j.neuron.2013.10.002)
- [Semedo *et al.* 2020 - Statistical methods for dissecting interactions between brain areas](https://doi.org/10.1016/j.conb.2020.09.009)

# General overviews
- [Karl Friston 1994 - Functional and Effective Connectivity
in Neuroimaging: A Synthesis](https://doi.org/10.1002/hbm.460020107)
- [Karl Friston 2011 - Functional and Effective Connectivity: A Review](https://doi.org/10.1089/brain.2011.0008)
- [Stephen Smith 2012 - The future of FMRI connectivity](https://doi.org/10.1016/j.neuroimage.2012.01.022)
- [Smith *et al.* 2010 - Network modelling methods for FMRI](https://doi.org/10.1016/j.neuroimage.2010.08.063)
  - Note: one limitation of the model architecture used in this article is that it is not small-world (contrary to the statements in the paper) - it lacks closed triangles and is thus not clustered.
- [Bastos and Schoffelen 2016 - A Tutorial Review of Functional
Connectivity Analysis Methods and
Their Interpretational Pitfalls](https://doi.org/10.3389/fnsys.2015.00175)
- [Basti *et al.* 2020 - Multi-dimensional connectivity: a conceptual and mathematical review](https://doi.org/10.1016/j.neuroimage.2020.117179)
  - [Accompanying MATLAB toolbox](https://github.com/RikHenson/MultivarCon)
- [Duff *et al.* 2018 - Disambiguating brain functional connectivity](https://doi.org/10.1016/j.neuroimage.2018.01.053)

# Measuring task-related FC

[Huang *et al.* 2024 - Connectivity analyses for task-based fMRI](https://doi.org/10.1016/j.plrev.2024.04.012)

### Psychophysiological interactions
- [Friston *et al.* 1997 - Psychophysiological and Modulatory Interactions in Neuroimaging](https://doi.org/10.1006/nimg.1997.0291)
- [Gitelman *et al.* 2003 - Modeling regional and psychophysiologic interactions in fMRI: the importance of hemodynamic deconvolution](https://doi.org/10.1016/s1053-8119(03)00058-2)
- [Notes and resources from FSL team (zip download)](https://github.com/user-attachments/files/23575870/Archive.zip)
- [McLaren *et al.* 2012 - A generalized form of context-dependent psychophysiological interactions (gPPI):
A comparison to standard approaches](https://doi.org/10.1016/j.neuroimage.2012.03.068)
- [Mumford Brain Stats video tutorial](https://youtu.be/L3iBhfEYEgE?si=uyw-8S2cq2CDptku)
- [Cisler *et al.* 2014 - A comparison of statistical methods for detecting context-modulated functional connectivity connectivity in fMRI](https://doi.org/10.1016/j.neuroimage.2013.09.018)
- [Fornito *et al.* 2012 - Competitive and cooperative dynamics of large-scale brain functional networks supporting recollection](https://doi.org/10.1073/pnas.1204185109)
  - [Accompanying MATLAB toolbox](https://www.nitrc.org/projects/cppi_toolbox)

### Beta series regression
- [Rissman *et al.* 2004 - Measuring functional connectivity during distinct stages of a cognitive task](https://doi.org/10.1016/j.neuroimage.2004.06.035)
- [Fornito *et al.* 2011 - General and Specific Functional Connectivity Disturbances in First-Episode Schizophrenia During Cognitive Control Performance](https://doi.org/10.1016/j.biopsych.2011.02.019)

[Activity flow toolbox](https://colelab.github.io/ActflowToolbox/)

# Effective connectivity
Functional connectivity is a statistical dependence between recorded brain signals (e.g., BOLD). Effective connectivity is the **influence** that one **neuronal** system exerts over another. Influence is highlighted because we are talking about causal interaction. Neuronal is highlighted because we are no longer concerned with the measured signals - we aim to infer the causal structure of interactions at the neuronal level. To do this, we need some mapping from neural activity to the measure signal; e.g., from neuronal dynamics to BOLD.

Dynamic causal modelling (DCM) is the best-developed framework for measuring effective connectivity. Below are some key articles. This is not an exhaustive list as DCM is currently not widely used in the lab (this will likely change in future), but this is a start anyway.

### General considerations
- [Karl Friston 2009 - Causal Modelling and Brain Connectivity in Functional Magnetic Resonance Imaging](https://doi.org/10.1371/journal.pbio.1000033)
- [Friston *et al.* 2012 - Analysing connectivity with Granger causality and dynamic causal modelling](https://doi.org/10.1016/j.conb.2012.11.010)

### Key methodological papers
- [Friston *et al.* 2003 - Dynamic causal modelling](https://doi.org/10.1016/s1053-8119(03)00202-7)
- [Stephan *et al.* 2010 - Ten simple rules for dynamic causal modeling](https://doi.org/10.1016/j.neuroimage.2009.11.015)
- [Li *et al.* 2011 - Generalised filtering and stochastic DCM for fMRI](https://doi.org/10.1016/j.neuroimage.2011.01.085)
- [Seghier and Friston 2013 - Network discovery with large DCMs](https://doi.org/10.1016/j.neuroimage.2012.12.005)
- [Friston *et al.* 2011 - Network discovery with DCM](https://doi.org/10.1016/j.neuroimage.2010.12.039)
- [Zeidman *et al.* 2019 - A guide to group effective connectivity analysis, part 1: First level analysis with DCM for fMRI](https://doi.org/10.1016/j.neuroimage.2019.06.031)