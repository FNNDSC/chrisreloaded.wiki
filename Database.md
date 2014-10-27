# Database
## Introduction
In this document, we present the tables used in the CHRIS database and how it interact with each other.

## The tables
### Data
A data entry represents a dicom image series that has been indexed in CHRIS. Data is being indexed when it comes through the dicom listener for instance. It is not called “series” because we want to be able to extent data to more that series at some point. (i.e. meshes, tracts)

### Feed
A feed entry helps us to track the users activity. Who did what, at what time, did it finish, etc. It is created when a user starts a job (in launcher.php).

### Meta
A meta entry lets us attach additional information to any table. For instance, we attach extra meta information such as root id and pid to the feeds, via the meta table.

### Patient
Each time new data is indexed in CHRIS, we check if the patient the data originates from is indexed in CHRIS. If the patient is not indexed, we index it. For instance, it allows us to query for data on patient.

### Study
Each time new data is indexed in CHRIS, we check if the study the data belongs to is indexed in CHRIS. If the study doesn’t exist in the database, we add it. For instance, it allows us to query for data on a study. 

### Tag
We can tag feeds. This is a good way to group feeds and to mark important feeds. For instance, we can tag all the feeds which belongs to the same study with “StudyName”.

### Token
The token allows us to perform an action through api.php, without login. For instance, we need a token to update the feed status from the cluster, through api.php. A token is only valid 1 time. After being used it should be deleted.

### User
Each time a new user logs into CHRIS, we add him in the database. A database entry allows us to store extra information about the user, such as an email address.

### table1_table2
A linking table to allow n to n mapping: n elements from table1 can be mapped to 1 element from table2 and vice versa.
data/patient and data/study in this way because data could in theory be anything (not only a series). but it should be a 1 to N relationship.

## Entity-Relationship diagram
![entity relationship diagram](https://docs.google.com/drawings/d/1oZSHPeaMnx0g426Xz9r_wkFKP4WFVCsMGvDIsoztYVA/pub?w=960&h=720)
[Edit figure here](https://docs.google.com/a/babymri.org/drawings/d/1oZSHPeaMnx0g426Xz9r_wkFKP4WFVCsMGvDIsoztYVA/edit)