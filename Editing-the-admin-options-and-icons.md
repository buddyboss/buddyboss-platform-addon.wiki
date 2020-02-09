When you activate the plugin, you will find two new settings areas in the BuddyBoss admin area. In this document you will learn how to modify those settings for your own plugin.

## Table of Contents
* Item
* Item
* Item

## Primary Settings Tab

In the WordPress dashboard, navigate to BuddyBoss > Add-on. This is an entirely new settings area added by this plugin. You can use this to add your own primary set of options.

To change the name of the tab, you can open the file `buddyboss-addon-admin-setting.php` and then change the text 'Add-on' and the tab name 'bp-addon' found in these lines of code:

<pre>
$this->tab_label = __( 'Add-on', 'buddyboss' );
$this->tab_name  = 'bp-addon';
$this->tab_order = 99;
</pre>

Then, you can replace the settings to your own by editing the file `functions.php`.

If you decide to remove this settings tab, note that we are also linking to it in the Plugins directory in the WordPress dashboard. Under your plugin's name in the list, you will see a 'Settings' link that redirects to its primary settings tab. This is coming from the file `functions.php` in the following function:

<pre>
if ( ! function_exists( 'MYPLUGIN_modify_plugin_action_links' ) ) {
	function MYPLUGIN_modify_plugin_action_links( $links, $file ) {

		// Return normal links if not BuddyPress.
		if ( MYPLUGIN_BB_ADDON_PLUGIN_BASENAME != $file ) {
			return $links;
		}

		// Add a few links to the existing links array.
		return array_merge(
			$links,
			array(
				'settings' => '&lt;a href="' . esc_url( bp_get_admin_url( 'admin.php?page=bp-settings&tab=bp-addon' ) ) . '"&gt;' . __( 'Settings', 'buddyboss-platform-addon' ) . '&lt;/a&gt;',
			)
		);
	}

// Add link to settings page.
	add_filter( 'plugin_action_links', 'MYPLUGIN_modify_plugin_action_links', 10, 2 );
	add_filter( 'network_admin_plugin_action_links', 'MYPLUGIN_modify_plugin_action_links', 10, 2 );
}
</pre>

## Settings Sub-section

In the WordPress dashboard, navigate to BuddyBoss > Settings > General. Scroll to the bottom and you will see the new settings metabox titled 'Add-on Settings'. This is useful for adding additional options to existing components, such as new General settings, new Profile settings, new Activity settings, and so on. The functions that create this metabox can be found in the file `functions.php`.

You will see that we are hooking into the General settings are with the following hooks:
<pre>
bp_admin_setting_general_register_fields
</pre>

You can change this to any of the following to move the metabox into another settings tab:

<table>
<thead>
<tr>
<th>Section</th>
<th>Hook</th>
</tr>
</thead>
<tbody>
<tr>
<td>General Settings</td>
<td>`bp_admin_setting_general_register_fields`</td>
</tr>
<tr>
<td>Profile Settings</td>
<td>`bp_admin_setting_xprofile_register_fields`</td>
</tr>
<tr>
<td>Group Settings</td>
<td>`bp_admin_setting_groups_register_fields`</td>
</tr>
<tr>
<td>Activity Settings</td>
<td>`bp_admin_setting_activity_register_fields`</td>
</tr>
<tr>
<td>Media Settings</td>
<td>`bp_admin_setting_media_register_fields`</td>
</tr>
<tr>
<td>Connection Settings</td>
<td>`bp_admin_setting_friends_register_field`</td>
</tr>
<tr>
<td>Email Invites Settings</td>
<td>`bp_admin_setting_invites_register_fields`</td>
</tr>
<tr>
<td>Network Search Settings</td>
<td>`bp_admin_setting_search_register_fields`</td>
</tr>
</tbody>
</table>

**General Settings**
<pre>
bp_admin_setting_general_register_fields
</pre>

**Profile Settings**
<pre>
bp_admin_setting_xprofile_register_fields
</pre>

**Group Settings** - `bp_admin_setting_groups_register_fields`

**Activity Settings**
<pre>
bp_admin_setting_activity_register_fields
</pre>

**Media Settings**
<pre>
bp_admin_setting_media_register_fields
</pre>

**Connection Settings**
<pre>
bp_admin_setting_friends_register_field
</pre>

**Email Invites Settings**
<pre>
bp_admin_setting_invites_register_fields
</pre>

**Network Search Settings**
<pre>
bp_admin_setting_search_register_fields
</pre>

## Adding custom icons

