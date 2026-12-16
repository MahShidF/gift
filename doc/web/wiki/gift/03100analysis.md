##### 3.10 VISUALIZATION METHODS

###### 3.10.1 Display GUI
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

<div align="center">
  <img src="./Fig/F15.png" alt="Alt text" width="600">
  <p><em>Figure 3.11: Display defaults.</em></p>
</div>

####### 3.10.1.1 Component Explorer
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

<div align="center">
  <img src="./Fig/F16.png" alt="Alt text" width="600">
  <p><em>Figure 3.12: Component Explorer.</em></p>
</div>

###### 3.10.2 Subject Component Explorer
• Displays a specific component for all subjects, sessions, mean etc.
• When you click Subject button, the ’Component Number’ user interface control will be enabled.
• Click Display button. Figure 3.13 shows the component ’002’ of all the entries in the ’viewing set’.

<div align="center">
  <img src="./Fig/F17.png" alt="Alt text" width="600">
  <p><em>Figure 3.13: Subject Component Explorer.</em></p>
</div>


###### 3.10.3 Orthogonal Explorer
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

<div align="center">
  <img src="./Fig/F18.png" alt="Alt text" width="600">
  <p><em>Figure 3.14: Orthogonal Explorer.</em></p>
</div>


###### 3.10.4 Composite Viewer

Composite viewer is used to look at multiple components of interest. Use the component explorer to
find the task related components. In the ’Component Number’ user interface control, select the two
components that are task related. At most five different components can be overlaid on one another.
We used anatomical image ch2bet.nii from folder icatb/icatb_templates. Slices -40:4:72 mm are
selected (Figure 3.11). When you click Display button, Figure 3.15 will open in a new window.

<div align="center">
  <img src="./Fig/F19.png" alt="Alt text" width="600">
  <p><em>Figure 3.15: Composite Viewer.</em></p>
</div>

<div align="center">
  <img src="./Fig/F20.png" alt="Alt text" width="600">
  <p><em>Figure 3.16: Selected parameters for sorting the components temporally.</em></p>
</div>

##### 3.11 SORTING COMPONENTS
Sorting is a way to classify the components. The components can be sorted either spatially or temporally. For every independent component spatial maps and time courses are generated. Temporal sorting is a way to compare the model’s time course with the ICA time course whereas spatial sorting classifies the components by comparing the component’s image with the template. When you click Component button, ’Sort Components’ popup box will be enabled. Select ’Yes’ for ’Sort Components’. Click Display button then a figure (Figure 3.16) will open in a new window. We have implemented three different types of sorting criteria like Correlation, Kurtosis and Multiple Linear Regression (MLR). MLR can be a very useful method in separating the two task related components. First, temporal sorting is explained followed by spatial sorting. The following are the steps involved in sorting components:

###### 3.11.1	Temporal Sorting

Multiple regression sorting criteria is used to explain the temporal sorting. We select all data-sets (concatenated ICA time courses) and correlate with model time course. The regressors selected are ”right*bf(1)”, ”right*bf(2)”, ”left*bf(1)” and ”left*bf(2)” time courses. After the calculation is done, components are sorted based on the R-square statistic. The R-square statistic values and the slopes of the regressors are printed to a text file with the suffix regression.txt. Partial correlations and the slopes of the regressors are printed to a text file with the suffix partial_corr.txt. Figure 3.17 shows the components sorted based on the MLR sorting criteria in groupings of four. Here you can see that the first two components are task related. For a larger view of the time course plot (Figure 3.18) click on the time course plot in the main window. A list of menus is plotted on the time course plot. The explanation of each menu will be explained below: 
•	Utilities: Utilities contain sub menus like ”Power Spectrum”, ”Split-time courses” and ”Event Average”. When you click ”Split-time courses” sub menu, split of the time courses (Figure 3.19) will be shown. Click on sub menu ”Event Average” and select ”right*bf(1)” reference function to plot the event averages () of the ICA time courses. Explanation of the event average is given in Section 3.12.10.
•	Options: ”Options” menu has sub menus like ”Timecourse Options”, and ”Adjust ICA”.
o	Timecourse Options: When you click on sub menu ”Timecourse Options”, a new figure window will open that has options for detrending the ICA time course, model time course and options for event average. Explanation of this figure window is given in the Appendix 6.3. Leave the defaults as shown in the figure.
o	Adjust ICA: Option is provided in this sub-menu to remove the variance of other than selected regressor. When you click on sub menu ”Adjust ICA”, a list dialog box will open to select the reference function. For now select the ”right*bf(1)” time course. The ICA time course is adjusted by removing the line fit of the model with the ICA time course where model contains nuisance parameters and other than the selected reference function. After the ICA time course is adjusted the plot is shown in the expanded view time course plot (Figure 3.21). When you click on the sub menu ”Split-time courses” in ”Utilities” menu, a new figure window (Figure 3.22) showing the split of the adjusted ICA time courses will be shown. Similarly click on sub menu ”Event-Average” in ”Utilities” menu and select the ”right*bf(1)” reference function to view the event averages (Figure 3.23) of the new ICA time courses.
Note: Event average can also be done without sorting components (Section 3.12.10). Please see Appendix 6.2 for entering regressors through a text file for large data-sets.

<div align="center">
  <img src="./Fig/F21.png" alt="Alt text" width="600">
  <p><em>Figure 3.17: Components are sorted based on Multiple Regression criteria in groupings of four.</em></p>
</div>

<div align="center">
  <img src="./Fig/F22.png" alt="Alt text" width="600">
  <p><em>Figure 3.18: Enlarged view of task related timecourse.</em></p>
</div>

<div align="center">
  <img src="./Fig/F23.png" alt="Alt text" width="600">
  <p><em>Figure 3.19: Figure shows the split of the concatenated time courses of all the data-sets. Mean is calculated over all data-sets</em></p>
</div>

<div align="center">
  <img src="./Fig/F24.png" alt="Alt text" width="600">
  <p><em>Figure 3.20: Event average.</em></p>
</div>

<div align="center">
  <img src="./Fig/F25.png" alt="Alt text" width="600">
  <p><em>Figure 3.21: Enlarged view of task related timecourse after removing variance of other than the selected regressor (“right*bf(1)”).</em></p>
</div>

<div align="center">
  <img src="./Fig/F26.png" alt="Alt text" width="600">
  <p><em>Figure 3.22: Figure shows the split of the concatenated time courses of all the data-sets after adjusting.</em></p>
</div>

<div align="center">
  <img src="./Fig/F27.png" alt="Alt text" width="600">
  <p><em>Figure 3.23: Figure shows the event averages of the adjusted ICA time courses.</em></p>
</div>


###### 3.11.2	Spatial Sorting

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

<div align="center">
  <img src="./Fig/F28.png" alt="Alt text" width="600">
  <p><em>Figure 3.24: Figure shows the components spatially sorted using Multiple Regression sorting criteria.</em></p>
</div>

<div align="center">
  <img src="./Fig/F29.png" alt="Alt text" width="600">
  <p><em>Figure 3.25: Figure shows the components spatially sorted using Maximum Voxel sorting criteria.</em></p>
</div>

