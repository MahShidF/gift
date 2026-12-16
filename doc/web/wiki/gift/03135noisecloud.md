###### 3.13.5 Noise cloud

Noise cloud uses both spatial and temporal features to identify noise/artifact components from the specified components. This toolbox is based on https://github.com/vsoch/noisecloud. SPM toolbox must be installed on path in order to proceed with the noise cloud. To invoke the toolbox, use noisecloud_gui or select noise cloud from the toolboxes drop down box in the GIFT (Figure 3.2).

<div align="center">
  <img src="./Fig/F72.png" alt="Alt text" width="600">
  <p><em>Figure 3.68: Noise Cloud.</em></p>
</div

Noise cloud toolbox is divided into two panels like training and testing. Each option is explained below: Training set: Select known subject component spatial maps and timecourses in the training data parameters. You could select multiple subject component nifti files (*sub*comp*nii). Number of total components (subjects x components) must match when selecting training timecourses (*sub*time*nii). You could optionally remove the variance associated with the motion parameters from the timecourses in

“Regress Covariates” option. Enter experimental TR in seconds. You need to select labels associated with the training set. Labels must be specified in a text file containing zeros and ones where ones correspond to noise and zeros correspond to component networks. For example, if you selected 10 subjects each containing 50 components, labels file must contain a vector of length 1 by 500.
Testing set: Enter the testing data (component maps and timecourses) which needs to be classified. At the end of the analysis, confusion matrix is shown in the graphical window. Also, results are saved in file “noise_cloud_results.mat”. Variables description is as follows:
• class_labels - Contains flags associated with the testing components (Noise or network).
• result_nc_classifier - Classifier built using the training data
• fit_mdl - Model fit
• training_opts - Training options
• testing_opts - Testing options
Alternatively, you could invoke noise cloud from the command line using the function noisecloud_run.
Please see help noisecloud_run or “noisecloud_demo.m” for more details.

