## [Introduction](https://surfer.nmr.mgh.harvard.edu/fswiki/FreeSurferWiki)

FreeSurfer is a software package for the analysis and visualization of structural and functional neuroimaging data from cross-sectional or longitudinal studies. It is developed by the [Laboratory for Computational Neuroimaging](https://www.martinos.org/lab/lcn) at the [Athinoula A. Martinos Center for Biomedical Imaging.](http://martinos.org/) FreeSurfer is the structural MRI analysis software of choice for the [Human Connectome Project.](https://github.com/Washington-University/Pipelines/wiki/v3.4.0-Release-Notes,-Installation,-and-Usage)

## General use
The [FS wiki](https://surfer.nmr.mgh.harvard.edu/fswiki) has many tutorials for the different commands in FreeSurfer. [Andy's Brain Book!](https://andysbrainbook.readthedocs.io/en/latest/FreeSurfer/FreeSurfer_Introduction.html) also has a good intro tutorial for FreeSurfer

Before you use FreeSurfer, you'll need to download a free license available [here](https://surfer.nmr.mgh.harvard.edu/registration.html)

### [Recon-all](https://surfer.nmr.mgh.harvard.edu/fswiki/recon-all)
The most important command is recon-all which manages the full cortical surface reconstruction pipeline

* This can be broken down into autorecon1, autorecon2, and autorecon3 depending on which stage of the pipeline you want to run (or re-run), but recon-all -all will run everything too

### [FreeView](https://surfer.nmr.mgh.harvard.edu/fswiki/FsTutorial/OutputData_freeview)

* Visualisation software for FreeSurfer surfaces and outputs
* On MASSIVE specifically, visualisation software will require the addition of ‘vglrun’ before any commands when using the [command line interface](https://open.win.ox.ac.uk/pages/fsl/fsleyes/fsleyes/userdoc/command_line.html)
*[Manual edits](https://surfer.nmr.mgh.harvard.edu/fswiki/FsTutorial/TroubleshootingData) to cortical surfaces can be conducted within FreeSurfer through the edit mode in FreeView