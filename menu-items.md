# Menu Items

There are many functions that can be accessed through the OWServer Plugin Menu.  
![Plugin Menu Items](img/img_plugin_menu_items.png)

#### *Enable/Disable*  
  Depending on the state of the plugin, either option will allow you to enable or disable the plugin.

#### *Reload*  
  The reload option will only be available if the plugin is running. Selecting this option will cause the plugin to
  restart. Previously saved settings will be retained.

#### *Reload in Debugger*  
  This option will only be available if you have enabled debugging menus with the Manage Plugins... menu item. This
  feature will only work if you have a configured development environment that supports remote debugging. Chances are
  that you will not need to use this option.

#### *Reload in Interactive Shell*  
  This option will only be available if you have enabled debugging menus with the Manage Plugins... menu item. This
  feature will reload the plugin in an interactive Python Shell. Chances are that you will not need to use this option.

#### *Configure...*  
  Selecting the "Configure" menu option will cause the [plugin
  configuration](https://github.com/DaveL17/OWServer/wiki/configuration) dialog to open.

#### Show in Plugin Store...
  Select this option to navigate to the Indigo Plugin Store page for the OWServer plugin.

#### Copy Plugin ID
  Select this option to obtain a copy of the Indigo Plugin ID which is `com.fogbert.indigoplugin.OWServer`.

#### About OWServer Version
  Select this option to navigate to this wiki.

----

#### *Enable/Disable All OWServer Devices*  
  Selecting either of these two menu items will turn communication on or off for all OWServer devices at once. This is
  useful when trying to isolate problems. For example, making it easier to disable all and then re-enable one-by-one.

#### *Display Plugin Information*  
  Selecting this menu item will print a summary of the plugin's environment (plugin version, Indigo version, Python
  version, and other diagnostic details) to the Indigo Events Log. This is useful information to include when
  reporting a bug.

----

#### *Refresh All Sensors Now*  
  Use this function to initiate a sensor refresh cycle immediately. This is essentially equivalent to allowing the
  plugin to update on its own. Selecting this function will not affect the timing of the next scheduled data refresh
  cycle.

#### *Send Command to 1-Wire Device*  
 Use this function to send a one-time command to a 1-Wire device via the OWServer Sensor Command Framework (see
 Communicating Directly with a 1-Wire Device below.)

#### *Test Server Communication*  
  Use this function to test communication with your OWS. Select the server you want to test from the Server IP drop-down
  menu and click Execute. You can also choose to dump the XML to the log if you wish.
