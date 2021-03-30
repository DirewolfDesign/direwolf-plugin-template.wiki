# `Admin`

The core admin class for your plugin.

---

## More Information

> We'll describe the class in more detail here...

---

## Usage

### Helper Function

```
<?php

// Call the `plugin()` function from your plugin's namespace
use function {{plugin_namespace}}\plugin as {{plugin_namespace}};

// Contains a reference to the current instance of your plugin's admin class
{{plugin_namespace}}()->admin(); 
```
> Replace `{{plugin_namespace}}` with the namespace of your generated plugin

### Call Directly

```
<?php

// Use the `Plugin` class from your plugin's namespace
use {{plugin_namespace}}\Plugin as {{plugin_namespace}};

// Contains a reference to the current instance of your plugin's admin class
{{plugin_namespace}}()::instance()->admin(); 
```
> Replace `{{plugin_namespace}}` with the namespace of your generated plugin

---

## Properties & Methods

This is the formal documentation of `admin`. 
You shouldn’t alter the properties directly, but instead use the methods ([see methods list below](#methods)) to interact with them.

---

### Properties

*Section Incomplete*

---

### Parameters

*none*

---

### Methods

* [__construct](#method-link) - Constructor.

---

### Actions & Filters

> **NOTE: All action and filter hook names are prefixed with the text-domain of your plugin.**<br />
> e.g: If your plugin's text domain is `my-plugin`, the `admin_menu` hook would become: `my-plugin/admin_menu`

#### Actions

* [admin_menu](#hook-link) - Runs directly after the top-level admin menu has been registered
* [admin_submenu](#hook-link) - Runs directly after the admin sub-menu has been registered
* [admin_page_header](#hook-link) - Runs at the top of an admin page registered by this plugin
* [before_admin_page_title](#hook-link) - Runs directly before the title of an admin page registered by this plugin
* [after_admin_page_title](#hook-link) - Runs directly after the title of an admin page registered by this plugin
* [before_admin_page_content](#hook-link) - Runs directly before the content of an admin page registered by this plugin
* [admin_page_content](#hook-link) - Controls the main content of an admin page registered by this plugin
* [after_admin_page_content](#hook-link) - Runs directly after the content of an admin page registered by this plugin

#### Filters

* [show_admin_menu](#hook-link) - Filter whether or not to show the admin menu registered by this plugin
* [constructor_enqueue_scripts](#hook-link) - Runs directly after the constructor styles and scripts are registered by the plugin
* [enqueue_script_translations](#hook-link) - Runs directly after the script translations are registered by the plugin
* [show_admin_toolbar](#hook-link) - Filter whether or not to show the admin toolbar at the top of pages registered by this plugin
* [admin_toolbar_logo](#hook-link) - Filter the logo URL to apply to the admin toolbar
* [admin_toolbar_path](#hook-link) - Filter the path for the admin toolbar template file
* [admin_toolbar_tabs](#hook-link) - Filter the array of tabs to assign to the admin toolbar

---

## Source
File: [direwolf-plugin-template/classes/core/admin.php](https://github.com/DirewolfDesign/direwolf-plugin-template/blob/master/classes/core/class-admin.php)