###### 3.13.2 Mancovan

Mancovan toolbox is based on the paper (E. Allen, E. Erhardt, E. Damaraju, W. Gruner, J. Segall, R.
Silva, M. Havlicek, S. Rachakonda, J. Fries, R.Kalyanam, A. Michael, J. Turner, T. Eichele, S.
Adelsheim, A. Bryan, J. R. Bustillo, V. P. Clark, S. Feldstein,F. M. Filbey, C. Ford, et al, 2011). This
toolbox works on MATLAB versions greater than R2008a. Features used are subject component
spatial maps, timecourses spectra and FNC correlations. Multivariate tests are done on the features
to determine the significant covariates which are later used in the univariate tests on each feature.
To invoke the toolbox, select “Mancovan” under “Toolboxes” menu (Figure 3.2). You could also
invoke toolbox using mancovan_toolbox at the command prompt. Mancovan toolbox (Figure 3.38)
is divided into four parts like create design matrix, setup features, run mancova and display. Each
step is explained below:

<div align="center">
  <img src="./Fig/F42.png" alt="Alt text" width="600">
  <p><em>Figure 3.38: Mancovan Toolbox.</em></p>
</div>

<div align="center">
  <img src="./Fig/F43.png" alt="Alt text" width="600">
  <p><em>Figure 3.39: Setup Mancova Design.</em></p>
</div

<div align="center">
  <img src="./Fig/F44.png" alt="Alt text" width="600">
  <p><em>Figure 3.40: Add Covariates.</em></p>
</div>


Create design matrix
When you click on Create Design Matrix button, a figure window will open to select the ICA
parameter file. All the output files will have prefix prefix_mancovan where prefix is from ICA
parameter file. Figure 3.39 shows the initial mancovan setup screen. Options for “Select design
criteria” are “Mancova”, “One sample t-test”, “Two sample t-test” and “Paired t-test”.
• Mancova - Add covariates of interest using + button next to the listbox (Figure 3.39). You
could type covariate values by hand or use right click on the edit box (Figure 3.40) and this
will open a figure window to load the ascii file for continuous covariates. For categorical
covariates, specify labels to distinguish the levels. Each covariate vector must have length
equal to no. of subjects in the original ICA analysis. Option is also provided to apply
transformation function to the continuous covariates. Use create button to create the
design matrix. Design information is stored in mancovan parameter file *mancovan.mat. At
the end, option is provided to select subjects to model time. Currently, at most paired
samples are handled. Modeling time covariate involves computing mancova for each
timepoint and mancova on difference between the timepoints.
• The following options does univariate tests on features automatically bypassing the
multivariate step:
o One sample t-test – Components are averaged across sessions. Select subjects for
doing one sample t-test.
Group ICA/IVA Of fMRI Toolbox o Two sample t-test - Components are averaged across sessions. Select subjects for
group 1 and group for doing two sample t-test between groups.
o Paired t-test - Option is provided to select data-sets for condition 1 and condition 2.

Setup Features
When you click on Setup Features button (Figure 3.38), a figure window will open to select the
mancovan parameter file. The following are the steps involved:
• Features - Select feature or features of interest (Figure 3.41).
• Add ICA components - Enter component networks using + button.
• p-value significance - Enter p-value significance threshold which will be used in multivariate and
univariate tests.
• Enter TR in seconds - Enter TR of the original data in seconds. This information will be used in
computing spectra and filtering of timecourses.
• Enter no. of principal components - Enter no. of principal components for each feature in a
vector. The entered components should not exceed the minimum feature dimensions.
Maximum number of principal components you could select for each feature is dependent on
the actual degrees of freedom in the data. Approximate degrees of freedom for each feature is
as shown below:
o Spatial maps – Minimum of voxels and subjects.
o Spectra – Minimum of spectral length and subjects.
o FNC correlations – Minimum of number of ICA component pairs and subjects.
• Mancovan defaults - Mancovan defaults (Figure 3.42) will open when you use ”Mancovan
defaults” menu. The defaults for each feature are as follows:
o Spatial Maps - You could use the user specified mask or default mask. Default mask
includes the voxels based on the distribution of voxelwise t-statistics. Only the voxels
with strong and consistent activation across subjects are included.
o Timecourses Spectra - The following are the options:
▪ TC detrend number - Options are 0, 1, 2, and 3. Timecourses are detrended
based on the detrend level.
▪ Tapers from dpss - Multi-taper approach is used as implemented in Chronux
(Chronux, 2011), with the timebandwidth product set to 3 and the number of
tapers set to 5.
▪ Sampling frequency - Default sampling frequency is set to 1/TR.
▪ Frequency band - Default frequency band is set to [0, 1/(2*TR)].
▪ Use Fractional amplitude - If the value is set to ’yes’, each subject’s spectra is
normalized in the spectra dimension.
▪ Log transform spectra - Option is provided to do log transformation on the
spectra.
o FNC Correlations - Subject specific timecourses will be detrended and despiked using
3dDespike (AFNI, 1995), then filtered using a fifth-order Butterworth low-pass filter with
a high frequency cutoff of 0.15 Hz. You could turn off the default options, if you don’t

want to do pre-processing on the timecourses. There is an option to remove the
variance associated with the covariates when you select “Regress Covariates” option.
You could specify the motion parameters (rp*txt) from SPM realign or other motion
correction algorithms. Enter file names of first subject sessions followed by second
subject sessions and so on.
When you click Run button, computation is done on the features and the results are saved in each
feature stats directory. The file names stored are as follows:
• Spatial Maps - T-maps are saved as sm_stats\mancovan*tmap*img and the spatial map
parameters like mask and offset information is stored in sm_stats\mancovan*results*sm*mat.
• Timecourses spectra - Spectra information is stored in
spectra_stats\mancovan*results*spectra*mat.
• FNC correlations - FNC correlations are stored in fnc_stats\*mancovan_results_fnc.mat.

<div align="center">
  <img src="./Fig/F45.png" alt="Alt text" width="600">
  <p><em>Figure 3.41: Setup Features.</em></p>
</div

<div align="center">
  <img src="./Fig/F46.png" alt="Alt text" width="600">
  <p><em>Figure 3.42: Setup Features.</em></p>
</div>

  
Run Mancovan
Select the mancovan parameter file which was created after the end of setup features step. A figure
window will open to select nuisance covariates to be removed from the features. For example, you could
remove site related variance from the features before computing mancova. By default, multivariate tests
are computed followed by univariate tests on the covariates which are significant in the multivariate step
(Figure 3.43). If you selected option “yes” for question “Do you want to skip multivariate tests?” (Figure
3.43), multivariate tests part is skipped and univariate tests are done only on the selected covariates. All
covariates are shown in the listbox on the left hand side. In the middle listbox, you could add covariates of
interest and for each selected covariate you could optionally remove variance associated with the other
covariates (right listbox). After the selection is done, mancova is done on each feature. Multivariate and
univariate test results (‘MULT’ and ‘UNI’) are saved in the *stats\*mancovan*results*mat files.


<div align="center">
  <img src="./Fig/F47.png" alt="Alt text" width="600">
  <p><em>3.43: Run mancovan GUI</em></p>
</div


Display Mancovan
When you click Display button (Figure 3.38), Figure 3.44 will open.
• Features - Features will be displayed when you select features and click on display button.
Figure 3.45 and Figure 3.46 show orthogonal views of T-maps, power spectra, and FNC
correlations. T-maps are thresholded using the threshold specified under “threshold” edit box.
You can interactively browse using mouse within each slice. Low frequency and high frequency
limits are used to compute fALFF values.
• Multivariate results - Significant results of covariates will be plotted in a matrix of dimensions
covariates by components (Figure 3.47).
 • Univariate results - Univariate results of age covariate are shown for each feature in Figures
Figure 3.48-Figure 3.51 . Un-corrected p < 0.05 threshold is used. Description of each plot is
shown below:
o Spatial maps – In the top row of the plot (Figure 3.48), composite maps of significant
effects over all components are displayed as −sign(t)log10(p)1. Effects are considered
significant if test statistics exceeded the p < 0.05 threshold with a cluster extent of at
least 27 contiguous voxels. Bottom row of the plot shows average β values over
significant clusters with effects of the same directionality and the color of the bar is
proportional to the fraction of component voxels contributing to each effect.
o Timecourses spectra - In the top row of the plot (Figure 3.51), covariates significance
is shown as a function of frequency for each component displayed as −sign(t)log10(p).
Bottom row of the plot shows β-values averaged over frequency bands with effects of
the same directionality where test statistics exceeded the p < 0.05 threshold. The
color of the bar is proportional to the fraction of contributing frequency bins. The
absence of a bar indicates that univariate tests were not performed or test statistics
were not significant.
o FNC Correlations - Significance and direction of each pairwise correlation is displayed
as the −sign(t)log10(p). You have the option to display mean FNC correlations for each
level in categorical covariate when you use right click on each covariate axes provided
the covariate is significant. Figure 3.49 shows the significant univariate results. Also,
connectogram of the FNC univariate results is shown in Figure 3.50. By default, mean
components of all data-sets is used to plot the thumbnails of the spatial maps.
Note: Option is now provided to export mancova results to HTML or PDF file when you click on
menu “Results Summary” (Figure 3.44).

-Sign(t)log10(p) is defined as follows: -log(p) transforms the p-values so that larger values are associated with higher
significance of a given contrast, allowing smaller p-values on the colourbar. We multiply -log10(p) by the sign of the
corresponding contrast's t-statistic in order to indicate the directionality of the test result. For example, suppose we are performing a two sample ttest with Group1 (N1=50) vs Group2 (N2=50), t-statistic=5, DF=98, and p-value=0.0001. -
Sign(t)log10(p) will be -3.999 indicating that Group1's variable values of interest is significantly less than Group2's.

<div align="center">
  <img src="./Fig/F48.png" alt="Alt text" width="600">
  <p><em>Figure 3.44: Mancovan display GUI.</em></p>
</div


<div align="center">
  <img src="./Fig/F49.jpg" alt="Alt text" width="600">
  <p><em>Figure 3.45: T-map and Spectra.</em></p>
</div

<div align="center">
  <img src="./Fig/F50.jpg" alt="Alt text" width="600">
  <p><em>Figure 3.46: FNC correlations.</em></p>
</div

<div align="center">
  <img src="./Fig/F51.jpg" alt="Alt text" width="600">
  <p><em>Figure 3.47: Multivariate Results.</em></p>
</div

<div align="center">
  <img src="./Fig/F52.png" alt="Alt text" width="600">
  <p><em>Figure 3.48: Spatial maps univariate results.</em></p>
</div

<div align="center">
  <img src="./Fig/F53.png" alt="Alt text" width="600">
  <p><em>3.49: FNC univariate results.</em></p>
</div

<div align="center">
  <img src="./Fig/F54.jpg" alt="Alt text" width="600">
  <p><em>3.50: Connectogram of FNC univariate results.</em></p>
</div

<div align="center">
  <img src="./Fig/F55.png" alt="Alt text" width="600">
  <p><em>Figure 3.51: Spectra univariate results.</em></p>
</div

<div align="center">
  <img src="./Fig/F56.png" alt="Alt text" width="600">
  <p><em>Figure 3.52: Temporal dFNC Toolbox.</em></p>
</div

<div align="center">
  <img src="./Fig/F57.png" alt="Alt text" width="600">
  <p><em>Figure 3.53: Temporal dFNC Setup Analysis.</em></p>
</div

<div align="center">
  <img src="./Fig/F58.png" alt="Alt text" width="600">
  <p><em>Figure 3.54: Temporal dFNC Defaults.</em></p>
</div
