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
```python
#!/usr/bin/env python
# import the plugin.py superclass
import os, sys
sys.path.append(os.path.join(os.path.dirname(__file__), '../'))
from plugin import Plugin
```

It **MUST** contain at least the following global vars and a run method:
```python
 class YOUR_PLUGIN(Plugin):
  Plugin.AUTHORS = 'FNNDSC Dev Team (dev@babyMRI.org)'
  Plugin.TITLE = 'YOUR_PLUGIN'
  Plugin.CATEGORY = 'MY_COOL_PLUGINS'
  Plugin.DESCRIPTION = '''
    I do this and that.
  '''
  Plugin.DOCUMENTATION = 'https://github.com/FNNDSC/chrisreloaded/wiki/...'
  Plugin.LICENSE = 'Opensource (MIT)'
  Plugin.VERSION = '0.1'

  def run(self):
    print "Hello world"

# ENTRY POINT
if __name__ == "__main__":
  plugin = YOUR_PLUGIN()
  plugin.launch()
```

Make sure the plugin is executable by everybody.
```
$> chmod 755 YOUR_PLUGIN
$> chmod 755 YOUR_PLUGIN/YOUR_PLUGIN
```

Test your plugin by generating its XML representation.
```xml
$> ./YOUR_PLUGIN/YOUR_PLUGIN --xml

<?xml version="1.0" encoding="utf-8"?>
<executable  memory="512">
<category>MY_COOL_PLUGINS</category>
<title>YOUR_PLUGIN</title>
<description>
    I do this and that.
  </description>
<version>0.1</version>
<documentation-url>https://github.com/FNNDSC/chrisreloaded/wiki/...</documentation-url>
<license>Opensource (MIT)</license>
<contributor>FNNDSC Dev Team (dev@babyMRI.org)</contributor>
<version>0.1</version>
<parameters hidden="true">
<label>Output Parameters</label>
<directory>
<channel>output</channel>
<longflag>output</longflag>
<label>The output folder</label>
<description>The output folder</description>
</directory>
</parameters>
</executable>
```

### Adding parameters

### Accessing CHRIS configuration
Some variables from the chris.config.inc.php are sourced through chris.env before running the plugin. You do not have to worry about those.
For reference: [runner.php](https://github.com/FNNDSC/chrisreloaded/blob/master/controller/runner.php#L59-L74)
```
ENV_CHRISRUN_DIR
ENV_CLUSTERTYPE
PYTHONPATH
LD_LIBRARY_PATH
```
### Accessing plugins configuration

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



