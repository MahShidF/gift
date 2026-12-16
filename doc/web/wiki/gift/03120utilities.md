##### 3.12	UTILITIES

###### 3.12.1	Generate Mask

We now provide an option to generate average mask and exclude outlier subjects from the analysis by correlating an average mask with the individual masks. To invoke the tool, use “Generate mask” under “Utilities” (See Figure 3.2) drop down box. The following figure window will open after you have selected output directory:
 
<div align="center">
  <img src="./Fig/F30.png" alt="Alt text" width="600">
  <p><em>Figure 3.26: Data selection.</em></p>
</div>

Select data for all the subjects. If data is in 3D analyze image format, enter the full file pattern using ED button. Input screen window (Figure 3.27) will open to enter mask specific defaults:
•	Enter mask multiplier: Voxels above or equaling the multiplier times the mean is included for each subject. Only the first volume is used in the mask calculation for each subject.
•	Enter average mask threshold: Binary masks are averaged across subjects and threshold is applied on the average mask.
•	Enter output prefix: All the output files will have this prefix. 

After the parameters are entered, average mask is correlated with the individual subject masks and an option is provided to enter the correlation threshold. Subjects surpassing the correlation threshold are only included in the analysis. At the end of the step, mask file is generated with suffix *Mask.nii and a batch file with suffix *gift*batch*.m file is created. You could customize the batch file according to your needs.To run the batch file, use command icatb_batch_file_run(file_name). 

<div align="center">
  <img src="./Fig/F31.png" alt="Alt text" width="600">
  <p><em>Figure 3.27: Input mask parameters.</em></p>
</div>


The above utility could also be invoked from the MATLAB command line. Please use help icatb_generateMask.m at the MATLAB command line.

###### 3.12.2	Remove Component (s)

Artifact signals like eye blinks, eye movements, muscle activity, etc make the detection of brain activity difficult. Therefore, signal processing techniques should be used to remove the artifacts from the data. Signal processing techniques like Independent Component Analysis (ICA) (EEGLAB Toolbox, 1997), Principal Component Analysis or Maximum Signal Fraction (Knight, 2003) are some of the techniques used to remove the artifacts from the data. Here, we discuss how ICA can be used to remove the components from the fMRI data using the GIFT toolbox.
•	We remove task related components (Figure 3.15) to demonstrate the experiment. Select ”Remove Component(s)” entry from “Utilities” drop down box. A figure window will open to select the parameter file used for the analysis. This is the same parameter file that you have used for running ICA on the fMRI data.
•	After the parameter file is selected, a list dialog box will open to select subjects followed by components that need to be removed from the fMRI Data. The selected components will be removed from the data by zeroing out the corresponding columns of the mixing matrix and the rows of the spatial maps. The modified data is written to the selected output directory. The new set of images will have prefix R_.
•	The modified data can now be analyzed using any toolbox that analyzes fMRI data. ICA is used to analyze the modified data and the components are sorted temporally using Multiple Regression and the regressors selected are”right*bf(1)”, ”right*bf(2)”, ”left*bf(1)” and ”left*bf(2)”. Figure 3.28 shows that both left and right visual components are removed from the data.


<div align="center">
  <img src="./Fig/F32.png" alt="Alt text" width="600">
  <p><em>Figure 3.28: Temporal sorting results after removing components.</em></p>
</div> 

<div align="center">
  <img src="./Fig/F33.png" alt="Alt text" width="600">
  <p><em>Figure 3.29: Stats on beta weights GUI.</em></p>
</div>

<div align="center">
  <img src="./Fig/F34.png" alt="Alt text" width="600">
  <p><em>Figure 3.30: Group selection.</em></p>
</div>

###### 3.12.3	Temporal Sorting

We now provide a stand-alone option for doing temporal sorting using all data-sets and selected regressors of interest. This option is useful if you have cross-task SPM design matrices which have different regressor names or missing conditions across some subjects. Multiple regression is computed using the ICA timecourses as observations and timecourses in SPM design matrix as model. One sample t-test is computed on the beta weights for each run and condition and saved in “temporal_stats” field in the ICA parameter file. An option is provided to export results to PDF or HTML file formats. Figure 3.31 shows T-values of each run and condition for a component. This utility could also be invoked using function “icatb_temp_regress.m”. 

<div align="center">
  <img src="./Fig/F35.png" alt="Alt text" width="600">
  <p><em>Figure 3.31: One sample t-test on beta weights.</em></p>
</div>


###### 3.12.4	Stats On Beta Weights

This utility is provided to test the significance of the component time courses by doing statistics on the beta weights, which are obtained after doing temporal sorting on all data-sets. Design criteria like one sample t-test, two sample t-test, one way anova (groups), one way anova (regressors), two way anova (groups, regressors) and Multiple Regression are provided. The following are the steps involved:
•	When you select ”Stats On Beta Weights” option in ”Utilities” drop down box (Figure 3.2), a figure window will open to select the regression parameters text file, which is obtained during temporal sorting of all data-sets.
•	After selecting regression parameters text file, an option is provided to average beta weights across runs or sessions. Figure 3.29 shows the GUI for doing stats on beta weights.
•	The parameters in the figure are explained below:
o	”Select design criteria” - Options provided are ’one sample t-test’, ’two sample t-test’, ’one way anova (groups)’, ’one way anova (regressors)’, ’two way anova (groups, regressors)’ and ’Multiple Regression’.
o	Groups Listbox - You can add groups using + button adjacent to groups listbox. Figure 3.30 will open to select subjects and sessions for that group. You can also use edit box below the listbox to select the subjects, if the subject numbers are stored in ascii file by entering load(’c:\sub1.asc’) or using any other valid MATLAB expression. Each group added will be an entry in groups listbox. You need to double click on the entry or press enter key to view or make any changes to the selected group. To remove the selected groups use - button adjacent to groups listbox.
o	Regressors Listbox - You can select only one regressor for one sample t-test and two sample t-test whereas for Anova and Multiple Regression you can select multiple regressors.
o	Contrasts Listbox - This option is provided to do Anova contrasts. To add a contrast use + button adjacent to contrasts listbox. Sum of contrast vector must equal to zero. The length of contrast vector to enter will change depending on the design criteria. The description is as follows: 
	One way anova (Groups) - Length of contrast vector is equal to the number of selected groups. For example if there are 2 groups contrast vector must be of length 2.
	One way anova (Regressors) - Length of contrast vector is equal to the number of selected regressors. For example if there are 4 regressors contrast vector must be of length 4.
	Two way anova (Groups, Regressors) - Length of contrast vector is equal to the number of selected groups and regressors. For example if there are 2 groups and 4 regressors, contrast vector must be of length 6. First 2 entries correspond to groups and the next 4 entries correspond to regressors.
Note: You need to use double click or press enter key on the selected contrast, if you decide to change the name of the contrast or value of the contrast vector.
•	Calculate - Statistics are done after selecting the design criteria, groups, regressors and contrasts (Figure 3.29). All the results are printed to a file with suffix summary.txt. This file also contains mean and standard deviation for each condition of a group. An additional option is provided for one way anova (groups) to do operation on regressors and treat it as a single regressor. For example, if you have selected two regressors like targets and novels to test the significance of components. You can directly subtract targets and novels and do a one way anova (groups) by specifying [1 -1] for the equation of regressors.
Note: 
•	When you select Multiple regression tool, a figure window will open to select the regressor file or files like age, test scores, etc. After you selected the regressor files, R-square statistic is calculated for each component. We also report the slopes and partial correlations of the regressors. 
•	Option is provided to do statistics on the beta weights using a batch file. Please see Section 3.14.3 for more information. 
•	If you wish to use your favorite statistics package to do the statistics on the beta weights, icatb_parse_regression_mat function is provided that will write regression parameters in a excel file or load it in the MATLAB command window. Type help icatb_parse_regression_mat.m for more information.

###### 3.12.5	SPM Stats

You can test the significance of components by doing a one sample t-test or two sample t-test on subject component images. We provide options to do one sample, two sample and paired t-tests using SPM (SPM5/SPM8/SPM12).
•	One sample t-test - One sample t-test for each component will be automatically calculated if you set variable SPM_STATS_WRITE_TAL in icatb_defaults.m to 1 or 2. If you set variable SPM_STATS_WRITE_TAL value to 1 only one sample t-test will be calculated whereas a value of 2 will also write talairach tables for the t-map. 
o	Note: An option is also provided in ”Utilities” (Figure 3.2) drop down box to calculate t-maps for the selected data-sets.
•	Two sample t-test - When you click ”Utilities” (Figure 3.2) drop down box and have selected ”SPM Stats” as the option, a figure window will open to select the design criteria. When you select design as ”Two sample t-test”, two sample t-test for a component will be calculated between the selected groups by using an explicit mask. The explicit mask is calculated by applying a threshold (SPM_STATS_TTEST_THRESHOLD) on t-map obtained by doing a one sample t-test on data-sets.
o	Note: When you set SPM_STATS_TTEST2_EXPLICIT_MASK variable in icatb_defaults.m file to 0, explicit mask is not used.

###### 3.12.6	Spatial-temporal Regression

GLM or ICA spatial maps are used as design matrix and the original data of subjects as observations to reconstruct individual subject components using Multiple Regression. This utility can also be invoked from the MATLAB command line.

compFiles={'E:\Multiple_sub_Multiple_sess\sens\Sensorimotor_agg__component_ica_018.img',...
'E:\Multiple_sub_Multiple_sess\sens\Sensorimotor_agg__component_ica_019.img'};
inputFiles={'F:\smr1\swSm_nifti.nii', 'F:\smr2\swSm_nifti.nii'};
icatb_spatial_temp_regress(compFiles, inputFiles, 'outputDir', '.','format', '.nii', 'outputPrefix', 'STR');

Where compFiles and inputFiles must be in a cell array. Each cell in inputFiles can contain a character array of 3D analyze images. The resulting subject components are saved in the specified format and the selected output directory. These components can be displayed in GIFT by using display tools like Component Explore, Orthogonal Viewer and Composite Viewer (Figure 3.2).

###### 3.12.7	Write Taliarach Table

We use Talairach Daemon software for generating talairach tables. When you select ”Write Talairach Table” option in ”Utilities” (Figure 3.2) drop down box, a figure window will open to select the image. We apply a threshold from variable TALAIRACH_THRESHOLD and write talairach coordinates for positive and negative regions in separate excel files.

###### 3.12.8	Component Labeler

Option is provided to label components given the templates of interest. We provide templates in icatb/icatb_templates/RSN.zip file and description about the templates in icatb/icatb_templates/RSN.txt. Each component is correlated with the given templates and best template is selected based on the maximum correlation value. Figures below shows the component labeler GUI and one of the labeled components. 
 
<div align="center">
  <img src="./Fig/F36.png" alt="Alt text" width="600">
  <p><em>Figure 3.32: Component Labeler GUI.</em></p>
</div>

<div align="center">
  <img src="./Fig/F37.png" alt="Alt text" width="600">
  <p><em>Figure 3.33: One of the labeled components. Also correlation value w.r.t template is displayed.</em></p>
</div

###### 3.12.9	Ascii To SPM.mat

Temporal sorting is done using a SPM design matrix. You can create SPM design matrix from a ascii file containing regressor time courses using ”Utilities” (Figure 3.2) drop down box. Under ”Utilities” drop down box select Ascii_to_spm.mat. The time course matrix is of dimensions m by n where m is the sum of the number of scans over sessions and n is the number of total regressors. Type help icatb_formDesignMat at the MATLAB command prompt for an example. See icatb_templates folder for example regressor data files.

###### 3.12.10	Event Average

Event related average means the average of the events in the ICA time course. Events are calculated based on the onsets of the selected reference function or model time course. GIFT also provides the user to calculate the event average without sorting the components temporally. Under ”Utilities” drop down box (Figure 3.2) select ”Event Average”. This will open a figure window to select the parameter file. After selecting the parameter file you can specify the subjects, sessions, component and reference function required for event average.
Note:
•	For large data-sets regressors can be entered through a sorting text file (Appendix 6.2). The first regressor specified in the text file will be used for event average.
•	ICA time courses are not adjusted when calculating event average using ”Utilities” drop down box in . Please see Section 3.11.1 for calculating event average with the variance removal (”Adjust ICA”) tool.

###### 3.12.11	Calculate Stats

Option is provided under ”Utilities” drop down box (Figure 3.2) to calculate the statistics for the required data-sets over sessions or subjects or subjects and sessions. The resulting set of images can be used in SPM to do multi-group comparisons (between subjects or sessions) like two sample t-test.
Note: The images created using ”Calculate Stats” under ”Utilities” drop down box cannot be viewed using Display GUI and therefore, display tools like Component Explorer, Composite Viewer and Orthogonal Viewer in must be used (Figure 3.2).

###### 3.12.12	Spectral Group Compare

Group comparison of time courses is done by comparing the power spectra between the groups at different frequency bins. The results of the power spectra comparison is saved in a MAT file having suffix *comparison_frequency_bins.mat. The variables stored in the file are as follows:
•	mean_power_group1 - Mean power for group 1.
•	mean_power_group2 - Mean power for group 2.
•	tValues - T-values. This variable is used for plotting the bar graphs.
•	pValues - p-values.
•	fftPlots – Power spectra for all subjects of dimensions subjects by components by spectral length.
Figure 3.34 shows the T-values of the components in groupings of four at different frequency bins. Bins are labeled using the variable DEFAULT_TR_SPECTRAL_GROUP_COMPARE.

<div align="center">
  <img src="./Fig/F38.png" alt="Alt text" width="600">
  <p><em>Figure 3.34: Spectral group comparison between groups.</em></p>
</div

  
###### 3.12.13	Single Trial Amplitudes

Single trial amplitudes are the beta weights which are obtained by doing a Multiple Regression of the design matrix and the ICA time course where the design matrix is obtained by doing a convolution of the onsets and the event averages. This utility must be used after doing temporal sorting of all data-sets in the GIFT and using only the regressors of interest. The best regressor onsets for each data set are used to compute single trial amplitudes and event averages. We determine the best regressor for each data-set based on the maximum beta weight value (not the absolute value). Figure 3.35 shows the orthogonal slices at the maximum voxel, event average and the single trial amplitudes for the selected components. We also store the single trial amplitude results in a file having suffix *single_trial_results.mat.

<div align="center">
  <img src="./Fig/F39.png" alt="Alt text" width="600">
  <p><em>Figure 3.35: Single Trial Amplitudes.</em></p>
</div



###### 3.12.14	Z-shift

Z-shift is used to center the image distribution to zero based on the peak of the distribution. Please select the file or files of interest. The function used for computing Z-shift is icatb_convert_to_z_shift. This tool is redundant as the back-reconstructed component images are already centered by default in GIFT (Please see CENTER_IMAGES variable in icatb_defaults.m).

###### 3.12.15	Percent Variance

Percent variance utility can be used after running a group ICA analysis. Percent variance explained by the components in the data is calculated by doing a Multiple Regression of the BOLD signal and the component time courses at each voxel where the component time courses are treated as a model. After the calculation is done, the final result is printed to the MATLAB command window.

