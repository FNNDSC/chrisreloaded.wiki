ChRIS comes with a bunch of plugins (16 right now) which can operate on your data. The plugins are grouped in categories:

# 3D Slicer

This category holds CLI modules from [3D Slicer](http://slicer.org).

### BRAINSFit

The BRAINSFit General Registration can be used to register two images to a common space. Documentation: http://www.slicer.org/slicerWiki/index.php/Documentation/4.2/Modules/BRAINSFit

### Checker BoardFilter

The Checker BoardFilter can be used to compare the alignment of two images (f.e. after registration). Documentation: http://www.slicer.org/slicerWiki/index.php/Documentation/4.2/Modules/CheckerBoardFilter

### Resample ScalarVolume

The Resample ScalarVolume module can resample a given image by modifying the voxel size (spacing). Documentation: http://www.slicer.org/slicerWiki/index.php/Documentation/4.2/Modules/ResampleScalarVolume

# Diffusion

This category groups plugins which operate of Diffusion MRI data.

### [[Connectome|plugin-connectome]]

This plugin enables access to the [Connectome Mapping Toolkit (CMTK)](http://www.cmtk.org/about/start). Given a DTI scan and a T1, it maps the connectome.

### Fyborg

Fyborg runs on top of either the Connectome plugin or the Freesurfer Recon-All and the Diffusion Toolkit. It enables a neighborhood look-around method when mapping connectivity and creates connectivity matrices as well as automatic structural as well as fiber ROIs.

### [[Tractography|plugin-tractography]]

Tractography creates streamlines from DTI images by using the [Diffusion Toolkit reconstruction](http://trackvis.org/dtk/).

# fMRI

Functional MRI plugins reside in this category.

### fcMRI

This plugin performs Resting State Connectivity Analysis.

# Freesurfer

This category holds modules from the [Freesurfer](http://ftp.nmr.mgh.harvard.edu/) package for brain reconstruction.

### MRI Convert

MRI Convert can convert images to a different format. For example DICOM to NIfTI (.nii).

### Recon All

This plugin provides a full-blown reconstruction of a structural MRI scan featuring automatic segmentation, modeling and labeling. Documentation: http://surfer.nmr.mgh.harvard.edu/fswiki/recon-all

# PACS

All plugins related to PACS access.

### [[Pacs Pull|plugin-pacs-pull]]

The Pacs Pull plugin retrieves data from a PACS system.

### Pacs Push

The Pacs Push plugin can submit DICOM data to a PACS listener. This module can be used to import external DICOM data in the ChRIS system.

# Registration

Registration related plugins are grouped in this category (if they are not part of 3D Slicer or Freesurfer).

### Fetal Moco

The Fetal Moco plugin enables Fetal MRI Motion Correction by using 3 orthogonal scans and combining them using the super resolution principle.

# System

The system category groups tools for interacting with System components.

### [[Search|plugin-search]]

This database search plugin enables one-click access to the internal database of ChRIS. Several filters can be configured.

### [[File Uploader|plugin-file-uploader]]

This plugins allow user to upload file to the ChRIS server.

### File Browser

The File Browser plugin creates a feed with a view on a specific directory. This enables access to data in home folders or anywhere else on the filesystem.

### Mail

The Mail plugin can send (anonymized) emails from the ChRIS system. Perfect for an April Fool's Day.

### Note

The Note plugin creates a feed with HTML formatted notes. This is different then the feed associated notes.