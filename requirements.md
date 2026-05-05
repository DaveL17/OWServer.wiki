The OWServer plugin requires system resources that should be available with newer macOS installations and should run
"out of the box". I can't guarantee compatibility with older versions of the resources listed below, but I will do my
best to keep on top of any changes to macOS or Indigo that might affect the plugin's operation going forward.

| Resource | Version                                                                                              |
|:--------:|------------------------------------------------------------------------------------------------------|
|  Indigo  | The plugin currently requires Indigo 2022.1+. Legacy versions of the plugin are available on GitHub. |
| Internet | The plugin requires LAN access to your OW-SERVER hardware. WAN access is not supported.              |
|  macOS   | High Sierra (10.13) or later. While earlier versions of macOS may work, they are not guaranteed.     |
|  Python  | The plugin requires Python v3.10.                                                                    |

#### Supported Hardware

The following EDS OW-SERVER hardware variants are supported:

- OW-SERVER-ENET (Rev. 1)
- OW-SERVER-ENET (Rev. 2)
- OW-SERVER-WiFi
- OW-SERVER-ENET2
- OW-SERVER-WiFi-2G

#### Framework

The framework of the entire plugin as it relates to Indigo is very straightforward. The plugin communicates with EDS
1-Wire servers to obtain data for connected sensors. Communication is bidirectional, and presently happens through
routine calls using common Python communication protocols. Plugin users choose a predefined polling interval. The
plugin interprets the results and presents the information in plugin devices.
