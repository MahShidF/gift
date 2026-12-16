###### 3.13.4 Spatial dFNC
We now provide an option to do dynamic functional connectivity using the component maps. Spatial dFNC toolbox is based on paper (S. Ma, V. Calhoun, R. Phlypo and T. Adali, 2014) . We provide a brief description
of the method below:
• Method: Sliding windows are used to divide total time points for each subject into smaller data
sets. IVA-GL algorithm is applied on all these smaller data sets for all subjects. Back-reconstructed
component maps are obtained for each subject at each time window.
• Post-processing:
o For each subject at each window, mutual information (spatial connectivity) is computed
between all possible pairs of spatial maps.
o Standard deviation of functional connectivity across windows is calculated for each subject.
Mann-Whitney U-test is used to examine if there is significant group difference.
o For each component, connectivity values with other components are used to perform
Markov modeling. Connectivity values are used as features to perform K-means clustering
and each cluster represents one state in Markov chain. State transition is computed for each
subject at all windows.
To invoke spatial dFNC toolbox (sDFNC), click on “Spatial dFNC” under “Toolboxes” drop down box (Figure
3.2). Toolbox (Figure 3.62) is divided into Setup/Run sDFNC, Post-processing and Write HTML Report. Each
option is discussed below:

Setup/Run sdFNC

When you click on Setup/Run sdFNC, a figure window will open to select the ICA parameter file (*ica*param*mat). After you selected the ICA parameter file, Figure 3.63 will open to configure analysis
for doing spatial dFNC. The following are the options:
• “Enter output prefix” - All the output files will be prepended with the string selected.
• “Add Groups” - Use + button to select groups. Enter group name and select the subjects for each group.
• “Enter window size (scans)” - Enter window size in scans. There will be 50% overlap between the sequential windows. Please note that IVA-GL algorithm might run slower if the window size is decreased and large subjects are analyzed.
• “Enter number of IVA components to extract from the data” - Enter number of independent components to be extracted from the data using the IVA-GL algorithm.
• “Enter number of times IVA is run” - Stability analysis using MST (3.9.1) is done if more than one IVA run is selected.

After you click on Run button (Figure 3.63), IVA-GL analysis is performed on all windows and data-sets. File with suffix _sdfnc.mat is written to the analysis output directory. Back-reconstructed IVA components are written for each data-set in *sub*results*mat. Also, voxel-wise univariate component t-maps across all data-sets and windows is written in *sdfnc*tmap*nii file.

<div align="center">
  <img src="./Fig/F68.png" alt="Alt text" width="600">
  <p><em>Figure 3.64: Spatial dFNC Post-processing GUI.</em></p>
</div
  
Post-processing

When you click on post-processing button (Figure 3.62) and select the spatial dFNC information file (*sdfnc.mat), Figure 3.64 will open to do post-processing as discussed in setup analysis. You need to select components of interest using the Select button. Option is provided to enter Markov modeling parameters and threshold for doing t-tests. After you click on Ok button, post-processing results are saved in file with suffix *sdfnc_post_process.mat. Variables stored in post-processing results file are as follows:
• KL – Kullback-Liebler (KL) divergence is computed between sequential windows for each group in a cell array. Each cell is of dimensions number of subjects in current group by number of windows - 1.

• MI – Mutual information is computed for each component pair for all subjects, sessions and windows. Dimensions of variable are components by components by subjects by sessions by windows.
• MIStdVals – Standard deviation across windows is computed for each subject in each group. If there are sessions, connectivity values are averaged across sessions before computing standard deviation. Dimensions of each cell are components by components by subjects.
• clusterInfo - K-means clustering is computed for each component connectivity values with other components.
• median_test_results – Mann-Whitney U-test is conducted between groups on standard deviation values as computed in MIStdVals.
• ttest_results – Two sample t-test is computed between groups at each window. 

Write HTML Report 

All the spatial dFNC results discussed above are summarized in HTML page and shown in web browser.
Figure 3.65 shows one of the component t-map across all data-sets and windows. T-test results at each window are shown in Figure 3.66. KL divergence results are summarized in Figure 3.67.

<div align="center">
  <img src="./Fig/F69.png" alt="Alt text" width="600">
  <p><em>Figure 3.65: T-map across all data-sets and windows.</em></p>
</div

<div align="center">
  <img src="./Fig/F70.png" alt="Alt text" width="600">
  <p><em>Figure 3.66: Two sample t-test between groups at each window.</em></p>
</div

<div align="center">
  <img src="./Fig/F71.png" alt="Alt text" width="600">
  <p><em>Figure 3.67: KL divergence between sequential windows for each group.</em></p>
</div
  
