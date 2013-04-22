[[Plugingeneral]]
[[Plugininteractive]]
Plugins enable any kind of processing in ChRIS. It is easy to create new plugins.

# Example
A ***Hello World*** plugin is available here:
https://github.com/FNNDSC/chrisreloaded/tree/master/doc/hello_world

# Plugin Structure
Plugins have two components:
* **User Interface**
* **Execution Code**

All plugins reside in the ***plugins/*** subfolder. On each access, ChRIS re-checks for new plugins and detects them like this:

`plugins/PLUGIN_NAME/PLUGIN_NAME`

This means each plugin_folder must match an executable inside this folder.

## User Interface
Everything related to the user experience is part of the User Interface component of a plugin. There is some ***artwork*** and the ***graphical user interface (GUI)***.

### Graphical User Interface
The ChRIS web front-end probes each plugin for its graphical user interface by running `plugins/PLUGIN_NAME/PLUGIN_NAME --xml`. The `--xml` flag should deliver a description of the GUI of a plugin. The XML is defined by the [***Slicer Execution Model***](http://www.slicer.org/slicerWiki/index.php/Slicer3:Execution_Model_Documentation).

An example `--xml` output:

```
chris@chris:/chb/users/chris/src/chrisreloaded/plugins/recon_all (r1.3@97d2-)$>./recon_all --xml
<?xml version="1.0" encoding="utf-8"?>
<executable  memory="512">
<category>Freesurfer</category>
<title>Freesurfer Recon-All</title>
<description>Reconstruct a brain using Freesurfer</description>
<version>0.1</version>
<documentation-url>http://wiki</documentation-url>
<license>Opensource (MIT)</license>
<contributor>FNNDSC (dev@babyMRI.org)</contributor>
<version>0.1</version>
<parameters>
<label>Output Parameters</label>
<directory>
<channel>output</channel>
<longflag>output</longflag>
<label>The output folder</label>
<description>The output folder</description>
</directory>
</parameters>
<parameters>
<label>Input</label>
<image><label>MRI</label><longflag>--mri</longflag><description>the mri scan to reconstruct</description></image>
</parameters>
</executable>
```
ChRIS then transfers this XML internally to a HTML/JS layout using jQuery UI.

So one option would be to return XML code when the `--xml` flag is passed to your plugin. This makes all 3D Slicer CLI modules work in connection with ChRIS.

***Another option is to write your plugin in Python and deriving from the plugin.py superclass. This is the recommended way and has many advantages. See Plugin 101 down below.***

### Artwork
A plugin needs two icons:
* plugin.png
 * the icon for the plugin panel where users select the plugin
 * dimensions: 200x100, should be in the color of the category and clearly state the plugin name
* feed.png
 * the feed icon. Whenever a new feed of this plugin gets created, this icon will be used.
 * dimensions: 48x48, should be in the same color as the plugin.png icon

## Execution Code
Each plugin can do ***anything***. Think of plugins like stand-alone units. In fact, they are standalone executables or executable scripts. ChRIS does nothing else but run them with some parameters.

One of the parameters is the ***output*** folder. The plugin has to store all output data at this location so that users can access it in their feed.

# Plugin 101
So far the theory. Now let's take a look at an example.

## The plugin.py SuperClass

The plugin.py SuperClass enables pain-less writing of plugins in pure Python. There is no need to write any XML when using this class.

Let's look at an example: Here is the full code for the **fileBrowser** plugin.

```
#!/usr/bin/env python
#
#       __ _ _     ______                                 
#     / _(_) |    | ___ \                                
#    | |_ _| | ___| |_/ /_ __ _____      _____  ___ _ __ 
#    |  _| | |/ _ \ ___ \ '__/ _ \ \ /\ / / __|/ _ \ '__|
#    | | | | |  __/ |_/ / | | (_) \ V  V /\__ \  __/ |   
#    |_| |_|_|\___\____/|_|  \___/ \_/\_/ |___/\___|_|   
#
# (c) 2012 Fetal-Neonatal Neuroimaging & Developmental Science Center
#                   Boston Children's Hospital
#
#              http://childrenshospital.org/FNNDSC/
#                        dev@babyMRI.org
#

# import the plugin.py superclass
import os, sys
sys.path.append( os.path.join(os.path.dirname(__file__), '../') )
from plugin import Plugin

class file_browser( Plugin ):
  '''
  '''
  Plugin.AUTHORS = 'FNNDSC (dev@babyMRI.org)'
  Plugin.TITLE = 'FileBrowser'
  Plugin.CATEGORY = 'System'
  Plugin.DESCRIPTION = 'Generate a file/directory browser on given path'
  Plugin.DOCUMENTATION = 'http://wiki'
  Plugin.LICENSE = 'Opensource (MIT)'
  Plugin.VERSION = '0.1'

  def run( self, options ):

    current_dir = os.path.dirname(os.path.abspath(__file__))
    os.system('ln -s %s %s' % (options.DIR, options.output))

# ENTRYPOINT
if __name__ == "__main__":
  plugin = file_browser()
  plugin.add_parameter( 'Input', Plugin.STRING, '--dir', action='store', dest='DIR', help='directory to browse' )
  plugin.status = 100 # no cluster job monitoring to mark a feed instantly as done
  plugin.launch( sys.argv )
```

And now in detail...

### 1. Import the plugin.py superclass and derive from it
```
#!/usr/bin/env python
...
# import the plugin.py superclass
import os, sys
sys.path.append( os.path.join(os.path.dirname(__file__), '../') )
from plugin import Plugin

class file_browser( Plugin ):
```

The ```import```s and ```sys.path.append``` just make sure that we can find the plugin.py superclass. Then, ```class file_browser(Plugin):``` derives our new plugin file_browser from it. This classname should match the foldername and the name of the executable as shown before. So the file_browser class should be defined in a file ***plugins/file_browser/file_browser*** (no .py even so it's python code).

### 2. Define some Plugin information
Next, we define some plugin properties like Author, Title, Category etc. If you look at the XML example from above, you will see that these fields are defined in the XML. By setting the properties in Python, the plugin.py superclass knows what to setup.
```
  Plugin.AUTHORS = 'FNNDSC (dev@babyMRI.org)'
  Plugin.TITLE = 'FileBrowser'
  Plugin.CATEGORY = 'System'
  Plugin.DESCRIPTION = 'Generate a file/directory browser on given path'
  Plugin.DOCUMENTATION = 'http://wiki'
  Plugin.LICENSE = 'Opensource (MIT)'
  Plugin.VERSION = '0.1'
```

### 3. The RUN method
```
  def run( self, options ):
    # do anything
```
The RUN method has to be defined since it performs the actual computation. Again, ***anything*** is possible here. The only important information is that ***all options are passed to it***. Some plugins even call another executable directly and just pass the options through.

But what are these options? Let's take a look..

### 4. The ENTRYPOINT, the OPTIONS and glueing it all together
```
if __name__ == "__main__":
  plugin = file_browser()
  plugin.add_parameter( 'Input', Plugin.STRING, '--dir', action='store', dest='DIR', help='directory to browse' )
  ...
  plugin.launch( sys.argv )
```

This code gets run whenever the plugin executable is executed. First, we create the instance of our defined class. Since our class derives from ```plugin.py```, we have now a bunch of methods available. For example ```.add_parameter(...)```

***add_parameter(...)*** does a lot. So this is important actually. It adds a) commandline arguments similar to python argparse's add_argument method, b) it generates the XML for the XML2HTML/JS user interface generation and c) it adds an entry to our ***options*** collection which gets passed to the ***run*** method.

So let's look at the arguments for ```.add_parameter(...)```. First argument is ***panel*** (here 'Input') which groups parameters together in panels. Second argument is the ***type***. Of course, there are different kinds of parameters. Currently we have:
* ```Plugin.IMAGE```
 * will become a dropzone where the user can drop files and folders from a feed's filebrowser.
* ```Plugin.INTEGER```
 * ..-2,-1,0,1,2,3,4,5... will be adjustable through a spinbox in the UI
* ```Plugin.DOUBLE```
 * ..-0.1,-0.00001,0.0,1.0.. will be adjustable through a spinbox in the UI
* ```Plugin.BOOLEAN```
 * just TRUE/FALSE and represented by a checkbox
* ```Plugin.STRING```
 * a free text entry field
* ```Plugin.COMBOBOX```
 * a combobox with multiple values

Then the third, and also very important, argument is the **flag**. This defines a) how to pass values via command-line and b) how the ChRIS launcher passes this parameter.

The following parameters (default, action, dest, help) are actually derived from Python's [add_argument](http://docs.python.org/dev/library/argparse.html#the-add-argument-method) method. Maybe just as a note:
* dest
 * defines how to access the value in our ***run*** method. For example if ***dest='DIR'***, then in our run method we can access this value as ```options.DIR```. Of course, this has to be a valid variable name and spaces are not allowed.
* help
 * The help defines a special description for a parameter which gets shown when `--help` is passed to our plugin and also when the user hovers over the parameter in the ChRIS GUI. 

Let's jump back to the ```run()``` method.

***All defined parameters*** are passed to the ```run()``` method by ChRIS. And not only that, ChRIS also passes the ***output*** parameter: This is the **output** folder where the plugin has to write all output files since it will be mapped to a feed. Only this data can be accessed by the user in the feed. 

In the example, the ```run()```-method does the following:

```
  def run( self, options ):

    current_dir = os.path.dirname(os.path.abspath(__file__))
    os.system('ln -s %s %s' % (options.DIR, options.output))
```

First, some ```current_dir``` is defined and here it actually is not required. It is just shown to highlight how to access a plugin's own pluginfolder so that we could call other executable within this folder. Some plugins do that.

Enough of the confusion, let's take a look at ```os.system('ln -s %s %s' % (options.DIR, options.output))```. This line runs a system command ```ln -s``` with two arguments. The first one is ***options.DIR***. Where does it come from? It was defined using the ```add_parameter(...)``` function (look again above) and is one of the arguments of our plugin. The second one is ***options.output*** and, as you know, gets passed by ChRIS to the run method. 

So on execution of the plugin, ```ln -s``` is called with some flexible parameter and then the output directory of the feed. The ```--dir``` option was defined above as a ```Plugin.STRING```. This means in the ChRIS GUI there is a text field to enter a filepath. This filepath then get's linked into the feed output folder and *tada* the user can access the contents of the entered filepath through the feed.