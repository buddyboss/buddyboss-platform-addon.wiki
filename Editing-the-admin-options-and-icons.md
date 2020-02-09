When you activate the plugin, you will find two new settings areas in the BuddyBoss admin area. In this document you will learn how to modify those settings for your own plugin.

## Table of Contents
* Item
* Item
* Item

## Primary Settings Tab

In the WordPress dashboard, navigate to BuddyBoss > Add-on. This is an entirely new settings are which has been added by this plugin. You can use this to add your own primary set of options if necessary.

To change the name of the tab, you can open the file `buddyboss-addon-admin-setting.php` and then change the text 'Add-on' and the tab name 'bp-addon' found in these lines of code:

<pre>
$this->tab_label = __( 'Add-on', 'buddyboss' );
$this->tab_name  = 'bp-addon';
$this->tab_order = 99;
</pre>

Then, you can replace the settings to your own by editing the file `functions.php`.

If you decide to remove this settings tab, note that we are also linking to it on the plugins.php page in the WordPress dashboard. When you find your plugin name in the list, under it you will see a 'Settings' link that redirects to this primary settings tab. This is coming from the following function from `functions.php`:

<pre>
if ( ! function_exists( 'MYPLUGIN_bp_admin_setting_general_register_fields' ) ) {
    function MYPLUGIN_bp_admin_setting_general_register_fields( $setting ) {
	    // Main General Settings Section
	    $setting->add_section( 'MYPLUGIN_addon', __( 'Add-on Settings', 'buddyboss-platform-addon' ) );

	    $args          = array();
	    $setting->add_field( 'bp-enable-my-addon', __( 'My Field', 'buddyboss-platform-addon' ), 'MYPLUGIN_admin_general_setting_callback_my_addon', 'intval', $args );
    }

	add_action( 'bp_admin_setting_general_register_fields', 'MYPLUGIN_bp_admin_setting_general_register_fields' );
}
</pre>

## Settings Sub-section

In the WordPress dashboard, navigate to BuddyBoss > Settings > General. Scroll to the bottom and you will see the new settings metabox titled 'Add-on Settings'. 

## Adding custom icons

