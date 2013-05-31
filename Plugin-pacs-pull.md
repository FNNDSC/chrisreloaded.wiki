![Search plugin art](https://github.com/FNNDSC/chrisreloaded/blob/master/plugins/pacs_pull/plugin.png?raw=true) | Developped and maintained by:<br/> **FNNDSC Dev Team (dev@babymri.org)**
---- | ----
**Current version:** 0.2 | **Category:** PACS
**Stand-alone:** No | **Source:** [here](https://github.com/FNNDSC/chrisreloaded/tree/master/plugins/pacs_pull)
**Interactive:** Yes | **License:** Opensource (MIT)
## Description
Pull data from a PACS system to your ChRIS server.

Retrieve data based on:
* **Patient:** MRN, Name
* **Series:** Date, Modality, Station, Study description, Series description

Advanced queries mechanism to search over:
* **Multiple patients:** in the MRN field, multiple MRN separated by a white space (MRN1 MRN2 MRN2 ...)
* **Multiple days:** in the DATE field, start and end date separated by a white space (yyyymmdd-yyyymmdd)

Filter output data in real-time for even more control.

## Usage
1. Set Simple/Advanced search parameters as expected.
2. Make sure Settings are properly configured.
3. Start the plugin.
4. Check the data-sets of interest.
5. Hit the 'Pull Selection' button.

**Date:** **20130101-20130501** returns all data-sets acquired between **01-01-2013** and **05-01-2013**.

**Name:** **Nicolas** returns all data-sets where the patient first or last name is **Nicolas**. It will not return anything if the patient name contains **Nicolas**, for instance, **Nicolasete**.

## Output

## Implementation

It is a 3 steps process:

1. **query.php:** Collect all data-sets than match the parameters.
2. **interactive plugin:** Display all the results. User should check data of interest then hit 'Pull Selection'.
3. **process.php:** Pull first selected data-sets one by one. If one data-set is not available, it tries 5 times to pull it before skipping it and pulling the next data-set. (back to step 3 with a the next data-set)
4. **chris/controller/pacs.listener/handler.php:** Process incoming series and put them in the right location.
5. **process.php:** Create all file system links for user-friendly interaction.
6. back to step 3 until we loop through all the data-sets.