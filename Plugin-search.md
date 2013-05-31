![Search plugin art](https://github.com/FNNDSC/chrisreloaded/blob/master/plugins/search/plugin.png?raw=true) | Developped and maintained by:<br/> **FNNDSC Dev Team (dev@babymri.org)**
---- | ----
**Current version:** 0.3 | **Category:** System
**Stand-alone:** No | **Source:** [here](https://github.com/FNNDSC/chrisreloaded/tree/master/plugins/search)
**Interactive:** No | **License:** Opensource (MIT)
## Description
Plugin to search **in the ChRIS database** for data-sets matching the search string.

It compares the search string to:
* **Patient:** Name, DOB (yyyy-mm-dd), MRN, Sex, Age</li>
* **Series:** Description, Location, Modality, Date (yyyy-mm-dd)</li>

If a patient name matches, it returns all the data-sets associated to the patient.

If the modality matches, it returns only this single data-set.

**It only supports single string search yet:** _**'hello world'**_ will be interpreted as **_'hello'_** by the search plugin.

## Usage
* 
* 

## Implementation