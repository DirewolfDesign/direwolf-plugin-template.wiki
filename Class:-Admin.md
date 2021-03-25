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

## Source
File: [direwolf-plugin-template/classes/core/admin.php](https://github.com/DirewolfDesign/direwolf-plugin-template/blob/master/classes/core/class-admin.php)