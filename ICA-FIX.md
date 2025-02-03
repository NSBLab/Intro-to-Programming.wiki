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

The red box shows your component on the brain, the green box shows its time-series, and the blue box shows its power spectra. You will use these features to decide how to label them. You can click on the items in the yellow box to change views of the brain. The purple box has a list of all of the components and their labels, you can see a different component by going clicking on them and you can add a label by double clicking on the white box of each component. When you do that a list of potential labels will appear, as shown in the image below. You can labels the as signal, unclassified noise, or a specific type of noise, but don't worry too much about identifying which type of noise your components are, just labelling them as either signal or unclassified noise is enough! 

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
![Screenshot 2024-09-13 145441](https://github.com/user-attachments/assets/1795819d-4c6a-45c6-a1f8-9ea333864077)

* Here are some examples of signal structures commonly seen in the data. Note that they often map onto known networks, such as visual and DMN.

![Screenshot 2025-02-04 093953](https://github.com/user-attachments/assets/d4f358e9-b252-4724-8524-05051337003a)
![Screenshot 2025-02-04 094127](https://github.com/user-attachments/assets/c90b79b9-3c66-4473-97cb-2cdd1326a105)
![Screenshot 2025-02-04 094351](https://github.com/user-attachments/assets/7ec04a0a-b196-45bd-a3a8-6c1ff90ec0f6)
![Screenshot 2025-02-04 100418](https://github.com/user-attachments/assets/7b5f379a-d18f-4265-bc09-e97fce06431a)


**Signs that something is noise:**

* Ring-like activity around the head

![Screenshot 2024-09-13 150036](https://github.com/user-attachments/assets/6c2e1c83-72fb-4fde-9219-c590eb74f96d)
![Screenshot 2024-09-13 150058](https://github.com/user-attachments/assets/3aa01d88-cd3a-42ed-a305-a093221cd9dd)
![Screenshot 2024-09-13 151204](https://github.com/user-attachments/assets/cb86dc53-a880-47dc-8162-a209282551c4)

* Unclustered activity

![Screenshot 2024-09-13 150205](https://github.com/user-attachments/assets/33f8206a-f273-44d8-ad47-b2218a472114)
![Screenshot 2024-09-13 150313](https://github.com/user-attachments/assets/19e2dbc8-07fb-48e2-9b85-9295f79a6476)

* Activity in a nice straight line

![Screenshot 2024-09-13 150233](https://github.com/user-attachments/assets/cc5c079b-ad52-4259-ab74-f496c39b5e68)
![Screenshot 2024-09-13 150617](https://github.com/user-attachments/assets/4d0a1f43-7357-42e0-aee8-5b43fa9a48f0)

* Acitivity not in grey matter

![Screenshot 2024-09-13 150658](https://github.com/user-attachments/assets/41e3cf22-9977-49fc-bde5-cd200d0591f9)
![Screenshot 2024-09-13 150505](https://github.com/user-attachments/assets/3c6831f4-087d-4ab0-ae52-94a4ed548b68)

* High frequency or very rythmic time series
![Screenshot 2024-09-13 151212](https://github.com/user-attachments/assets/92ebed99-ff28-492b-9881-33613ecb0f6d)
![Screenshot 2024-09-13 150023](https://github.com/user-attachments/assets/c1b71aa6-66b6-428f-8232-0caff2b58e97)
![Screenshot 2024-09-13 150902](https://github.com/user-attachments/assets/34291e96-b38c-49f0-8f3f-be3eac6a2350)
![Screenshot 2024-09-13 151327](https://github.com/user-attachments/assets/560cfb67-f97e-44bc-abf0-44e4837c402f)

* Spread-out, high or single peak power spectra
![Screenshot 2024-09-13 151454](https://github.com/user-attachments/assets/735f3f9d-5a2e-49bd-ab6f-cf41a3d409a5)
![Screenshot 2024-09-13 151552](https://github.com/user-attachments/assets/6bc3ebdb-7582-40b7-97ec-fa66b41dbd70)

After you have labelled all the components, you can save them by clicking **Save labels** (located in the purple box shown in fig1). You should save them as hand_labels.txt on the same folder as filtered_fun_data.ica

### 3rd step: Train the classifier:

You can do that by running `fix -t </full/path/to/output/> [-l] <full/path/to/subject/melodic/folder/sub1.ica> <full/path/to/subject/melodic/folder/sub2.ica>...`

### 4th step: Run FIX

Now you need to extract features from every subject, then automatically labels their components, and finally remove the 'bad' components. At this stage, you're going to need to choose a threashold for cleaning, we recommend trying a few, like 5, 10, 20, 30, 40, 50. The higher the number, the more aggressive FIX will be. You can also apply a highpass filter. If you do, we recommnd 2000.

Run the following commands in terminal:

`fix -f <full/path/to/subject/melodic/folder/subn.ica>`

`fix -c <full/path/to/subject/melodic/folder/subn.ica> </full/path/to/training/classifier.RData <threshold>`

`fix -a <full/path/to/subject/melodic/folder/subn.ica/fix4melview.txt> -m -h 2000`

### 5th step: Quality control:

Check the LOO results for false positives and false negative rates and manually check yor labels. You can do that through fsleyes, as shown above, or by looking at the html reports generated.
