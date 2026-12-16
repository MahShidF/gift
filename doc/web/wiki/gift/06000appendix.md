#### 6 APPENDIX

##### 6.1 EXPERIMENTAL PARADIGMS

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
  
##### 6.2 DEFAULTS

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


##### 6.3 OPTIONS WINDOW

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


##### 6.4 DEFAULTS GUI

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

##### 6.5 REGULAR EXPRESSIONS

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
  

##### 6.6 INTERACTIVE FIGURE WINDOW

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

##### 6.7 GIFT STARTUP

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

##### 6.8 ALGORITHM TABLE

