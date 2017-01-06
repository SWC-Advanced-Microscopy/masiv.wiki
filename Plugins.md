# Plugins

The functionality of MaSIV can be extended by the creation of plugins. 
Plugins are started from the plugins menu in the main MaSIV window.
The *tutorial* plugins are for developers who wish to learn how to write their own and can be disabled from the preferences file. 
Certain *core* plugins are included. 
Additional plugins can be installed using the plugin manager (for now, see description in the first link below):

* [neurite tracer](https://github.com/raacampbell/neuriteTracer)
* [cell counter](https://github.com/alexanderbrown/masiv-cell-counter)
* [nifi display](https://github.com/alexanderbrown/masiv-nifti-display)
* [three channel overlay](https://github.com/alexanderbrown/masiv-three-channel-overlay)


### Writing plugins
Like the rest of MaSIV, the plugins are written using [object-oriented](https://www.mathworks.com/discovery/object-oriented-programming.html) code.
Each plugin is a [class](https://www.mathworks.com/help/matlab/ref/classdef.html) that inherits [masivPlugin](https://github.com/alexanderbrown/masiv/blob/master/code/plugins/masivPlugin.m).
Please see the tutorial plugins for getting started. 
If you want something more complicated, the [neurite tracer](https://github.com/raacampbell/neuriteTracer) plugin is quite heavily commented. 