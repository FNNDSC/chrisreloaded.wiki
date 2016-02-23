Plugin Starter

Know all what you need to get started with ChRIS plugins. More details @ plugin CLI.

## Directory structure
### Location
All plugins must be located in chrisreoaded/plugins/
```
***[nicolas.rannou@chris:x86_64-Linux]...eloaded/plugins$>ls***
file_browser mail mri_convert note pacs_push search viewer med2image  mri_deface   pacs_pull recon_all tractography  zip ...
```

### Naming convention
Plugin directory name must match its executable:
mri_convert/mri_convert

### Icons
Plugin directory must also contain a feed.png file and a plugin.png file to be displayed in chris.

## Python wrapper
Plugin must inherit from base class
Follow structure.
Run + parameters
Note chris global env variables accessible through chris.env
plugin conf directly accessible.

Input option important
Status 100 important
Run local

## Run from command line
source vars from chris config if any used
./mri_convert/mri_convert ....

## Debugging
./mri_convert/mri_convert --xml should return a well formatted XML file.
test passwordless ssh to cluster as cluster user or as user running the feed.
go in feed directory
source chris.env and run chris.run (remove log redirection for easier debug)
passwordless ssh back to chris




