![Search plugin art](https://github.com/FNNDSC/chrisreloaded/blob/master/plugins/tractography/plugin.png?raw=true) | Developped and maintained by:<br/> **FNNDSC Dev Team (dev@babymri.org)**
---- | ----
**Current version:** 0.1 | **Category:** Diffusion
**Stand-alone:** No | **Source:** [here](https://github.com/FNNDSC/chrisreloaded/tree/master/plugins/tractography)
**Interactive:** No | **License:** Opensource (MIT)
## Description
Simply stated, the plugin is called with a target directory containing DICOM files. These files are scanned for any series of specific diffusion sequences. If any such sequences are found, the script starts a pipeline process that performs a tractography reconstruction, slices the resultant into a set of images, converts these back to DICOM and transmits these to a target server.

## Usage
1. Drag and drop a directory containing the diffusion images from the feed panel to the input dti field.
2. Tune the parameters.
3. Start the plugin.

###Tuning the parameters
**General:**
* **Angle threshold:** Threshold angle for tracking.
* **Reconstruction algorithm:** Specifies the reconstruction algorithm.
* **Image model:** Specifies the model to use.
* **Eddy Correction:** If checked, perform eddy current correction when creating the track volume.

**1st Mask Filter:**
* **Mask 1:** Selects which volume to use as a mask image 1.
* **Mask 1 lower threshold:** The lower cutoff threshold on mask image 1. To use the entire 
        volume, use '0.0'. This option only has an effect if the mask is not 'dwi'.
* **Mask 1 upper threshold:** The upper cutoff threshold on mask image 1. To use the entire 
        volume, use '1.0'. This option only has an effect if the mask is not 'dwi'.

**2nd Mask Filter:**
* **Use Mask 2:** If checked, will use the mask 2 filter.
* **Mask 2:** Selects which volume to use as a mask image 2.
* **Mask 2 lower threshold:** The lower cutoff threshold on mask image 2. To use the entire 
        volume, use '0.0'. This option only has an effect if the mask is not 'dwi'.
* **Mask 2 upper threshold:** The upper cutoff threshold on mask image 2. To use the entire 
        volume, use '1.0'. This option only has an effect if the mask is not 'dwi'.

**Gradient:**
* **Use B0:** If checked, will use the provided B0. (This option should only be used with care and overrides the internal detection of the number of b0 volumes)
* **B0:** New B0 value. (This option should only be used with care and overrides the internal detection of the number of b0 volumes)
* **Use Gradient:** If checked, will use the provided gradient table.
* **Gradient:** Drag and drop a gradient table file from the feed panel here
* **Invert X Gradient:** Invert the X column in the gradient file.
* **Invert Y Gradient:** Invert the X column in the gradient file.
* **Invert Z Gradient:** Invert the X column in the gradient file.

## Implementation

collect

stage

stage

stage

_search_ python file is a simple interface to the _search.php_ script.

The _search.php_ script builds a complex SQL query with ChRIS' mapper class.

The SQL query returns all data-sets that match the search string somehow (patient name, modality, etc.).

The SQL output it then processed to create relevant symbolic links so the user can access the matches from his plugin result.