## Table of Contents
* stub
* stub
* stub

## Plugin Name

The first thing you will want to do after [forking the plugin](https://help.github.com/en/github/getting-started-with-github/fork-a-repo), is to change its name to make it your own.

You will do this by editing the load file `buddyboss-platform-addon.php` and editing the intro details to match your own Plugin Name, Plugin URI, Description, Author, Author URI, and [Text Domain](https://github.com/buddyboss/buddyboss-platform-addon/wiki/Changing-the-plugin's-name#text-domain):

<pre>
/**
 * Plugin Name: BuddyBoss Platform Add-on
 * Plugin URI:  https://buddyboss.com/
 * Description: Example plugin to show developers how to add their own settings into BuddyBoss Platform.
 * Author:      BuddyBoss
 * Author URI:  https://buddyboss.com/
 * Version:     1.0.0
 * Text Domain: buddyboss-platform-addon
 * Domain Path: /languages/
 * License:     GPLv3 or later (license.txt)
 */
</pre>

## File Names

You will need to edit the following file and folder names to match your plugin naming scheme:

<pre>
/buddyboss-platform-addon/
buddyboss-addon-admin-setting.php
buddyboss-platform-addon.php
</pre>

## Function Names

You will need to give the plugin unique function and class names to match your plugin. We have made this easy for you by adding the prefix `MYPLUGIN_` in every instance that needs to be changed. You can just copy/paste a new prefix over all of these instances and you should be done. You can find all instances in the following PHP files:

<pre>
buddyboss-addon-admin-setting.php
buddyboss-platform-addon.php
functions.php
</pre>

You will also need to replace the CSS class prefix `MYPLUGIN_` with your newer prefix in the following CSS file:

<pre>
style.css
</pre>


## Text Domain