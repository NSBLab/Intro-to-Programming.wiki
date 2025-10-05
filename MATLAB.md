# MATLAB
_Reproduced from [http://web.khu.ac.kr/~tskim/PM_2_3_Introduction%20to%20Matlab%202.pdf](http://web.khu.ac.kr/~tskim/PM_2_3_Introduction%20to%20Matlab%202.pdf)_

MATLAB is a high-performance programming environment for numerical and technical applications. The first version was written at the University of New Mexico in the 1970s. The “MATrix LABoratory” program was invented by Cleve Moler to provide a simple and interactive way to write programs using the Linpack and Eispack libraries of FORTRAN subroutines for matrix manipulation. MATLAB has since evolved to become an effective and powerful tool for programming, data visualisation and analysis, education, engineering and research. 

The strengths of MATLAB include extensive data handling and graphics capabilities, powerful programming tools and highly advanced algorithms. Although it specialises in numerical computation, MATLAB is also capable of performing symbolic computation by having an interface with Maple (a leading symbolic mathematics computing environment). Besides fast numerics for linear algebra and the availability of a large number of domainspecific built-in functions and libraries (e.g., for statistics, optimization, image processing, neural networks), another useful feature of MATLAB is its capability to easily generate various kinds of visualisations of your data and/or simulation results. 

For every MATLAB feature in general, and for graphics in particular, the usefulness of MATLAB is mainly based on the large number of built-in functions and libraries. The intention of this tutorial is not to provide a comprehensive coverage of all MATLAB features but rather to prepare you for your own exploration of its functionality.

# Getting Set Up (5 minutes)
## MATLAB on MASSIVE 
Option 1: via GUI
- Login to MASSIVE desktop
- Go To Applications > General Scientific > MATLAB

![MATLAB MASSIVE GUI](https://user-images.githubusercontent.com/98678665/229658097-7435cc12-8ff0-4859-9b15-22c8a2bff998.png)

Option 2: via command line
- Login to MASSIVE desktop
- Right click > Open in terminal
- Type `module load matlab/r2022b`
- Type `matlab &`

![MATLAB MASSIVE terminal](https://user-images.githubusercontent.com/98678665/229658260-4ef151da-b0ed-4748-9d32-9f3bf07345ed.png)

## MATLAB on your own computer
Follow the Monash Uni instructions here: [https://www.monash.edu/esolutions/software/mathworks-register](https://www.monash.edu/esolutions/software/mathworks-register) 

# Introduction
## [Get Started with MATLAB](https://au.mathworks.com/help/matlab/getting-started-with-matlab.html) (~30-60mins) 
This tutorial from MathWorks provides an introduction to the graphical user interface (GUI), matrices and arrays, text and characters, generating plots, and making functions and scripts - all the basics you need to get started reading and writing code. You should be very familiar with all the content covered in this short course. 

Alternatively, Mathworks has the [same content presented with videos](https://matlabacademy.mathworks.com/details/matlab-onramp/gettingstarted) ~1-2 hours

You should be very familiar with all the content covered in this tutorial. You should be able to generate and manipulate matrices, and make simple plots like these: 

![plot 1.0](https://au.mathworks.com/help/examples/matlab/win64/GS2DAnd3DPlotsExample_04.png)

## [The Basics of Plotting in MATLAB](https://projects.iq.harvard.edu/files/acmg/files/doc_gsf_matlab_plotting.pdf) (~10-20 mins)
A super short and concise tutorial to provide some introductions to plotting in 2-D and 3-D. Highly recommend!

You can have a look at the [MathWorks Graphics Intro page](https://au.mathworks.com/help/matlab/graphics.html) for some further details if you want. 

You should be very familiar with all the content covered in this tutorial. You should be able to generate multiple plots, and make more complex 3-D plots like these: 

![plot 2.0](https://au.mathworks.com/help/examples/matlab/win64/GS2DAnd3DPlotsExample_05.png)

## [Get Started with Data Analysis, Figures, and Brain Visualisations](https://github.com/BMHLab/MATLAB-connectome-intro) (~30-60 mins)
This tutorial from our labs provides an introduction to visualisaing data in MATLAB, including graphs, heatmaps, and 3-D interactive brain visualisations. It also shows how to install libraries from GitHub and NITRC and use of the MATLAB path. You can follow the course through the instructions in the README and the comments in `MATLAB_connectome_intro.m`. You should be very familiar with all the content covered in this short course. 

You should be used to working with matrices, importing and exporting data, and visualising data on brain surfaces like these: 

![plot 3.0](https://raw.githubusercontent.com/StuartJO/plotSurfaceROIBoundary/master/figures/Example1.png)

# Applications in Neuroimaging
## Freesurfer in MATLAB
- [FreeSurfer runtime in MATLAB](https://github.com/freesurfer/freesurfer/tree/dev/matlab): for reading many FreeSurfer file formats like `.annot` files (`read_annotation.m`), `.curv` (`read_curv.m`), etc.

## Brain Visualisations
- [plotSurfaceRoiBoundary](https://github.com/StuartJO/plotSurfaceROIBoundary): For visualisation of data on the brain surface
- [BMH_utils_matlab ](https://github.com/BMHLab/BMH_utils_matlab): Useful functions from the lab, including for brain data visualisation

## Using CIFTI Data
- [cifti-matlab](https://github.com/Washington-University/cifti-matlab): For reading [CIFTI data](https://mandymejia.com/2015/08/10/a-laymans-guide-to-working-with-cifti-files/) like `XXX.dscalar.nii` files.

## Using GIFTI Data
- [gifti](https://github.com/gllmflndn/gifti): For reading GIFTI data like `XXX.gii` files. 

# Other Useful Libraries
- [BMH_utils_matlab ](https://github.com/BMHLab/BMH_utils_matlab): Useful functions from the lab, including for brain data visualisation
- [toolbox-graph](https://github.com/gpeyre/matlab-toolboxes/tree/master/toolbox_graph): which contains the hekpful files `compute_mesh_laplacian.m` (related to eigenmodes) and `read_vtk.m` (for reading in surface files).
- [NBS](https://sites.google.com/site/bctnet/network-based-statistic-toolbox) (Brain Connectivity Toolbox) for analysing all subnetworks of edges
- [SPM](https://andysbrainbook.readthedocs.io/en/latest/SPM/SPM_Short_Course/SPM_fMRI_Intro.html) for fMRI analysis
- [Gradient based analyses](https://brainspace.readthedocs.io/en/latest/pages/matlab_doc/index.html), which also includes examples for loading and plotting fMRI data and FC

# Advanced Techniques
- You'll find some more advanced techniques on the MathWorks help pages, e.g. [data importing and analysis](https://au.mathworks.com/help/matlab/data-import-and-analysis.html), [debugging and testing](https://au.mathworks.com/help/matlab/software-development.html).
- A fantastic introduction to diverse aspects of computational neuroscience (including fMRI) from Mike Cohen [here](https://github.com/mikexcohen/EssentialsOfNeuroscienceWithMATLAB)
