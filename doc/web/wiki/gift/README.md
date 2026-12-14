# Group ICA/IVA of fMRI Toolbox (GIFT) Manual
### The GIFT Documentation Team

![](./Fig/F1.jpg)
![](./Fig/F2.jpg)

1	TABLE OF CONTENTS
2	Introduction	5
2.1	What is GIFT?	5
2.2	Why ICA On fMRI data?	5
2.3	Why Group ICA?	5
3	Getting Started With GIFT	8
3.1	Installing GIFT	8
3.2	Installing Example Subjects	8
3.3	HTML Help Manual	8
3.4	New Features	8
3.5	GIFT Updates	9
3.6	Things to do before configuring the analysis	9
3.6.1	Compiling MEX files	9
3.6.2	Memory Requirements	10
3.6.3	Organizing data	10
3.6.4	Defaults	10
3.7	Spatial Templates	11
3.8	Menus	12
3.9	Analysis Functions	15
3.9.1	Setup ICA  Analysis	15
3.9.2	Run Analysis	25
3.9.3	Analysis Info	27
3.10	Visualization methods	29
3.10.1	Display GUI	29
3.10.2	Subject Component Explorer	32
3.10.3	Orthogonal Explorer	34
3.10.4	Composite Viewer	35
3.11	Sorting Components	36
3.11.1	Temporal Sorting	36
3.11.2	Spatial Sorting	41
3.12	Utilities	44
3.12.1	Generate Mask	45
3.12.2	Remove Component (s)	46
3.12.3	Temporal Sorting	49
3.12.4	Stats On Beta Weights	49
3.12.5	SPM Stats	51
3.12.6	Spatial-temporal Regression	51
3.12.7	Write Taliarach Table	52
3.12.8	Component Labeler	52
3.12.9	Ascii To SPM.mat	53
3.12.10	Event Average	53
3.12.11	Calculate Stats	54
3.12.12	Spectral Group Compare	54
3.12.13	Single Trial Amplitudes	55
3.12.14	Z-shift	56
3.12.15	Percent Variance	56
3.13	Toolboxes	57
3.13.1	ICASSO	57
3.13.2	Mancovan	59
3.13.3	Temporal dFNC	75
3.13.4	Spatial dFNC	84
3.13.5	Noise cloud	88
3.14	Batch Script	89
3.14.1	Analysis	89
3.14.2	Display	94
3.14.3	Stats On Beta Weights	95
3.14.4	Mancovan	96
3.14.5	Temporal dFNC	97
3.15	GICA Command line	98
3.16	Output files naming	98
3.17	Source Based Morphometry	99
3.17.1	SBM Stats	100
3.18	Independent Vector Analysis	101
3.19	Display Tools	103
3.19.1	Image Viewer	103
3.19.2	Component Viewer	106
3.19.3	Network Summary	107
4	Process Involved In Group ICA	111
4.1	Data Reduction (PCA)	111
4.2	Independent Component analysis	111
4.2.1	Infomax	112
4.2.2	Fast ICA	112
4.2.3	JADE OPAC	112
4.2.4	SIMBEC	113
4.2.5	AMUSE	113
4.2.6	ERICA	113
4.2.7	EVD	113
4.2.8	Constrained ICA (Spatial)	114
4.2.9	GIG-ICA	114
4.2.10	Real-valued ICA-EBM	114
4.2.11	Real-valued ICA-ERBM	114
4.3	Back-reconstruction	115
4.4	Scaling Components	115
4.5	Group Stats	115
5	Bibliography	115
6	Appendix	120
6.1	Experimental Paradigms	120
6.2	Defaults	120
6.3	Options Window	123
6.4	Defaults GUI	125
6.5	Regular Expressions	125
6.6	Interactive Figure Window	126
6.7	GIFT Startup	127

2	INTRODUCTION

This manual is divided mainly into three chapters. Motivation for using the group ICA of fMRI Toolbox (GIFT) is discussed in this chapter. In Chapter 3, quick start to the toolbox is discussed. Chapter 4 focusses on the process involved in group ICA. In Section 3.17, Source Based Morphometry is discussed. A brief discussion is given on Independent Vector Analysis (IVA) in Section 3.18.

2.1	WHAT IS GIFT?

GIFT is an application developed in MATLAB that enables group inferences from fMRI data using Independent Component Analysis (ICA). A detailed explanation of ICA is explained in the next section. GIFT is used to run both single subject and single session analysis as well as group analysis. Toolbox is thoroughly tested and works on MATLAB R2008a and higher.

2.2	WHY ICA ON FMRI DATA?

Functional Magnetic Resonance Imaging (fMRI) is a modality for studying the brain function. fMRI techniques use Blood Oxygenation Level Dependent (BOLD) signal as a measure for detecting the neural activity. Since fMRI uses an indirect measure of neural activity, mathematical models are needed to analyze the data. Many fMRI experiments use a block design in which the subject is instructed to perform experimental and control tasks in an alternating sequence of 20-40 second blocks. The resulting activity is recorded for each volume element (voxel) of the brain. Based on events of the experimental task and knowing shape of the haemodynamic response, a reference function is constructed. Model based techniques such as SPM (Statistical Parameteric Mapping, 1991) use this reference function to separate the signals of interest and the signals not of interest. A general method is necessary which does not depend on the prior information of the experiment or task. In this respect, a statistical technique called Independent Component Analysis (ICA) (M. J. McKneown, Scott Makeig, Greg G. Brown, Tzyy-Ping Jung, Sandra S. Kindermann, Anthony J. Bell and Terrence J. Sejnowski, 1998) is proposed that allows the extraction of signals of interest and not of interest without any prior information about the task. Thus ICA analysis could reveal characteristics of the brain function that cannot be modeled due to lack of prior information. Independent Component Analysis (ICA) is a method of blind source signal separation i.e., ICA allows one to extract or “unmix” unknown source signals which are linearly mixed together (Figure 2.1). For fMRI data, temporal and spatial ICA are possible, but spatial ICA is by far the most common approach. The GIFT implements spatial ICA of fMRI data. In the current version, option is provided to do temporal ICA. In spatial ICA, spatially independent brain sources or components are calculated from fMRI data. Figure 2.2 shows a component extracted from the fMRI data. For a complete description of this experiment please see Appendix 6.1.

2.3	WHY GROUP ICA?

ICA has been successfully applied to single subject and single session analyses. Group analysis of fMRI is important to study specific conditions within or between groups of subjects. It is not clear how ICA can be applied on a group of subjects as different individuals in the group will have different time courses. In (V.D. Calhoun, T. Adali, G.D. Pearlson, and J.J. Pekar, 2001), a model was proposed to extend ICA to group studies. The GIFT contains an implementation of ICA for analyzing the fMRI data. Specifically, the GIFT implements both analysis and display tools, each using standard input and output file types (Analyze or Nifti format). There are three main stages to Group ICA; Data Compression, ICA, and Back Reconstruction (V.D. Calhoun, T. Adali, G.D. Pearlson, and J.J. Pekar, 2001). The outputs from these stages are multiple time courses. Each time course has an image map associated with it. A detailed explanation of the process involved in group ICA is discussed in the Chapter 4.

![](./Fig/F3.jpg)
Figure 2.1: Unknown source signals (top row) are determined from mixed signals (bottom row).



![](./Fig/F4.jpg)
Figure 2.2: A component consists of a spatial map and a timecourse


3	GETTING STARTED WITH GIFT

The source code and the example subjects fMRI data need to be installed. These are available on project web page (http://mialab.mrn.org/software/gift/index.html). Also available on this web page are posters on GIFT at the conferences like Society of Biological Psychiatry and Human Brain Mapping. The mailing list is: icatb-discuss@lists.sourceforge.net. Please send comments and bug reports to: vcalhoun@unm.edu or srachakonda@mrn.org.

3.1	INSTALLING GIFT

Unzip the file GroupICATv4.0b.zip and copy the folder GroupICATv4.0b onto your local machine. Add GIFT directories to the MATLAB search path or run the gift.m file to automatically add GIFT directories. The GIFT path by default will be set at the bottom of the MATLAB path. You can create gift_startup.m (Appendix 6.7) file for setting the path according to your needs. After the GIFT path is set, GIFT toolbox (Figure 3.2) opens in a new figure window. There is also an option to run group ICA using a batch script (Section 3.14.1). Batch script is very useful for running large data-sets.

Note:
•	GIFT toolbox can also be invoked by using the statement groupica and clicking on the fMRI button (Figure 3.1) or by typing groupica fmri at the MATLAB command window.
•	If you have downloaded an older version of GIFT, make sure that there is only one version on path at a time.
3.2	INSTALLING EXAMPLE SUBJECTS

Download the example_subjects.zip file and unzip into an appropriate directory. Included in this file are three subjects pre-processed fMRI data from a visuomotor task (See (V.D. Calhoun, T. Adali, G.D. Pearlson, and J.J. Pekar, 2001) for a complete description of the task). Whole brain and single slice data (for rapid testing) are provided. More information on the task the subject performed while in the scanner is given in the Appendix 6.1. Each example subject also contains a functional data-set, which contains only one brain slice. If you are having problems with this toolbox you may test this with a smaller data-set.

3.3	HTML HELP MANUAL

When you click Help button (Figure 3.2), HTML help manual is opened in the default web browser. ”GIFT-help” menu is plotted on some figures which will directly open a particular topic.
3.4	NEW FEATURES

1)	A subject outlier detection tool is now added as a “Generate Mask” utility in the GIFT toolbox. An average mask is generated and subjects below a certain correlation threshold are excluded from the analysis. At the end of the mask generation, a GIFT batch file is created which can be used to run the group ICA.
2)	An option is now provided to generate results summary in the Mancovan toolbox. This tool can be accessed using “display” button in the Mancovan toolbox. Univariate results are plotted in a separate figure for each significant covariate and a connectogram display (Rashid, B., et al. (2014), “Dynamic connectivity states estimated from resting fMRI Identify differences among Schizophrenia, bipolar disorder, and healthy control subjects”, Frontiers in human neuroscience) is used to show the FNC plots.
3)	We now provide an option in the Mancovan toolbox to run univariate tests using the selected covariates bypassing the multivariate tests. This tool can be accessed using “Run analysis” button in the Mancovan toolbox.
4)	The “Group networks” tool is renamed to a more general “network summary” in the GIFT display tools. The network summary display uses the component network information and optional FNC information to generate composite orthogonal views (Damaraju, E., et al. (2014), “Dynamic functional connectivity analysis reveals transient states of dysconnectivity in schizophrenia", NeuroImage), composite rendered surfaces of brain, stacked orthogonal slices, FNC matrix viewer and connectogram FNC plot. 
5)	We now provide an option to use the temporal design matrix information in the “Results Summary” button to compute R2 and one sample t-test on beta weights in the GIFT toolbox. This tool can also be accessed as temporal sorting under “Utilities” drop down box. 
6)	The stand-alone image viewer tool is now enabled to select multiple component images which can be plotted independently or in a composite plot (montage, render or orthogonal slices). 
7)	An option is now provided to export results to PDF or HTML file in the component viewer display tool.
8)	MOO-ICAR algorithm name is changed to GIG-ICA.
3.5	GIFT UPDATES

We post the updates to the software that contain new features or any bug fixes in the updates section of the project web page (http://mialab.mrn.org/software/gift/index.html). Please see Updates_Readme.txt in updates webpage for more details.

3.6	THINGS TO DO BEFORE CONFIGURING THE ANALYSIS

3.6.1	Compiling MEX files

•	SPM MEX binaries - We use SPM8 volume functions to read and write image data. 
•	Group ICA MEX binaries - C-MEX files are provided for computing the eigen values of a symmetric matrix. The compiled MEX binaries are used only when you select packed storage scheme for computing covariance matrix. 
•	GLASSO - FORTRAN MEX file (GLASSO, 2007) is provided for estimating a sparse inverse covariance matrix using a L1 penalty when using temporal dFNC toolbox.

To compile the MEX source code, type icatb_compile_mex_files at the MATLAB command prompt. Please see below to copy the SPM MEX binaries manually if the source code fails to compile: 

•	Copy SPM8 MEX binaries like spm_bwlabel*, spm_existfile*, spm_sample_vol*, spm_slice_vol* to the directory icatb\icatb_spm8_files and prefix them with icatb_. 
•	Copy SPM8 MEX binaries like spm8\@file_array\private\* to icatb_spm8_files\@icatb_file_array\private and prefix them with icatb_.

Note: * refers to the MEX file extension on your Operating System. Type mexext on the MATLAB command window to get the MEX file extension on the Operating System you are working on.

3.6.2	Memory Requirements

Since PCA and ICA are multivariate approaches unlike General Linear Model, there are some memory requirements to do the group ICA/IVA analysis. We added a script icatb_mem_ica.m which will give a close estimate of RAM required to do the group ICA/IVA analysis. Please enter the parameters like number of voxels, time points, subjects, sessions, components and reduction steps in the input parameters section of the script and run the script to get an approximate amount of RAM required in gigabytes.

3.6.3	Organizing data

Organizing data reduces the amount of selection. GIFT has two ways to enter the data for GUI and four ways to enter the data using the batch script.
•	First method requires the data to be in one root folder with a common file pattern (like sw*.img) for all subjects and sessions. Each subject folder can have session folders and the number of session folders with the matching file pattern should be the same over subjects.
•	Second method does not require the data to be in one root folder or have a common file pattern but the selection process through GUI can be tedious for large data-sets and therefore batch script (Section 3.14.1) is recommended.
•	Third method uses regular expressions to get the subject and session directories. This option is useful in matching directories that have nested paths. However, this option still requires a common file pattern for all the subjects. Please see Section 3.14.1 for more information.
•	Option is provided to paste the file names in the fourth method (Section 3.14.1).

3.6.4	Defaults

Defaults are stored in icatb_defaults.m file. You could also change these defaults from the GUI (Appendix 6.4). Configure the specified defaults before using setup ICA as needed.
•	FUNCTIONAL_DATA_FILTER - Set the variable to *.nii if you would like to write components as 4D Nifti files.
•	ZIP_IMAGE_FILES - By default, components will be compressed in zip format. If you want to turn off the compression, set variable value to ’no’. Uncompressed data is faster to load in memory.
•	SPM_STATS_WRITE_TAL - If you plan to do one sample t-tests on components over subjects using SPM5, SPM8 or SPM12, set variable value to 1.
•	CENTER_IMAGES - By default, subject component spatial maps after the scaling components step is centered based on the skewness of the distribution of the mean component maps. If you want to turn off this option, set the variable to 0.
•	MAX_AVAILABLE_RAM - This variable is used during the run analysis step and best PCA settings for each option (maximize performance or less memory usage) are used. Set this variable value to the maximum available RAM.
•	WRITE_ANALYSIS_STEPS_IN_DIRS - Organize analysis results in directories. When this variable is set to 1, analysis steps are saved in separate directories. The directories naming are as follows:
o	Data reduction files are stored in *_data_reduction_files
o	ICA files are stored in *_ica_files
o	Back-reconstruction files are stored in *_back_reconstruction_files
o	Scaled components are stored in *_scaling_components_files
o	Group stats are stored in *_group_stats_files
•	CONSERVE_DISK_SPACE - Set the variable value as needed. The following are the options:
o	0 - Analysis runs faster with this option. All the intermediate analysis files are written.
o	1 - Only the required analysis files are written which will be used during the post-processing (display, components sorting, remove components, etc).
o	2 - All the intermediate analysis files (Data reduction, back-reconstruction, scaled components MAT files) are cleaned up after the end of the group stats step. Only the basic post-processing steps like display and components sorting will work with this option.
•	DEFAULT_MASK_OPTION - By default, first file of each subject is used to generate the default mask. If you want to use all files, set the variable value to ‘all_files’.
•	REMOVE_CONSTANT_VOXELS - Constant voxels are removed in the fMRI data when this variable is set to 1.
•	DEFAULT_MASK_SBM_MULTIPLIER - Default mask multiplier in SBM. Defaults is 1% of mean i.e., voxels greater than or equal to 1% of mean will be used.
•	EXPERIMENTAL_TR – Specify experimental TR in seconds. This information is used when computing spectra, filtering and despiking.
•	USE_UNIFORM_COLOR_COMPOSITE – By default, composite plots in the network summary and image viewer are shown as intensity maps. You have the option to use uniform colors when you set a value of 1 in the  “USE_UNIFORM_COLOR_COMPOSITE” variable.
•	CONNECTOGRAM_SM_WIDTH – By default, the size of the connectogram spatial maps is automatically determined. If the thumbnails are too small, you could set a specified value like 0.06.

3.7	SPATIAL TEMPLATES

The following example spatial templates are provided in icatb\icatb_templates:
•	ref_right_visuomotor.nii - Mask containing the right visual regions.
•	ref_left_visuomotor.nii - Mask containing the left visual regions.
•	ref_default_mode.nii - Mask containing the default mode network regions. Please see (A. R. Franco, A. Pritchard, V. D. Calhoun, A. R Mayer, 2009) for more information.
•	*DMN_ICA_REST*.nii - This mask was created from a data-set of 42 subjects. During a fMRI scan, subjects were asked to relax and passively stare at a fixation cross. A pooled group ICA was performed and the default mode component network was selected to create this mask. We provide templates like rDMN_ICA_REST_3x3x3.nii and rDMN_ICA_REST_3x3x4.nii in the GIFT. Please see (A. R. Franco, A. Pritchard, V. D. Calhoun, A. R Mayer, 2009) for more information.
•	*DMN_MASK.WFU*.nii - This mask was constructed using the Wake Forest Pick atlas toolbox. A binary mask was created by selecting the anatomical regions that have been most commonly reported to comprise the default mode network. The labels from the Wake Forest Atlas that constituted this mask included posterior cingulate (BAs 23/31), inferior and superior parietal lobes (BAs 7/39/40), superior frontal gyrus (BAs 8/9/10), and anterior cingulate cortex (BAs 11/32). In addition, a larger weight was given to the anterior and posterior cingulate cortex, which are believed to be the central nodes of the default mode network. A higher correlation was observed when giving a higher weight to these two central nodes. We provide templates like rDMN_MASK.WFU.3x3x3.nii and rDMN_MASK.WFU.3x3x4.nii in the GIFT. Please see (A. R. Franco, A. Pritchard, V. D. Calhoun, A. R Mayer, 2009) for more information.


3.8	MENUS

Menus are provided as a shortcut to the user-interface controls in the GIFT toolbox (Figure 3.2). The function of each menu is given below:

•	File 
o	New - Setup ICA GUI will open after you have selected the output directory.
o	Open - Setup ICA GUI will open showing the values for the parameters after you have selected the subject file that has suffix Subject.mat.
o	Close - Closes the GIFT Toolbox and the figures generated by the GIFT.
•	View 
o	Analysis Info - Analysis information will be shown after you have selected the parameter file that has suffix ica_parameter_info.mat.
•	Tools
o	Run Analysis - Analysis will be run after you have selected the parameter file.
o	Display GUI - Display GUI will be opened after you have selected the parameter file.
o	Utilities 
	Generate mask – Please see Section 3.12.1.
	Batch – This option runs multiple batch analyses. More information on input file required for batch analysis is provided in Section 3.14.1.
	Remove component (s) - Removes a component or components from the data after you have selected the parameter file. Please see Section 3.12.1 for more information.
	Ascii_to_spm.mat - Creates SPM.mat from ascii file (containing regressor time courses) that is needed during temporal sorting. Please see Section 3.12.9 for more information.
	Event Average - Event average is calculated for the ICA time courses. Please see Section 3.12.10 for more information.
	Calculate Stats - Mean, standard deviation, t-maps are calculated for components over sessions, subjects or subjects and sessions.
	Spectral Group Compare - This utility is used to compare the power spectra between groups. Please see Section 3.12.12 for more information. 
	Temporal Sorting – Stand-alone tool is now provided to do multiple linear regression on ICA timecourses and model timecourses (Section 3.12.3). 
	Stats on beta weights - This utility is used to do one sample t-test or two sample t-test on the component images. Please see Section 3.12.3 for more information.
	SPM Stats - Group statistics are computed on individual subject component maps using SPM toolbox. We integrated option to do t-tests using SPM in the GIFT toolbox.
	Spatial-temporal regression - Given a set of GLM or ICA spatial maps and the original data of the subjects, you could use this utility to back reconstruct subject components (Section 3.12.6).
	Write talairach table - Talairach daemon client is used to generate the talairach tables for the selected image. Please see Section 3.12.7 for more information.
	Single trial amplitudes - We provide the option for calculating single trial amplitudes (Section 3.12.13) in GIFT.
	Z-shift - Please see Section 3.12.14 for more information.
	Percent variance – Variance explained by the components in the data is determined. Please see Section 3.12.15 for more information.
o	Display Tools 
	Image viewer - Options to do image rendering and displaying images as a montage or orthogonal slices are provided. We now provide options to do composite plots if multiple images are selected.
	Component explorer - Standalone tool to display component maps and timecourses.
	Composite viewer - Multiple components could be displayed as a composite map.
	Orthogonal viewer - Component timecourse and orthogonal slices of components are shown. Also, BOLD timecourse is plotted for the selected voxel.
	Component viewer - Mean and standard error mean of spectra is shown. Also orthogonal slices are plotted at the maximum voxel.
	Network summary – This tool uses network information and corresponding components to generate composite orthogonal plots, rendered surface plots, stacked orthogonal slices, FNC matrix viewer and connectogram plots. 
o	Toolboxes 
	ICASSO – ICA is run several times and best stable run estimates are used to reconstruct individual subject components.
	Mancovan - Mancovan toolbox works on the ICA output. Multivariate stats is used to determine the significant covariates which will be used later in the univariate tests. Please see 3.13.2 for more information. 
	Temporal dFNC - Dynamic FNC (dFNC) toolbox is used to study functional network connectivity dynamics. dFNC toolbox is based on paper (E. Allen, E. Damaraju, S. M. Plis, E. Erhardt, T. Eichele, and V. D.Calhoun, 2012). Please see 3.14.5 for using the toolbox.
	Spatial dFNC – Dynamic FNC is computed in space using the mutual information between component maps. Please see Section 3.13.4 for more information.
o	Results summary - Results are summarized using HTML or PDF report. Report includes ICASSO plots, components (maps, timecourses and spectra), statistics on beta weights obtained from temporal sorting, kurtosis values of components, FNC correlations and FNC values of spatial maps. To get accurate values for spectra, you need to set EXPERIMENTAL_TR in icatb_defaults.m for your experiment before doing group ICA.

 

Figure 3.1: Group ICA/IVA Toolbox

 

Figure 3.2: GIFT Toolbox

3.9	ANALYSIS FUNCTIONS

3.9.1	Setup ICA  Analysis

When you click Setup ICA button (Figure 3.2), Setup ICA GUI (Figure 3.3) will open after you have selected the output directory for the analysis. Setup ICA is the GUI used for entering parameters required for group ICA. Figure 3.3 shows the main user interface controls. Some of the parameters are plotted in ”Setup ICA-Defaults” menu (Figure 3.4). It is recommended that after entering the parameters in the main figure window parameters plotted in menu be changed. The parameters are explained below:

Main User Interface Controls
•	Enter Name (Prefix) Of Output Files’ is the prefix string to all the output files created by GIFT. This should be a valid character name as the files will be saved using this prefix. Avoid characters like \, /, :, *, ?, ”, < and > in the prefix.
•	‘Have You Selected the fMRI Data Files?’ Click on the push button Select to select the data. There are two options for selecting the data as explained in Section 3.6.3. After the data is selected, the push button Select will be changed to popup with ’Yes’ and ’No’ as the options.
o	Yes’ - Data reduction steps will be enabled if you have selected the parameters previously with the same output prefix.
o	’No’ - the data can be selected again
o	Note: After the data-sets are selected, a file will be saved with suffix Subject.mat. This MAT file contains information about number of subjects, sessions and files.
•	 ’Do you want to estimate the number of independent components?’ Components are estimated (Y.-O. Li, T. Adali and V. D. Calhoun, 2007) from the fMRI data using the MDL criteria. All the data-sets or a particular data-set can be used to estimate the components. When all the data-sets are used, components are estimated for each data-set separately. Mean, median, max and standard deviation are reported in a dialog box.
•	 ’Number of IC’ refers to the number of independent components that will be extracted from the data.
o	Note: If you have selected Constrained ICA (Spatial) and GIG-ICA algorithms, the number of independent components is set to the number of spatial reference files selected.
•	’Do you want to auto fill data reduction values?’ By default this option is set to ’Yes’ when the data is selected and the ’Number of IC’ is set to 20. If there are more than one data reduction step, initial PC numbers are set to 1.5 times the number of final components.
•	’Which Algorithm Do You Want To Use?’ There are 16 ICA/IVA algorithms available like Infomax, FastICA, ERICA, SIMBEC, EVD, JADE OPAC, AMUSE, SDD ICA, Semi-blind Infomax, Constrained ICA (Spatial), Radical ICA, Combi, ICA-EBM, ERBM, IVA-GL, GIG-ICA and IVA-L.
•	 ’Which Group ICA Analysis You Want To Use?’ Options are ’Regular’, ’ICASSO’ and ‘MST’. When you select ’ICASSO’ or ‘MST’, ICA is run several times and the best estimate for each component is used (See Section 3.13.1). Please note that algorithms like JADE OPAC, Constrained ICA (Spatial), GIG-ICA and IVA-GL don’t work with ICASSO. If you want to run stability analysis on IVA-GL algorithm, select ‘MST’. When you select ‘MST’, best run is selected using the highest correlation between the selected component estimates and t-maps obtained using all ICA/IVA runs. Please see (W. Du, S. Ma, G-S. Fu, V. Calhoun, and T. Adalı, 2014) for more information. 
•	‘How Do You Want To Run Group ICA? Options are ‘Serial’ and ‘Parallel’. Enter the number of MATLAB workers desired when group ICA is run in parallel. If Parallel Computing Toolbox is not installed, parts of code are run in separate MATLAB sessions.

Note: If the auto fill data reduction steps drop down box is set to ’No’ after entering the prefix, check the numbers for principal components by clicking the ”Setup-ICA Defaults” menu. (Figure 3.4).

 

Figure 3.3: Initial Parameter Window
 
Figure 3.4: Setup ICA Defaults
Setup ICA Defaults
•	’Select Type Of Data Pre-processing’ - Data is pre-processed prior to the first data reduction. Options are discussed below: 
o	’Remove Mean Per Timepoint’ - At each time point, image mean is removed.
o	’Remove Mean Per Voxel’ - Timeseries mean is removed at each voxel.
o	’Intensity Normalization’ - At each voxel, time-series is scaled to have a mean of 100. When intensity normalization is selected as the pre-processing step, don’t use Z-scores or percent signal change for scaling components.
o	‘Variance Normalization’ - At each voxel, time-series is linearly detrended and converted to z-scores.
•	’What Mask Do You Want To Use?’ There are two options like ’Default Mask’ and ’Select Mask’.
o	‘Default Mask’ - Mask is calculated using all the files for subjects and sessions or only the first file for each subject and session depending upon the variable DEFAULT_MASK_OPTION value in defaults. Boolean AND operation is done to include the voxels that surpass the mean of each subject’s session.
	Note: By default first file for each subject session is selected because using all the files is time consuming. You can use all the files for each subject and session by setting variable DEFAULT_MASK_OPTION value to ‘all_files’. 
o	’Select Mask’ - You can specify a mask containing the selected regions for the analysis. This mask must be in Analyze or Nifti format.
 
Figure 3.5: PCA Options
•	’Select Type Of PCA’ - There are five options like ’Standard’, ’Expectation Maximization’, ’SVD’, ‘MPOWIT’ and ‘STP’. PCA options window (Figure 3.5) will change depending on the type of PCA selected. 
o	Standard 
	’Do You Want To Stack Datasets?’ - Options are ’Yes’ and ’No’.
•	’Yes’ - Data sets are stacked to compute covariance matrix. This option assumes that there is enough RAM available to stack the data sets and for computing covariance matrix. Please note that full storage of covariance matrix is required when you select this option. Storing covariance matrix in memory is expensive for large data.
•	’No’ – GIFT subsamples data in voxel dimension or loads a pair of data sets at a time to compute covariance matrix. This option uses less memory compared to stacked data option but requires multiple data loads and is very slow for large data.
	’Select Matrix Storage Type’ - Options are ’Full’ and ’Packed’. You have the option to store only lower triangular portion of the symmetric matrix with the packed storage scheme. 
	’Select Precision’ - Options are ’Double’ and ’Single’. Single precision uses 50% less memory required when compared to double precision. Single precision is accurate up to 7 digits after decimal point. 
	’Select Eigen Solver Type’ - Options are ’Selective’ and ’All’. These options will be used only for the packed storage scheme. 
•	’Selective’ - Only a few desired eigen values are computed. This option will compute eigen values faster when compared to ’All’ option. However, if there are convergence issues use option ’All’ to compute eigen values. 
•	’All’ - All eigen values are computed. We recommend to use this option for computing eigen values only when the selective eigen solver doesn’t converge.
o	Expectation Maximization (EM PCA) has fewer memory constraints and is advantageous over standard PCA when only few eigen values need to be computed from a large data-set (S.Roweis, 1998). PCA options of this approach are discussed below: 
	’Do You Want To Stack Datasets?’ - Options are ’Yes’ and ’No’. 
•	’Yes’ - This option assumes that there is enough RAM available to stack the data sets. 
•	’No’ – By default, GIFT runs MPOWIT when all data is not loaded in memory as EM PCA is very slow for large data.
	’Select Precision’ - Options are ’Double’ and ’Single’. 
	’Select Stopping Tolerance’ - Norm of residual error is used. Residual error is computed by subtracting the transformation matrix at the current iteration from the previous iteration.
	’Enter Max No. Of Iterations’ - Maximum number of iterations to use.
o	SVD – Singular value decomposition (SVD) is preferable when the data is ill-conditioned. Memory requirements of SVD are similar to covariance based PCA. 
	’Select Precision’ - Options are ’Double’ and ’Single’.
	’Select Solver’ - Options are ’Selective’ and ’All’.
o	MPOWIT – MPOWIT is very useful technique for analyzing large data. The algorithm uses larger subspace than the desired number of components and checks for convergence of desired number of components only.
	’Do You Want To Stack Datasets?’ - Options are ’Yes’ and ’No’. 
•	’Yes’ - This option assumes that there is enough RAM available to stack the data sets. 
•	’No’ – STP estimates are used as initial PCA subspace to minimize the number of data-loads.  
	’Select Precision’ - Options are ’Double’ and ’Single’. 
	’Select Stopping Tolerance’ - Norm of residual error is used. Residual error is computed by subtracting the eigen values in the current and previous iterations.
	’Enter Max No. Of Iterations’ - Maximum number of iterations to use.
	‘Enter block multiplier’ – Default value is set to 10.  
o	STP - Subsampled Time PCA borrows the concept from 3 step data reduction PCA by dividing the data into groups. STP overcomes the shortcomings of 3 step PCA by avoiding whitening in the intermediate PCA stage and updates PCA estimates for each group selected instead of stacking estimates from the intermediate PCA step. STP is an efficient approach for analyzing large data as there is only a single pass over the data. Also, STP estimates could be used as an initial PCA subspace in the MPOWIT algorithm. Options are discussed below:
	’Select Precision’ - Options are ’Double’ and ’Single’. 
	‘Enter number of intermediate components to retain’ – Default value is set to 500 for obtaining accurate estimates.
	‘Select number of subjects in each group’ – Default value is set to 10. If you have less memory on your Operating system, select a value of 4.
Note: Before setting up analysis, please see icatb_mem_ica.m script to get a close estimate of the RAM required for all the analysis types. In general for better performance, stack data-sets using single precision. However, if memory is an issue don’t stack data-sets and use MPOWIT or STP methods to estimate PCA subspace. By default, GIFT will save MAT files in the uncompressed format (-v6). Always use uncompressed format if you want a better performance during the analysis phase. 
•	 ’Select The Type Of Group PCA’ – These options are only used if you are using 2 data reduction approach. Options are ’subject specific’ and ’grand mean’.
o	’Subject Specific’ - PCA is done on each data-set before doing group PCA.
o	’Grand Mean’ - Each data-set is projected on to the eigen space of the mean of all data-sets before doing group PCA (MELODIC, 2004). This PCA requires that time points or number of images are the same between the data-sets.
Note: Subject specific approach retains maximum variance at the individual level PCA when compared to the grand mean approach. Grand mean approach retains more variance at the group PCA when compared to the subject specific approach.
•	’Select The Backreconstruction Type’ - Options are ’Regular’ (GICA2), ’Spatial-temporal regression’, ’GICA3’ and ’GICA’. GICA2 and GICA3 are not shown in the GUI but can be called in the batch script. 
o	’Regular’ - Regular or GICA2 has one desirable property that the sum of the reconstructed subject spatial maps equals the aggregate spatial map. However, product of time courses and spatial maps doesn’t estimate the PCA reduced data. 
o	’Spatial-temporal Regression’ - Back reconstruction is done using a two step multiple regression (N. Filippini, B. J. MacIntosh, M. G. Hough, G. M. Goodwin, G. B. Frisoni, S. M. Smith, P. M. Matthews, C.F. Beckmann, and C. E. Mackay, 2009). In the first step, aggregate component spatial maps are used as basis functions and projected on to the subject’s data resulting in subject component time courses. In the second step, subject component time courses are used as basis functions and projected on to the subject’s data resulting in component spatial maps for that subject. 
o	’GICA3’ - GICA3 has two desirable properties that the sum of the subject spatial maps is the aggregate spatial map and the product of the time courses and spatial maps estimate the data to the accuracy of the PCA’s. Please see (E. Erhardt, S. Rachakonda, E. Bedrick, T. Adali, and V. D. Calhoun, 2010) for more information. 
o	’GICA’ – GICA (V.D. Calhoun, T. Adali, G.D. Pearlson, and J.J. Pekar, 2001) is a more robust tool to back reconstruct components when compared to GICA2 and GICA3 for low model order. 
Note: 
	GICA, GICA2 and GICA3 back reconstruction methods use the PCA whitening and dewhitening matrices to reconstruct subject spatial maps and timecourses. GICA and GICA2 timecourses are similar to the timecourses obtained using Spatial-temporal Regression. 
	Spatial maps obtained using GICA2 are exactly equal to the GICA3 method. 
	All the back reconstruction methods give the same spatial maps and timecourses for one single subject single session analysis. 
	GICA, GICA2 and Spatial-temporal Regression component timecourses are equivalent when 100% variance is retained in the first step PCA.
•	 ’Do You Want To Scale The Results?’ The options available are ’No Scaling’, ’Scale To Original Data(%)’, ’Z-Scores’, ’Scaling in Timecourses’ and ’Scaling in Maps and Timecourses’. ’
o	Scale To Original Data(%)’ - Each subject component image and time course will be scaled to represent percent signal change. 
o	’Z-Scores’ - Each subject component image and time course will be converted to Z-scores. Standard deviation of image is calculated only for the voxels that are in the mask. 
o	’Scaling in Timecourses’ - Spatial maps are normalized using the average of top 1% voxels and the resulting value is multiplied to the timecourses. 
o	’Scaling in Maps and Timecourses’ - Spatial maps are scaled using the standard deviation of timecourses and timecourses are scaled using the maximum spatial intensity value. 
Note: By default, subject component images are centered based on the peak of the distribution. Please see variable CENTER_IMAGES in icatb_defaults.m. 
•	‘Select Group ICA Type’ – Options are ‘Spatial’ and ‘Temporal’. By default, GIFT uses spatial ICA. Options are described below:
o	‘Spatial’ – Independent components are estimated by maximizing independence in space. 
o	‘Temporal’ - Independent components are estimated by maximizing independence in time.
•	’How Many Reduction (PCA) Steps Do You Want To Run?’ A maximum of two reduction steps is provided. If the number of data-sets are greater than one, option is provided to use one or two data reductions. For the example data-set, two reduction steps are automatically selected. 
o	If you are using IVA-GL or IVA-L, each subject’s data is PCA reduced and whitened. There is no data reduction prior to running ICA if you use Constrained ICA (spatial) and GIG-ICA algorithms.
o	If you have selected one data reduction step when analyzing multiple data-sets, group PCA is computed on the stacked pre-processed data-sets.
•	’Number Of PC (Step 1)’ - Number of principal components extracted from each subject’s session. For one subject one session this control will be disabled as the number of principal components extracted from the data is the same as the number of independent components.
•	’Number Of PC (Step 2)’ - Number of principal components extracted during the second reduction step. This control will be disabled for two data reduction steps as the number of principal components is the same as the number of independent components.
Figure 3.6 shows the completed parameters window. Press Done button after selecting all the answers for the parameters. This will open a figure window (Figure 3.7) to select the ICA options. You can select the defaults, which are already selected in the dialog box or you can change the parameters within the acceptable limits that are shown in the prompt string. ICA options window can be turned off by changing defaults (icatb_defaults.m). Currently, the dialog box is only available for the Infomax, FastICA, SDD ICA, Semi-blind ICA, Constrained ICA (Spatial) algorithms and ERBM. After selecting the options, parameter file for the analysis is created in the working directory with the suffix ica_parameter_info.mat.
Note:
•	Different analyses for the same functional data can be run by copying subject and parameter files to a different directory.
•	All the parameters can also be entered by using an input file (3.14.1) or using the GICA command line (Section 3.15). Batch option is very useful for analyzing large data-sets.
 
Figure 3.6: Completed parameters window
 
Figure 3.7: ICA Options
 
Figure 3.8: Run Analysis

3.9.2 Run Analysis
Run Analysis is the step used to perform the group ICA on fMRI data.
• The parameter file required for the analysis should be selected (*ica_parameter_info.mat). This
file is the same file where you entered all the analysis information. Once the parameter file is
selected, a figure (Figure 3.8) will pop up showing the options for run analysis. The options are
as follows:
o ’All***’ - All the group ICA steps are run at once. The analysis can also be run by
selecting steps from ’Parameter Initialization’ to ’Group Stats’ in order.
o ’Resume’ - Resume option is used to handle interrupted analysis. Resume option also
detects changes in the user input and runs the appropriate group ICA steps. For
example, if you changed back-reconstruction approach resume option runs the steps
from back-reconstruction to group stats. Resume option is currently disabled if you have
run analysis in parallel.
o ’Parameter Initialization’ - All the variables that are needed later on or during the
analysis are declared and initialized. A parameter error check is also preformed to try
and catch errors before the group analysis begins.
o ’Data Reduction’ – Depending on the number of data reduction steps and number of
data-sets, there is difference in how the common group PCA space is obtained. Please
see Section 4.1 for more information. Each reduced data is saved in a MAT file and will
be used in both ICA and back reconstruction steps.
Group ICA/IVA Of fMRI Toolbox
o ’Calculate ICA’ - The concatenated data from the data reduction step is used and the
aggregate ICA components are saved in both MAT and Analyze (or Nifti) format.
o ’Back Reconstruction’ - For ’GICA’, ’GICA2’ and ’GICA3’, the aggregate components and
the results from data reduction are used to compute the individual subject components.
’Spatial-temporal Regression’ - The aggregate components and the original data are
used to compute the individual subject components. The individual subject components
are saved in Analyze (or Nifti) format.
o ’Calibrating Components’ - By default, components are in arbitrary units. Components
are scaled to percent signal change, Z-scores, scaling in timecourses or scaling in maps
and timecourses.
o ’Group Stats’ - The individual back reconstructed components are used to compute a
mean spatial map and time course, a standard deviation spatial map and time course
and a t-statistic spatial map. The time course used for the t-statistic component is the
mean time course. These group stats components are calculated for each session and
are saved in Analyze (or Nifti) format. Results during each of the steps are printed to the
MATLAB command window. After the analysis is completed, Display GUI (Figure 3.10)
will open automatically for visualizing components.
• Group PCA Performance Settings - There are three options like ’Maximize Performance’, ’Less
Memory Usage’ and ’User Specified Settings’. Best match for each option is selected based on
the variable MAX_AVAILABLE_RAM.
o ’Maximize Performance’ - Reduced data-sets from the first data reduction step are
stacked by default.
o ’Less Memory Usage’ – Small groups of data-sets are loaded at a time in a memory.
o ’User Specified Settings’ - User specified PCA options are selected.
Note:
• All the analysis information is stored in the _results.log file. This file gets appended each time the
analysis is run with the same prefix for the output files.
• Run analysis steps can also be accessed from the command line.
• load(param_file); % Load parameter file (*ica*param*mat)
• sesInfo = icatb_runAnalysis(sesInfo, 1); % Run All Steps
• sesInfo = icatb_runAnalysis(sesInfo, 2); % Parameter
Initialization
• sesInfo = icatb_runAnalysis(sesInfo, 3); % Data Reduction
• sesInfo = icatb_runAnalysis(sesInfo, 4); % ICA
• sesInfo = icatb_runAnalysis(sesInfo, 5); % Back reconstruction
• sesInfo = icatb_runAnalysis(sesInfo, 6); % Scaling components
• sesInfo = icatb_runAnalysis(sesInfo, 7); % Group Stats
• sesInfo = icatb_runAnalysis(sesInfo, 8); % Resume interrupted analysis
Group ICA/IVA Of fMRI Toolbox
• Option is provided in the GIFT to run a particular data reduction step. This is useful when a
particular data reduction step was already done and you would like to go to the next step without
re-running the earlier step.
• load(param_file); % Load parameter file (*ica*param*mat)
sesInfo.reductionStepsToRun = 2; %Run 2nd reduction only
• sesInfo = icatb_runAnalysis(sesInfo, 3); % Call Data
Reduction
• You could also switch between PCA types using command line. For example, the first data
reduction could be done using standard PCA and the memory intensive second data reduction
could be done using MPOWIT algorithm.
• load(param_file); % Load parameter file (*ica*param*mat)
• %% Run 1st data reduction using Standard PCA
• sesInfo.pcaType = ’standard’; % Standard PCA
sesInfo.reductionStepsToRun = 1; % First reduction
• sesInfo = icatb_runAnalysis(sesInfo, 3); % Call data
reduction
• %% Run 2nd data reduction using MPOWIT
• sesInfo.pcaType = ’mpowit’; % MPOWIT
• sesInfo.reductionStepsToRun = 2; % Second reduction
• sesInfo=icatb_runAnalysis(sesInfo, 3); % Call data
reduction
• By default, the component spatial maps and time courses will be written as Nifti files. You have
the option to compress image files according to their viewing set name like subject 1 session 1,
mean for session 1, etc. The variable used for compressing files is ZIP_IMAGE_FILES (Appendix
6.2).
3.9.3 Analysis Info
Analysis Info contains the information about the parameters, data reduction and the output files. Once
the analysis is done, click on the Analysis Info button on the GIFT main window and select the
parameter file that you want to look at. Then a figure (Figure 3.9) will pop up showing the information
contained within this window.
Group ICA/IVA Of fMRI Toolbox
Figure 3.9: Analysis Info
Figure 3.10: Display GUI
Group ICA/IVA Of fMRI Toolbox
3.10 VISUALIZATION METHODS
3.10.1 Display GUI
GIFT contains three main ways of visualizing the components after analysis like the Component
Explorer, the Composite Viewer and the Orthogonal Viewer. These three visualization options can be
used independently (Display Tools in Figure 3.2) or collectively using the Display GUI. This visualization
tool provides the user an easy way to explore all the three visualization options along with subject
component explorer.
The selected visualization method will be highlighted in colored text. By default, Component Explorer
visualization method will be selected after selecting the parameter file. Figure 3.10 shows the main
user interface controls. Some of the user-interface controls are shielded from the user and plotted in
the ”Display Defaults” menu (Figure 3.11). All the display parameters are explained below followed by
explanation of visualization methods:
Main user interface controls
• ’Sort Components’ - Components will be sorted spatially or temporally. This control will be
enabled only for Component Explorer visualization methods.
• ‘Viewing Set’ - This is the component viewing set to look at like subject 1 session 1, mean for
session 1, etc and will be disabled for Subject Explorer visualization method.
• ’Component number’ - Component number/numbers to look at. This will be disabled for
Component Explorer visualization method.
• Load Anatomical - Load Anatomical button is used to select anatomical image. Component images
will be overlaid on this anatomical image. By default, first image of functional data will be used as
an anatomical image.
• Display - Display button is used to display the components of different visualization methods.
• Display Defaults menu - Hidden display parameters will be shown in a figure (Figure 3.11) when
you click on Display Defaults menu. This figure contains parameters like ’Image Values’,
’Anatomical Plane’, ’Threshold’, ’Slice Range’ and ’Images Per Figure’. ”Display GUI Options” menu
can be used to change design matrix and selecting the text file (See Appendix 6.2) that contains
regressor information for temporal sorting. Select ’Design Matrix’ for selecting design matrix for
temporal sorting. There are three options for selecting design matrix like ’Same regressors for all
subjects and sessions’, ’Different regressors over sessions’, ’Different regressors for subjects and
sessions’. The options are explained below:
Group ICA/IVA Of fMRI Toolbox
– ’Same regressors for all subjects and sessions’ - The regressors used will be the same over
data-sets. This will open a figure window for selecting SPM design matrix.
– ’Different regressors over sessions’ - The regressors used will be the same over subjects but
different over sessions. This will open a figure window for selecting SPM design matrix.
– ’Different regressors over subjects and sessions’ - Different regressors can be used for each
subject’s session. This will open a figure window for selecting a design matrix for each
subject.
User Controls in Display Defaults menu
• ’Image Values’ - There are four options like ’Positive’, ’Positive and Negative’, ’Absolute’,
’Negative’. ’Positive’ and ’Negative’ refer to activations and de-activations on spatial map. You
should also look at the time course (flipped or un-flipped) to make the conclusion.
• ’Convert To Z-scores’ - Converts spatial maps to z-scores.
• ’Threshold Value’ - This is the Z threshold value.
• ’Images Per Figure’ - Number of images per figure for Component Explorer and Subject Explorer
visualization methods.
• ’Anatomical Plane’ - This is the anatomical plane to look at for Component Explorer, Subject
Explorer and Composite Viewer.
• ’Slices Range’ - Slices plotted in mm. Slices in mm are calculated based on the anatomical data.
You can change this setting to not use the slices based on the anatomical data by setting
USE_DEFAULT_SLICE_RANGE variable value to 1 and specify the slices you want to plot in variable
SLICE_RANGE.
Group ICA/IVA Of fMRI Toolbox
Figure 3.11: Display defaults
3.10.1.1 Component Explorer
• Component Explorer is used to display all components of a particular viewing set. Therefore,
’Component Number’ control (Figure 3.10) will be disabled for this visualization method.
• Figure 3.10 shows the selected parameters for the Component Explorer. Click on Display button
and wait for the figures containing spatial maps to pop up. Figure 3.12 shows all the components
of mean for all subjects and sessions in groupings of four. By default all the slices in axial plane are
plotted. You can change these parameters by clicking on menu ”Display Defaults” (Figure 3.11).
• The time course for each component is displayed on the top of the figure (Figure 3.12). The color
bar for each component is displayed next to it. Click on the time course for an enlarged view. Look
through the components by clicking on the arrow keys at the bottom of each figure. Find the
components of interest and take a note. With this data-set you should find two task related
components and one transiently related component. The task related components show
activation in the visual cortex. The act of classifying components becomes more difficult with
more complex tasks and is the motivation for adding the sorting option.
Group ICA/IVA Of fMRI Toolbox
Figure 3.12: Component Explorer
3.10.2 Subject Component Explorer
• Displays a specific component for all subjects, sessions, mean etc.
• When you click Subject button, the ’Component Number’ user interface control will be enabled.
• Click Display button. Figure 3.13 shows the component ’002’ of all the entries in the ’viewing set’.
Group ICA/IVA Of fMRI Toolbox
Figure 3.13: Subject Component Explorer
Group ICA/IVA Of fMRI Toolbox
3.10.3 Orthogonal Explorer
• Orthogonal viewer is used to look at a component and compare it to the functional data.
• Figure 3.14 shows one of the task related components.
• Upper plot is the BOLD time course for the selected data-set in the popup window at the current
voxel. You can interactively select voxel by clicking on any of the slices. Lower plot shows the ICA
time course for the maximum voxel (red), minimum voxel (dotted red) and the selected voxel
(green).
• When you click on Plot button top five components (of the selected viewing set in Display GUI) for
the selected voxel will be displayed. The maximum voxel and the location will be printed to the
command prompt. Option (Click on ”Options” menu) is provided in the Figure 3.14 to enter the
voxel (real world coordinates) instead of navigating around the brain.
Figure 3.14: Orthogonal Explorer
Group ICA/IVA Of fMRI Toolbox
3.10.4 Composite Viewer
Composite viewer is used to look at multiple components of interest. Use the component explorer to
find the task related components. In the ’Component Number’ user interface control, select the two
components that are task related. At most five different components can be overlaid on one another.
We used anatomical image ch2bet.nii from folder icatb/icatb_templates. Slices -40:4:72 mm are
selected (Figure 3.11). When you click Display button, Figure 3.15 will open in a new window.
Figure 3.15: Composite Viewer
Group ICA/IVA Of fMRI Toolbox
Figure 3.16: Selected parameters for sorting the components temporally.

3.11 SORTING COMPONENTS
Sorting is a way to classify the components. The components can be sorted either spatially or temporally. For every independent component spatial maps and time courses are generated. Temporal sorting is a way to compare the model’s time course with the ICA time course whereas spatial sorting classifies the components by comparing the component’s image with the template. When you click Component button, ’Sort Components’ popup box will be enabled. Select ’Yes’ for ’Sort Components’. Click Display button then a figure (Figure 3.16) will open in a new window. We have implemented three different types of sorting criteria like Correlation, Kurtosis and Multiple Linear Regression (MLR). MLR can be a very useful method in separating the two task related components. First, temporal sorting is explained followed by spatial sorting. The following are the steps involved in sorting components:
3.11.1	Temporal Sorting

Multiple regression sorting criteria is used to explain the temporal sorting. We select all data-sets (concatenated ICA time courses) and correlate with model time course. The regressors selected are ”right*bf(1)”, ”right*bf(2)”, ”left*bf(1)” and ”left*bf(2)” time courses. After the calculation is done, components are sorted based on the R-square statistic. The R-square statistic values and the slopes of the regressors are printed to a text file with the suffix regression.txt. Partial correlations and the slopes of the regressors are printed to a text file with the suffix partial_corr.txt. Figure 3.17 shows the components sorted based on the MLR sorting criteria in groupings of four. Here you can see that the first two components are task related. For a larger view of the time course plot (Figure 3.18) click on the time course plot in the main window. A list of menus is plotted on the time course plot. The explanation of each menu will be explained below: 
•	Utilities: Utilities contain sub menus like ”Power Spectrum”, ”Split-time courses” and ”Event Average”. When you click ”Split-time courses” sub menu, split of the time courses (Figure 3.19) will be shown. Click on sub menu ”Event Average” and select ”right*bf(1)” reference function to plot the event averages () of the ICA time courses. Explanation of the event average is given in Section 3.12.10.
•	Options: ”Options” menu has sub menus like ”Timecourse Options”, and ”Adjust ICA”.
o	Timecourse Options: When you click on sub menu ”Timecourse Options”, a new figure window will open that has options for detrending the ICA time course, model time course and options for event average. Explanation of this figure window is given in the Appendix 6.3. Leave the defaults as shown in the figure.
o	Adjust ICA: Option is provided in this sub-menu to remove the variance of other than selected regressor. When you click on sub menu ”Adjust ICA”, a list dialog box will open to select the reference function. For now select the ”right*bf(1)” time course. The ICA time course is adjusted by removing the line fit of the model with the ICA time course where model contains nuisance parameters and other than the selected reference function. After the ICA time course is adjusted the plot is shown in the expanded view time course plot (Figure 3.21). When you click on the sub menu ”Split-time courses” in ”Utilities” menu, a new figure window (Figure 3.22) showing the split of the adjusted ICA time courses will be shown. Similarly click on sub menu ”Event-Average” in ”Utilities” menu and select the ”right*bf(1)” reference function to view the event averages (Figure 3.23) of the new ICA time courses.
Note: Event average can also be done without sorting components (Section 3.12.10). Please see Appendix 6.2 for entering regressors through a text file for large data-sets.
 
Figure 3.17: Components are sorted based on Multiple Regression criteria in groupings of four. 
 
Figure 3.18: Enlarged view of task related timecourse
 
Figure 3.19: Figure shows the split of the concatenated time courses of all the data-sets. Mean is calculated over all data-sets

 
Figure 3.20: Event average
 
Figure 3.21: Enlarged view of task related timecourse after removing variance of other than the selected regressor (“right*bf(1)”).
  
Figure 3.22: Figure shows the split of the concatenated time courses of all the data-sets after adjusting.
 
Figure 3.23: Figure shows the event averages of the adjusted ICA time courses.
3.11.2	Spatial Sorting

Components can be spatially sorted by defining the regions of interest or a spatial template. Presently, there are four ways of sorting the components spatially like Multiple Regression, Correlation, Kurtosis and Maximum Voxel.
•	’Select Sorting Criteria’
o	The options available are ’Multiple Regression’, ’Correlation’, ’Kurtosis’ and ’Maximum Voxel’. Kurtosis criteria does not need a template for sorting the components. Multiple Regression criteria can be used to select one or more templates.
•	’Select Sorting Type’
o	Options are ’Temporal’ and ’Spatial’. Select ’Spatial’ option.
•	’Select Template’
o	Template is used to define the regions of interest. For ‘Maximum Voxel’ and ‘Correlation criteria’ only one template should be used whereas for Multiple Regression more than one template can be selected. All the templates are located in icatb_templates folder.
•	’Select component set to sort’
o	Component set consists of individual subject’s sessions, mean over sessions and mean of all subjects and sessions.
•	Figure 3.24 shows the components of subject 1 session 1 sorted based on the MLR sorting criteria in groupings of four. The templates used are RighTemplate.nii and LeftTemplate.nii. Here, you can see that the first two components are task related.
•	Figure 3.25 shows the components of subject 1 session 1 sorted based on the Maximum Voxel sorting criteria in groupings of four. The template used is VisuomotorMask.img in the analysis directory. The results are stored in a file with the suffix max_voxel.txt.
 
Figure 3.24: Figure shows the components spatially sorted using Multiple Regression sorting criteria.
 
Figure 3.25: Figure shows the components spatially sorted using Maximum Voxel sorting criteria.

3.12	UTILITIES


