# Group ICA/IVA of fMRI Toolbox (GIFT) Manual
### The GIFT Documentation Team

<!--  ![](./Fig/F1.jpg) -->
<!--  ![](./Fig/F2.jpg) -->

<div align="center">
  <table>
    <tr>
      <td align="center"><img src="./Fig/F1.jpg" alt="Part A" width="300"></td>
      <td align="center"><img src="./Fig/F2.jpg" alt="Part B" width="300"></td>
    </tr>
  </table>
</div>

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

<div align="center">
  <img src="./Fig/F3.jpg" alt="Alt text" width="600">
  <p><em>Figure 2.1: Unknown source signals (top row) are determined from mixed signals (bottom row).
</em></p>
</div>


<div align="center">
  <img src="./Fig/F4.jpg" alt="Alt text" width="600">
  <p><em>Figure 2.2: A component consists of a spatial map and a timecourse.</em></p>
</div>








3.14 BATCH SCRIPT
3.14.1 Analysis
Batch script is an alternative way to run the group ICA. You could run group ICA in batch in two ways. We
discuss below option to run batch script using preference file. Alternative option to run batch script using
GICA command line is discussed in Section 3.15.
Preference files like Input_spatial_ica.m, Input_data_subjects_1.m and Input_data_subjects_2.m are
provided as examples. Input_spatial_ica.m contains preferred settings for performing group ICA. Function
for running the batch file is icatb_batch_file_run. The syntax for the function is as given below:
Enter icatb_batch_file_run(inputFile) at the MATLAB command prompt where inputFile is the full file path
for the input data of the subjects. Batch script and preference files are located in folder icatb_batch_files.
Parameters in the preference file are as follows:
• perfType - Group PCA performance settings. The best match for each option is dependent on the
variable MAX_AVAILABLE_RAM in defaults file. Options are 1, 2 and 3.
o 1 - Maximize performance.
o 2 - Use less memory.
o 3 - User specified settings will be selected based on the PCA options.
• which_analysis - Options are 1, 2 and 3.

o 1 - Group ICA is run only once. If you have set NUM_RUNS_GICA to more than 1, ICA is run
multiple times and averaged across ICA runs. Better options to do stability analysis are
ICASSO or MST.
o 2 - Group ICA is run using ICASSSO. The following are the options available:
▪ icasso_opts.sel_mode - Selection mode. Options are ‘randinit’, ‘bootstrap’ and
‘both’.
▪ icasso_opts.num_ica_runs - Number of times you want ICA to be run.
o 3 – Minimum spanning tree approach is used to determine the stable run estimates. You
could set number of ICA runs using mst_opts.num_ica_runs.
• dataSelectionMethod - There are four ways to select the data and the SPM design matrix (required
for temporal sorting). Options are 1, 2, 3 and 4. Each option is explained below:
o 1 - Data will be selected automatically if you specify the root folder for subjects and
sessions, file pattern, a flag and file numbers to include. Options for flag are
data_in_subject_folder and data_in_subject_subfolder.
▪ data_in_subject_subfolder - Data is selected from the subject sub-folders. Number
of sessions is equal to the number of sub-folders containing the specified file
pattern.
▪ data_in_subject_folder - Data is selected from the subject folders. The number of
sessions is 1 and the number of subjects is equal to the number of subject folders
containing the specified file pattern.
spmDesignFilter - Specify design matrix filter pattern here if you have selected
‘diff_sub_diff_sess’ option for variable keyword_designMatrix. It looks for the design
matrix in the respective subject folder or session folders.
o 2 - This option can be used when all the data is not in one directory. You need to specify the
data directory for each subject and session followed by file pattern. The required variables
are selectedSubjects and numOfSess. selectedSubjects contains the names (arbitrary) of
subjects (s1 refers to subject1, s2 refers to subject 2, etc) and numOfSess contains the
number of sessions. Subject 1 session 1 data information must be entered in variable s1_s1
and subject 2 session 2 information must be entered in variable s1_s2. Design matrix
information must be entered in _designMat variable.
o 3 - This option uses regular expressions to get the data set directories. The required
variables are as follows:
▪ input_directory_name - Full path of the directory where the subjects and sessions
are located.
▪ subject_dir_regexp - Regular expression used for matching subject directories.
This variable accepts nested paths. For example, to match single slice data in
Group ICA/IVA Of fMRI Toolbox 91
the example subjects directory, you can use Sub\w+; single\w+ regular
expression where semi-colon is used as a delimiter. If there are no subject
directories inside the input directory, leave it as empty.
▪ session_dir_regexp - Regular expression used for getting the session directories
inside the subject directories. Unlike subject_dir_regexp variable this cannot
contain nested paths. If there are no session directories, leave this as empty.
Note: More information on regular expressions is given in the Appendix 6.5. For a
detailed information about regular expressions, please refer to the MATLAB help.
▪ data_file_pattern - File pattern used for getting data. Use wild card not regular
expressions.
▪ file_numbers_to_include - This option will let you work on a subset of files. Enter
the file numbers to include. Leave it as empty if you want to include all the files.
▪ spm_stats_dir - SPM stats directory name relative to subject or session directories.
GIFT will automatically search in the appropriate directories to get SPM.mat file for
the subject. Please note that this variable will be read only when you use
‘diff_sub_diff_sess’ value for the variable keyword_designMatrix.
o 4 - This option is useful when you want to specify the file names directly. Each variable is
explained below:
▪ input_data_file_patterns - File patterns in a cell of dimensions equal to number of
subjects and sessions. Each new subject must be entered in a new row.
▪ input_design_matrices - This variable will be read only when you are using a
different design between subjects and sessions.
▪ dummy_scans - Enter number of dummy scans to exclude from the analysis.
• keyword_designMatrix - Design matrix is used for sorting the components temporally during
display and will not be used during the analysis stage except for semi-blind ICA. There are four
options like ‘no’
,
‘same_sub_same_sess’
,
‘same_sub_diff_sess’ and ‘diff_sub_diff_sess’
.
o ‘no’
- SPM design matrix is not specified for the analysis.
o ‘same_sub_same_sess’
- All the subjects and sessions will share the same regressors.
Specify location of the SPM design matrix in variable OnedesignMat.
o ‘same_sub_diff_sess’
- Different regressors can be specified over sessions but same over
subjects. Specify location of the SPM design matrix in variable OnedesignMat.
o ‘diff_sub_diff_sess’
- Different regressors can be specified over subjects and sessions.
• outputDir - Output directory of the analysis.
• prefix - All the output files will be pre-pended with this prefix.
• maskFile - Specify the location of the mask file or leave it as empty (Default mask).
• preproc_type - Specify type of data pre-processing.

o 1 -
‘Remove mean per time point’
o 2 -
‘Remove mean per voxel’
o 3 -
‘Intensity normalization’
o 4 -
‘Variance normalization’
• group_pca_type - Select the type of group PCA.
o ’subject specific’ - Subject specific
o ’grand mean’ - Grand mean
• pcaType - Specify PCA type.
o 1 -
‘Standard’
o 2 -
‘Expectation Maximization’
o 3 -
‘SVD’
o 4 -
‘MPOWIT’
o 5 -
‘STP’
• pca_opts - Optional parameters for PCA.
o ‘Standard’:
▪ pca_opts.stack_data - Options are as follows:
- ’Yes’ - Data sets are stacked to compute covariance matrix. This option
assumes that there is enough RAM to stack the data sets and for computing
the covariance matrix. Full storage of covariance matrix is used.
- ’No’ - A pair of data sets are loaded at a time to compute covariance
matrix. This option uses less memory usage but slower than the other
option. You also have the option to store only the lower triangular
portion of the covariance matrix (packed storage) when using this
option.
▪ pca_opts.storage - Options are ’Full’ and ’Packed’. Packed storage scheme uses only
lower triangular portion of symmetric matrix to compute eigen values.
▪ pca_opts.precision - Options are ’Double’ and ’Single’. Single precision is accurate up
to 7 digits after decimal place and uses 50% less memory usage when compared to
double precision.
▪ pca_opts.eig_solver - Options are ’Selective’ and ’All’. These options will be used
only when you use packed storage scheme. Use option ’All’ only when there are
convergence issues with the option ’Selective’.
• ‘Expectation Maximization’:
o pca_opts.stack_data - Options are as follows:
▪ ’Yes’ - This option assumes that there is enough RAM to stack the data sets.
▪ ’No’ - A data-set is loaded at a time to compute the transformation matrix.
o pca_opts.precision - Options are ’Double’ and ’Single’.
Group ICA/IVA Of fMRI Toolbox o pca_opts.tolerance - Enter stopping tolerance. Default is 1e-4.
o pca_opts.max_iter - Enter maximum number of iterations to use.
• ‘SVD’:
o pca_opts.precision - Options are ’Double’ and ’Single’.
o pca_opts.solver - Options are ’Selective’ and ’All’.
• ‘MPOWIT’:
o pca_opts.stack_data - Options are as follows:
▪ ’Yes’ - This option assumes that there is enough RAM to stack the data sets.
▪ ’No’ - A data-set is loaded at a time to solve the eigen value problem.
o pca_opts.precision - Options are ’Double’ and ’Single’.
o pca_opts.tolerance - Enter stopping tolerance. Default is 1e-6.
o pca_opts.max_iter - Enter maximum number of iterations to use.
o pca_opts.block_multiplier - Enter block multiplier. Default is set to 10.
• ‘STP’:
o pca_opts.precision - Options are ’Double’ and ’Single’.
o pca_opts.num_comp - Enter number of intermediate components to retain. Default is set to
500.
o pca_opts.numGroups - Number of subjects in each group. Default is set to 10.
• backReconType - Options are 1, 2, 3 and 4.
o 1 - Regular
o 2 - Spatial-temporal regression
o 3 - GICA3
o 4 - GICA
• numReductionSteps - The number of reduction steps used and is dependent on the number of
data-sets used. A maximum of two reduction steps is used.
• doEstimation - 1 means dimensionality estimation is done and PC step numbers are set to this
value. You could select max, mean or median for a particular PC step in variable estimation_opts.
• numOfPC1 - Number of PC for reduction step 1.
• numOfPC2 - Number of PC for reduction step 2.
• scaleType - Options are 0, 1, 2, 3 and 4.
o 0 - No scaling
o 1 - Scale components to percent signal change
o 2 - Z-scores
o 3 - Scaling in timecourses
o 4 - Scaling in maps and timecourses
• algoType - Currently, there are 16 ICA/IVA algorithms available in the GIFT toolbox. The algorithms
are as follows:
▪ 1 -
‘Infomax’
Group ICA/IVA Of fMRI Toolbox 94
▪ 2 -
‘FastICA’
▪ 3 -
‘ERICA’
▪ 4 -
‘SIMBEC’
▪ 5 -
‘EVD’
▪ 6 -
‘JADE OPAC’
▪ 7 -
‘AMUSE’
▪ 8 -
‘SDD ICA’
▪ 9 -
▪ 10 -
▪ 11 -
‘Semi-blind ICA’
‘Constrained ICA (Spatial)’
‘Radical ICA’
▪ 12 -
‘Combi’
▪ 13 -
‘ICA-EBM’
▪ 14 - ‘ERBM’
▪ 15 -
‘IVA-GL’
▪ 16 -
‘GIG-ICA’
▪ 17 – ‘IVA-L’
• refFunNames - Reference function or regressor names to constrain ICA time courses. This is needed
when using semi-blind ICA for the analysis.
• refFiles - Spatial reference or template files required to constrain the ICA source maps. This variable
is required when Constrained ICA (Spatial) and GIG-ICA algorithms are used for doing ICA. Enter the
files in a cell array.
3.14.2 Display
Display methods like Component Explorer, Composite Viewer and Orthogonal Viewer can be accessed
through a batch script. The function for running the batch file is icatb_batch_display. The syntax for
the function is as given below:
Type icatb_batch_display(inputFile) at the MATLAB command prompt
where inputFile is the file containing the necessary display parameters.
The display parameters in the input file are as follows:
• sourceDir - Directory where fMRI images are located.
• sourceFilePattern - File pattern for fMRI images.
• outputDir - Directory where the component images are located.
• compNumbers - Component numbers to plot.
• structFile - All the component images will be overlaid on this anatomical file.
• returnValue - Variable used for plotting activations or deactivations or activations and deactivations
on spatial map. There are four options like 1, 2, 3 and 4.
o 1 - ‘Positive and Negative’
o 2 - ‘Positive’
o 3 - ‘Absolute Value’
o 4 - ‘Negative’
• convertToZ - Convert image values to Z-scores. Options are 1 and 0. 1 means convert to Z-scores.
• thresholdValue - Z-threshold for spatial maps.
• imagesPerFigure - Number of images plotted per figure. Options are 1, 4, 9, 16 and 25.
• anatomicalPlane - Slice plane used for Component Explorer or Composite Viewer display methods.
Options used are ’axial’, ’sagittal’ and ’coronal’.
• displayType - Display method to use. Options are ’component explorer’, ’composite viewer’ and
’orthogonal viewer’.

3.14.3 Stats On Beta Weights
Statistics on beta weights can also be done using a batch script. Example batch file
(Input_data_stats_beta_weights.m) is in folder icatb/icatb_batch_files. The parameters in the batch file
are as follows:
• averageRuns - A value of 1 means beta weights will be averaged across runs or sessions. The number
of sessions will be set to 1.
• desCriteria - Design criteria used to test the significance of components. There are six options like:
– 1 - One sample t-test
– 2 - Two sample t-test
– 3 - One way anova between the groups
– 4 - One way anova between the regressors
– 5 - Two way anova where groups and regressors are used as independent variables
– 6 - Multiple Regression

• groupInfo - Variable containing information about the groups. This variable must be a cell array of size
number of groups by 3. Each row must contain a name for group, subject numbers and session
numbers. You can also use commands like load(’c:\healthy.asc’) in place of subject or session
numbers.
• selGroups - Groups used for doing statistics on beta weights.
• selConditions - Regressors used for doing statistics on beta weights.
• multi_regress_files - You can specify regressor files like age, test scores, etc in a cell array. The format
for the text files is ASCII or MAT.
• eq_regressors - This option is provided when one way anova (groups) design criteria is selected. For
example, you could do a one way anova between groups by subtracting one condition from another.
• contrastNames - A cell array containing contrast names.
• contrastMatrix - Each row of contrast matrix must equal to zero. The number of contrasts must equal
the number of rows of contrast matrix. Contrast matrix depends on the design criteria selected. The
description is as follows:
– One way anova (groups) - The length of contrast vector must equal the number of selected
groups like [g1, g2, etc].
– One way anova (regressors) - The length of contrast vector must equal the number of selected
regressors or conditions like [c1, c2, c3, c4, etc].
– Two way anova (groups, regressors) - The length of contrast vector must equal the number of
selected groups and regressors like [g1, g2, c1, c2, c3, c4, etc].
After entering the values for the variables in a batch file, type the following at the MATLAB command
prompt:
icatb_statistical_testing_TC(regressParamFile, userInputFile); where regressParamFile is the regression
parameters text file and userInputFile is the batch file.

3.14.4 Mancovan
Batch template for mancova is located at icatb\icatb_batch_files\input_mancovan.m. The following are
the variables:
• outputDir - Output directory to place the analysis results.
• ica_param_file - Full path to ICA parameter file.
• features - Options are spatial maps, timecourses spectra and FNC correlations.
• covariates - Enter covariates information in a cell array of dimensions no. of covariates by 4. The four
columns are covariate name, type, vector and transformation function. You could use file name
instead of entering covariate vector. This file must be ascii for continuous covariates and a text file
with new line, comma or tab as delimiter for categorical covariates. Transformation function will be
used only for continuous covariates.
• interactions - Specify pairwise model interactions. If you don’t want to use interactions, you could
leave it as empty.
• comp_network_names - Component networks. Enter name followed by values where values are
component numbers. The names information will be used in future release for advanced plotting.
• numOfPCs - Number of principal components used to reduce the data in voxel or spectra dimension
which will be used in multivariate tests. The vector length must match the no. of features.
• p_threshold - Significance threshold used in multivariate and univariate tests.
• TR - TR of the experiment in seconds.
After entering the parameters, use icatb_mancovan_batch(inputFile); at the command prompt.

3.14.5 Temporal dFNC
Batch template for temporal dFNC is located at icatb\icatb_batch_files\input_dfnc.m. The following are
the variables:
• outputDir - Output directory to place the analysis results.
• ica_param_file - Full path to ICA parameter file.
• comp_network_names - Component networks. Enter name followed by values where values are
component numbers. The names information will be used in future release for advanced plotting.
• TR - TR of the experiment in seconds.
• dfnc_params – Parameters used for despiking and filtering. Option is also provided to use L1
regularization when computing dFNC correlations.

3.15 GICA COMMAND LINE
Option is now provided to run group ICA in batch mode using minimum number of input parameters. Each
option should be preceded with “--“ prefix. Please use “help gica_cmd” at the MATLAB prompt for more
information. Some examples are shown below:
• “gica_cmd --data ‘C:\sub001.nii’ ‘C:\sub002.nii’” - Runs standard group ICA using two data
reductions and Infomax algorithm. Since the number of components is not provided, MDL
dimensionality estimation tool is used to determine the number of components. Note you could
also specify text file containing Nifti file names instead of entering file names by hand (“gica_cmd --
data ‘C:\files.txt’ ”).
• “gica_cmd -- data ‘C:\sub001.nii’ --n 15 --a combi” - Number of components is set to 15 and
algorithm is set to Combi.
• “gica_cmd --data ‘C:\sub001.nii’ ‘C:\sub002.nii’ ‘C:\sub003.nii’ --n 20 --reductions 1” - Runs group
ICA on multiple data-sets using one data reduction step i.e., the group PCA is directly done on the
stacked pre-processed data.
• “gica_cmd --data ‘C:\sub001.nii’ ‘C:\sub002.nii’ ‘C:\sub003.nii’ --templates ‘C:\spatial_ref.nii’ --a
gig-ica ” - Runs constrained spatial algorithm GIG-ICA using the given spatial reference Nifti files.
• “gica_cmd --data ‘C:\sub001.nii’ --icasso 5 --o ‘C:\tmp’ ” - ICASSO is run five times on the Infomax
algorithm. Results are written to specified output directory to ‘C:\tmp’.
• “gica_cmd --data ‘C:\files.txt’ --n 30 --reductions 2 --parallel 4” - Large data-sets are run in parallel
using the specified number of MATLAB workers after the “--parallel” prefix.
3.16 OUTPUT FILES NAMING
• Parameter file - File used for storing parameters before and after the analysis.
_ica_parameter_info.mat is the suffix used for parameter file.
• Reduction step file - After PCA, the information is stored in a MAT file. _pca_r is the suffix used for
reduction files.
• ICA step file - After ICA, the information is stored in a MAT file with the suffix _ica. The aggregate
images are written in Analyze or Nifti format with the suffix _agg__component_ica_.
• Back reconstruction step file - After back reconstruction step, the information is stored in a MAT file
with the suffix _ica_br.
• Calibrate step file - After scaling, the information is stored in a MAT file with the suffix _ica_c.
• Component map file - Component maps are stored with the suffix _component_ica_ in Analyze or
Nifti format. Subject component maps are stored as *sub*component_ica*nii.
• Component time course file - Component time course for a particular data-set is stored with the suffix
_timecourses_ica_ in Analyze or Nifti format.
Note: To load the image files, use icatb_loadData(file_name).

<div align="center">
  <img src="./Fig/F73.png" alt="Alt text" width="600">
  <p><em>Figure 3.69: Source Based Morphometry.</em></p>
</div

3.17 SOURCE BASED MORPHOMETRY
Source Based Morphometry (SBM) is a multivariate tool to study the gray matter differences between
the patients and controls (A. Caprihan, C. Abbott, J. Yamamoto, G. D. Pearlson, N. Bizzozero, J. Sui, and
V. D. Calhoun, 2011) and (L. Xu, K. Groth, G. Pearlson, D. Schretlen, and V. Calhoun, 2009). ICA is used
on the subject images to determine the maximally independent sources. Basically ICA decomposes
data into subject loading coefficients and component maps. It is similar to doing single subject single
session analysis in the GIFT except the timepoints are subject images. To invoke SBM (Figure 3.69),
type sbm or groupica smri at the MATLAB command prompt. The following are the differences
between the GIFT and SBM:

• Setup ICA - Default mask used in the SBM includes voxels greater than or equal to 1% of mean of
the data.
• Display - Subject explorer is excluded in the display GUI.
• Output files naming - Component maps are stored with the suffix *group*component*ica* in
Analyze or Nifti format. Subject component loading coefficients are stored with the suffix
*group*loading*coeff* in Analyze or Nifti format. To load the image files, use
icatb_loadData(file_name).
• Batch template is provided in icatb\icatb_batch_files\Input_sbm.m. Specify modalityType as
’smri’ and enter the parameters similar to one subject one session analysis as in the GIFT. After
entering the parameters, use icatb_batch_file_run(inputFile) at the MATLAB command prompt.
• Only remove components, write talairach tables and ICASSO utilities are included.

3.17.1 SBM Stats
We provide statistics tool to compute T-test, ANOVA and Multiple Regression on subject ICA loading
coefficients. To access the tool, use ”Utilities” drop down box (Figure 3.69) and select the loading
coefficients file (*group*coeff*). Figure 3.70 will open after selecting the loading coefficients. You need to
enter categorical covariates for anova and continuous covariates for multiple regression. Please see
Section 3.13.2 for adding covariates. When you click on Calculate button, statistics summary text
(*stats*summary*txt) file will be written to the disk.

<div align="center">
  <img src="./Fig/F74.png" alt="Alt text" width="600">
  <p><em>Figure 3.70: SBM Stats GUI.</em></p>
</div

3.18 INDEPENDENT VECTOR ANALYSIS
IVA-GL is based on a two-step procedure using IVA with multivariate Gaussian priors (IVA-G) (M.
Anderson, T. Adali and X.-L. Li, 2012) and IVA algorithm with a Laplacian prior (T. Kim, H. T. Attias, S.-Y. Lee,
and T.-W. Lee, 2007). IVA-GL uses only a single subject level PCA step and is shown to provide good
performance in capturing extreme subject variability (S. Ma, R.Phlypo, V.D. Calhoun, and T. Adali, 2013)
and (J. T. Dea, M. Anderson, E. Allen, V. D. Calhoun, and T. Adali, 2011). We used 3 subjects and 1 session
from Visuomotor data and extracted 16 components. Figure 3.71 shows top 4 components ranked based
on temporal regression value (R2).
Note: When analyzing large data-sets computational time and memory will impact the performance of
IVA-GL algorithm. To handle this, you could use IVA-L algorithm. By default, weights are initialized using
weights from the group PCA. We confirm our findings using a simulated data-set (Figure 3.72). Top row
shows individual subject components from a simulation and estimated subject components using IVA-GL.
Bottom row shows components estimated using IVA-L algorithm with group PCA initialization. IVA-L using
weights from the group PCA is comparable to IVA-GL (Figure 3.72).

<div align="center">
  <img src="./Fig/F75.png" alt="Alt text" width="600">
  <p><em>Figure 3.71: IVA Analysis.</em></p>
</div

<div align="center">
  <img src="./Fig/F76.png" alt="Alt text" width="600">
  <p><em>3.72: IVA Simulation.</em></p>
</div
  

3.19 DISPLAY TOOLS
Display tools like ‘Image Viewer’, ‘Component Explorer’, ‘Composite Viewer’, ‘Orthogonal Explorer’,
‘Component Viewer’ and ‘Group Networks’ are available. ‘Component Explorer’, ‘Orthogonal Explorer’ and
‘Component Viewer’ are standalone tools and are independent of the ICA parameter file. For specific
details about the display parameters, please see Section 3.10.1. We discuss below ‘Image Viewer’,
‘Component Viewer’ and ‘Group Networks’:

3.19.1 Image Viewer
Options to do image rendering and displaying components as montage or as orthogonal slices are
provided. You also have the option to use composite plot. Figure 3.73 will open when you click on ‘Image
Viewer’ in ‘Display Tools’ (Figure 3.2) and select file to display. Display parameters are the same as
described in Section 3.10.1. We selected ‘Render’ for option “Select display type”. By default, templated
selected for rendering is icatb_templates\render_single_subj.mat (Statistical Parameteric Mapping, 1991).
It is advised not to convert images to Z-scores if you are using T-maps. Figure 3.74 shows two task-related
components and a transiently task related component from visuomotor task in a composite plot. Also, orthogonal slices are shown in Figure 3.75. You could also invoke ‘Image Viewer’ using the following
commands:
• Montage:
icatb_image_viewer('C:\Users\Srinivas\mrn\results\visuo\Visuo_agg__component_ica_.nii,2',
'display_type', 'montage', 'structfile', fullfile(fileparts(which('gift.m')), 'icatb_templates',
'ch2bet.nii'), 'threshold', 1.0, 'slices_in_mm', (-40:4:72), 'convert_to_zscores', 'yes', 'image_values',
'positive');
• Ortho:
icatb_image_viewer('C:\Users\Srinivas\mrn\results\visuo\Visuo_agg__component_ica_.nii,2',
'display_type', 'ortho', 'structfile', fullfile(fileparts(which('gift.m')), 'icatb_templates', 'ch2bet.nii'),
'threshold', 1.0, 'convert_to_zscores', 'yes', 'image_values', 'positive');
• Render:
icatb_image_viewer('C:\Users\Srinivas\mrn\results\visuo\Visuo_agg__component_ica_.nii,2',
'display_type', 'render', 'threshold', 1.0, 'convert_to_zscores', 'yes', 'image_values', 'positive');
Orthogonal viewer gives user the options to move the cursor interactively around slices. Also, when you
use right click on the figure (Figure 3.75), context menu is shown which lets you set the voxel position in
millimeters, go to maximum voxel for each component or voxels where maximum number of components
are found.

<div align="center">
  <img src="./Fig/F77.jpg" alt="Alt text" width="600">
  <p><em>Figure 3.73: Image Viewer GUI.</em></p>
</div

<div align="center">
  <img src="./Fig/F78.jpg" alt="Alt text" width="600">
  <p><em>Figure 3.74: Rendered Image.</em></p>
</div

<div align="center">
  <img src="./Fig/F79.png" alt="Alt text" width="600">
  <p><em>Figure 3.75: Composite ortho-slices.</em></p>
</div

<div align="center">
  <img src="./Fig/F80.png" alt="Alt text" width="600">
  <p><em>Figure 3.76: Component Viewer GUI.</em></p>
</div

3.19.2 Component Viewer
Component viewer displays orthogonal slices of the selected viewing set and mean with standard error of
mean of spectra across data-sets (Figure 3.77). The following GUI (Figure 3.76) will open when you
selected the anatomical file to overlay components and selected the viewing set. Display parameters are
similar to display GUI parameters (3.10.1). We explain key options below:
“Enter TR in seconds”: Enter the TR of the experiment in seconds. For accurate results of spectra, you need
to use exact TR.
“Enter Low and High Frequency Limits to compute fALFF” - You need to enter the low and high frequency
limits to compute ratio of low to high frequency power. Power is calculated by computing area under the
curve. To compute low and high frequency power, frequencies less than lower limit and frequencies higher
than higher limit are used respectively.
“Average timecourses across sessions?” - For block design, averaging timecourses across sessions is
preferred. If your design is event related or resting state, it is preferred not to average timecourses across
sessions.
“Select Results Format” – Option is now provided to export results to HTML or PDF file.

<div align="center">
  <img src="./Fig/F81.png" alt="Alt text" width="600">
  <p><em>Figure 3.77: Component Viewer.</em></p>
</div

3.19.3 Network Summary
Network summary tool lets you organize components by network names. Optionally, you could also
provide FNC matrix. FNC matrix is a 2D numeric array containing correlations and is of dimensions
components by components. The following GUI will open and the options in the GUI are shown below:

<div align="center">
  <img src="./Fig/F82.png" alt="Alt text" width="600">
  <p><em>Figure 3.78: Network summary GUI.</em></p>
</div

• Add components: Enter network name and select components corresponding to the network name
(Similar to ‘Add Components’ button in Figure 3.41).
• Enter prefix: Results HTML file will be saved with this prefix.
• Enter threshold: Enter threshold for spatial maps.
• Convert to z-scores: Option is provided to convert component maps to Z-scores.
• Select image values: You have the option to display positive, positive and negative, absolute value
and negative values of the spatial maps.
• Enter FNC label: Enter a label for FNC correlations which will be used in the matrix and
connectogram.
• Select anatomical: By default, icatb/icatb_templates/ch2bet.nii file is used as anatomical file for
overlaying the components.

When you click on Ok button, composite rendered plots, composite orthogonal slices, stacked orthogonal
slices, FNC matrix viewer and connectogram2 of FNC correlations are generated. Figures Figure 3.79 and
Figure 3.80 show composite orthogonal views, connectogram of FNC correlations and stacked orthogonal
slices.

<div align="center">
  <img src="./Fig/F83.png" alt="Alt text" width="600">
  <p><em>Figure 3.79: Composite ortho-slices.</em></p>
</div

2 Components are plotted in a circle and are color coded based on the network names. Correlations are plotted using bezier
curves (Komarov, 2013) and color of the curves is based on the colormap defined at the bottom. Component spatial maps are
plotted outside the circle in sagittal view.

<div align="center">
  <img src="./Fig/F84.png" alt="Alt text" width="600">
  <p><em>Figure 3.80: Connectogram of FNC correlations.</em></p>
</div


4 PROCESS INVOLVED IN GROUP ICA

In this chapter, the process involved in group ICA is described. This chapter is divided into five sections. Each
section is a step involved in group ICA. In Section 4.1, data reduction step is discussed. In Section 4.2, ICA
process and the different ICA algorithms used in GIFT are explained. In Sections 4.3, brief description about
back-reconstruction is included. In Section 4.4, calibrating the components images and time-courses is
discussed. Group statistics on components is discussed in Section 4.5.
4.1 DATA REDUCTION (PCA)
Data reduction is a step to reduce the size of the subject’s functional data. Principal Components Analysis
(PCA) is used as a technique to reduce the dimensions. At most two data reduction steps are used for multi-
subject analysis.
• One data reduction Step - Group PCA components are directly estimated from the stacked pre-processed
data.
• Two data reduction steps - A single subject might be reduced from 53*63*34*220 to 53*63*34*50. After
each subject’s functional data is reduced, the subjects are then concatenated into one group and put
through another data reduction step.
Note: When using one common data reduction step on multiple subjects, data for each subject needs to be
normalized using intensity normalization or variance normalization. Also, higher number of components
needs to be estimated from the data when compared to two data reduction step.
4.2 INDEPENDENT COMPONENT ANALYSIS
Independent Component Analysis (ICA) is used to find independent components (ICs). GIFT includes a number
of ICA algorithms that are available online and on ICALAB (A. Cichocki, S. Amari, K. Siwek, T. Tanaka, 2003).
Here we briefly introduce some of the ICA algorithms included in GIFT and cite relevant references. We also
discuss a few parameters that affect their separation performance and some of the observations we obtained
in our runs with simulated and real fMRI data (N. Correa, T. Adali, Yi-Ou Li and V. Calhoun, 2005) using
Infomax, FastICA, Jade, SIMBEC and AMUSE.
Infomax uses a fixed sigmoid nonlinearity as the score function and hence emphasizes the estimation of
sources that are super-Gaussian, i.e., have probability density functions (pdfs) that are heavier-tailed and
more peaky than the Gaussian. Hence, the performances of algorithms like Infomax and FastICA that use a
fixed nonlinearity tend to be biased towards certain types of pdfs, in that they provide better estimate for certain classes of sources and hence cannot maximally optimize independence. Algorithms like ICA-EBM
however use a more flexible density model providing more accurate estimation of sources/components with a
broader class of underlying pdfs.
4.2.1 Infomax
Infomax (A. J. Bell and T. J. Sejnowski, 1995) maximizes the information transfer from the input to the output
of a network using a non-linear function. A majority of applications of ICA to fMRI use Infomax since the
sources of interest in this case are super gaussian in nature and the algorithm favors separation of super-
gaussian sources. However, the artifacts present in fMRI data typically have sub-gaussian distributions. To
improve separation of the mixture containing both super-gaussian and sub-gaussian sources, Extended
Infomax (T. W. Lee, M. Girolami, and T. J. Sejnowski, 1999) can be used.
To use Extended Infomax, choose ’1’ instead of the default of ’0’ while selecting ICA options for the Infomax
algorithm. Based on our experiments, we observed that Infomax is a reliable choice for performing ICA on
fMRI data. Z-scores for Infomax were higher than the other algorithms for the task-related source, indicating
that Infomax achieves a higher contrast to noise ratio. Repeated runs showed that the changing initial random
condition does not change results significantly. Infomax is much slower than the other algorithms listed in the
toolbox.
4.2.2 Fast ICA
FastICA (A. Hyvarinen and E. Oja, 1997) maximizes the higher order statistics or negentropy of the output to
maximize the non-gaussianity of the estimated sources using fixed point iterations. Two approaches exist: The
symmetric approach estimates all the ICs in parallel and the deflationary approach estimates the ICs one at a
time. The tanh, pow3, gauss and skew non linearities can be used (Hyvarinen, A., 1999).
The desired non-linearity can be chosen while selecting ICA options for FastICA. In our experiments, we used
FastICA in the symmetric mode and compared results obtained using the non linearities tanh, pow3 and
gauss. On simulated data, this algorithm does better in terms of spatial correlation of the estimated sources
with the original sources, for super-gaussian sources when compared to the other sources. For smaller
number of components (number of components=5), FastICA with the gauss non-linearity provides better
performance compared to the other two non-linearities for the gaussian and sub-gaussian sources. However,
for a slightly larger simulated set (number of components=8), all three non-linearities result in very similar
performance. Overall, the general performance of FastICA using tanh is better than the results obtained using
the other two non-linearities. For actual fMRI data, we observed that for the transiently task-related
component the spatial extent is slightly higher in FastICA as compared to Infomax. FastICA is slow when it has
convergence problems and in this case it would be advisable to use the stabilized version of the algorithm.
This can be done by changing the stabilization option to ’ON’, while selecting the ICA options.
4.2.3 JADE OPAC
JADE (joint approximate diagonalization of eigenmatrices) (J. F. Cardoso and A. Souloumiac), uses the Jacobi
technique, to perform joint approximate diagonalization on fourth order cumulant matrices to achieve spatial
independence among the sources. The version of JADE included in GIFT is MATLAB optimized with a reduced
number of eigen matrices (A. Cichocki, S. Amari, K. Siwek, T. Tanaka, 2003). JADE is fast and the results are
comparable to those obtained using Infomax. In the case of transiently task related components this
algorithm shows spatial extent of activations to be higher than the obtained using Infomax.
4.2.4 SIMBEC
SIMBEC (simultaneous blind extraction using cumulants) (S. Cruces, A. Cichocki and S. Amari, 2001), uses
natural gradient ascent in a Stiefel manifold to simultaneously extract sources using a contrast function based
on higher order cumulants with a learning rate that provides fast convergence.
In our simulations, we observed that for smaller number of components, SIMBEC performs well for the
sources of interest. However, SIMBEC may prove useful to identify the sub-gaussian sources, i.e. artifacts in
fMRI data as its performance for these sources was consistently observed to be very good. SIMBEC is also
observed to be one of the faster algorithms.
4.2.5 AMUSE
AMUSE (algorithm for multiple unknown signal extraction) (L. Tong, V. C. Soon, Y. F. Huang and R. Liu, 1991), is
a second order Blind Source Separation algorithm that utilizes the structure within the data to obtain
uncorrelated components. It performs singular value decomposition on the shifted cross-variance matrix and
the shift should be chosen such that the autocorrelations of the sources at that shift are non-zero and as
different from each other as possible. The default shift is set to ’1’.
AMUSE is highly dependent on the differentiability of the spectra i.e. the autocorrelation of the sources
should be different, for a given delay and its performance suffers greatly when this condition is not met. In
our simulations, we observed that this condition is limiting for fMRI data especially when the number of
sources is increased.
4.2.6 ERICA
ERICA (equivariant robust ICA) (S. Cruces, L. Castedo, A. Cichochki, 2000) novel blind source separation
algorithms using cumulants) uses a cumulant based entropy cost function instead of a nonlinearity. The
algorithm uses quasi-Newton iterations and converges at a saddle point of the entropy cost function. The
algorithm achieves isotropic convergence, is fast and is independent of the source distributions regardless of
Gaussian noise.
4.2.7 EVD
EVD (eigen value decomposition) algorithm (P. Georgiev and A. Cichocki, 2001) is based on second order
statistics and very similar to AMUSE, the main difference being that EVD uses higher order correlations
instead of second order correlations and is based on non-smooth optimization theory. To achieve separation,
the source signals are required to have linearly independent higher self-correlation functions of even order.
The algorithm does not assume non-gaussianity, non-stationarity and independence.
4.2.8 Constrained ICA (Spatial)
Constrained ICA (Q. Lin, J. Liu, Y. Zheng, H. Liang and V. D. Calhoun, 2010) is a semi-blind ICA algorithm that
utilizes prior information about desired sources as reference signals to extract only the desired sources. This
algorithm uses fixed point iteration scheme (fICA-R) for optimizing the constrained ICA contrast function.
Compared with the Newton-like ICA with reference, the fICA-R algorithm has the following advantages:
• The fICA-R algorithm has no learning rate and is insensitive to the initialization.
• The fICA-R algorithm is simplified since no second derivatives are needed.
The resulting independent components have higher SNR ratio than traditional ICA algorithms.
4.2.9 GIG-ICA
Group information guided ICA (GIG-ICA) (Y. Du, Y. Fan, 2013) uses a no data reduction approach and
aggregate component maps from previous group ICA analysis as reference to estimate sources of interest for
each subject.
4.2.10 Real-valued ICA-EBM
ICA by entropy bound minimization (X.-L. Li and T. Adali, Oct 2010) provides flexible density matching through
use of four measuring functions based on the maximum entropy principle. Four nonlinearities are used as
measuring functions for calculating the entropy bound, and the associated maximum entropy density can be
symmetric or skewed, heavy-tailed or not heavy-tailed.
4.2.11 Real-valued ICA-ERBM
ICA by entropy rate bound minimization (X.-L. Li and T. Adali, March 2010) takes both non-Gaussianity and
sample correlation into account by minimizing mutual information rate. It is originally introduced as Full Blind
Source Separation (FBSS). The algorithm by assuming the sources are outputs of linear systems driven by
independently and identically distributed (i.i.d.) noise, the entropy rate estimation problem is converted to an
entropy estimation problem solved using EBM.
More information on algorithms is shown in the algorithm table in the Appendix 6.8.
115
4.3 BACK-RECONSTRUCTION
The components resulting from ICA represent group components and therefore, is the motivation for adding
the back-reconstruction step. GICA based back-reconstruction methods uses the aggregate components of ICA
and the results from data reduction step to compute the individual subject components whereas Spatial-
temporal regression approach uses aggregate components and original data to reconstruct individual subject
components.
4.4 SCALING COMPONENTS
The spatial maps and time courses of components have arbitrary units after the back reconstruction step.
Component spatial maps and timecourses can be scaled using percent signal change, Z-scores, scaling in
timecourses or scaling in timecourses and maps. It is preferred not to scale components if you have scaled
original data using intensity normalization or variance normalization.
4.5 GROUP STATS
Statistics is performed on the group of subjects. Mean, standard deviation and t-maps are calculated on the
group of subjects. To give an illustration, let us say M data-sets are used and N components are extracted for
each data-set. The mean, standard deviation and t-map are calculated for each component over the number
of data-sets used. This will produce N components for mean, standard deviation and t-map.
5 BIBLIOGRAPHY
(1991). Retrieved from Statistical Parameteric Mapping: http://www.fil.ion.ucl.ac.uk/spm/
(1995). Retrieved from AFNI: http://afni.nimh.nih.gov/afni
(1997). Retrieved from EEGLAB Toolbox: http://sccn.ucsd.edu/eeglab/
(2003). Retrieved from ICASSO Toolbox: http://www.cis.hut.fi/projects/ica/icasso/
(2004). Retrieved from MELODIC: http://www.fmrib.ox.ac.uk/fsl/melodic/index.html
(2007). Retrieved from GLASSO: http://cran.r-project.org/web/packages/glasso/
(2011). Retrieved from Chronux: http://chronux.org
A. Caprihan, C. Abbott, J. Yamamoto, G. D. Pearlson, N. Bizzozero, J. Sui, and V. D. Calhoun. (2011). Source-
based morphometry analysis of group differences in fractional anisotropy in schizophrenia. Brain
Connectivity, 133-145.
A. Cichocki, "Blind signal processing methods for analyzing multichannel brain signals," System, vol. 1, p. 2,
2004.
A. Cichocki, S. Amari, K. Siwek, T. Tanaka. (2003). ICALAB Toolboxes. Retrieved from
http://www.bsp.brain.riken.jp/ICALAB.
A. Garrity, G. D. Pearlson, K. McKiernan, D. Lloyd, K. A. Kiehl, and V. D. Calhoun. (2007). Aberrant default mode
functional connectivity in schizophrenia” Am.J.Psychiatry. Am.J.Psychiatry, 164, 450-457.
A. Hyvarinen and E. Oja. (1997). A fast fixed-point algorithm for independent component analysis. Neural
Computing, 9, 1483-1492.
A. J. Bell and T. J. Sejnowski. (1995). An information maximisation approach to blind separation and blind
deconvolution. Neural Computing, 1129-1159.
A. R. Franco, A. Pritchard, V. D. Calhoun, A. R Mayer. (2009). Inter-rater and Inter-method Reliability for
Selecting the Default Mode Network during Data-Driven Analyses. HBM, 30, 2293-2303.
A. Michael, M. Anderson, R. Miller, T. Adali, and V. D. Calhoun, "Preserving subject variability in group fMRI
analysis: Performance evaluation of GICA versus IVA," Frontiers in Systems Neuroscience, vol. 8, pp. 106-123,
2014.
A. von Luhmann, Z. Boukouvalas, K.-R.M•uller, and T. Adali, "A new blind source separation framework for
signal analysis and artifact rejection in functional near-infrared spectroscopy," NeuroImage, 2019.
B. Hong, G. D. Pearlson, and V. D. Calhoun, "Source density-driven independent component analysis approach
for fmri data," Human brain mapping, vol. 25, no. 3, pp. 297-307, 2005.
E. Allen, E. Damaraju, S. M. Plis, E. Erhardt, T. Eichele, and V. D.Calhoun. (2012). Tracking whole-brain
connectivity dynamics in the resting state. Cereb Cortex.
E. Allen, E. Erhardt, E. Damaraju, W. Gruner, J. Segall, R. Silva, M. Havlicek, S. Rachakonda, J. Fries, R.Kalyanam,
A. Michael, J. Turner, T. Eichele, S. Adelsheim, A. Bryan, J. R. Bustillo, V. P. Clark, S. Feldstein,F. M.
Filbey, C. Ford, et al. (2011). A baseline for the multivariate comparison of resting state networks.
Frontiers in Human Neuroscience.
E. Allen, E. Erhardt, T. Eichele, A. R. Mayer, and V. D. Calhoun. (2010). Comparison of pre-normalization
methods on the accuracy of group ICA results. Barcelona, Spain: HBM.
E. Allen, T. Eichele, L. Wu, and V. D. Calhoun. (2013). EEG Signatures of Functional Connectivity States. Seattle.
E. Erhardt, S. Rachakonda, E. Bedrick, T. Adali, and V. D. Calhoun. (2010). Comparison of multi-subject ICA
methods for analysis of fMRI data. Barcelona, Spain: HBM.
E. G. Learned-Miller, J. W. Fisher III, T.-W. Lee, J.-F. Cardoso, E. Oja, and S.-I. Amari, "ICA using spacings
estimates of entropy," Journal of Machine Learning Research, vol. 4, pp. 1271-1295, 2003.
Glahn, D. (2000). SPM fMRI Analysis.
Hyvarinen, A. (1999). Fast and robust fixed-point algorithms for independent component analysis. Neural
Networks, 10, 626-634.
J. F. Cardoso and A. Souloumiac. (n.d.). Blind beamforming for non gaussian signals. IEEE, 140(6), 362-370.
J. T. Dea, M. Anderson, E. Allen, V. D. Calhoun, and T. Adali. (2011). IVA for multi- subject fMRI analysis: A
comparative study using a new simulation toolbox. Beijing, China: IEEE Workshop on Machine Learning
for Signal Processing (MLSP).
Knight, J. (2003). Signal Fraction Analysis and Artifact Removal in EEG. Colorado State University, Fort Collins,
MS Thesis.
Komarov, O. (2013). Schemaball. Retrieved from
https://www.mathworks.com/matlabcentral/fileexchange/42279-okomarov-
schemaball?requestedDomain=www.mathworks.com.
L. Tong, V. C. Soon, Y. F. Huang and R. Liu. (1991). Indeterminacy and identifiability of blind identification. IEEE
Trans. Circuits Sys., 38, 499-509.
L. Tong, V. Soon, Y. Huang, and R. Liu, "AMUSE: a new blind identification algorithm," in IEEE International
Symposium on Circuits and Systems, vol. 3, pp. 1784-1787, May 1990.
L. Xu, K. Groth, G. Pearlson, D. Schretlen, and V. Calhoun. (2009). Source Based Morphometry: The Use of
Independent Component Analysis to Identify Gray Matter Differences with Application to
Schizophrenia. HBM, 711-724.
M. Anderson, T. Adali and X.-L. Li. (2012). Joint Blind Source Separation of Multivariate Gaussian Sources:
Algorithms and Performance Analysis. IEEE Trans. Signal Process, 60, 1672-1683.
M. J. McKneown, Scott Makeig, Greg G. Brown, Tzyy-Ping Jung, Sandra S. Kindermann, Anthony J. Bell and
Terrence J. Sejnowski. (1998). Analysis of fMRI Data by Blind Separation Into Independent Spatial
Components. HBM, 6, 160-188.
N. Correa, T. Adali, and V. D. Calhoun, "Performance of blind source separation algorithms for fMRI analysis
using a group ICA method," Magnetic Resonance Imaging, vol. 25, no. 5, pp. 684-694, 2007.
N. Correa, T. Adali, Yi-Ou Li and V. Calhoun. (2005). Comparison of Blind Source Separation algorithms for
fMRI. ICASSP, 401-404.
N. Filippini, B. J. MacIntosh, M. G. Hough, G. M. Goodwin, G. B. Frisoni, S. M. Smith, P. M. Matthews, C.F.
Beckmann, and C. E. Mackay. (2009). Distinct patterns of brain activity in young carriers of the APOE-
epsilon4. Proc Natl Acad Sci USA, 106, 7209-7214.
P. Georgiev and A. Cichocki. (2001). Blind source separation via symmetric eigenvalue decomposition. Proc.
Sixth International Symposium on Signal Processing and its Applications, Shangri-La Hotel, Kuala
Lumpur, Malaysia, 17-20.
P. Tichavsky, Z. Koldovsky, E. Doron, A. Yeredor, and G. Gomez-Herrero, "Blind signal separation by
combining two ica algorithms: Hos-based eca and time structure-based wasobi," pp. 1-5, 2006.
Q. Lin, J. Liu, Y. Zheng, H. Liang and V. D. Calhoun. (2010). Semiblind Spatial ICA of fMRI Using Spatial
Constraints. HBM, 31(7), 1076-1088.
Q. Long, S. Bhinge, Y. Levin-Schwartz, Z. Boukouvalas, V. D. Calhoun, and T. Adali, "The role of diversity in
data-driven analysis of multi-subject fMRI data: Comparison of approaches based on independence and
sparsity using global performance metrics," Human brain mapping, vol. 40, no. 2, pp. 489-504, 2019.
Q. Long, C. Jia, Z. Boukouvalas, B. Gabrielson, D. Emge, and T. Adali, "Consistent run selection for independent
component analysis: Application to fmri analysis," in 2018 IEEE International Conference on Acoustics, Speech
and Signal Processing (ICASSP), pp. 2581-2585, IEEE, 2018.
Robyn L. Miller, M. Y. (2016). Higher Dimensional Meta-State Analysis Reveals Reduced Resting fMRI
Connectivity Dynamism in Schizophrenia Patients. PLOS .
S. Bhinge, R. Mowakeaa, V. D. Calhoun, and T. Adali. (2019), "Extraction of time-varying spatio-temporal
networks using parameter-tuned constrained IVA," IEEE transactions on medical imaging.
S. Choi, A. Cichocki, H.-M. Park, and S.-Y. Lee, "Blind source separation and independent component analysis:
A review," Neural Information Processing-Letters and Reviews, vol. 6, no. 1, pp. 1-57, 2005.
S. Cruces, A. Cichocki and S. Amari. (2001). Criteria for the simultaneous blind extraction of arbitrary groups of
sources. San Diego, California, USA: Int. Conf. Independent Component Analysis and Blind Sig.
Separation.
S. Cruces, L. Castedo, A. Cichochki. (2000). Novel blind source separation algorithms using cumulants. IEEE
International Conference on Acoustics, Speech, and Signal Processing, 3152-3155.
S. Cruces, L. Castedo, and A. Cichocki, "Robust blind source separation algorithms using
cumulants,"Neurocomputing, vol. 49, no. 1-4, pp. 87-118, 2002.
S. Ma, N. Correa, X.-L. Li, T. Eichele, V. D. Calhoun, and T. Adali, "Automatic identication of functional clusters
in fMRI data using spatial dependence," IEEE Transactions on Biomedical Engineering, vol. 58, no. 12, pp.
3406-3417, 2011.
S. Ma, R.Phlypo, V.D. Calhoun, and T. Adali. (2013). Capturing group variability using IVA: A simulation study
and graph-theoretical analysis. Vancouver, Canada: IEEE Int. Conf. Acoust., Speech, Signal Processing
(ICASSP).
S. Ma, V. Calhoun, R. Phlypo and T. Adali. (2014). Dynamic changes of spatial function network connectivity in
healthy individuals and schizophrenia patients using independent vector analysis. NeuroImage, 90,
196-206.
S.Roweis. (1998). EM algorithms for PCA and sensible PCA. Advances in Neural Information Processing
Systems.
T. Adali, M. Anderson, and G.-S. Fu, "Diversity in independent component and vector analyses: Identi ability,
algorithms, and applications in medical imaging," IEEE Signal Processing Magazine, vol. 31, pp. 18-33, May
2014).
T. Kim, H. T. Attias, S.-Y. Lee, and T.-W. Lee. (2007). Blind Source Separation Exploiting Higher-Order
Frequency Dependencies. IEEE Trans. Audio Speech Lang. Process., 15, 70-79.
T. Kim, T. Eltoft, and T.-W. Lee, Independent vector analysis: "An extension of ICA to multivariate
components," in Independent Component Analysis and Blind Signal Separation (J. Rosca, D. Erdogmus, J.
Prncipe, and S. Haykin, eds.), vol. 3889 of Lecture Notes in Computer Science, pp. 165-172, Springer Berlin /
Heidelberg, 2006.
T. W. Lee, M. Girolami, and T. J. Sejnowski. (1999). Independent component analysis using an extended
Infomax algorithm for mixed sub-Gaussian and super-Gaussian sources. Neural Computing, 11(2), 417-
441.
V. D. Calhoun, T. Adal, M. C. Stevens, K. A. Kiehl, and J. J. Pekar, "Semi-blind ICA of fMRI: a method for utilizing
hypothesis-derived time courses in a spatial ICA analysis," NeuroImage, vol. 25, no. 2, pp. 527-538, 2005.
V.D. Calhoun, T. Adali, G.D. Pearlson, and J.J. Pekar. (2001). A Method for Making Group Inferences From
Functional MRI Data Using Independent Component Analysis. HBM, 14, 140-151.
V.D. Calhoun, T. Adali, J.J. Pekar, and G.D. Pearlson. (2003). Latency (in) Sensitive ICA: Group Independent
Component Analysis of FMRI Data in the Temporal Frequency Domain. NeuroImage, 20(3), 1661-1669.
W. Du, Y. Levin-Schwartz, G.-S. Fu, S. Ma, V. D. Calhoun, and T. Adali, "The role of diversity in complex ICA
algorithms for fMRI analysis," Journal of Neuroscience Methods, vol. 264, pp. 129-135, 2016.
W. Du, S. Ma, G-S. Fu, V. Calhoun, and T. Adalı. (2014). A novel approach for assessing reliability of ICA for
fMRI analysis. Florence, Italy: ICASSP.
X.-L. Li and T. Adali. (March 2010). Blind spatiotemporal separation of second and/or higher-order correlated
sources by entropy rate minimization. Dallas, TX: IEEE Int. Conf. Acoust., Speech, Signal Processing
(ICASSP).
X.-L. Li and T. Adali. (Oct 2010). Independent component analysis by entropy bound minimization. IEEE Trans.
Signal Processing, 58(10), 5151-5164.
Y. Du, Y. Fan. (2013). Group information guided ICA for fMRI data analysis. NeuroImage, 69, 157-197.
Y.-O. Li, T. Adali and V. D. Calhoun. (2007). Estimating the number of independent components for fMRI data.
HBM, 28, 1251-1266.
Z. Boukouvalas, Y. Levin-Schwartz, and T. Adali, "Enhancing ICA performance by exploiting sparsity:
Application to fMRI analysis," in Acoustics, Speech and Signal Processing (ICASSP), 2017 IEEE International
Conference on, pp. 2532-2536, 2017.
Z. Boukouvalas, Y. Levin-Schwartz, V. D. Calhoun, and T. Adali, "Sparsity and independence: Balancing two
objectives in optimization for source separation with application to fMRI analysis," Journal of the Franklin
Institute, 2017.

6 APPENDIX

6.1 EXPERIMENTAL PARADIGMS
The GIFT contains an example data-set which employs visuomotor paradigm (Figure 6.1). The paradigm
contains two identical but spatially offset, periodic, visual stimuli, shifted by 20 seconds from one another.
The visual stimuli were projected via an LCD projector onto a rear-projection screen subtending approximately
25 degrees of visual field, visible via a mirror attached to the MRI head coil. The stimuli consisted of an 8 Hz
reversing checkerboard pattern presented for 15 seconds in the right visual hemi-field, followed by 5 seconds
of an asterisk fixation, followed by 15 seconds of checkerboard presented to the left visual hemi-field,
followed by 20 seconds of an asterisk fixation. The 55 second set of events was repeated four times for a total
of 220 seconds. The motor stimuli consisted of participants touching their right thumb to each of their four
fingers sequentially, back and forth, at a self-paced rate using the hand on the same side on which the visual
stimulus is presented. fMRI data from this paradigm, when analyzed with standard ICA, separates into two
different task-related components (one in left visual and motor cortex, one in right visual and motor cortex).

<div align="center">
  <img src="./Fig/F85.jpg" alt="Alt text" width="600">
  <p><em>Figure 6.1: Visuomotor Paradim.</em></p>
</div
  
6.2 DEFAULTS
Defaults used in GIFT toolbox are in icatb_defaults.m file. The variable names are in capital letters.
Explanation of some of the variables is given below:
• FUNCTIONAL_DATA_FILTER - Variable used for listing functional data with the specified file pattern. You
can also write Nifti images by changing the file pattern to *.nii.
• Colors: Colors are RGB values i.e., [0 0 0] means black. Background color can be changed by changing
variable values. The variable names are listed below for figures and user interface controls:
– BG_COLOR: Figure background color.
– BG2_COLOR: User interface controls background color except push button.
– FONT_COLOR: User interface controls font color except push button.
– BUTTON_COLOR: Push button background color.
– BUTTON_FONT_COLOR: Push button font color.
– Fonts for user interface controls:
▪ UI_FONTNAME: Font name.
▪ UI_FONTUNITS: Font units.
▪ UI_FS: Font size.
• Display Defaults: Defaults in display GUI are plotted first. These can be changed by accessing variables
like:
– SORT_COMPONENTS: Options available are ’No’ to ’Yes’.
– IMAGE_VALUES: Options available are ’Positive’, ’Positive and Negative’, ’Absolute Value’ and
’Negative’.
– CONVERT_Z: Options are ’Yes’ and ’No’.
– THRESHOLD_VALUE: Threshold value to use voxels above or equal to the threshold.
– IMAGES_PER_FIGURE: Options are ’1’, ’4’, ’9’, ’16’, ’25’.
– ANATOMICAL_PLANE: Options are ’axial’, ’sagittal’ and ’coronal’.
• DETRENDNUMBER: Detrend defaults for ICA time courses can be changed by changing the variable value.
Options are 0, 1, 2 and 3.
• Smoothing parameters: When SMOOTHPARA variable is changed to ’Yes’ the time courses are smoothed
by the value indicated in the variable SMOOTHINGVALUE.
• FLAG_ACKNOWLEDGE_CREATORS: Variable used to display acknowledgement for creators. You can turn
off the dialog box by changing value to ’off’.
• ICAOPTIONS_WINDOW_DISPLAY: Variable used to display ICA options window. You can turn off the
figure window by changing value to ’off’.
• STORE_DIRECTORY_INFORMATION: When this variable is changed to ’Yes’, directories specified in cell
array DIRS_TO_BE_STORED are stored in the file selection window.

• ZIP_IMAGE_FILES: When this variable is set to ’Yes’, the component images will be compressed to a zip
file based on their viewing set.
• METHOD_ENTERING_REGRESSORS: Variable has three options like ’AUTOMATIC’, ’GUI’ and ’BATCH’ for
temporal sorting. Each option is explained below:
– ’AUTOMATIC’ - Regressors in SPM.mat file will be used directly. For ’Different regressors over
sessions’ or ’Different regressors for subjects and sessions’ session related regressors will be used.
– ’GUI’ - Figure window will open to select regressors.
– ’BATCH’ - Regressors can be entered using a text file by specifying the file name. This is the best way
to enter regressors if you have many data-sets and selected ’Different regressors over subjects and
sessions’.
Note:
• TXTFILE_REGRESSORS is the variable used for specifying the sorting text file.
• Sorting text file specified in defaults will not be used if you had changed using Display GUI.
• FLIP_ANALYZE_IMAGES: Flip parameter for the analyze images. Default value is 0.
• NUM_RUNS_GICA: Number of times ICA will be run. Default is 1.
• DEFAULT_MASK_OPTION: Mask is calculated by doing a Boolean AND of voxels that surpass or equal the
mean. By default first file for each subject is used. You can use all files by changing variable value to ’all
files’.
• OPEN_DISPLAY_GUI: Option is provided to open the display GUI automatically after the analysis. You can
turn off the option by changing variable value to 0.
• CENTER_IMAGES: A value of 1 means subject spatial maps will be centered based on the peak of the
distribution.
• PREPROC_DEFAULT: Data pre-processing default.
– 1 - ‘Remove mean per time point’
– 2 - ‘Remove mean per voxel’
– 3 - ‘Intensity normalization’
– 4 – ‘Variance normalization’
• PREPROC_DEFAULT: Data pre-processing default.
– 1 - ‘Standard’
– 2 - ‘Expectation Maximization’
– 3 - ‘SVD’
– 4 - ‘MPOWIT’
– 5 – ‘STP’
• BACKRECON_DEFAULT: Back-reconstruction default.
– 1 - Regular
– 2 - Spatial-temporal Regression
– 3 - GICA3
– 4 - GICA
• SCALE_DEFAULT: SCALE default.
– 0 - No scaling
– 1 - Scale To Original Data(%)
– 2 - Z-scores
– 3 - Scaling in Timecourses
– 4 - Scaling in Maps and Timecourses

<div align="center">
  <img src="./Fig/F86.png" alt="Alt text" width="600">
  <p><em>Figure 6.2: Timecourse Options.</em></p>
</div


6.3 OPTIONS WINDOW
When you click ”Timecourse Options” sub menu in Options Menu (Figure 3.18), options window (Figure 6.2)
appears with the defaults used from the icatb_defaults.m. There are three categories in the left list box like

Model Time course, ICA Time course” and Event Average. The explanation of each option in the list box is
explained below:
• Model Time course:
o Normalize Model Timecourse: Model time course is normalized and the ICA time course is used
as a reference.
o Linear detrend Model Time course: Linear trend is removed in model time course.
• ICA Time course:
o Detrend Number: ICA time course is detrended with the number specified in popup control.
o Flip ICA Time course: ICA time course is flipped.
o Smoothing Parameter: ICA time course is smoothed if the option is set to ’Yes’.
o Smoothing Value: ICA time course is smoothed using the value specified in edit control.
• Event Average:
o Window size in seconds: Window size to display the event average of ICA time course.
o Interpolation factor: Factor to interpolate the ICA time course.
When you click OK button, the values in the controls are used and the time courses are plotted in the
expanded view of time course (Figure 3.18). Cancel button closes the figure window. Default button uses the
defaults from icatb_defaults.m file.

<div align="center">
  <img src="./Fig/F87.png" alt="Alt text" width="600">
  <p><em>Figure 6.3: Defaults GUI.</em></p>
</div


6.4 DEFAULTS GUI

You could invoke the defaults GUI (Figure 6.3) when you click on Defaults button in group ICA main window.
Use groupica command to invoke the group ICA main window. The following are the options:
• Colors - You could change the graphics background and foreground colors by entering RGB values in a
3 element vector. You should enter values within the range [0, 1]. Option is provided to select the
colors interactively when you right click on an edit box.
• Fonts - Font style and size defaults.
• Component image defaults - Defaults like image format, zip compression and centering the images
based on the spatial distribution could be set.
• Mask - Options are available to use the first scan of all subjects or all scans of all subjects to generate
the default mask. You could also do an additional check to remove the constant fMRI time series from
the mask.
• SPM Stats - SPM statistics defaults that are done at the end of the group stats step could be set.
• FFT - You could change the spectra defaults that are used during the group comparison of timecourses.
• Other - Other defaults like conserving disk space, detrend number, maximum RAM available and
writing analysis files in directories could be set.
6.5 REGULAR EXPRESSIONS
Regular expressions are used for pattern matching. Some of the regular expressions are given below:
• \w+ - Match strings containing alphabets, numerals or underscore characters like M8710345,
M8710g45_aod, etc.
• ^Study\w+ - Match strings that start with ‘Study’ followed by alpha numerals or underscore characters.
• \<\d\> - Match strings containing exactly one numeral like 1, 2, etc.
• aod.* - Match strings that contain ‘aod’ followed by zero or more characters.
• aod.+ - Match strings that contain ‘aod’ followed by one or more characters.
• ^S1.*V1$ - Match strings that start with ‘S1’ and end with ‘V1’.

<div align="center">
  <img src="./Fig/F88.png" alt="Alt text" width="600">
  <p><em>Figure 6.4: Interactive Figure Window.</em></p>
</div
  

6.6 INTERACTIVE FIGURE WINDOW
Interactive figure window is used to select a directory, file or files for performing the group ICA. Figure 6.4
shows the file selection window with the ability to select more than one file. The explanation for each user
interface control in the figure is explained below:
• Directory text box shows the current directory or you can edit the text box to specify the directory.
When enter key is pressed the sub-folders on the left list box are displayed and also the files or folders
on the right list box are displayed.
• Directory History shows the history of the directories recently visited in the MATLAB along with the
path for the GIFT.
• Back button is used to return to the previous folder in the same drive.
• Filter button resets the filter text box to *.
• Filter text box filters the files based on the text entered. If you want to list files with different patterns,
separate them with semi-colon as delimiter.
• File numbers edit box adjacent to filter text box is used to enter the file numbers for a 4D Nifti file.

Drives show the drives available for the Windows operating system except the floppy drive. For other
operating systems the root directory is displayed.
• Sub-folders list box shows sub-folders in the left list box.
• Files or sub-folders list box plotted on the right shows files in the current directory. In case of directory
selection, sub-folders in the current directory will be displayed.
• Ed button is used to edit the files.
• Reset refreshes the drives in the Windows operating system and de-selects all the files or directories
previously selected. It is also used to enable the Select-all button.
• Expand lists files in expanded mode.
• Select-All selects all the files in the current working directory depending on the filter specified.
• OK closes the figure window when the entries on the right list box are selected.
6.7 GIFT STARTUP
You can add GIFT paths in a gift_startup.m file in the sequence you want and add this M file on MATLAB path.
gift_startup.m will be executed when you run gift.m file. You can add the following statements in
gift_startup.m file:
addpath 'C:\GroupICATv4.0a\icatb'
addpath 'C:\GroupICATv4.0a\icatb\icatb_analysis_functions'
addpath 'C:\GroupICATv4.0a\icatb\icatb_analysis_functions\icatb_algorithms'
addpath 'C:\GroupICATv4.0a\icatb\icatb_batch_files'
addpath 'C:\GroupICATv4.0a\icatb\icatb_display_functions'
addpath 'C:\GroupICATv4.0a\icatb\icatb_helpManual'
addpath 'C:\GroupICATv4.0a\icatb\icatb_helper_functions'
addpath 'C:\GroupICATv4.0a\icatb\icatb_io_data_functions'
addpath 'C:\GroupICATv4.0a\icatb\icatb_spm8_files'
addpath 'C:\GroupICATv4.0a\icatb\icatb_scripts'
addpath 'C:\GroupICATv4.0a\icatb\icatb_templates

6.8 ALGORITHM TABLE
