## Table of Contents
* [Requiring BuddyBoss Platform](https://github.com/buddyboss/buddyboss-platform-addon/wiki/Requiring-BuddyBoss-Platform-to-activate#requiring-buddyboss-platform)
* [Adding the requirement into an existing plugin](https://github.com/buddyboss/buddyboss-platform-addon/wiki/Requiring-BuddyBoss-Platform-to-activate#adding-the-requirement-into-an-existing-plugin)

## Requiring BuddyBoss Platform
The <strong>BuddyBoss Platform Add-on</strong> requires BuddyBoss Platform be enabled before it can activate, to ensure that all of the functionality it depends on is loaded. The plugin actually requires BuddyBoss Platform [version 1.2.6](https://github.com/buddyboss/buddyboss-platform/releases/tag/1.2.6) or higher to work properly, because we added new hooks into this version, which allow add-on plugins to easily insert their own options into the BuddyBoss settings area.

### Platform enabled notice

We already include a function in the plugin to check if BuddyBoss Platform is enabled before allowing the plugin to activate. If BuddyBoss Platform is not enabled, the user will see the following message when trying to activate the add-on plugin:
> <strong>BuddyBoss Platform Add-on</strong> requires the BuddyBoss Platform plugin to work. Please install BuddyBoss Platform first.

You will want to edit this error notice to use the actual name of your plugin. This notice comes from the file
 [buddyboss-platform-addon.php](https://github.com/buddyboss/buddyboss-platform-addon/blob/master/buddyboss-platform-addon.php) and is found in this function:
<pre>MYPLUGIN_BB_Platform_install_bb_platform_notice</pre>

### Platform minimum version notice

The plugin also checks to make sure the version of BuddyBoss Platform currently enabled is 1.2.6 or above. If BuddyBoss Platform is enabled with a version below 1.2.6, the user will see the following message when trying to activate the add-on plugin:
> <strong>BuddyBoss Platform Add-on</strong> requires BuddyBoss Platform plugin version 1.2.6 or higher to work. Please update BuddyBoss Platform.

You will want to edit this error notice to use the actual name of your plugin. This notice comes from the file
 [buddyboss-platform-addon.php](https://github.com/buddyboss/buddyboss-platform-addon/blob/master/buddyboss-platform-addon.php) and is found in this function:
<pre>MYPLUGIN_BB_Platform_update_bb_platform_notice</pre>

## Adding the requirement into an existing plugin
If you have an existing plugin and want to add our BuddyBoss Platform check into your plugin, you can add the below function into your plugin:

<pre>
if ( ! MYPLUGIN_BB_Platform_is_active() ) {
   add_action( 'admin_notices', 'MYPLUGIN_BB_Platform_install_bb_platform_notice' );
   add_action( 'network_admin_notices', 'MYPLUGIN_BB_Platform_install_bb_platform_notice' );
   return;
}
function MYPLUGIN_BB_Platform_is_active() {
   if ( defined( 'BP_PLATFORM_VERSION' ) ) {
      return true;
   }
   return false;
}
function MYPLUGIN_BB_Platform_install_bb_platform_notice() {
   echo '&lt;div class="error fade"&gt;&lt;p&gt;';
   _e('&lt;strong&gt;MY PLUGIN NAME&lt;/strong&gt;&lt;/a&gt; requires the BuddyBoss Platform plugin to work. Please &lt;a href="https://buddyboss.com/platform/" target="_blank"&gt;install BuddyBoss Platform&lt;/a&gt; first.', 'buddyboss-platform-addon');
   echo '&lt;/p&gt;&lt;/div&gt;';
}
</pre>

You will need to replace the function prefix `MYPLUGIN_` with the correct prefix from your plugin. You will also need to change the text 'MY PLUGIN NAME' with your plugin's name in the error notice. You can optionally include a minimum version of BuddyBoss Platform if required for your plugin. In the above example the minimum version is 1.2.6.