  The OWServer plugin requires system resources that should be available with newer macOS
  installations and should run "out of the box". I can't guarantee compatibility with older 
  versions of the resources listed below, but I will do my best to keep on top of any changes to 
  macOS or Indigo that might affect the plugin's operation going forward.

| Resource | Version                                                                                                                                        |
|:--------:|------------------------------------------------------------------------------------------------------------------------------------------------|
|  Indigo  | The plugin requires Indigo 2022.1. It is not compatible with prior versions of Indigo.  Legacy versions of the plugin are available on GitHub. |
| Internet | The plugin requires LAN/WAN access to obtain sensor data.                                                                                      |
|  macOS   | High Sierra (10.13) or later.                                                                                                                  |
|  Python  | The plugin requires v3.10.                                                                                                                     |

#### Framework
  The framework of the entire plugin as it relates to Indigo is very 
  straightforward. The plugin communicates with EDS 1-Wire servers to 
  obtain data for connected sensors. Communication is bidirectional, and 
  presently happens through routine calls using common Python communication 
  protocols. Plugin users choose a predefined polling interval. The 
  plugin interprets the results and presents the information in plugin 
  devices.
