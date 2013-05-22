# What?
ChRIS' advanced plugins mechanism allows you to generate interactive plugins.
# Why?
Sometimes, you want to do more than running a command with a given set of input parameters.
# How?
All you need is:
* **widget** directory inside your plugin's directory
* **index.html** inside the widget directory
* turn on the "interactive" flag in you plugin python executable

A ***Hello World*** plugin is available here:
https://github.com/FNNDSC/chrisreloaded/tree/master/doc/hello_world_interactive

***It covers everything you need to create an awesome interactive plugin!***

And that's it! The ChRIS infrastructure takes care of the rest! 

# ChRIS implementation
## Entering an interactive plugin

ChRIS performs the followin steps when we click on the "submit" button of an interactive plugin.

 1. Modify the divs layout: plugins go to the left, feeds to the right.
 2. Inject some javascript to provide some convenience functions.
  * **param()**: pass/retrive parameters
  * **init()**: init the plugin
  * **destroy()**: destroy/disconnect a plugins, callbacks, events bindings
  * **submitted()**: clean after CLI job submitted from our interactive plugin
 3. Load **index.html**.
 4. Pass parameters with the **param()** method.
 5. Initialize the interactive widget with the **init()** method.

## Leaving an interactive plugin
 1. Destroy plugin/connections with the **destroy()** method.
 2. Modify the divs layout back to original state.

## Notes on hybrid plugin
You will have to turn ON the "force" flag if you want to submit a CLI job from an interactive plugin.
``` 
// trigger submit with "True"
_CHRIS_INTERACTIVE_PLUGIN_.force = true;
$("#plugin_submit").click();
```