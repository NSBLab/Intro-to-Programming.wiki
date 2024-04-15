_We suggest becoming proficient in the same language as your direct supervisor (start by choosing 1 language)_


<table>
  <tr>
   <td>
   </td>
   <td>
   <strong>Python</strong>
   </td>
   <td>
   <strong>MATLAB</strong>
   </td>
   <td>
   <strong>R</strong>
   </td>
  </tr>
  <tr>
   <td><strong>I’m stuck. I don’t know what to choose!</strong>
   </td>
   <td colspan="3" >In general, we suggest asking your supervisor what they use and start there. However, here are some other things to consider:
<ul>

<li>Python is <em>extremely</em> commonly used. If you see yourself as a  hobbyist and like to run personal projects, it is great to  learn Python. If you want any kind of ‘tech’ career, Python is an absolute must (and JavaScript, C#, Ruby etc. though Python makes it easier to learn these). In neuroimaging, a lot of newer libraries are being written in Python. 

<li>MATLAB is the most ‘specialist’ of the languages, as it was designed  for numerical computing and is mostly used in the science and engineering fields. In neuroimaging, a lot of the foundational libraries are written in Python. 

<li>If you are an honours student, you will need to use R for your coursework and so it might make sense to carry over what you learn for your data analysis and visualisations. It’s more specific than Python, as it has a strong focus on statistical models and wrangling/visualising  datasets. It is also used widely in industry and government because it’s free and simpler than Python. Most people really like RStudio (a graphical user interface (GUI) that is technically a separate entity from R) as well. Most people who used to use SPSS have now transitioned to R. R is the least commonly used in neuroimaging. 
</li>
</ul>
   </td>
  </tr>
  <tr>
   <td><strong>Principles and Philosophy</strong>
   </td>
   <td><a href="https://betterprogramming.pub/contemplating-the-zen-of-python-186722b833e5">Zen</a>
   </td>
   <td>The strengths of MATLAB include extensive data handling and graphics capabilities, and advanced algorithms. This includes fast numerics for linear algebra, a large number of domain-specific built-in functions and libraries (e.g., for statistics, optimization, image processing, neural networks), easy generation of various kinds of visualisations of your data and/or simulation results.
   </td>
   <td><a href="https://r4ds.had.co.nz/">R for Data Science</a> by Hadley Wickham
<p>
‘Just as a chemist learns how to clean test tubes and stock a lab, you’ll learn how to clean data and draw plots—and many other things besides. These are the skills that allow data science to happen, and here you will find the best practices for doing each of these things with R’.
   </td>
  </tr>
  <tr>
   <td><strong>Is it open-source</strong>
   </td>
   <td>Yes. Python is an open-source, general-purpose programming language run by a US not-for-profit called the ‘Python Software Foundation’.
   </td>
   <td>No. MATLAB is a <em>language</em> but it is also a proprietary <em>computing environmen</em>t (software).  It is owned by Mathworks and Monash provides access to all staff and students. Octave, Scilab, and Julia are open-source alternatives, but are less popular. 
   </td>
   <td>Yes. R and RStudio (a downloadable development environment/software that most people prefer to use when running R)  are open source developed by some friendly kiwis :)
   </td>
  </tr>
  <tr>
   <td><strong>Getting Started</strong>
   </td>
   <td>
<ol>

Option 1 - [Using Python on MASSIVE](https://github.com/BMHLab/Intro-to-Programming/wiki/Getting-Set-Up)

Option 2 - Download Python on your device

<li>1st  step - Download the language <a href="https://www.python.org/downloads/">here</a> 

<li>2nd step - choose your IDE (integrated development environment - software that you’ll use to interact with the code and run your code in). We recommend on of the following: 
<ul>
 
<li>PyCharm - freely available <a href="https://www.jetbrains.com/pycharm/download/#section=windows">here</a>
 
<li>Spyder - you can access through Anaconda - freely available <a href="https://www.anaconda.com/products/distribution">here</a> 
</li> 
</ul>
</li> 
</ol>
   </td>
   <td>
<ol>

<li><span style="text-decoration:underline;">Option 1 - MASSIVE</span> 
<ol>
 
<li>via GUI  
<ul>
  
<li>Login to MASSIVE desktop
  
<li>Go To Applications > General Scientific > MATLAB
<em>Alternatively</em> 
<ol>
 
<li>via Desktop  
<ul>
  
<li>Login to MASSIVE desktop
  
<li>Open terminal 
  
<li>Type <code>module load matlab/r2022b</code>
  
<li>Type <code>matlab &</code>
</li>  
</ul>
</li>  
</ol>

<li><span style="text-decoration:underline;">Option 2 - Download Matlab on your device</span>

<li>Available on the <a href="https://au.mathworks.com/academia/tah-portal/monash-university-30678256.html">mathworks website</a>  using your Monash account. See the <a href="https://www.monash.edu/esolutions/software/mathworks-register">Monash Software Catalogue</a> for more detailed instructions

<li>You will need approx 4GB available
</li>
</ul>
</li>
</ol>
</li>
</ol>
   </td>
   <td>
<ol>

<li>Use RStudio on MASSIVE

<li>Download R <strong>and </strong>R Studio 
<ol>
 
<li><a href="https://cran.r-project.org/bin/windows/base/">Download R-4.2.3 for Windows. The R-project for statistical computing.</a>
 
<li><a href="https://posit.co/download/rstudio-desktop/">RStudio Desktop - Posit</a>
</li> 
</ol>

<li>Use RStudio - R sits in the background without much influence
</li>
</ol>
   </td>
  </tr>
  <tr>
   <td><strong>Introduction: </strong>Introduction to variables,  loops, statements etc.
   </td>
   <td><a href="https://learning.edx.org/course/course-v1:edX+BCT-python+2T2022/home">Start with a simple self-paced course</a> (intro to variables and if statements) ~1 hour.
<ul>

<li>This will give you a very brief introduction to python and programming

<p>
Alternatively, try this intro to <a href="https://www.datacamp.com/courses/intro-to-python-for-data-science">Python for data science course</a> ~4 hours 
<ul>

<li>This covers a bit more, including functions, and an intro to stats in python

<p>
<a href="https://matplotlib.org/stable/tutorials/">Introduction to plotting and data visualisation in Python via Matplotlib</a>
<p>
Most other plotting tools (including ones listed below) are built upon Matplotlib, so these are important fundamentals
<p>
Or this more comprehensive course on <a href="https://pyforneuro.com">python for neuroscience</a>
<ul>

<li>This course does not include videos

<li>It covers basics from variables and loops, to data manipulation and statistics.

<li>It might be good to check it out to fill in the gaps in your knowledge
</li>
</ul>
For a more in depth course, you can do a [Machine Learning in Python course](https://www.fun-mooc.fr/en/courses/machine-learning-python-scikit-learn/) (~20-30h)
<li> this can be claimed as PD hours for PhD students!!!
</li>
</ul>
</li>
</ul>
</li>
</ul>
   </td>
   <td>
<ol>

<li><span style="text-decoration:underline;">Choose 1:</span> 
<ol>
 
<li>Start with introductory materials from MathWorks ~1hr: <a href="https://au.mathworks.com/help/matlab/learn_matlab/desktop.html">Get Started</a>
 
<li>Alternatively, <a href="https://matlabacademy.mathworks.com/details/matlab-onramp/gettingstarted">Mathworks has the same content presented with videos</a> ~1-2 hours
</li> 
</ol>

<li><span style="text-decoration:underline;">For a more technical introduction</span>, add on 1 of these: 
<ol>
 
<li><a href="https://www.youtube.com/playlist?list=PLCC064D27ED118884">1 hour YouTube course</a>
 
<li><a href="https://courseware.epfl.ch/courses/course-v1:EPFL+MatlabOctaveBeginners+2018/about"> Long format MOOC from EPFL</a>
</li> 
</ol>
</li> 
</ol>
   </td>
   <td>For loops and if statements:
<p>
<a href="https://www.dataquest.io/blog/control-structures-in-r-using-loops-and-if-else-statements/">How to Use If-Else Statements and Loops in R – Dataquest</a>
<p>
Functions
<p>
<a href="https://www.tutorialspoint.com/r/r_functions.htm">R - Functions</a> 
<p>
Intro to R:
<p>
<a href="https://cran.r-project.org/doc/manuals/r-release/R-intro.pdf">An Introduction to R</a> 
<p>
<a href="https://r4ds.had.co.nz/introduction.html">1 Introduction | R for Data Science</a> 
   </td>
  </tr>
  <tr>
   <td><strong>Applications in neuroimaging</strong>
   </td>
   <td>
<ol>

<li>Start here: <a href="https://carpentries-incubator.github.io/SDC-BIDS-IntroMRI/">Introduction to MRI in Python</a>

<li>Choose the following as needed: 
<ol>
 
<li><a href="https://carpentries-incubator.github.io/SDC-BIDS-dMRI/index.html">dMRI analysis in Python</a>
 
<li><a href="https://carpentries-incubator.github.io/SDC-BIDS-fMRI/">fMRI analysis in Python</a>
 
<li><a href="https://carpentries-incubator.github.io/SDC-BIDS-sMRI/">sMRI analysis in Python</a>
</li> 
</ol>

<li><a href="https://nilearn.github.io/dev/auto_examples/01_plotting/index.html">Plotting neuroimaging data via nilearn.plotting</a>, including plotting of: 
<ol>
 
<li>Volumetric data
 
<li>Surface data
 
<li>FC matrices
 
<li>fMRI carpet plots
</li> 
</ol>

<li><a href="https://miykael.github.io/nipype_tutorial/">MRI preprocessing pipelines in Python</a> (warning: more complex than previous resources)

<li><a href="https://brainspace.readthedocs.io/en/latest/python_doc/auto_examples/index.html">Gradient analyses in Python</a> (also includes examples for loading and plotting fMRI data and FC)
</li>
</ol>
   </td>
   <td>
<ol>

<li><a href="https://github.com/BMHLab/MATLAB-connectome-intro">Our lab’s introductory tutorial</a> to working with connectomes ~1 hour

<li><a href="https://sites.google.com/site/bctnet/network-based-statistic-toolbox">Network Based Statistic</a> (Brain Connectivity Toolbox) for analysing all edges

<li><a href="https://andysbrainbook.readthedocs.io/en/latest/SPM/SPM_Short_Course/SPM_fMRI_Intro.html">SPM</a> for fMRI analysis

<li><a href="https://brainspace.readthedocs.io/en/latest/pages/matlab_doc/index.html">Gradient analyses in MATLAB</a> (also includes examples for loading and plotting fMRI data and FC)
</li>
</ol>
   </td>
   <td>R is not commonly used in neuroimaging contexts - but there are packages out there (e.g. ROBEX for ‘robust brain extraction’) built on R. Here is a good walk through on using some R packages for neuroimaging analyses:
<p>
<a href="https://johnmuschelli.com/imaging_in_r/">Neuroimaging Analysis within R</a>
<p>
However, there is also FSLR - a wrapper of FSL for R (it is more common for FSL to be used outside of R)
<p>
<a href="https://journal.r-project.org/articles/RJ-2015-013/RJ-2015-013.pdf">https://journal.r-project.org/articles/RJ-2015-013/RJ-2015-013.pdf</a><span style="text-decoration:underline;"> </span>
<p>
Otherwise - R is great for cleaning dataframes with psychological data (e.g. Likert scale based depression instrument data)
<p>
<a href="https://learningstatisticswithr.com/book/">Learning statistics with R: A tutorial for psychology students and other beginners. (Version 0.6.1)</a>
<p>
<span style="text-decoration:underline;">https://towardsdatascience.com/data-cleaning-in-r-made-simple-1b77303b0b17</span>
   </td>
  </tr>
  <tr>
   <td>
   </td>
   <td colspan="3" ><strong>For further reading as you develop your skills</strong>
   </td>
  </tr>
  <tr>
   <td><strong>Advanced techniques</strong>
   </td>
   <td><a href="https://www.fun-mooc.fr/en/courses/machine-learning-python-scikit-learn/">Machine Learning in Python</a>
<ul>

<li>Semi-introductory course to Python with an emphasis on ML
</li>
</ul>
   </td>
   <td><a href="https://matlabacademy.mathworks.com/details/matlab-programming-techniques/mlpr">MATLAB Programming Techniques</a>
<p>
<a href="https://au.mathworks.com/matlabcentral/fileexchange/37976-numerical-computing-with-matlab">Numerical Computing</a>
<p>
<a href="https://undocumentedmatlab.com/articles">Undocumented tip and tricks</a>
   </td>
   <td><a href="https://www.r-bloggers.com/2022/02/beginners-guide-to-machine-learning-in-r-with-step-by-step-tutorial/">Beginner’s guide to machine learning in R (with step-by-step tutorial) | R-bloggers</a> 
   </td>
  </tr>
  <tr>
   <td><strong>Other notes</strong>
   </td>
   <td><a href="https://miykael.github.io/nipype_tutorial/notebooks/resources_python_cheat_sheet.html">Python Cheat Sheet</a>
<ul>

<li>Basic guide that covers types of variables, lists, dicts, functions, numpy, matplotlib, etc
</li>
</ul>
   </td>
   <td><a href="https://blogs.mathworks.com/">Blogs</a>/<a href="https://blogs.mathworks.com/pick/">Pick of the week</a>
<p>
<a href="https://www.youtube.com/channel/UCgdHSFcXvkN6O3NXvif0-pA">MATLAB on YouTube</a>
   </td>
   <td><a href="https://levelup.gitconnected.com/8-r-programming-tips-and-tricks-that-will-make-you-more-efficient-d3d6c33134e1">8 R Programming Tips and Tricks That Will Make You More Efficient | by Adejumo Ridwan Suleiman | Level Up Coding</a> 
   </td>
  </tr>
</table>

