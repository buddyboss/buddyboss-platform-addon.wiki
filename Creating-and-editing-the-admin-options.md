When you activate the plugin, you will find two newly added option settings in the BuddyBoss admin area. In this document you will learn how to modify those settings for your own plugin.

## Table of Contents
* Item
* Item
* Item

## Settings Section

In the WordPress dashboard, navigate to BuddyBoss > Add-on. This is an entirely new settings are which has been added by this plugin. You can use this to add your own primary set of options if necessary. 

To change the name of the tab, you can open the file `buddyboss-addon-admin-setting.php` and then change the text 'Add-on' and the tab name 'bp-addon' found in these lines of code:

<pre>
$this->tab_label = __( 'Add-on', 'buddyboss' );
$this->tab_name  = 'bp-addon';
$this->tab_order = 99;
</pre>

Then, you can replace the settings to your own by editing the file `functions.php`.

## Settings Sub-section

In the WordPress dashboard, navigate to BuddyBoss > Settings > General. Scroll to the bottom and you will see the new settings metabox titled 'Add-on Settings'. 

## Adding custom icons

