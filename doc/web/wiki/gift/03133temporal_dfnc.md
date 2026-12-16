###### 3.13.3 Temporal dFNC
Temporal dynamic FNC toolbox (dFNC) is used to study function network connectivity dynamics
using the component timecourses. dFNC toolbox computes windowed correlation matrices from
component time courses and offers approaches to estimate stable connectivity states (E. Allen, E.
Damaraju, S. M. Plis, E. Erhardt, T. Eichele, and V. D.Calhoun, 2012). This toolbox works on MATLAB
versions greater than R2008a. dFNC toolbox could be invoked by using ”Temporal dFNC” option
under “Toolboxes” drop down box under GIFT main figure window (Figure 3.2) or by using
command dfnc_toolbox at the command prompt. dFNC toolbox (Figure 3.53) is divided into four
parts like Setup/Run dFNC, Post-processing, Display, and Stats. Each step is explained below:

Setup/Run dFNC

dFNC works on the group ICA output from the GIFT toolbox. We used 50 healthy subjects (subset of
original 603 subjects) and 28 resting state components to do the demo (E. Allen, E. Erhardt, E.
Damaraju, W. Gruner, J. Segall, R. Silva, M. Havlicek, S. Rachakonda, J. Fries, R.Kalyanam, A.
Michael, J. Turner, T. Eichele, S. Adelsheim, A. Bryan, J. R. Bustillo, V. P. Clark, S. Feldstein,F. M.
Filbey, C. Ford, et al, 2011). When you click Setup/Run dFNC (Figure 3.52), a figure window will open
to select the ICA parameter file followed by output directory selection window. Figure 3.53 shows
the setup GUI. Each option is explained below:
• Add components - Enter component networks using + button. You could group components by
network names. The same network names are used in plotting dFNC cluster plots. If you made
a bad selection, you could remove the network names using - button.
• Enter TR in seconds - This is the TR of your experiment.
When you click on ”dFNC-defaults” menu, options window (Figure 3.54) will open to change or view the
defaults. Each option is explained below:
• Preprocessing - Subject specific timecourses will be detrended and despiked using 3dDespike
(AFNI, 1995), then filtered using a fifth-order Butterworth low-pass filter with a high frequency
cutoff of 0.15 Hz. You could turn off the defaults if you do not want to do pre-processing on
timecourses. Option is provided to remove the variance associated with the covariates from
the timecourses. For example, you could regress out the variance associated with the motion
parameters.
• Dynamic FNC - dFNC options are below:
– Regularisation Method - Options are ’none’ and ’L1’. If you select ’L1’, sparse inverse
covariance matrix is computed using L1 penalty (GLASSO, 2007).
Group ICA/IVA Of fMRI Toolbox – Window size (scans) - Enter the window size in scans or leave it at 30.
– Alpha value - Reciprocal of the standard deviation. As the parameter increases, width of the
window will decrease.
– No. of repetitions (L1 regularisation) - No. of times the timecourses are trained to get a
better estimates of Lambda which will be used in L1 regularisation.

After completing the parameters selection, use Run (Figure 3.53) to run the dynamic FNC. Windowed
correlation matrices are saved for each subject in variable FNCdyn in file prefix_sub_*_results.mat.
dFNC parameters are saved in variable dfncInfo in file prefix_dfnc.mat where prefix is the same prefix
you gave during the ICA analysis.

<div align="center">
  <img src="./Fig/F59.png" alt="Alt text" width="600">
  <p><em>Figure 3.55: Postprocessing.</em></p>
</div

Post-processing

Figure 3.55 will open when you click on Post-processing button (Figure 3.55). Before proceeding with the post-processing part, an option is provided to remove the variance associated with the covariates from the subject windowed FNC correlations. Covariates should have dimensions number of subjects by number of covariates. Post-processing is divided into two panels like standard dFNC and meta state dFNC. Options in each panel are explained as follows:
Standard dFNC: Prior to K-means clustering on all subject time windows and connectivity pairs, time windows were sub-sampled for each subject and only those windows with local maxima in functional connectivity variance are chosen (E. Allen, E. Damaraju, S. M. Plis, E. Erhardt, T. Eichele, and V. D.Calhoun, 2012). K-means is computed on the subject exemplars. “Cluster options” menu contains options to run k-means multiple times, change distance metric, set maximum number of iterations and number of reference data-sets for using gap statistic. Option is provided to estimate the number of clusters using Gap statistic and Silhouette algorithms. To speed up the process, estimate clusters step is done only on the subject exemplars. If you skip this part, enter the number of k-means clusters in the edit box. Resulting centroids are used in the initialization of k-means on the windowed FNC correlations across all subjects.

Meta states dFNC: Meta state dynamics method (Robyn L. Miller, 2016) relies on reducing the number of windowed FNC correlations to a few components/clusters using methods like k-means, temporal ICA, spatial ICA and PCA (User specified). Dynamic FNC correlations are basically factorized into continuous loading coefficients or timecourses and connectivity patterns. Resulting continuous loading coefficients are discretized using quartile discretization and are of dimensions windows by number of clusters by subjects. The following metrics are performed on the discretized loading coefficients:
• Number of states: Number of unique windows for each subject.
• Change of states: Number of times each subject changes from one meta state to other.
• State span: Maximum L1 distance between states for each subject.
• Total distance: Sum of L1 distances between successive meta-states for each subject.
At the end of the post-processing step, results are saved in file _post_process.mat. Meta state analysis information is saved in field “meta_states_info”.

Note: Please note that k-means in meta state analysis uses random initialization and also you could select different number of clusters for each dFNC panel.

Display

Display GUI includes options to display FNC spectra, cluster centroids and meta states. When you click on Display button (Figure 3.52), display window (Figure 3.56) will open. There are two options like ”FNC Oscillations and ”Cluster stats”.
• FNC Oscillations - Average standard deviation of spectra and average spectral central of mass are computed. Figure 3.57 shows the average standard deviation of FNC spectra across subjects.
• Cluster stats - K-means is computed on the windowed correlations and 6 clusters are selected. Figure 3.58 shows one of the cluster centroids. Title shows percentage of number of occurrences of the cluster over the total number of occurrences. Figure 3.59 shows the
frequency of each cluster, mean dwell time in windows for each cluster and state transition matrix. State vector for each subject is displayed is shown in Figure 3.60.
• Meta state analysis: Connectivity patterns of the selected method in the post-process GUI will be shown similar to Figure 3.58.

Note: HTML report is created in html directory when you click on ”HTML” menu in display GUI shown
below.

<div align="center">
  <img src="./Fig/F60.png" alt="Alt text" width="600">
  <p><em>Figure 3.56: Display dFNC Results.</em></p>
</div

<div align="center">
  <img src="./Fig/F61.png" alt="Alt text" width="600">
  <p><em>Figure 3.57: Average standard deviation of FNC Spectra across subjects.</em></p>
</div

<div align="center">
  <img src="./Fig/F62.png" alt="Alt text" width="600">
  <p><em>Figure 3.58: Cluster centroid.</em></p>
</div

<div align="center">
  <img src="./Fig/F63.png" alt="Alt text" width="600">
  <p><em>Figure 3.59: State Vector Stats.</em></p>
</div

<div align="center">
  <img src="./Fig/F64.png" alt="Alt text" width="600">
  <p><em>Figure 3.60: State vector for each subject.</em></p>
</div


Stats

Option is now provided to compute statistics on median of dFNC correlations when you click on Stats button (Figure 3.52). The following are the parameters in Figure 3.61: “Select design criteria” – Options are “one sample t-test”, “two sample t-test” and “paired t-test”. When you select the design criteria, you have the option to specify subjects used in the calculation. “Enter threshold in windows” - For each subject, median of dFNC correlations across windows is computed. Only those subjects are included in the stats which have at least the threshold in number of windows specified. When you click on “Calculate” button, t-test results are written to file with suffix ttest_results.mat. Median of dFNC correlations and state vector stats information is written to file with suffix cluster_stats.mat. To view the results in a web browser, click on “HTML results” menu (Figure 3.61).

Note: T-tests are done on meta-state metrics and also summarized in the HTML report. Option to use select threshold criteria (FDR or un-corrected) and threshold are available in “Stats-Defaults” menu.

<div align="center">
  <img src="./Fig/F65.png" alt="Alt text" width="600">
  <p><em>Figure 3.61: dFNC Stats GUI.</em></p>
</div

<div align="center">
  <img src="./Fig/F66.png" alt="Alt text" width="600">
  <p><em>Figure 3.62: Spatial dFNC Toolbox.</em></p>
</div

<div align="center">
  <img src="./Fig/F67.png" alt="Alt text" width="600">
  <p><em>Figure 3.63: Setup spatial dFNC.</em></p>
</div

