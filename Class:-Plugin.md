# `Plugin`

The main class for your plugin. This class handles loading in all the core files, setting up some of the basic hooks and registering the core classes used throughout the plugin.

---

## More Information

> We'll describe the class in more detail here...


## Usage

### Helper Function

```
<?php

// Call the `plugin()` function from your plugin's namespace
use function {{plugin_namespace}}\plugin as {{plugin_namespace}};

// Contains a reference to the current instance of your plugin
{{plugin_namespace}}(); 
```
> Replace `{{plugin_namespace}}` with the namespace of your generated plugin

### Call Directly

```
<?php

// Use the `Plugin` class from your plugin's namespace
use {{plugin_namespace}}\Plugin as {{plugin_namespace}};

// Contains a reference to the current instance of your plugin
{{plugin_namespace}}()::instance(); 
```
> Replace `{{plugin_namespace}}` with the namespace of your generated plugin

---

## Properties & Methods

This is the formal documentation of `Plugin`. 
You shouldn’t alter the properties directly, but instead use the methods ([see methods list below](#methods)) to interact with them.

---

### Properties

* `$instance`<br />
Contains a reference to the current instance of the `Plugin` class.

* `$plugin_path`<br />
Returns the absolute path to your plugin's directory

* `$plugin_url`<br />
Returns the absolute URL to your plugin's directory

* `$plugin_methods`<br />
Contains a list of dynamic methods that can be called by your plugin. Useful for referencing sub-classes loaded into your plugin at runtime.

---

### Parameters

*none*

---

### Methods

* [__call](#method-link) - Make private and dynamic methods callable for backward compatibility.
* [__construct](#method-link) - Constructor.
* [init](#method-link) - Kicks off plugin life-cycle and loads dependencies - *See [Hook:init](#hook-link)*
* [instance](#method-link) - Gets the currently active class instance.
* [activation_hook](#method-link) - Runs when the plugin is activated in WordPress - *See [Hook:activation_hook](#hook-link)*
* [deactivation_hook](#method-link) - Runs when the plugin is deactivated in WordPress - *See [Hook:deactivation_hook](#hook-link)*
* [plugin_path](#method-link) - Returns the absolute path to the plugin directory - *See [Hook:plugin_path](#hook-link)*
* [plugin_url](#method-link) - Returns the absolute URL to the plugin directory - *See [Hook:plugin_url](#hook-link)*
* [load_text_domain](#method-link) - Load the text domain for your plugin into WordPress
* [_load_core_class](#method-link) - Loads in a core class dependency for the plugin - *private*
* [load_class](#method-link) - Helper method to load a plugin class into the plugin. - *See [Plugin Setup: Custom Classes](#docs-link)*
* [_register_class_prop](#method-link) - Registers a sub-class as a property of the main plugin class so it can be accessed through a method call - *See [Plugin Setup: Accessing Classes](#docs-link)* - *private*
* [_include_dependencies](#method-link) - Loads the required classes for the plugin to run - *See [Hook:load_dependencies](#hook-link)* - *private*

---

### Actions & Filters

#### Actions

* [activation_hook](#hook-link) - Fired when the plugin is activated in WordPress
* [deactivation_hook](#hook-link) - Fired when the plugin is deactivated in WordPress
* [init](#hook-link) - Fired when the plugin is initialised on each page load
* [load_dependencies](#hook-link) - Fired directly after the plugin has loaded it's core classes

#### Filters

* [plugin_path](#hook-link) - Allows the absolute path to the plugin to be modified
* [plugin_url](#hook-link) - Allows the absolute URL to the plugin to be modified

---

## Source
File: [direwolf-plugin-template/plugin.php](https://github.com/DirewolfDesign/direwolf-plugin-template/blob/master/plugin.php)