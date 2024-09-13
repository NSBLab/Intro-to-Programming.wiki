ICA-FIX is a great tool for removing noise from fMRI. Simmilarly to AROMA, it works by classyfying independent coponents of 4D fMRI data into 'good' or 'bad' and regressing out the 'bad' ones. Unlike AROMA, you build your own training set based on the structure of noise you may find in you particular dataset. This means that FIX should only be used if you have a large enough dataset, so you can spare a few subjects to use as a training set. It also means that you can train the model specifically to your data, so it might perform better than AROMA for different types of acqusition. For example, if you have multi-band data, 'bad' signals will look different to what AROMA is expecting, so you should use FIX to denoise. [Here](https://ftp.nmr.mgh.harvard.edu/pub/dist/freesurfer/tutorial_packages/centos6/fsl_507/doc/wiki/FIX.html) is a wiki page for FIX.

## Running FIX

On MASSIVE, start by loading fix by typing this in a terminal `module load fix`

### 1st step: Running ICA:

To start the process you should run Independent Component Analyses to extract the different features of you data.
* We recommend not specifying the numbers of components you want to run. 
* If you have data is already preprocessed, we also recommend adding the flag `--nobet` to not run brain extration again.

To run ICA, you can type the folowing example command on your terminal:
'melodic -i </ful/path/to/nifti/preprocessed/nifti/file.nii.gz> -o </full/path/to/output/dir/filtered_fun_data.ica> --nobet --report --Oall`

For more options type `melodic --help`

### 2nd step: Creating a trainning set:

There are few trainning sets available in the FIX directory, but these are based on different datasets and you should only use them if your data has the exact same acquisition parameters as the training set data. Otherwise, you need to create your own trainning set. This is the trickiest step! For this you need to hand label components into 'good' and 'bad' for at least 10 subjects. The best way to do this is to open the components in fsleyes melodic view using the following commands: `module load fsleyes` and `vglrun fsleyes -s melodic -ad </directory/with/melodic/output/filtered_func_data.ica>`

This should open a window that looks like this 
![melodic_temp](https://github.com/user-attachments/assets/5965e0d0-fa12-4a24-91d4-78d8f5bcc6fb)

The red box shows your component on the brain, the green box shows its time-series, and the blue box shows its power spectra. You will use these features to dcide how to label them. You can click on the items in the yellow box to change views of the brain. The purple box has a list of all of the components and their labels, you can see a different component by going clicking on them and you can add a label by double clicking on the white box of each component. When you do that a list of potential labels will appear, as shown in the image below. You can labels the as signal, unclassified noise, or a specific type of noise, but don't worry too much about identifying which type of noise your components are, just labelling them as either signal or unclassified noise is enough! 

There are a few resources you can use to help label these components. Here are two paper with some examples: [Griffanti et. al.](https://pubmed.ncbi.nlm.nih.gov/24657355/) and [Salimi-Khorshidi et. al.](https://pubmed.ncbi.nlm.nih.gov/24389422/). But there are lots of tutorials and other papers available. Here we outline a couple of examples and what to look for.

**Signs that something is a signal:**

* Big clusters of activity, a lot of the times they will be located in the DMN or in the visual cortex, but in general, true signal usually comes in clusters.
![Screenshot 2024-09-13 144842](https://github.com/user-attachments/assets/db99a253-b206-46a4-8940-6c7b5b8ad93a)
![Screenshot 2024-09-13 144429](https://github.com/user-attachments/assets/3080a799-8bf3-4ec6-ad4b-a8bfc1651c97)
![Screenshot 2024-09-13 144718](https://github.com/user-attachments/assets/3513c482-915f-4f3a-9e43-df22a14b5f45)
![Screenshot 2024-09-13 144813](https://github.com/user-attachments/assets/c6cd9cc0-df83-41ee-b55d-5985e3fabe7b)

* Sinosidal-like time series
![Screenshot 2024-09-13 144446](https://github.com/user-attachments/assets/d01a6298-b2be-4ac0-ad0b-ef740eb98326)
![Screenshot 2024-09-13 145303](https://github.com/user-attachments/assets/242e241a-2974-46db-8d40-99f78528f41d)

* Low power scpectra that looks something like this:
![Screenshot 2024-09-13 144454](https://github.com/user-attachments/assets/c1b4b74f-99e5-4340-b59f-6451796b871a)

The following power-spectra is another example from a signal component, but it's not as clear:
![Screenshot 2024-09-13 145441](https://github.com/user-attachments/assets/1795819d-4c6a-45c6-a1f8-9ea333864077)

**Signs that something is a noise:**
