Plugin Starter

Know all what you need to get started with ChRIS plugins. More details @ [plugin CLI](https://github.com/FNNDSC/chrisreloaded/wiki/PluginCLI).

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
The name of the plugin executable must match the name of the plugin directory.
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
![](https://cloud.githubusercontent.com/assets/214063/13250416/1e5191cc-da2a-11e5-9445-bd93aaf17480.png)
![](https://cloud.githubusercontent.com/assets/214063/13250447/48e40cf8-da2a-11e5-9752-b12e4f281235.png)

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
Plugin support different type of inputs:

* Plugin.IMAGE
..will become a dropzone where the user can drop files and folders from a feed's filebrowser.
* Plugin.INTEGER
..-2,-1,0,1,2,3,4,5... will be adjustable through a spinbox in the UI
* Plugin.DOUBLE
..-0.1,-0.00001,0.0,1.0.. will be adjustable through a spinbox in the UI
* Plugin.BOOLEAN
..just TRUE/FALSE and represented by a checkbox
* Plugin.STRING
..a free text entry field
* Plugin.COMBOBOX
..a combobox

Add an input to you plugin:
```python
# ENTRY POINT
if __name__ == "__main__":
   plugin = YOUR_PLUGIN()
   # different options
   plugin.add_parameter('IMAGE', Plugin.IMAGE, '--image', action='store', dest='Image', help='Image input')
   plugin.add_parameter('INTEGER', Plugin.INTEGER, '--integer', default=10, action='store', dest='Integer', help='Integer input')
   plugin.add_parameter('DOUBLE', Plugin.DOUBLE, '--double', default=2.02, action='store', dest='Double', help='Double input')
   plugin.add_parameter('BOOLEAN', Plugin.BOOLEAN, '--boolean', default=False, action='store_true', dest='Boolean', help='Boolean input')
   plugin.add_parameter('STRING', Plugin.STRING, '--string', default='hello', action='store', dest='String', help='String input')
   plugin.add_parameter('COMBOBOX', Plugin.COMBOBOX, '--combobox', values=['OPTION1', 'OPTION2'], default='OPTION1', action='store', dest='Combo    Box', help='ComboBox input')
  ...
```

Generates the following interface:
![](https://cloud.githubusercontent.com/assets/214063/13253677/72286790-da3d-11e5-94c7-97ba1d0f888c.png)

Access value from the run method:
```python
def run(self):
     print "Hello world"
     print "image: "
     print self.options.Image
     print
     print "integer: "
     print self.options.Integer
     print
     print "double: "
     print self.options.Double
     print
     print "boolean: "
     print self.options.Boolean
     print
     print "string: "
     print self.options.String
     print
     print "combobox: "
     print self.options.ComboBox
     print
     print "image: "
     print self.options.Image
```
### Output desitnation
**It is important to not that self.options.output is the location where the feed will be running from on the file system.**

**You will have to use it many times to specify location of the files your plugin might generate.**
```python
def run(self):
  ...
  # create a dmmy file
  f = open('%s/hello.log' % self.options.output, 'w')
  f.write("Some dummy content")
  f.close()

```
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
You might want to access scripts or variables common to all plugins. The common configuration variables are stored at **plugins/plugin.conf**.
```json
# Configuration file that contains the envionment variables requiered
# by all chris's plugins. Please, modify this file by appending a new
# name: value pair any time a new plugin is added to chris that requieres 
# to read a new environment variable to run properly.

[DEFAULT]
ENV_CLUSTER_TMP_DIR: /tmp
ENV_CHRIS_TMP_DIR: /tmp
ENV_SCRIPT_DIR: /neuro/arch/scripts
ENV_FREESURFER_SCRIPT: /neuro/arch/scripts/neuro-fs
ENV_SLICER_DIR: /neuro/arch/Linux64/packages/Slicer4/current
...
```

Ask your administrator if you want to add a plugin specific variable.

You can directly access those variable in the plugin:
```python
plugin.envVars['ENV_CLUSTER_TMP_DIR']
plugin.envVars['ENV_FREESURFER_SCRIPT']
```

Your can access it in the run method:
```python
  def run(self):
    print "Hello world"
    print
    print "access plugin configuration: "
    print plugin.envVars['ENV_CLUSTER_TMP_DIR']
```

You can also use it to set default input values in the #entry point.
```
if __name__ == "__main__":
    plugin = YOUR_PLUGIN()
    ...
    plugin.add_parameter('Advanced', Plugin.STRING, '--freesurferscript', action='store', dest='FreesurferScript',
                          default=plugin.envVars['ENV_FREESURFER_SCRIPT'], help='The Freesurfer script')
```
### Important notes
#### Copy input images
In general, it is better to have the input data (images) to be copied (rather than linked) to the feed directory.
To enable that, list the inputs to be copied in the python script:
```python
# ENTRY POINT
if __name__ == "__main__":
   plugin = YOUR_PLUGIN()
   # list inputs to be copied
   plugin.inputs = "--image,--anotherimage"
   # different options
   plugin.add_parameter('IMAGE', Plugin.IMAGE, '--image', action='store', dest='Image', help='Image input')
   plugin.add_parameter('IMAGE', Plugin.IMAGE, '--anotherimage', action='store', dest='AnotherImage', help='Another Image input')
  ...
```
See [MRI Convert](https://github.com/FNNDSC/chrisreloaded/blob/master/plugins/mri_convert/mri_convert)
#### Advanced parameters:
If a parameter name contains advanced, it will be collapsed by default:
```python
  plugin.add_parameter('INTEGER', Plugin.INTEGER, '--integer', default=10, action='store', dest='Integer', help='Integer input')
  plugin.add_parameter('INTEGER (Advanced)', Plugin.INTEGER, '--integerAdvanced', default=10, action='store', dest='IntegerAdvanced', help='Integer Advanced input')
```
![](https://cloud.githubusercontent.com/assets/214063/13253887/c1c46c44-da3e-11e5-8f5d-e5978a4255fe.png)
Input option:

#### Status 100:
If you set status of a plugin to 100, it will run immediately as chris on the server. No curl, no cluster.
```python
if __name__ == "__main__":
  plugin = YOUR_PLUGIN()
  ...

  plugin.status = 100
  plugin.launch()
```

See [File Browser](https://github.com/FNNDSC/chrisreloaded/blob/master/plugins/file_browser/file_browser)

### Run local:
If you plugin has to run locally on the chris server (because some dependencies (libraries or data) are not available frm the cluster), ask you administrator to add it to the "CHRIS_RUN_AS_CHRIS_LOCAL" variable in the config.inc.php.
```php
define('CHRIS_RUN_AS_CHRIS_LOCAL', 'pacs_pull,search,pacs_push,chris_push');
```
## Run from command line
To run a plugin from command line, just run the script with the desired parameters. **Do not forget to provide a "output" directory.**
```bash
$> ./YOUR_PLUGIN --image /tmp/1_29_2016_11_17_48-19219 --integer 10 --integerAdvanced 10 --double 2 --string hello --combobox OPTION1 --clustertmp /tmp --output /tmp/test
```
You have to make sure all the enviroment variables you script might need are available in the shell.

A good practice is to run it in **ChRIS** first then look at the **_chrisRun_/chris.run** file to see how **ChRIS** runs it.
## Debugging
### Try to generate XML on the chris server
```bash
./YOUR_PLUGIN/YOUR_PLUGIN --xml should return a well formatted XML file.
```
### Test passwordless connection
Passwordless ssh to cluster as cluster user or as user running the feed is **required** by ChRIS.

Passwordless ssh from cluster to ChRIS server is also required.

### Run scripts by hand
In the feed directory (on cluster or on ChRIS server, depending whether the plugin is local or not):
```
$> source chris.env
$> bash chris.run
(remove log redirection for easier debug)
```

## Test script
```python
#!/usr/bin/env python
# import the plugin.py superclass
import os, sys
sys.path.append(os.path.join(os.path.dirname(__file__), '../'))
from plugin import Plugin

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
    print "image: "
    print self.options.Image
    print
    print "integer: "
    print self.options.Integer
    print
    print "double: "
    print self.options.Double
    print
    print "boolean: "
    print self.options.Boolean
    print
    print "string: "
    print self.options.String
    print
    print "combobox: "
    print self.options.ComboBox
    print
    print "image: "
    print self.options.Image
    print
    print "access option"
    print self.options.ClusterTmp
    print
    print "access plugin configuration: "
    print plugin.envVars['ENV_CLUSTER_TMP_DIR']

    # create a dmmy file
    f = open('%s/hello.log' % self.options.output, 'w')
    f.write("Some dummy content")
    f.close()

# ENTRY POINT
if __name__ == "__main__":
  plugin = YOUR_PLUGIN()
  plugin.inputs = "--image"
  # different options
  plugin.add_parameter('IMAGE', Plugin.IMAGE, '--image', action='store', dest='Image', help='Image input')
  plugin.add_parameter('INTEGER', Plugin.INTEGER, '--integer', default=10, action='store', dest='Integer', help='Integer input')
  plugin.add_parameter('INTEGER (Advanced)', Plugin.INTEGER, '--integerAdvanced', default=10, action='store', dest='IntegerAdvanced', help='Integer Advanced input')
  plugin.add_parameter('DOUBLE', Plugin.DOUBLE, '--double', default=2.02, action='store', dest='Double', help='Double input')
  plugin.add_parameter('BOOLEAN', Plugin.BOOLEAN, '--boolean', default=False, action='store_true', dest='Boolean', help='Boolean input')
  plugin.add_parameter('STRING', Plugin.STRING, '--string', default='hello', action='store', dest='String', help='String input')
  plugin.add_parameter('COMBOBOX', Plugin.COMBOBOX, '--combobox', values=['OPTION1', 'OPTION2'], default='OPTION1', action='store', dest='ComboBox', help='ComboBox input')
  
  plugin.add_parameter('CLUSTER_TMP', Plugin.STRING, '--clustertmp', action='store', dest='ClusterTmp',default=plugin.envVars['ENV_CLUSTER_TMP_DIR'], help='Cluster tmp dir')
  plugin.launch()
```