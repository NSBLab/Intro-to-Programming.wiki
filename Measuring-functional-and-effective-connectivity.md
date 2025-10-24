**NOTE: This page is unfinished, see the Evernote page instead**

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
  - [Accompanying MATLAB code](https://github.com/RikHenson/MultivarCon)