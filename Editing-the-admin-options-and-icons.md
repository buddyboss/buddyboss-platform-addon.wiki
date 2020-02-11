When you activate the plugin, you will find two new settings areas in the BuddyBoss admin area. In this document you will learn how to modify those settings for your own plugin.

## Table of Contents
* [Integrations Settings Tab](https://github.com/buddyboss/buddyboss-platform-addon/wiki/Editing-the-admin-options-and-icons#integrations-settings-tab)
* [Additional Component Settings](https://github.com/buddyboss/buddyboss-platform-addon/wiki/Editing-the-admin-options-and-icons#additional-component-settings)
* [Adding custom icons](https://github.com/buddyboss/buddyboss-platform-addon/wiki/Editing-the-admin-options-and-icons#adding-custom-icons)

## Integrations Settings Tab

### Tab Name and Slug

In the WordPress dashboard, navigate to BuddyBoss > Integrations > Add-on. This is an entirely new Integrations tab added by this plugin. You can use this to add your own primary set of options for your integration add-on.

![](https://github.com/buddyboss/buddyboss-platform-addon/raw/master/.github/addon-wiki-integration-settings.jpg)

To change the name of the tab, you will open the file `/integration/buddyboss-integration.php` and then change the tab slug 'add-on' and the tab title 'Add-on' in these three lines of code:

<pre>
'add-on',
__( 'Add-on', 'buddyboss-platform-addon' ),
'add-on',
</pre>

Note that there is a 'Settings' link in /wp-admin/plugins.php under the name of your plugin, which links to its Integrations tab. After changing the above function, this link will break. To fix this, find the following lines of code in the same file:

<pre>
array(
	'settings' =&gt; '&lt;a href="' . esc_url( bp_get_admin_url( 'admin.php?page=bp-integrations&tab=bp-add-on' ) ) . '"&gt;' . __( 'Settings', 'buddyboss-platform-addon' ) . '&lt;/a&gt;',
)
</pre>

Then edit the text 'add-on' at the end of the URI `admin.php?page=bp-integrations&tab=bp-add-on` in the function, to be the same as the tab slug you defined above. So for example, if your tab slug is 'my_plugin' then the URI becomes `admin.php?page=bp-integrations&tab=bp-my_plugin`

### Tab Options

Now you can start modifying the options in the Integrations tab, by editing the file `functions.php`. The default setting is just a dummy option; it is non-functional. You will want to replace it with your own set of options.

## Additional Component Settings

In the WordPress dashboard, navigate to BuddyBoss > Settings > General. Scroll to the bottom and you will see a new settings metabox titled 'Add-on Settings'. This is useful for extending our existing components with your own additional settings, such as adding to the General settings, Profile settings, Activity settings, and so on. 

![](https://github.com/buddyboss/buddyboss-platform-addon/raw/master/.github/addon-wiki-component-settings.jpg)

The functions that create this metabox can be found in the file `functions.php`.
You will see that we are hooking into the General Settings area with the following hook:
<pre>
bp_admin_setting_general_register_fields
</pre>

You can change this to any of the following to move the metabox into another settings tab:

<table>
<thead>
<tr>
<th>Settings Tab</th>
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
<td>Forum Settings</td>
<td>`bp_admin_setting_forums_register_fields`</td>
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

If you are not planning to extend our existing components with your own settings, then you should remove this metabox completely from your plugin. To do this, remove the following code from `functions.php`:

<pre>
if ( ! function_exists( 'MYPLUGIN_bp_admin_setting_general_register_fields' ) ) {
    function MYPLUGIN_bp_admin_setting_general_register_fields( $setting ) {
	    // Main General Settings Section
	    $setting-&gt;add_section( 'MYPLUGIN_addon', __( 'Add-on Settings', 'buddyboss-platform-addon' ) );

	    $args          = array();
	    $setting-&gt;add_field( 'bp-enable-my-addon', __( 'My Field', 'buddyboss-platform-addon' ), 'MYPLUGIN_admin_general_setting_callback_my_addon', 'intval', $args );
    }

	add_action( 'bp_admin_setting_general_register_fields', 'MYPLUGIN_bp_admin_setting_general_register_fields' );
}

if ( ! function_exists( 'MYPLUGIN_admin_general_setting_callback_my_addon' ) ) {
	function MYPLUGIN_admin_general_setting_callback_my_addon() {
		?&gt;
        &lt;input id="bp-enable-my-addon" name="bp-enable-my-addon" type="checkbox"
               value="1" &lt;?php checked( MYPLUGIN_enable_my_addon() ); ?&gt; /&gt;
        &lt;label for="bp-enable-my-addon"&gt;&lt;?php _e( 'Enable my option', 'buddyboss-platform-addon' ); ?&gt;&lt;/label&gt;
		&lt;?php
	}
}

if ( ! function_exists( 'MYPLUGIN_enable_my_addon' ) ) {
	function MYPLUGIN_enable_my_addon( $default = false ) {
		return (bool) apply_filters( 'MYPLUGIN_enable_my_addon', (bool) bp_get_option( 'bp-enable-my-addon', $default ) );
	}
}
</pre>

## Adding custom icons

Icon styles are important, as they contribute to a consistent and pleasing admin experience for site owners. Both of the settings areas above are using icons that match the style of our other admin areas. However, you will want to replace these icons with ones that make sense for your plugin.

First, you will need to find the icon(s) that you will be using. Most of the icons in our admin settings come from Font Awesome SVG files, and we suggest you do the same (unless your logo is the icon). You will need to download a copy of all of their SVG icons from [this Font Awesome URL](https://fontawesome.com/how-to-use/on-the-web/setup/hosting-font-awesome-yourself). Click the button prompting you to 'Download Font Awesome Free for the Web'. Once you extract the downloaded ZIP file, you will find all of the SVG files that match our admin icon style in the folder `/svgs/solid/`.

Once you pick out the icon(s) you want to use in your admin options, copy and paste those SVG files into the `/images/` directory in your plugin.

Then open the file `style.css`, used for loading CSS in the WordPress dashboard. Edit the background-image paths in the below CSS to reference your newly copied SVG file(s):

<pre>
/* Integration Tab Icon */
.bp-admin-card.section-MYPLUGIN_settings_section h2:before {
	background-image: url('images/feather.svg');
}

/* Component Settings Icon */
.bp-admin-card.section-MYPLUGIN_addon h2:before {
	background-image: url('images/feather.svg');	
}
</pre>

### Generic Icon

If you just want to use a generic settings icon, you can reference `tools.svg` which is already included in the `/images/` directory. You can also create your own custom icon if you prefer, but just make sure to use the same monochrome hex `#333333` color as the other icons, and to match the icon style. 

### Logo Icon

If you are adding your logo as the icon, in the Integrations tab, then it is recommended for you to use color in your logo icon.