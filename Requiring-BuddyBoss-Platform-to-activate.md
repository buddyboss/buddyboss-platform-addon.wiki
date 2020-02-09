## Requiring BuddyBoss Platform to activate
The BuddyBoss Platform Add-on plugin requires BuddyBoss Platform be enabled before it can activate, as many of its features would be expected to require the platform to function properly. Therefore we already include a check for BuddyBoss Platform before allowing the plugin to activate. If BuddyBoss Platform is not enabled, the user will see the following message when trying to activate the add-on plugin:
> <strong>BuddyBoss Platform Add-on</strong> requires the BuddyBoss Platform plugin to work. Please <a href="https://buddyboss.com/platform/">install BuddyBoss Platform</a> first.

## Minimum BuddyBoss version
This plugin requires BuddyBoss Platform [version 1.2.6](https://github.com/buddyboss/buddyboss-platform/releases/tag/1.2.6) or higher to function properly. We added new hooks into this version, which allow add-on plugins to easily insert their own options into the BuddyBoss settings area.

## Adding checks into your own plugin
If you have an existing plugin and want to add our BuddyBoss Platform check into your plugin, you can paste the below code into your plugin making sure it is firing on activation.

<pre>code</pre>