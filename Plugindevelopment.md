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
The ChRIS web front-end probes each plugin for its graphical user interface.


### Artwork

## Execution Code

...