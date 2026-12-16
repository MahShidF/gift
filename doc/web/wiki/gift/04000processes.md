#### 4 PROCESS INVOLVED IN GROUP ICA

In this chapter, the process involved in group ICA is described. This chapter is divided into five sections. Each section is a step involved in group ICA. In Section 4.1, data reduction step is discussed. In Section 4.2, ICA process and the different ICA algorithms used in GIFT are explained. In Sections 4.3, brief description about back-reconstruction is included. In Section 4.4, calibrating the components images and time-courses is discussed. Group statistics on components is discussed in Section 4.5.

##### 4.1 DATA REDUCTION (PCA)

Data reduction is a step to reduce the size of the subject’s functional data. Principal Components Analysis (PCA) is used as a technique to reduce the dimensions. At most two data reduction steps are used for multi- subject analysis.
• One data reduction Step - Group PCA components are directly estimated from the stacked pre-processed data.
• Two data reduction steps - A single subject might be reduced from 53*63*34*220 to 53*63*34*50. After each subject’s functional data is reduced, the subjects are then concatenated into one group and put through another data reduction step.

Note: When using one common data reduction step on multiple subjects, data for each subject needs to be normalized using intensity normalization or variance normalization. Also, higher number of components needs to be estimated from the data when compared to two data reduction step.

##### 4.2 INDEPENDENT COMPONENT ANALYSIS

Independent Component Analysis (ICA) is used to find independent components (ICs). GIFT includes a number of ICA algorithms that are available online and on ICALAB (A. Cichocki, S. Amari, K. Siwek, T. Tanaka, 2003). Here we briefly introduce some of the ICA algorithms included in GIFT and cite relevant references. We also discuss a few parameters that affect their separation performance and some of the observations we obtained in our runs with simulated and real fMRI data (N. Correa, T. Adali, Yi-Ou Li and V. Calhoun, 2005) using Infomax, FastICA, Jade, SIMBEC and AMUSE. 
Infomax uses a fixed sigmoid nonlinearity as the score function and hence emphasizes the estimation of sources that are super-Gaussian, i.e., have probability density functions (pdfs) that are heavier-tailed and more peaky than the Gaussian. Hence, the performances of algorithms like Infomax and FastICA that use a fixed nonlinearity tend to be biased towards certain types of pdfs, in that they provide better estimate for certain classes of sources and hence cannot maximally optimize independence. Algorithms like ICA-EBM however use a more flexible density model providing more accurate estimation of sources/components with a broader class of underlying pdfs.

###### 4.2.1 Infomax

Infomax (A. J. Bell and T. J. Sejnowski, 1995) maximizes the information transfer from the input to the output of a network using a non-linear function. A majority of applications of ICA to fMRI use Infomax since the sources of interest in this case are super gaussian in nature and the algorithm favors separation of super- gaussian sources. However, the artifacts present in fMRI data typically have sub-gaussian distributions. To improve separation of the mixture containing both super-gaussian and sub-gaussian sources, Extended Infomax (T. W. Lee, M. Girolami, and T. J. Sejnowski, 1999) can be used.
To use Extended Infomax, choose ’1’ instead of the default of ’0’ while selecting ICA options for the Infomax algorithm. Based on our experiments, we observed that Infomax is a reliable choice for performing ICA on fMRI data. Z-scores for Infomax were higher than the other algorithms for the task-related source, indicating that Infomax achieves a higher contrast to noise ratio. Repeated runs showed that the changing initial random condition does not change results significantly. Infomax is much slower than the other algorithms listed in the toolbox.

###### 4.2.2 Fast ICA

FastICA (A. Hyvarinen and E. Oja, 1997) maximizes the higher order statistics or negentropy of the output to maximize the non-gaussianity of the estimated sources using fixed point iterations. Two approaches exist: The symmetric approach estimates all the ICs in parallel and the deflationary approach estimates the ICs one at a time. The tanh, pow3, gauss and skew non linearities can be used (Hyvarinen, A., 1999). The desired non-linearity can be chosen while selecting ICA options for FastICA. In our experiments, we used FastICA in the symmetric mode and compared results obtained using the non linearities tanh, pow3 and gauss. On simulated data, this algorithm does better in terms of spatial correlation of the estimated sources with the original sources, for super-gaussian sources when compared to the other sources. For smaller number of components (number of components=5), FastICA with the gauss non-linearity provides better performance compared to the other two non-linearities for the gaussian and sub-gaussian sources. However, for a slightly larger simulated set (number of components=8), all three non-linearities result in very similar performance. Overall, the general performance of FastICA using tanh is better than the results obtained using the other two non-linearities. For actual fMRI data, we observed that for the transiently task-related component the spatial extent is slightly higher in FastICA as compared to Infomax. FastICA is slow when it has convergence problems and in this case it would be advisable to use the stabilized version of the algorithm. This can be done by changing the stabilization option to ’ON’, while selecting the ICA options.

###### 4.2.3 JADE OPAC

JADE (joint approximate diagonalization of eigenmatrices) (J. F. Cardoso and A. Souloumiac), uses the Jacobi technique, to perform joint approximate diagonalization on fourth order cumulant matrices to achieve spatial independence among the sources. The version of JADE included in GIFT is MATLAB optimized with a reduced number of eigen matrices (A. Cichocki, S. Amari, K. Siwek, T. Tanaka, 2003). JADE is fast and the results are comparable to those obtained using Infomax. In the case of transiently task related components this algorithm shows spatial extent of activations to be higher than the obtained using Infomax.

###### 4.2.4 SIMBEC

SIMBEC (simultaneous blind extraction using cumulants) (S. Cruces, A. Cichocki and S. Amari, 2001), uses natural gradient ascent in a Stiefel manifold to simultaneously extract sources using a contrast function based on higher order cumulants with a learning rate that provides fast convergence. In our simulations, we observed that for smaller number of components, SIMBEC performs well for the sources of interest. However, SIMBEC may prove useful to identify the sub-gaussian sources, i.e. artifacts in
fMRI data as its performance for these sources was consistently observed to be very good. SIMBEC is also observed to be one of the faster algorithms.

###### 4.2.5 AMUSE

AMUSE (algorithm for multiple unknown signal extraction) (L. Tong, V. C. Soon, Y. F. Huang and R. Liu, 1991), is a second order Blind Source Separation algorithm that utilizes the structure within the data to obtain uncorrelated components. It performs singular value decomposition on the shifted cross-variance matrix and the shift should be chosen such that the autocorrelations of the sources at that shift are non-zero and as different from each other as possible. The default shift is set to ’1’. AMUSE is highly dependent on the differentiability of the spectra i.e. the autocorrelation of the sources should be different, for a given delay and its performance suffers greatly when this condition is not met. In our simulations, we observed that this condition is limiting for fMRI data especially when the number of sources is increased.

###### 4.2.6 ERICA

ERICA (equivariant robust ICA) (S. Cruces, L. Castedo, A. Cichochki, 2000) novel blind source separation algorithms using cumulants) uses a cumulant based entropy cost function instead of a nonlinearity. The algorithm uses quasi-Newton iterations and converges at a saddle point of the entropy cost function. The algorithm achieves isotropic convergence, is fast and is independent of the source distributions regardless of Gaussian noise.

###### 4.2.7 EVD

EVD (eigen value decomposition) algorithm (P. Georgiev and A. Cichocki, 2001) is based on second order statistics and very similar to AMUSE, the main difference being that EVD uses higher order correlations instead of second order correlations and is based on non-smooth optimization theory. To achieve separation, the source signals are required to have linearly independent higher self-correlation functions of even order. The algorithm does not assume non-gaussianity, non-stationarity and independence.

###### 4.2.8 Constrained ICA (Spatial)

Constrained ICA (Q. Lin, J. Liu, Y. Zheng, H. Liang and V. D. Calhoun, 2010) is a semi-blind ICA algorithm that utilizes prior information about desired sources as reference signals to extract only the desired sources. This algorithm uses fixed point iteration scheme (fICA-R) for optimizing the constrained ICA contrast function. Compared with the Newton-like ICA with reference, the fICA-R algorithm has the following advantages:
• The fICA-R algorithm has no learning rate and is insensitive to the initialization.
• The fICA-R algorithm is simplified since no second derivatives are needed.
The resulting independent components have higher SNR ratio than traditional ICA algorithms.

###### 4.2.9 GIG-ICA

Group information guided ICA (GIG-ICA) (Y. Du, Y. Fan, 2013) uses a no data reduction approach and aggregate component maps from previous group ICA analysis as reference to estimate sources of interest for each subject.

###### 4.2.10 Real-valued ICA-EBM

ICA by entropy bound minimization (X.-L. Li and T. Adali, Oct 2010) provides flexible density matching through use of four measuring functions based on the maximum entropy principle. Four nonlinearities are used as measuring functions for calculating the entropy bound, and the associated maximum entropy density can be symmetric or skewed, heavy-tailed or not heavy-tailed.

###### 4.2.11 Real-valued ICA-ERBM

ICA by entropy rate bound minimization (X.-L. Li and T. Adali, March 2010) takes both non-Gaussianity and sample correlation into account by minimizing mutual information rate. It is originally introduced as Full Blind Source Separation (FBSS). The algorithm by assuming the sources are outputs of linear systems driven by independently and identically distributed (i.i.d.) noise, the entropy rate estimation problem is converted to an entropy estimation problem solved using EBM. More information on algorithms is shown in the algorithm table in the Appendix 6.8.

##### 4.3 BACK-RECONSTRUCTION

The components resulting from ICA represent group components and therefore, is the motivation for adding the back-reconstruction step. GICA based back-reconstruction methods uses the aggregate components of ICA and the results from data reduction step to compute the individual subject components whereas Spatial- temporal regression approach uses aggregate components and original data to reconstruct individual subject components.

##### 4.4 SCALING COMPONENTS

The spatial maps and time courses of components have arbitrary units after the back reconstruction step. Component spatial maps and timecourses can be scaled using percent signal change, Z-scores, scaling in timecourses or scaling in timecourses and maps. It is preferred not to scale components if you have scaled original data using intensity normalization or variance normalization.

##### 4.5 GROUP STATS

Statistics is performed on the group of subjects. Mean, standard deviation and t-maps are calculated on the group of subjects. To give an illustration, let us say M data-sets are used and N components are extracted for each data-set. The mean, standard deviation and t-map are calculated for each component over the number of data-sets used. This will produce N components for mean, standard deviation and t-map.
