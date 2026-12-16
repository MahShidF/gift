###### 3.13.1 ICASSO
ICASSO toolbox (ICASSO Toolbox, 2003) is used in GIFT to determine the reliability of ICA algorithm.
ICA algorithm is run several times to determine the algorithmic reliability or stability. Reliable
estimates correspond to tight clusters and unreliable ones do not point to any cluster. Figure 3.36
will open when you select “ICASSO” under ”Toolboxes” drop down box (Figure 3.2). The parameters
in the Figure 3.36 are as follows:
• ”Select Mode” - Options available are ’RandInit’, ’Bootstrap’ and ’both’. The explanation of
each option is given below:
o ’RandInit’ - Algorithm starts with different initial values.
o ’Bootstrap’ - Bootstrap technique is used.
o ’both’ - Uses both ’RandInit’ and ’Bootstrap’ options.
• ”Select number of ICA runs” - Number of times ICA algorithm will be run.
• “Enter min cluster size” - Enter minimum cluster size. It is preferred to use a value of 0.8
times the number of ICA runs.
• “Enter min cluster size” - Enter maximum cluster size. It is preferred to use a value equal to
the number of ICA runs.
We ran ICA 10 times on Infomax algorithm and extracted 16 components from the data. Figure 3.37
shows the results of Infomax algorithm. ICASSO results are written to a MAT file with suffix
_icasso_results.mat. This MAT file contains the following variables:
• iq - Stability index.
• sR - Variable containing information about similarity measure, clustering and projection.
• A - Mixing matrix.
• W - Un-mixing matrix.
• S - Source signal.

Since ICASSO uses clustering of components and there is no constraint in ICASSO on the number of
components within each cluster. A cluster containing more components than runs might combine
components from different functional areas. Also the mixing coefficients of centrotype might come from
different runs which might not be desirable as well. To avoid this stable run estimates are used. These
estimates are calculated using stability index, minimum and maximum cluster size. After the ICASSO step is
completed, subsequent group ICA analysis steps like Back Reconstruction, Scaling Components and Group
Stats are run.

<div align="center">
  <img src="./Fig/F40.png" alt="Alt text" width="600">
  <p><em>Figure 3.36: ICASSO GUI.</em></p>
</div>

<div align="center">
  <img src="./Fig/F41.png" alt="Alt text" width="600">
  <p><em>Figure 3.37: ICASSO Results.</em></p>
</div
