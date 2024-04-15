After you have carried out your pre-processing and denoising, or, if you are trying to decided which denoising strategy will provide the best quality functional connectivity data, you can run the steps given below. And after have run MRI-QC on your data, and excluded any subjects that have large artefacts, we can dig a little deeper and look at more subtle sources of noise, as well as the impact our chosen preprocessing pipeline, and any additional denoising strategies such as ICA, Tedana or Global Signal Regression (GSR).

## Head Motion exclusion

If you have run fmriprep on your data, you should have a file that contains a variable known as framewise displacement (FD). For each subject, you should have a FD timeseries equal to the number of volumes. FD is usually defined as the sum of the absolute temporal derivatives of the six motion parameters, following conversion of rotational parameters to distances by computing the arc length displacement on the surface of a sphere with radius 50 mm  or above (FD_power). The formula for calculating FD is below (you usually don't need to worry too much about this, as fmriprep has already calculated this for you):

![Screenshot 2024-04-15 142452](https://github.com/BMHLab/Intro-to-Programming/assets/89367888/2ee3498d-a862-4644-ba5d-939dc43cecc5)

where d denotes translation distances {x,y,z}, and r denotes rotation angles {α,β,γ}.  For each participant, a single (scalar) estimate of overall motion, the mean FD, can be calculated by simple taking the average of the FD time series. This variable index the amount of head motion during a scan, and some rules can be used to exclude scans which have above a certain threshold of movement. Note there are slightly different ways to calculate mean FD (FD_Power vs. FD_Jenk) which can result in values that are highly correlated but differ in magnitude.  [Parkes et al (2019](https://pubmed.ncbi.nlm.nih.gov/29278773/)) outline two sets of criteria based on Jenk's method of calculating FD.

* Lenient 
	* Any scan which has a mean FD (mFD) > 0.55mm is excluded
* Stringent  (scans are excluded if any of the below criteria are met) 
	* mean FD > 0.25 mm
	* more than 20% of the FDs were above 0.2 mm
	* if any FDs were greater than 5 mm

These are guidelines and can be modified according to your sample. For instance, if you are working in a very high head motion sample, such as in paediatric populations, you may want to be more lenient so you don't have to exclude a large number of scans.

Here is some example R (Alex F should also be able to provide Matlab code) code to apply these criteria to your own data:

``
#Read in FD files
list <- list.files("~/path/to/framewise/displacement/data", 
                   pattern = c("*Framewise*"), recursive = T, full.names = T)

#define output file
output <- matrix(nrow=length(list), ncol = 5)

for (s in 1:length(list)) {
fd <- read.table(list[[s]])
colnames(fd) <- "fd"

meanFD <- round(mean(fd),3)
output[s,] <- c(mean, 
                mean > .55, 
                mean > 0.25, 
                (sum(fd>0.2)/length(fd))>.20, 
                any(fd>5))
}

colnames(output) <- c("mean_fd", "lenient_mean_exclude", "stringent_mean_exclude", 
                          "percent_exclude", "large_spike_exclude")
write.table(output, "output/fd_exclude.txt") # this will output a file with subjects as rows and exclusion criteria as columns, and a 1 for any element which meets the exclusion criteria.
``

NOTE: If you are using multi-band data, you will need to downsample the FD timeseries if you want to directly apply the criteria above. E.g (the below matlab script, which also calls this function: 

``
function fd = GetFDJenk_multiband(mov, TR, k, stopband, head)

	% This function computes framewise displacement according to the Jenkinson method. 
    % The FD at a given timepoint is traditionally computed as the
    % difference in head position at time i and time i-1. This code allows
    % one to set the delay, so FD can be computed as the difference in head
    % position between time i and time i-k. This is useful for dealing with
    % multiband data, where the motion traces should be filtered and FD
    % computed over longer delays to allow more interpretable motion
    % estimates, as described in Power et al. (2019) NeuroImage, 116041.
    %
    % Note that here we use the Jenkinson et al. formulation of FD, whereas
    % the Power article uses his own formualtion. The two are highly
    % correlated.
	%
	% ------
	% INPUTS
	% ------
	% mov       - an N x 6 matrix containing 6 movement parameters and where 
    %             N = length of the time series.
    % TR        - TR of scan in seconds
	% k         - TR difference for computing displacement. For e.g., if 
    %             k=3, the position at each timepoint will be compared to 
    %             the position at the timepoint 3 TRs prior. Should ideally 
    %             be set so the effective TR is 2 < k*TR < 3. Default is
    %             k=3. Note: k=1 returns standard FD estimate.
    % stopband  - vector of 2 numbers representing the cut-off frequencies
    %             for the stopband. Frequencies in this band will be
    %             filtered out. Default = [0.2 0.5], as suggested by Power
    %             et al. If no filtering is desired, set stopband = [].
    % head      - head radius (in mm). Default = 80mm, as in Yan/FSL.
    %
	% -------
	% OUTPUTS
	% -------
	% fd        - N-1 length vector representing the total framewise
	%           displacement. There will be k zeros at the start of the
	%           vector.
    %
    % Calls additional function GetTMat.m
	%
    % Original FD code:
	% Linden Parkes & Ben Fulcher, Brain & Mental Health Laboratory, 2016
    %
    % Updated to to handle multiband data:
    % Linden Parkes, Tribikram Thapa, & Alex Fornito 2020
	% =====================================================================
    
    
    % ---------------------------------------------------------------------
    % Set defaults
    % ---------------------------------------------------------------------
    
    fprintf(1,'Computing Jenkinson''s framewise displacement...');
    
    % set defaults
    if nargin < 3
        k=3;
        stopband = [0.2 0.5];
        head = 80;
    elseif nargin<4  
        stopband = [0.2 0.5];
        head = 80;
    elseif nargin<5
        head = 80;
    end
    
    % ---------------------------------------------------------------------
    % Detrend and filter motion parameters
    % ---------------------------------------------------------------------
    
    if ~isempty(stopband)
        % construct temporal filter
        nyq = (1/TR)/2;                     %  nyquist
        Wn = stopband./nyq;                 %  cutoff frequencies
        order = 10;                         %  controls steepness of filter roll-off. Set to same value as in Power et al.
        [B, A] = butter(order,Wn,'stop');   %  construct filter

        % detrend and filter motion parameters
        mov = detrend(mov,'linear');
        mov = filtfilt(B, A, mov);
    else
        % detrend only if no filter desired
        mov = detrend(mov,'linear');
    end
    
    % ---------------------------------------------------------------------
    % Get FD
    % ---------------------------------------------------------------------
    
    % number of time points
    N = size(mov,1);

    % initialise fd variable.
    fd = zeros(N,1);

    % start at volume 2
    for i = k+1:N % loop from k+1 (e.g., if k = 1, loop runs 2:N as per original code)

    	% rigid body transform mat from time point i
    	T = GetTMat(mov(i,:));

    	% rigid body transform mat from time point i-k
    	T_k = GetTMat(mov(i-k,:)); 

    	Y = T * inv(T_k) - eye(size(T));

    	A = Y(1:3,1:3);
    	b = Y(1:3,4);

    	x = mov(i,1); y = mov(i,2); z = mov(i,3);
    	m = b + A * [x; y; z];

    	% store in i slot. e.g., for k=1, fd(1) = displacement difference betwen timepoint 2 and timepoint 1
    	fd(i) = sqrt(1/5 * head^2 * trace(A'*A) + m'*m);
    end
    	
    fprintf(1,' done\n');
``

## Carpet Plots

Carpet plots are becoming an increasingly popular way to visualize subject-level fMRI scan quality. The plot visualizes a matrix of color-coded signal intensities, in which rows represent voxels and columns represent time. The order in which these voxels are displayed has a major effect on the visual interpretation of carpet plots. Please see these two papers for more details:
- [Identifying and removing widespread signal deflections from fMRI data: Rethinking the global signal regression problem](https://www.sciencedirect.com/science/article/pii/S1053811920301014?via%3Dihub)
- [A simple but useful way to assess fMRI scan qualities](https://www.sciencedirect.com/science/article/abs/pii/S1053811916303871)

What am I looking for?

What you are looking for is large sections of high (white) or low (black) values, known as wide-spread signal deflections (WSD), more details on what causes WSDs can be found [here](https://www.sciencedirect.com/science/article/pii/S1053811920301014?via%3Dihub). These are assumed to be indicators of noise and need to be removed or controlled for where possible. Here is an example of a scan where there are large WSDs:

![Screenshot 2024-04-15 143123](https://github.com/BMHLab/Intro-to-Programming/assets/89367888/75414eb5-d789-459b-8e0c-b791b11b9c46)

Here is an example where WSDs are not obvious at all:

![Screenshot 2024-04-15 143130](https://github.com/BMHLab/Intro-to-Programming/assets/89367888/5efb740c-4f95-43a2-973d-9e1b9cb70595)

It is good to look at carpet plots before and after you have applied any preprocessing, to see if your chosen preprocessing strategy had reduced WSDs. An important thing to think about when making and looking at carpet plots is how the voxels are ordered along the Y-axis. Most of the time, these voxels are ordered randomly. You can also order these voxels based on correlation strength to the global signal, or using a clustering technique. Looking at these different orderings can reveal WSDs that are not always visible when viewing carpet plots with random ordering. To see how these ordering methods impact carpet plots, have explore on [this page made by Kevin Aquino](https://bmhlab.github.io/DiCER_results/CAM/general_report.html). 

Here is an example of carpet plots before and after some preprocessing and denoising have been applied. Cluster ordering of voxels has been used here to highlight WSDs:

![Screenshot 2024-04-15 143515](https://github.com/BMHLab/Intro-to-Programming/assets/89367888/95798959-6b40-48bf-9ed3-849f2b418fb9)

Note that it is still unclear which WSDs represent noise and which do not. Some are clearly tied to head motion whereas others have unknown origins. This paper by the HCP team suggests that some may be of neurophysiological interest:
https://pubmed.ncbi.nlm.nih.gov/29753843/
And see also the subsequent debate:
https://pubmed.ncbi.nlm.nih.gov/30849529/
https://pubmed.ncbi.nlm.nih.gov/31026516/

So, don't assume that all WSDs should be removed for adequately clean data. If using a technique such as DiCER, one strategy might involve being as unaggressive as possible, while ensuring that QC metrics (discussed below) are on par or better than GSR.

### How do I make them for my own data?

There are some tools already available for making carpet plots:

* [CarpetplotR](https://github.com/sidchop/carpetplotR)  - Bash command line-based tool. Allows for random, global signal and cluster ordering. 

Simple download and usage of carpetplotR (see git repo above for more details and trouble shooting):

```
wget  https://raw.githubusercontent.com/sidchop/carpetplotR/main/carpetplotR.R

Rscript  carpetplotR.R -f fmri_file.nii.gz
```

See also:
* [Dicer](https://github.com/BMHLab/DiCER)

* [VisualQC](https://raamana.github.io/visualqc/) - Python

## Check ROI coverage

Sometimes, due to the acquisition parameters of functional MRI scans, certain parts of the the brain do not have adequate signal coverage. Often these are ares of the orbito-frontal cortex, temporal pole or cerebellum. Here is an example of an fMRI image with low signal in frontal and temporal areas: 

![Screenshot 2024-04-15 143730](https://github.com/BMHLab/Intro-to-Programming/assets/89367888/97e4745f-f21a-431a-9de7-0399e5291ae9)

As a side note,  It is not obvious that low-signal == poor signal, but it is seems reasonable to assume that the signal from these areas may contain more noise, and as such, it may be best to exclude these regions. There are a few different  ways to quantify which ROIS to exclude. The  matlab code below will identify problem scans and problem regions that have low overlap based on user set percentages (see comments in code). 

Note that the zeroIntensity threshold in the script below will need to be adapted to different datasets. One way is to plot all regional time series and see what the average values fluctuate around. Pick a low value that should preserve the regional time series and exclude background voxels.

```
% This script will check the extent of overlap between each roi in a parcellation 
% and the epi data. It then identifies potentially problematic rois or subjects
% depending on whether a roi has more than a certain proportion of voxels
% with "zero" intensity. The proportion of voxels and the intensity
% threhsold for a "zero" voxel" are chosen by the user. Note that the
% overlap is only checked for the first image in the timeseries


% path where read.m and write.m functions are (in Linden's prepro package)
addpath /projects/kg98/Michelle/script/rs-fMRI/rs-fMRI-master/func/:

% base directory where all subject directories are
baseDir = '/home/mlamblin/kg98/Michelle/PROJECTS/VSC/derivatives/'; 

% load subject IDs
subs = dir([baseDir,'sub*']);
%subs(1).name = 'sub-020'; % single subject for testing

% name of parcellation file
parcName = 'HCPMMP1ANDfslatlas20_NativeAnat.nii';

% name of fMRI time series (must be coregistered to freesurfer t1)
funcName = 'fst1_epireg_mean_func_unsmoothed.nii';

% number of nodes in parcellation
nNodes = 380;

% intensity below which values are treated as zero
zeroIntensity = 1000;

% proportion of voxels in a ROI that have intensity < zeroIntensity for ROI
% to be identified as a problem.
propThr = .30;

% print summary figs of problems
printFig = 1;

problemRois = cell(nNodes,1);

for i = 3:length(subs)
    tic;
    
    % input file names
    parcFile = [baseDir,subs(i).name,'/anat/parcellations/',parcName];
    funcFile =  [baseDir,subs(i).name,'/func/rest/prepro.feat/',funcName];
    
    if exist([funcFile])
    
    % unzip if zipped
    if exist([funcFile,'.gz'])
        gunzip([funcFile,'.gz']);
    end
    
    if exist([parcFile,'.gz'])
        gunzip([parcFile,'.gz']);
    end
    
    % read in
    [hParc, parc] = read(parcFile);
    [hFunc, func] = read(funcFile);
    
    % zip files
    gzip(funcFile);
    gzip(parcFile);
    
    % get unique rois
    rois = unique(parc);
    rois = rois(find(rois));
    
    cnt=1;
    
    % for each roi
    for j = 1:length(rois)
        
        % get voxels of roi in func data
        roiInds = find(parc==rois(j));
        roiVals = func(roiInds);
        
        % determine proportion of zero voxels
        zeroProp = length(find(roiVals<zeroIntensity))/length(roiVals);
        
        % store results
        if zeroProp > propThr
            problemRois{j,1} = [problemRois{j,1} str2num(subs(i).name(end-2:end))];
            problemSubj{i,1}(cnt,1) = rois(j);
            cnt=cnt+1;
        end
        
    end
    
    fprintf('Subject %d of %d done \n',i,length(subs)); toc;
    
    else
        fprintf([subs(i).name,' does not have a valid time series file \n']);
    end
end

% print summary figs
if printFig == 1

    for i = 1:length(problemRois)
        problemRoisVec(i) = length(problemRois{i});
    end

    for i = 1:length(problemSubj)
        problemSubjVec(i) = length(problemSubj{i});
    end

    figure;
    bar(problemRoisVec);
    title('Problem ROIs');

    figure;
    bar(problemSubjVec);
    title('Problem Subjects');
    
end

```

Another method, which may provide a slightly more objective cut-offs is to calculate each region’s mean BOLD signal across the all scans. Sort these values from largest to smallest, and identify the ‘elbow’ of this distribution using the pairwise differences. This method is outline in [Brown et al. 2019](https://www.sciencedirect.com/science/article/pii/S0896627319307433?via%3Dihub) (see supplement). Here is some example R  code to implement this method:

```
#Identify low signal ROIS

all_timeseries <- list.files(path = "/path/to/timeseries/files", 
                            pattern = "*.txt", 
                            recursive = TRUE,
                            full.names = T)

#compute mean ROI intensity acoess all scans (one value per ROI) 
means <-   rowMeans(read.table(all_timeseries[1]))
for (s in 2:length(all_timeseries)) {
  temp <-   rowMeans(read.table(all_timeseries[s]))
  means <- cbind(means, temp)
}
roi_means <- as.data.frame(rowMeans(means))
roi_means[,2] <- c(1:dim(roi_means)[1])    #add a index to track the original ordering
#sort 
roi_means <- roi_means[order(roi_means$`rowMeans(means)`, decreasing = T),]

#calculate pairwise difference (pwd)
pwd <- data.frame(matrix(ncol = 1, nrow = dim(roi_means)[1]-1)) 
x <- 1 
y <- 2
for (i in 1:dim(roi_means)[1]) {
  pwd[i,] <- roi_means[x,1] - roi_means[y,1]
  x <- x + 1
  y <- y + 1
}

largest_pwd <- which.max(abs(na.omit(unlist(pwd))))
elbow <- roi_means[largest_pwd, 2]

##Visalise elbow
png(filename = paste0('low_singal_ROIs.png'))
boxplot(roi_means[1]) 
abline(h=roi_means[largest_pwd, 1], col="red", lty=2, lwd =2) 
dev.off()

#if you have ROI labels (e.g. atlas_labels.csv, this will output the list of ROIs which can be excluded
index <- as.integer(row.names(which(roi_means[1]<roi_means[largest_pwd, 1], arr.ind = T)))
atlas <- read.table("atlas_labels.csv", sep = ",")
roi <- as.character(atlas$V2[index])
low_signal_rois <- cbind(roi, index)
write.table(low_signal_rois, 'low_singal_ROIs.txt',
            col.names = F, quote = F, row.names = F)
```

Here is an example out put from the code above, where the red line signifies the largest drop in signal, and the regions below this line may be exclude:

![Screenshot 2024-04-15 144019](https://github.com/BMHLab/Intro-to-Programming/assets/89367888/31bdb4de-703f-423b-8680-a76b53a1e325)

Based on the plot above, here is a visualisation of the ROIs that were excluded, overlaid on the mean fmri scan, across all subjects:

![Screenshot 2024-04-15 144031](https://github.com/BMHLab/Intro-to-Programming/assets/89367888/5c73f164-bf06-4337-9d89-c1994bed66e2)

Another method is explained [here](https://github.com/NSBLab/individualised_parc_psychosis/blob/main/utils_lib/calc_ROI_exc.m). This is very similar to the Brwn et. al method. We also find the 'elbow; of the distribution and use it as the cut-off point, but this is done separatelly for every subject, instead of across all the scans.

## Examine derivatives such as functional connectivity matrices 

In addition to examining scan quality, before and after preprocessing it is also good to visualize the final derivatives on which you will be running your analyses. For instance, if you are doing whole-brain atlas-based connectivity analysis, you should plot the connectivity matrices for each scan, before and after denoising.  

Once you have extracted your timeseries, you can read them into your analysis software of choice for further analysis. As we mentioned at the start of this section, functional connectivity matrices (FC matrices; sometimes known as functional connectomes) are often calculated from time series for further analysis.  FC matrices can also be good indicators of scan quality. Here is some example R code to generate FC matrices both as a .png  image to examine, as well as a .txt table for analysis:

```
library(pheatmap)
library(RColorBrewer)

#read in timeseries
ts_list <- list.files(path = "/path/to/timeseries/", 
                        pattern = "*.txt", 
                        recursive = TRUE,
                        full.names = T)

#read in list of subject ids (optional)
subjid <- read.table('subject_ids.txt')

breaksList = seq(-1, 1, by = 0.1) #set upper and lower limits of plot

color = colorRampPalette(rev(RColorBrewer::brewer.pal(n = 11, name = "RdBu")))(length(breaksList)) # Defines the vector of colors for the legend (it has to be of the same lenght of breaksList)

#for each subject, read in timeseires, compute correlatiom matrix, write out correlation matrix, and a .png plot of connectivity. 
for (s in 1:length(ts_list)) {

ts <- as.matrix(read.table(ts_list[[s]], header = F))
conmat <- cor(t(ts)) 
write.table(round(conmat,3), 
paste0(subjid[s],"_conmat.txt"), 
               row.names = F, 
               col.names = F,
               quote = F)
  
 png(filename = paste0(subjid[s],"_conmat.png"))
 print(pheatmap::pheatmap(conmat, treeheight_row = 0, treeheight_col = 0,
                      main = subjid[s], 
                      cluster_rows=FALSE, 
                      cluster_cols=FALSE, 
                      breaks = breaksList, 
                        color = color))
dev.off()
}
```

For example, here is the functional connectivity matrix of a scan before and after GSR has been applied:

![Screenshot 2024-04-15 144605](https://github.com/BMHLab/Intro-to-Programming/assets/89367888/2831d69b-dec8-4228-b62a-9ab06ad00fbb)

### What am I looking for in terms of quality?

What you are looking for here will depend on the type of analysis you are running. For instance, if you are doing whole-brain atlas-based connectivity analysis, you should expect to see a higher correlation within resting-state networks. While there is no ground truth here, we should really see some structure in these matrices, like the ones shown above. If there is no or very little structure, such as the matrix shown below, then there might be an issue with scan quality, or the denoising used. 

![Screenshot 2024-04-15 144823](https://github.com/BMHLab/Intro-to-Programming/assets/89367888/5f943520-c68c-46b6-a7e4-c15df1d4e695)

Likewise, if you are seeing very high correlations across most regions, you might also want to investigate further.

![Screenshot 2024-04-15 144832](https://github.com/BMHLab/Intro-to-Programming/assets/89367888/4aeb110a-e5fd-4712-8372-11f890e62f50)

Sometimes, you may find that you can see noise within the correlation structure of these matrices, which might imply that your denoising procedures have not worked correctly, or that you have re-introduced noise into your scan at some point.

![Screenshot 2024-04-15 144844](https://github.com/BMHLab/Intro-to-Programming/assets/89367888/f99dab08-02b4-4977-8465-94c569e64d1a)

The trick is to look at the theory and what is known about the data you are examining. If you are looking at seed-based correlations, do the subject-level seed-to-brain correlation match with what is know about anatomy and function in those networks? Likewise, if you're examining whole-brain resting-state networks connectivity, can you see a resting-state network correlation structure within each subjects data? These are difficult questions, as we do not have ground-truth as to what correctly denoised FC matrices should look like, but I hope the above examples have given you a few guidelines as to what they should not look like. 

It can also be useful to look at an average functional connectivity matrix,  across all subjects. This is especially useful for comparing the impact of different preprocessing and denoising methods. 

## Examine the association between derivatives and QC metrics

A very useful set of metrics for assessing fMRI data quality are known as QC-FC metrics. These metrics look at the correlations between measures of quality (such as mean Frame-wise Displacement) and functional connectivity. Ideally,  there should be a low correlation between mean Frame-wise Displacement (a proxy for head motion) and functional connectivity values. For a more detailed discussion on QC-FC metrics, see [Parkes et al (2019) ](https://pubmed.ncbi.nlm.nih.gov/29278773/)and [Cric et al (2018)](https://www.nature.com/articles/s41596-018-0065-y?WT.feed_name=subjects_magnetic-resonance-imaging) - the Ciric paper come with some code you can use as well, although, I provide similar R code below. 

FD-FC Correlation
First, we can assess the correlation between each subjects connectivity value (Pearson's r) and mean FD, at each edge. Here is some code which reads in a vector of mean FD values, and each subjects connectivity matrix, and calculates this FD-FC correlation, and outputs a .png file. 

```
#read mean fd
mean_fd <- read.table('meanFD.txt') # read in meanFD (one value per subject)

#read all FC mats into 3D array
FC_mats <- list.files(path = "path/to/fc/mats", 
                          pattern = "*.txt", 
                          recursive = TRUE,
                          full.names = T)

parc <- length(read.table(FC_mats[1]) #number of parcels in the brain atlas used to extract timeseires (i.e. number of rows/cols in FC matric) 

#Setup empty 3D array (x- and y-axis = regions, z-axis= subjects)
all_FCmats <- array(numeric(),dim = c(parc,parc, length(FC_mats))
        
for (s in 1:length(FC_mats)){
    all_FCmats[ , , s] <-  as.matrix(read.table(FC_mats[s]))
}

#compute correlation between meanFD and connectivity at each edge. 

C <- array(numeric(),c(parc,parc))
for (e in 1:parc) { 
  for (i in 1:parc) {
    C[e, i] <- cor(all_FCmat[e, i, ], mean_fd)
  }
}
C[is.na(C)] <- 0

#save FD-FC matrix
write.table(round(C,3), 'FD_FC_matrix.txt', 
            row.names = F, 
            col.names = F,
            quote = F)

#print FD-FC matrix png

library(RColorBrewer)
breaks = seq(-1,1, 0.1)
colours = colorRampPalette(c("navy", "white", "firebrick3"))(20)
png(filename = 'FD_FC_mat.png')
library(pheatmap)
pheatmap(C, cluster_rows=FALSE, cluster_cols=FALSE,
                   main = "FC-FD", breaks = breaks,
                   color = colours)
dev.off()
```

The above code will create an FD-FC matrix for evaluation. Here are some example of FD-FC matrices using data from different stages of denoising:

![Screenshot 2024-04-15 145029](https://github.com/BMHLab/Intro-to-Programming/assets/89367888/2c6b4f0f-aaa8-4e86-ae01-70cd0556a0af)

In the above matrices, each element represents the strength of correlation between connectivity values at the edge, and each subjects mean FD. Accordingly, red colours mean that the higher the FC values, the higher the mean FD, and blue values mean the opposite. Ideally, we want to reduce correlations between FC and mean FD, in either direction. As you can see from the plots above, the correlations generally get weaker with each denoising step - although, the final step which in this case was Global Signal Regression, may be inducing some negative correlations. A more objective way to compare the above plots would be to visualise the distribution of values (only using the upper triangles of the matrices, as they are symmetric), for example, using box plots: 

```
library(ggplot2)
fd_fc <- as.data.frame(c(C[upper.tri(C)]))

ggplot(data = fd_fc, aes(x="", y=`c(C[upper.tri(C)])`)) + 
  geom_boxplot() +
  ylab('FC-FD correlation') +
  ylim(-1,1) +
  ggtitle("FC-FD distribution")
```

![Screenshot 2024-04-15 145040](https://github.com/BMHLab/Intro-to-Programming/assets/89367888/a4a45070-cff4-44a0-a9d1-12c5624f3bba)

FD-FC-Distance Correlation
We can also examine the extent to which FD–FC correlations are dependent on the Euclidean distance between the centroids of any pair of regions. The presence of head-motion artificially increases correlations between regions that are closer, and decreases correlation between regions that are further part. Therefore, if there is no or minimal impact of head-motion on FC, we should not see any pattern of correlation between distance and FD-FC correlations.  For instance, have a look at this FD-FC-Distance plot from Parkers et al: 

![Screenshot 2024-04-15 145057](https://github.com/BMHLab/Intro-to-Programming/assets/89367888/ba430381-3553-4fef-af9f-3f08b14e76e3)

As we can see, there is a clear trend for higher correlations between FD and FC at shorter distances, and lower  correlations at longer distances. Now here is an example where a particular denoising strategy has substantially reduced this association (which is what we hope to see):

![Screenshot 2024-04-15 145102](https://github.com/BMHLab/Intro-to-Programming/assets/89367888/a2aa4b43-8233-4870-89d8-b594d4146a07)

If you do now have the centroid coordinates for the atlas you are using, you can use FSL (fslstats) to get centroid/COG coordinates from .nii atlas or use the R code below: 
```
library(neurobase)
atlas <- readNIfTI2('path/to/atlas.nii')
message('Calulating center of gravity (COG) for each ROI in the atlas image.')
#get voxel coordinates
cog <- matrix(nrow=length(unique(atlas[atlas>0])), ncol = 3)
for (s in 1:length(unique(atlas[atlas>0]))){
  temp <- atlas
  temp[temp!=s] <- NA
  cog[s,] <-  neurobase::cog(temp,)
}
#vox to MNI
for (c in 1:dim(cog)[1]){
cog[c,] <- oro.nifti::translateCoordinate(cog[c,],nim=atlas)
}
cog <- round(cog, 0)
write.table(cog, paste0('/atlas_centroids.txt'),
            col.names = F, quote = F, row.names = F)
```

Below is some R code to make FD-FC-Distance plots similar to the ones above:

```
library(ggplot2)
library(bio3d)
dist <- read.table(opt$cog, header = F) #load centroid coords
xyz.dist <- dist.xyz(dist)  #calculate euclidian distance between each pair of centroids
distance <- xyz.dist[upper.tri(xyz.dist)]
fc_fd <- read.table(opt$fdfc, header = F)
fc_fd <- fc_fd[upper.tri(fc_fd)] 
xy <- cbind(distance,fc_fd)

message('Making FC-FC distance plots')
ggplot(as.data.frame(xy), aes(x=distance, y=fc_fd)) + 
  geom_point(alpha=0.3)+
#  ggtitle("fix_gsr") + 
  stat_summary_bin(fun="mean", bins=20,
                   color='orange', size=2, geom='point') +
  stat_summary_bin(fun.data = mean_sdl, bins=20,
                   color='orange', size=0.5) + ylim(-1,1)

ggsave(filename = paste0(opt$out,'/group/FD_FC_dist.png'), 
       device = "png",
       width = 7, 
       height = 5)
```
Example output:

![Screenshot 2024-04-15 145115](https://github.com/BMHLab/Intro-to-Programming/assets/89367888/2205776d-b552-49eb-be46-11376b31954a)

## Subject to subject FC correlations

A useful final check to conduct is to examine the subject to subject correlation, between the vectorised FC values for each subject. This allows us to identify subjects/scans where FC values do not correlate with other subjects/scans, or potentially highly correlated clusters of subjects.  Here is an example of such a subject by subject correlation matrix for s study with 80 subjects: 

![Screenshot 2024-04-15 145134](https://github.com/BMHLab/Intro-to-Programming/assets/89367888/885f507a-5b13-4ff9-8319-54610fbb5585)

We can see that there is at-least one subject where their FC values are weakly correlated with all other subjects. It might be worth examining this subject more closely (e.g. look at the FC matrix, carpet plot, FD values). It can also be informative to make these plots before and after applying your denoising strategies. For instance, here is the same sample from above, this time after some more denoising: 

![Screenshot 2024-04-15 145151](https://github.com/BMHLab/Intro-to-Programming/assets/89367888/9f5a3405-64ba-4ad9-afb9-cd61f0e4f576)

As we can see, the subject no longer 'sticks out' and most subjects are moderately correlated. 
