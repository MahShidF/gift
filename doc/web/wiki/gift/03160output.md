##### 3.15 GICA COMMAND LINE
Option is now provided to run group ICA in batch mode using minimum number of input parameters. Each option should be preceded with “--“ prefix. Please use “help gica_cmd” at the MATLAB prompt for more information. Some examples are shown below:
• “gica_cmd --data ‘C:\sub001.nii’ ‘C:\sub002.nii’” - Runs standard group ICA using two data reductions and Infomax algorithm. Since the number of components is not provided, MDL dimensionality estimation tool is used to determine the number of components. Note you could also specify text file containing Nifti file names instead of entering file names by hand (“gica_cmd -- data ‘C:\files.txt’ ”).
• “gica_cmd -- data ‘C:\sub001.nii’ --n 15 --a combi” 
- Number of components is set to 15 and algorithm is set to Combi.
• “gica_cmd --data ‘C:\sub001.nii’ ‘C:\sub002.nii’ ‘C:\sub003.nii’ --n 20 --reductions 1”
- Runs group ICA on multiple data-sets using one data reduction step i.e., the group PCA is directly done on the stacked pre-processed data.
• “gica_cmd --data ‘C:\sub001.nii’ ‘C:\sub002.nii’ ‘C:\sub003.nii’ --templates ‘C:\spatial_ref.nii’ --a gig-ica ”
- Runs constrained spatial algorithm GIG-ICA using the given spatial reference Nifti files.
• “gica_cmd --data ‘C:\sub001.nii’ --icasso 5 --o ‘C:\tmp’ ”
- ICASSO is run five times on the Infomax algorithm. Results are written to specified output directory to ‘C:\tmp’.
• “gica_cmd --data ‘C:\files.txt’ --n 30 --reductions 2 --parallel 4”
- Large data-sets are run in parallel using the specified number of MATLAB workers after the “--parallel” prefix.
