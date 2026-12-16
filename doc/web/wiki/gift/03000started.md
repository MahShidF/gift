#### 3	GETTING STARTED WITH GIFT

The source code and the example subjects fMRI data need to be installed. These are available on project web page (http://mialab.mrn.org/software/gift/index.html). Also available on this web page are posters on GIFT at the conferences like Society of Biological Psychiatry and Human Brain Mapping. The mailing list is: icatb-discuss@lists.sourceforge.net. Please send comments and bug reports to: vcalhoun@unm.edu or srachakonda@mrn.org.

##### 3.1	INSTALLING GIFT

Unzip the file GroupICATv4.0b.zip and copy the folder GroupICATv4.0b onto your local machine. Add GIFT directories to the MATLAB search path or run the gift.m file to automatically add GIFT directories. The GIFT path by default will be set at the bottom of the MATLAB path. You can create gift_startup.m (Appendix 6.7) file for setting the path according to your needs. After the GIFT path is set, GIFT toolbox (Figure 3.2) opens in a new figure window. There is also an option to run group ICA using a batch script (Section 3.14.1). Batch script is very useful for running large data-sets.

Note:

•	GIFT toolbox can also be invoked by using the statement groupica and clicking on the fMRI button (Figure 3.1) or by typing groupica fmri at the MATLAB command window.
•	If you have downloaded an older version of GIFT, make sure that there is only one version on path at a time.
##### 3.2	INSTALLING EXAMPLE SUBJECTS

Download the example_subjects.zip file and unzip into an appropriate directory. Included in this file are three subjects pre-processed fMRI data from a visuomotor task (See (V.D. Calhoun, T. Adali, G.D. Pearlson, and J.J. Pekar, 2001) for a complete description of the task). Whole brain and single slice data (for rapid testing) are provided. More information on the task the subject performed while in the scanner is given in the Appendix 6.1. Each example subject also contains a functional data-set, which contains only one brain slice. If you are having problems with this toolbox you may test this with a smaller data-set.

##### 3.3	HTML HELP MANUAL

When you click Help button (Figure 3.2), HTML help manual is opened in the default web browser. ”GIFT-help” menu is plotted on some figures which will directly open a particular topic.

##### 3.4	NEW FEATURES

1)	A subject outlier detection tool is now added as a “Generate Mask” utility in the GIFT toolbox. An average mask is generated and subjects below a certain correlation threshold are excluded from the analysis. At the end of the mask generation, a GIFT batch file is created which can be used to run the group ICA.
2)	An option is now provided to generate results summary in the Mancovan toolbox. This tool can be accessed using “display” button in the Mancovan toolbox. Univariate results are plotted in a separate figure for each significant covariate and a connectogram display (Rashid, B., et al. (2014), “Dynamic connectivity states estimated from resting fMRI Identify differences among Schizophrenia, bipolar disorder, and healthy control subjects”, Frontiers in human neuroscience) is used to show the FNC plots.
3)	We now provide an option in the Mancovan toolbox to run univariate tests using the selected covariates bypassing the multivariate tests. This tool can be accessed using “Run analysis” button in the Mancovan toolbox.
4)	The “Group networks” tool is renamed to a more general “network summary” in the GIFT display tools. The network summary display uses the component network information and optional FNC information to generate composite orthogonal views (Damaraju, E., et al. (2014), “Dynamic functional connectivity analysis reveals transient states of dysconnectivity in schizophrenia", NeuroImage), composite rendered surfaces of brain, stacked orthogonal slices, FNC matrix viewer and connectogram FNC plot. 
5)	We now provide an option to use the temporal design matrix information in the “Results Summary” button to compute R2 and one sample t-test on beta weights in the GIFT toolbox. This tool can also be accessed as temporal sorting under “Utilities” drop down box. 
6)	The stand-alone image viewer tool is now enabled to select multiple component images which can be plotted independently or in a composite plot (montage, render or orthogonal slices). 
7)	An option is now provided to export results to PDF or HTML file in the component viewer display tool.
8)	MOO-ICAR algorithm name is changed to GIG-ICA.

##### 3.5	GIFT UPDATES

We post the updates to the software that contain new features or any bug fixes in the updates section of the project web page (http://mialab.mrn.org/software/gift/index.html). Please see Updates_Readme.txt in updates webpage for more details.

##### 3.6	THINGS TO DO BEFORE CONFIGURING THE ANALYSIS

###### 3.6.1	Compiling MEX files

•	SPM MEX binaries - We use SPM8 volume functions to read and write image data. 
•	Group ICA MEX binaries - C-MEX files are provided for computing the eigen values of a symmetric matrix. The compiled MEX binaries are used only when you select packed storage scheme for computing covariance matrix. 
•	GLASSO - FORTRAN MEX file (GLASSO, 2007) is provided for estimating a sparse inverse covariance matrix using a L1 penalty when using temporal dFNC toolbox.

To compile the MEX source code, type icatb_compile_mex_files at the MATLAB command prompt. Please see below to copy the SPM MEX binaries manually if the source code fails to compile: 

•	Copy SPM8 MEX binaries like spm_bwlabel*, spm_existfile*, spm_sample_vol*, spm_slice_vol* to the directory icatb\icatb_spm8_files and prefix them with icatb_. 
•	Copy SPM8 MEX binaries like spm8\@file_array\private\* to icatb_spm8_files\@icatb_file_array\private and prefix them with icatb_.

Note: * refers to the MEX file extension on your Operating System. Type mexext on the MATLAB command window to get the MEX file extension on the Operating System you are working on.

###### 3.6.2	Memory Requirements

Since PCA and ICA are multivariate approaches unlike General Linear Model, there are some memory requirements to do the group ICA/IVA analysis. We added a script icatb_mem_ica.m which will give a close estimate of RAM required to do the group ICA/IVA analysis. Please enter the parameters like number of voxels, time points, subjects, sessions, components and reduction steps in the input parameters section of the script and run the script to get an approximate amount of RAM required in gigabytes.

###### 3.6.3	Organizing data

Organizing data reduces the amount of selection. GIFT has two ways to enter the data for GUI and four ways to enter the data using the batch script.
•	First method requires the data to be in one root folder with a common file pattern (like sw*.img) for all subjects and sessions. Each subject folder can have session folders and the number of session folders with the matching file pattern should be the same over subjects.
•	Second method does not require the data to be in one root folder or have a common file pattern but the selection process through GUI can be tedious for large data-sets and therefore batch script (Section 3.14.1) is recommended.
•	Third method uses regular expressions to get the subject and session directories. This option is useful in matching directories that have nested paths. However, this option still requires a common file pattern for all the subjects. Please see Section 3.14.1 for more information.
•	Option is provided to paste the file names in the fourth method (Section 3.14.1).

###### 3.6.4	Defaults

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

##### 3.7	SPATIAL TEMPLATES

The following example spatial templates are provided in icatb\icatb_templates:
•	ref_right_visuomotor.nii - Mask containing the right visual regions.
•	ref_left_visuomotor.nii - Mask containing the left visual regions.
•	ref_default_mode.nii - Mask containing the default mode network regions. Please see (A. R. Franco, A. Pritchard, V. D. Calhoun, A. R Mayer, 2009) for more information.
•	*DMN_ICA_REST*.nii - This mask was created from a data-set of 42 subjects. During a fMRI scan, subjects were asked to relax and passively stare at a fixation cross. A pooled group ICA was performed and the default mode component network was selected to create this mask. We provide templates like rDMN_ICA_REST_3x3x3.nii and rDMN_ICA_REST_3x3x4.nii in the GIFT. Please see (A. R. Franco, A. Pritchard, V. D. Calhoun, A. R Mayer, 2009) for more information.
•	*DMN_MASK.WFU*.nii - This mask was constructed using the Wake Forest Pick atlas toolbox. A binary mask was created by selecting the anatomical regions that have been most commonly reported to comprise the default mode network. The labels from the Wake Forest Atlas that constituted this mask included posterior cingulate (BAs 23/31), inferior and superior parietal lobes (BAs 7/39/40), superior frontal gyrus (BAs 8/9/10), and anterior cingulate cortex (BAs 11/32). In addition, a larger weight was given to the anterior and posterior cingulate cortex, which are believed to be the central nodes of the default mode network. A higher correlation was observed when giving a higher weight to these two central nodes. We provide templates like rDMN_MASK.WFU.3x3x3.nii and rDMN_MASK.WFU.3x3x4.nii in the GIFT. Please see (A. R. Franco, A. Pritchard, V. D. Calhoun, A. R Mayer, 2009) for more information.


##### 3.8	MENUS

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

<div align="center">
  <img src="./Fig/F5.jpg" alt="Alt text" width="600">
  <p><em>Figure 3.1: Group ICA/IVA Toolbox.</em></p>
</div>

<div align="center">
  <img src="./Fig/F6.jpg" alt="Alt text" width="600">
  <p><em>Figure 3.2: GIFT Toolbox.</em></p>
</div>




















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

