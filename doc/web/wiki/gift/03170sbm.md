##### 3.16 OUTPUT FILES NAMING
• Parameter file - File used for storing parameters before and after the analysis.
_ica_parameter_info.mat is the suffix used for parameter file.
• Reduction step file - After PCA, the information is stored in a MAT file. _pca_r is the suffix used for reduction files.
• ICA step file - After ICA, the information is stored in a MAT file with the suffix _ica. The aggregate images are written in Analyze or Nifti format with the suffix _agg__component_ica_.
• Back reconstruction step file - After back reconstruction step, the information is stored in a MAT file with the suffix _ica_br.
• Calibrate step file - After scaling, the information is stored in a MAT file with the suffix _ica_c.
• Component map file - Component maps are stored with the suffix _component_ica_ in Analyze or Nifti format. Subject component maps are stored as *sub*component_ica*nii.
• Component time course file - Component time course for a particular data-set is stored with the suffix
_timecourses_ica_ in Analyze or Nifti format.

Note: To load the image files, use icatb_loadData(file_name).

<div align="center">
  <img src="./Fig/F73.png" alt="Alt text" width="600">
  <p><em>Figure 3.69: Source Based Morphometry.</em></p>
</div
