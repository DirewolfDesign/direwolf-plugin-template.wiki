Unlike normal plugin templates, the Direwolf Plugin Template is designed to allow you to make as many new plugins as you need using a simple command.

Looking at the base plugin files, you'll notice placeholders all over the place. These are strings wrapped in `{{` and `}}`. These are plugin template placeholders that are replaced during the build process of your plugin. There should be no need for you to modify any of the base template files (although you can if you want to) as these are just used to pull the core file content into your new plugin.

---

## Downloading the Installer

> The installer is located in the base directory of the `direwolf-plugin-template` package.
> In order to run the installer, you should have PHP 7 installed and running on your local machine.

To get started, clone or download the repo from [GitHub](https://github.com/DirewolfDesign/direwolf-plugin-template) and extract the downloaded archive into a memorable location on your local machine.

---

## Running the Installer

Using your preferred command line application, run the following commands to create your new plugin:

```
cd /path/to/your/direwolf-plugin-template
php install
```
> Replace `/path/to/your/direwolf-plugin-template` with the path you extracted your downloaded package to.

The installation script will ask you to input some details in order to generate your plugin's content an correctly namespace your files, then it will create a new directory alongside your `direwolf-plugin-template` folder and install all of the generated files in the correct place.

> Once complete, the installer will notify you of your new plugin's `namespace`. Be sure to make a note of this as you'll need it when you're developing your plugin!

---

## Installing in WordPress

Your new plugin should be set up and ready to go (even if it's not exactly doing anything particularly interesting yet!) 

You can install your plugin directly into WordPress at this point by dropping your new plugin directory into your `wp-content/plugins` directory and activating it in `wp-admin`

---

## What's Next?

Next up you're probably going to want to make your plugin do something, so let's take a look into one of the main use-cases; [Creating a Custom Post Type](#coming-soon)
