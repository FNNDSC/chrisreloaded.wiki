Plugin Starter

Know all what you need to get started with ChRIS plugins. More details @ plugin CLI.

## Directory structure
### Location
All plugins must be located in the **plugins** directory.
```
chrisreloaded/
  controller/...
  model/...
  plugins/
    mri_convert/
    tractography/
    YOUR_PLUGIN/  <==== Your plugins goes HERE
    ...
  ...
```

### Naming convention
The name of the plugin executable must math the name of the plugin directory.
```
chrisreloaded/
  controller/...
  model/...
  plugins/
    mri_convert/
    tractography/
    YOUR_PLUGIN/   <==== Plugin directory
      YOUR_PLUGIN  <==== Plugin executable with SAME name
    ...
  ...
```
### Icons
Plugin directory must also contain a feed.png file and a plugin.png file to be displayed in chris.
```
chrisreloaded/
  controller/...
  model/...
  plugins/
    mri_convert/
    tractography/
    YOUR_PLUGIN/   <==== Plugin directory
      YOUR_PLUGIN  <==== Plugin executable with SAME name
      feed.png
      plugin.png
    ...
  ...
```
![](https://cloud.githubusercontent.com/assets/214063/13249006/016a25a4-da22-11e5-992d-f2314bdd3713.png)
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



