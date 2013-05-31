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
* ad
* asd

## Implementation

collect

stage

stage

stage

_search_ python file is a simple interface to the _search.php_ script.

The _search.php_ script builds a complex SQL query with ChRIS' mapper class.

The SQL query returns all data-sets that match the search string somehow (patient name, modality, etc.).

The SQL output it then processed to create relevant symbolic links so the user can access the matches from his plugin result.
