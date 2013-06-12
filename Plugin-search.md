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

**It supports multiple string search :** _**'hello world'**_ will look for all matches for **_'hello'_** and for **_'world'_** separatly.

## Usage
1. Enter your search string in the search box.
2. Start the plugin.

<b><i>1982</i></b> will return patients born in <i>1982</i>, patient whose MRN contains <i>1982</i>, series where description contains <i>1982</i><br/>

<b><i>MR CT</i></b> will return patients whose name contains <i>MR</i>, series where description contains <i>MR</i>, series where modality contains <i>MR</i>

## Implementation

_search_ python file is a simple interface to the _search.php_ script.

The _search.php_ script builds a complex SQL query with ChRIS' mapper class.

The SQL query returns all data-sets that match the search string somehow (patient name, modality, etc.).

The SQL output it then processed to create relevant symbolic links so the user can access the matches from his plugin result.