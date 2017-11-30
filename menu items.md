There are many functions that can be accessed through the OWServer 
Plugin Menu.

- *Enable/Disable All OWServer Devices*  
  Selecting either of these two menu items will turn communication on 
or off for all OWServer devices at once. This is useful when trying 
to isolate problems. For example, making it easier to disable all 
and then re-enable one-by-one.

- *Check for Plugin Updates*  
  Use this function to check for plugin updates manually. This option 
  does not require you to enable email notification on the Plugin 
  Configuration menu or have email features turned on within Indigo. 
  The results of this check will be printed to the Indigo log.

- *Refresh All Sensors Now*  
  Use this function to initiate a sensor refresh cycle immediately. This 
is essentially equivalent to allowing the plugin to update on its own. 
Selecting this function will not affect the timing of the next 
scheduled data refresh cycle.

- *Send Command to 1-Wire Device*  
 Use this function to send a one-time command to a 1-Wire device via 
the OWServer Sensor Command Framework (see Communicating Directly 
with a 1-Wire Device below.)

- *Test Server Communication*  
  Use this function to test communication with your OWS. Select the 
server you want to test from the Server IP drop-down menu and click 
Execute. You can also choose to dump the XML to the log if you wish.

- *Toggle Debugging*  
Use this function to turn debugging on or off. If turning debug 
logging on, the debug level will be set to the current debug level 
preference listed under the Plugin Configuration options dialog.

