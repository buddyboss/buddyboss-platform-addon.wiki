## Table of Contents
* [Plugin Name](https://github.com/buddyboss/buddyboss-platform-addon/wiki/Changing-the-plugin's-name#plugin-name)
* [File Names](https://github.com/buddyboss/buddyboss-platform-addon/wiki/Changing-the-plugin's-name#file-names)
* [Function Names](https://github.com/buddyboss/buddyboss-platform-addon/wiki/Changing-the-plugin's-name#function-names)
* [Text Domain](https://github.com/buddyboss/buddyboss-platform-addon/wiki/Changing-the-plugin's-name#text-domain)

## Plugin Name

The first thing you will want to do after [forking](https://help.github.com/en/github/getting-started-with-github/fork-a-repo) or downloading the plugin, is to change the plugin's name to make it your own, and to make sure its functions and classes do not conflict with any other plugins.

You will start by opening the file `buddyboss-platform-addon.php` and editing the intro details to match your own Plugin Name, Plugin URI, Description, Author, Author URI, and [Text Domain](https://github.com/buddyboss/buddyboss-platform-addon/wiki/Changing-the-plugin's-name#text-domain):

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

You will also need to change the text 'BuddyBoss Platform Add-on' to your plugin's name, in the below functions of the same file. These functions provide an error notice if the website is not running BuddyBoss Platform or is running a version lower than 1.2.6. More info [here](https://github.com/buddyboss/buddyboss-platform-addon/wiki/Requiring-BuddyBoss-Platform-to-activate).

<pre>
function MYPLUGIN_BB_Platform_install_bb_platform_notice() {
	echo '&lt;div class="error fade"&gt;&lt;p&gt;';
	_e('&lt;strong&gt;BuddyBoss Platform Add-on&lt;/strong&gt;&lt;/a&gt; requires the BuddyBoss Platform plugin to work. Please &lt;a href="https://buddyboss.com/platform/" target="_blank"&gt;install BuddyBoss Platform&lt;/a&gt; first.', 'buddyboss-platform-addon');
	echo '&lt;/p&gt;&lt;/div&gt;';
}

function MYPLUGIN_BB_Platform_update_bb_platform_notice() {
	echo '&lt;div class="error fade"&gt;&lt;p&gt;';
	_e('&lt;strong&gt;BuddyBoss Platform Add-on&lt;/strong&gt;&lt;/a&gt; requires BuddyBoss Platform plugin version 1.2.6 or higher to work. Please update BuddyBoss Platform.', 'buddyboss-platform-addon');
	echo '&lt;/p&gt;&lt;/div&gt;';
}
</pre>

## File Names

You will need to edit the following file and folder names to match your plugin naming scheme:

<pre>
/buddyboss-platform-addon/
buddyboss-platform-addon.php
</pre>

## Function Names

You will need to have unique function and class names to match your plugin. We have made this easy for you by adding the prefix `MYPLUGIN_` in every instance that needs to be changed. You can just copy/paste a new prefix over all of these instances and you should be done. You can find all instances in the following PHP files:

<pre>
buddyboss-platform-addon.php
functions.php
/integration/buddyboss-addon-integration-tab.php
/integration/buddyboss-integration.php
</pre>

You will also need to replace the class names including `MYPLUGIN_` in the following CSS file:

<pre>
style.css
</pre>


## Text Domain

You will need to use your own text domain, for allowing all text instances in your plugin to be available for translation. The default text domain is `buddyboss-platform-addon`. You will need to edit all instances of this text domain, replacing it with your own. You can find all instances in the following files:

<pre>
buddyboss-platform-addon.php
functions.php
/integration/buddyboss-integration.php
</pre>
