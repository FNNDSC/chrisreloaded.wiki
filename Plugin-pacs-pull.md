![Search plugin art](https://github.com/FNNDSC/chrisreloaded/blob/master/plugins/pacs_pull/plugin.png?raw=true) | Developped and maintained by:<br/> **FNNDSC Dev Team (dev@babymri.org)**
---- | ----
**Current version:** 0.2 | **Category:** PACS
**Stand-alone:** No | **Source:** [here](https://github.com/FNNDSC/chrisreloaded/tree/master/plugins/pacs_pull)
**Interactive:** No | **License:** Opensource (MIT)
## Description
Pull data from a PACS system to your ChRIS server.

Retrieve data based on:
* **Patient:** MRN, Name
* **Series:** Date, Modality, Station, Study description, Series description

Advanced queries mechanism to search over:
* **Multiple patients:** in the MRN field, multiple MRN separated by a white space (MRN1 MRN2 MRN2 ...)
* **Series over a time period:** in the DATE field, start and end date separated by a white space (yyyy-mm-dd yyyy-mm-dd)

Filter output data in real-time for even more control.

## Usage
aet
ip
port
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

## Output

## Implementation

It is a 2 steps process:

1. **dicom_seriesCollect.bash:** Collect a DICOM series from a given directory.
2. **dcm2trk.bash:** Convert the series to a 'trackvis' trk file in 4 or 5 steps (depending on eddy current correction).
 1. mri_convert (FreeSurfer)
 2. eddy_correction (DTK)
 3. dti_recon (DTK)
 4. dti_tracker (DTK)
 5. spline_filter (DTK)