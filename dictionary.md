The dictionary is a repository of information regarding various server and device information. 
This is the information that the plugin uses to communicate with servers and sensors to read their 
current states, to write values to the server and sensors that support writable values, and to
cause certain actions to take place (for example, toggling device LEDs or relays).

Some of this information was taken directly from the XML returned from actual devices, some was 
taken directly from EDS documentation, and some was taken from online searches for others' 
posted XML data. If you have XML data to share that is not reflected below, please consider 
pushing an update to this page or sending me a copy of your data so that I can add it to the 
list.

Read URL: `http://IP-ADDRESS/details.xml`  
Write URL: `http://IP-ADDRESS/devices.htm?rom=ROM-ID-NUMBER&variable=VARIABLE-NAME&value=VALUE-TO-WRITE`
 
***ROM*** — the ROM ID of the device to modify, alpha characters must be upper case  
***VARIABLE*** — the name of the variable to modify. The name is the same as the XML field name, only XML 
fields with attributes of ‘Writable=”True”’ may be written, (e.g., `<UserByte1>`)  
***VALUE*** — the new decimal value to write to the 1-Wire device

#### Servers:
HA7Net - NAME (Unsupported)  
OWSERVER-ENET2 - NAME (supported)  
OWServer_v2G-WiFi - NAME (supported)

#### Sensors:
DS18B20 - ("Programmable resolution thermometer")  
DS18S20 - ("Parasite power thermometer")  
DS2406 - ("Dual addressable switch plus memory")  
DS2408 - ("8-Channel Addressable Switch")  
DS2423 - ("RAM with counters")  
DS2438 - ("Smart battery monitor")  
DS2450 - ("Quad A/D Converter")  
XXXXXX - (Light Sensor)  
EDS0064 - ("Temperature Sensor")  
EDS0065 - ("Temperature and Humidity Sensor")  
EDS0066 - ("Temperature and Barometric Pressure Sensor")  
EDS0067 - ("Temperature and Light Sensor")  
EDS0068 - ("Temperature, Humidity, Barometric Pressure and Light Sensor")  
EDS0070 - ("Vibration Sensor")  
EDS0071 - ("RTD Interface, 4 wire")  
EDS0080 - ("Octal 4-20 Milliamp Input")  
EDS0082 - ("Octal Current Input")  
EDS0083 - ("Quad 4-20 Milliamp Input")  
EDS0085 - ("Quad 0-10 Volt Input")  
EDS0090 - ("Octal Discrete IO")

#### Key:
| | |
|---:|:---|
|  | ***Variable Name*** | 
| Units | If known, the units appropriate to the variable.|
| Range | If applicable, shows the possible values for the variable. |
| XML | `<VariableName>` |
| State | `['OWServer state name']` |
| Sensors | Sensors and / or devices supporting variable.<br>[W] = writable|
| Notes | None |

| | |
|---:|:---|
| | ***Activity Latch A*** |
| Units | Unknown |
| Range | Unknown |
| XML | `<ActivityLatch_A>` |
| State | `['owsActivityLatch_A']` |
| Sensors | DS2406 |
| Notes | None |
| | |
| | ***Activity Latch B*** |
| Units | Unknown |
| Range | Unknown |
| XML | `<ActivityLatch_B>` |
| State | `['owsActivityLatch_B']` |
| Sensors | DS2406 |
| Notes | None |
| | |
| | ***Activity Latch Reset*** |
| Units | Boolean |
| Range | 0, 1 |
| XML | `<ActivityLatchReset>` |
| State | `['owsActivityLatchReset']` |
| Sensors | DS2406 [W] |
| Notes | None |
| | |
| | ***Barometric Pressure*** |
| Units | Hg |
| Range | Unknown |
| XML | `<BarometricPressureHg>` |
| State | `['owsBarometricPressureHg']` |
| Sensors | EDS0066, EDS0068 |
| Notes | None |
| | |
| | ***Barometric Pressure High Alarm State*** |
| Units | Boolean |
| Range | 0, 1|
| XML | `<BarometricPressureHgHighAlarmState>` |
| State | `['owsBarometricPressureHgHighAlarmState']` |
| Sensors | EDS0066, EDS0068 |
| Notes | None |
| | |
| | ***Barometric Pressure High Alarm Value*** |
| Units | Hg |
| Range | Unknown |
| XML | `<BarometricPressureHgHighAlarmValue>` |
| State | `['owsBarometricPressureHgHighAlarmValue']` |
| Sensors | EDS0066 [W], EDS0068 [W] |
| Notes | Alarms are programmed as signed integers. |
| | |
| | ***Barometric Pressure High Conditional Search State*** |
| Units | Hg |
| Range | Unknown |
| XML | `<BarometricPressureHgHighConditionalSearchState>` |
| State | `['owsBarometricPressureHgHighConditionalSearchState']` |
| Sensors | EDS0066 [W], EDS0068 [W]|
| Notes | None |
| | |
| | ***Barometric Pressure Low Alarm State*** |
| Units | Boolean |
| Range | 0, 1 |
| XML | `<BarometricPressureHgLowAlarmState>` |
| State | `['owsBarometricPressureHgLowAlarmState']` |
| Sensors | EDS0066, EDS0068 |
| Notes | None |
| | |
| | ***Barometric Pressure Low Alarm Value*** |
| Units | Hg |
| Range | Unknown |
| XML | `<BarometricPressureHgLowAlarmValue>` |
| State | `['owsBarometricPressureHgLowAlarmValue']` |
| Sensors | EDS0066 [W], EDS0068 [W] |
| Notes | Alarms are programmed as signed integers. |
| | |
| | ***Barometric Pressure Low Conditional Search State*** |
| Units | Hg |
| Range | Unknown |
| XML | `<BarometricPressureHgLowConditionalSearchState>` | 
| State | `['owsBarometricPressureHgLowConditionalSearchState']` |
| Sensors | EDS0066 [W], EDS0068 [W] |
| Notes | None |
| | |
| | ***Barometric Pressure*** |
| Units | Mb |
| Range | Unknown |
| XML | `<BarometricPressureMb>`|
| State | `['owsBarometricPressureMb']`|
| Sensors | EDS0066, EDS0068 |
| Notes | None |
| | |
| | ***Barometric Pressure High Alarm State*** |
| Units | Boolean |
| Range | 0, 1 |
| XML | `<BarometricPressureMbHighAlarmState>`|
| State | `['owsBarometricPressureMbHighAlarmState']`|
| Sensors | EDS0066, EDS0068 |
| Notes | None |
| | |
| | ***Barometric Pressure High Alarm Value*** |
| Units | Mb |
| Range | Unknown |
| XML | `<BarometricPressureMbHighAlarmValue>`|
| State | `['owsBarometricPressureMbHighAlarmValue']`|
| Sensors | EDS0066 [W], EDS0068 [W]|
| Notes |Alarms are programmed as signed integers.|
| | |
| | ***Barometric Pressure High Conditional Search State*** |
| Units | Mb |
| Range | Unknown |
| XML | `<BarometricPressureMbHighConditionalSearchState>`|
| State | `['owsBarometricPressureMbHighConditionalSearchState']`|
| Sensors | EDS0066 [W], EDS0068 [W]|
| Notes | None |
| | |
| | ***Barometric Pressure Low Alarm State*** |
| Units | Boolean |
| Range | 0, 1 |
| XML | `<BarometricPressureMbLowAlarmState>`|
| State | `['owsBarometricPressureMbLowAlarmState']`|
| Sensors | EDS0066, EDS0068|
| Notes | None |
| | |
| | ***Barometric Pressure Low Alarm Value*** |
| Units | Mb |
| Range | Unknown |
| XML | `<BarometricPressureMbLowAlarmValue>`|
| State | `['owsBarometricPressureMbLowAlarmValue']`|
| Sensors | EDS0066 [W], EDS0068 [W]
| Notes | Alarms are programmed as signed integers.|
| | |
| | ***Barometric Pressure Low Conditional Search State*** |
| Units | Unknown |
| Range | Unknown |
| XML | `<BarometricPressureMbLowConditionalSearchState>`|
| State | `['owsBarometricPressureMbLowConditionalSearchState']`|
| Sensors | EDS0066 [W], EDS0068 [W]|
| Notes | None |
| | |
| | ***Calibration Key*** |
| Units | Unknown |
| Range | Unknown |
| XML | `<CalibrationKey>` |
| State | `['owsCalibrationKey']` |
| Sensors | EDS0071 [W]
| Notes | None |
| | |
| | ***Calibration Value*** |
| Units | Unknown |
| Range | Unknown |
| XML | `<CalibrationValue>` |
| State | `['owsCalibrationValue']` |
| Sensors | EDS0071
| Notes | None |
| | |
| | ***Channel*** |
| Units | Unknown |
| Range | Unknown |
| XML | `<Channel>` |
| State | `['owsChannel']` |
| Sensors | DS18B20, DS2406, DS2423, DS2450, EDS0064, EDS0065, EDS0066, EDS0067, EDS0068, EDS0070, EDS0071, EDS0080, EDS0082, EDS0083, EDS0085, EDS0090|
| Notes | The channel location of the sensor (i.e., 1, 2, or 3).<br>(Applies only when connected toOW-SERVER-ENET2, OW-SERVER-WiFi-2G.) |
| | |
| | ***Channel Conversion Value (A-D)*** |
| Units | Volts |
| Range | Unknown |
| XML | `<ChannelAConversionValue>`<br>`<ChannelBConversionValue>`<br>`<ChannelCConversionValue>`<br>`<ChannelDConversionValue>`|
| State | `['owsChannelAConversionValue']`<br>`['owsChannelBConversionValue']`<br>`['owsChannelCConversionValue']`<br>`['owsChannelDConversionValue']` |
| Sensors |DS2450 |
| Notes | None |
| | |
| | ***Channel Conversion Range (A-D)*** |
| Units | Unknown |
| Range | Unknown |
| XML | `<ChannelAConversionRange>`<br>`<ChannelBConversionRange>`<br>`<ChannelCConversionRange>`<br>`<ChannelDConversionRange>` |
| State | `['owsChannelAConversionRange']`<br>`['owsChannelBConversionRange']`<br>`['owsChannelCConversionRange']`<br>`['owsChannelDConversionRange']` |
| Sensors |DS2450 [W] |
| Notes | None |
| | |
| | ***Channel Conversion Resolution (A-D)*** |
| Units | Bits |
| Range | Unknown |
| XML | `<ChannelAConversionResolution>`<br>`<ChannelBConversionResolution>`<br>`<ChannelCConversionResolution>`<br>`<ChannelDConversionResolution>` |
| State | `['owsChannelAConversionResolution']`<br>`['owsChannelBConversionResolution']`<br>`['owsChannelCConversionResolution']`<br>`['owsChannelDConversionResolution']` |
| Sensors | DS2450 [W] |
| Notes | None |
| | |
| | ***Channel Output Control (A-D)*** |
| Units | Boolean |
| Range | 0, 1 |
| XML | `<ChannelAOutputControl>`<br>`<ChannelBOutputControl>`<br>`<ChannelCOutputControl>`<br>`<ChannelDOutputControl>` |
| State | `['owsChannelAOutputControl']`<br>`['owsChannelBOutputControl']`<br>`['owsChannelCOutputControl']`<br>`['owsChannelDOutputControl']` |
| Sensors | DS2450 [W] |
| Notes | None |
| | |
| | ***Channel Output Enable (A-D)*** |
| Units | Boolean |
| Range | 0, 1 |
| XML | `<ChannelAOutputEnable>`<br>`<ChannelAOutputEnable>`<br>`<ChannelAOutputEnable>`<br>`<ChannelAOutputEnable>` |
| State | `['owsChannelAOutputEnable']`<br>`['owsChannelBOutputEnable']`<br>`['owsChannelCOutputEnable']`<br>`['owsChannelDOutputEnable']` |
| Sensors | DS2450 [W] |
| Notes | None |
| | |
| | ***Clear Alarms*** |
| Units | Boolean |
| Range | 0, 1 |
| XML | `<ClearAlarms>` |
| State | `['owsClearAlarms']` |
| Sensors |EDS0064 [W], EDS0065 [W], EDS0066 [W], EDS0067 [W], EDS0068 [W], EDS0070 [W], EDS0071 [W], EDS0080 [W], EDS0082 [W], EDS0085 [W], EDS0090 [W] |
| Notes | Alarm bits can only be cleared by sending the clear alarms command, which clears all alarm bits. No provision is made to clear individually selected alarm bits. |
| | |
| | ***Conversion Counter*** |
| Units | Unknown |
| Range | Unknown |
| XML | `<ConversionCounter>` |
| State | `['owsConversionCounter']` |
| Sensors |EDS0071 |
| Notes | None |
| | |
| | ***Counter*** |
| Units | Unknown |
| Range | Unknown |
| XML | `<Counter>` |
| State | `['owsCounter']` |
| Sensors | EDS0070, EDS0071, EDS0080, EDS0082, EDS0085, EDS0090 |
| Notes | None |
| | |
| | ***Counter A*** |
| Units | Unknown |
| Range | Unknown |
| XML | `<CounterA>` |
| State | `['owsCounterA']` |
| Ssensors |DS2423 |
| Notes | None |
| | |
| | ***Counter B*** |
| Units | Unknown |
| Range | Unknown |
| XML | `<CounterB>` |
| State | `['owsCounterB']` |
| Sensors | DS2423 |
| Notes | None |
| | |
| | ***Counter 1*** |
| Units | Unknown |
| Range | Unknown |
| XML | `<Counter1>` |
| State | `['owsCounter1']` |
| Sensors | EDS0064, EDS0065, EDS0066, EDS0067, EDS0068 |
| Notes | These counters are set to zero at power up, and increment approximately once per second. |
| | |
| | ***Counter 2*** |
| Units | Unknown |
| Range | Unknown |
| XML | `<Counter2>`|
| State | `['owsCounter2']` |
| Sensors | EDS0064, EDS0065, EDS0066, EDS0067, EDS0068 |
| Notes | These counters are set to zero at power up, and increment approximately once per second. |
| | |
| | ***Data Errors*** |
| Units | Unknown |
| Range | Unknown |
| XML | `<DataErrors>` |
| State | `['owsDataErrors']` |
| Sensors | OWSERVER-ENET |
| Notes | None |
| | |
| | ***Data Errors Channels (1-3)*** |
| Units | Unknown |
| Range | Unknown |
| XML | `<DataErrorsChannel1>`<br>`<DataErrorsChannel2>`<br>`<DataErrorsChannel3>` |
| State | `['owsDataErrorsChannel1']`<br>`['owsDataErrorsChannel2']`<br>`['owsDataErrorsChannel3']` |
| Sensors | OWSERVER-ENET2, OWServer_v2G-WiFi |
| Notes | None |
| | |
| | ***Date / Time*** |
| Units | Unknown |
| Range | Unknown |
| XML | `<DateTime>` |
| State | `['owsDateTime']` |
| Sensors |OWSERVER-ENET, OWSERVER-ENET2, OWServer_v2G-WiFi |
| Notes | Date and Time are not available in all firmware versions. Therefore, we can't use this as a valid value for all installations. |
| | |
| | ***Device Name*** |
| Units | Unknown |
| Range | Unknown |
| XML | `<DeviceName>` |
| State | `['owsDeviceName']` |
| Sensors | OWSERVER-ENET, OWSERVER-ENET2, OWServer_v2G-WiFi |
| Notes | None |
| | |
| | ***Devices Connected*** |
| Units | Unknown |
| Range | Unknown |
| XML | `<DevicesConnected>` |
| State | `['owsDevicesConnected']` |
| Sensors | OWSERVER-ENET, OWSERVER-ENET2 |
| Notes | None |
| | |
| | ***Devices Connected Channel (1-3)*** |
| Units | Unknown |
| Range | Unknown |
| XML | `<DevicesConnectedChannel1>`<br>`<DevicesConnectedChannel2>`<br>`<DevicesConnectedChannel3>` |
| State | `['owsDevicesConnectedChannel1']`<br>`['owsDevicesConnectedChannel2']`<br>`['owsDevicesConnectedChannel3']` |
| Sensors | OWSERVER-ENET2, OWServer_v2G-WiFi |
| Notes | The Total number of devices connected to the EDS Server. |
| | |
| | ***Dew Point*** |
| Units | Degrees centigrade |
| Range | Unknown |
| XML | `<DewPoint>` |
| State | `['owsDewPoint']` |
| Sensors | EDS0065, EDS0068 |
| Notes | None |
| | |
| | ***DewPoint High Alarm State*** |
| Units | Boolean |
| Range | 0, 1 |
| XML | `<DewPointHighAlarmState>` |
| State | `['owsDewPointHighAlarmState']` |
| Sensors | EDS0065, EDS0068 |
| Notes | None |
| | |
| | ***Dew Point High Alarm Value*** |
| Units | Degrees centigrade |
| Range | Unknown |
| XML | `<DewPointHighAlarmValue>` |
| State | `['owsDewPointHighAlarmValue']` |
| Sensors | EDS0065 [W], EDS0068 [W] |
| Notes | Alarms are programmed as signed integers. |
| | |
| | ***Dew Point High Conditional Search State*** |
| XML | `<DewPointHighConditionalSearchState>` |
| Units | Unknown |
| Range | Unknown |
| State | `['owsDewPointHighConditionalSearchState']` |
| Sensors | EDS0065 [W], EDS0068 [W] |
| Notes | None |
| | |
| | ***Dew Point Low Alarm State*** |
| Units | Boolean |
| Range | 0, 1 |
| XML | `<DewPointLowAlarmState>` |
| State | `['owsDewPointLowAlarmState']` |
| Sensors | EDS0065, EDS0068 |
| Notes | None |
| | |
| | ***Dew Point Low Alarm Value*** |
| Units | Degrees centigrade |
| Range | Unknown |
| XML | `<DewPointLowAlarmValue>` |
| State | `['owsDewPointLowAlarmValue']` |
| Sensors | EDS0065 [W], EDS0068 [W] |
| Notes | Alarms are programmed as signed integers. |
| | |
| | ***Dew Point Low Conditional Search State*** |
| Units | Unknown |
| Range | Unknown |
| XML | `<DewPointLowConditionalSearchState>` |
| State | `['owsDewPointLowConditionalSearchState']` |
| Sensors | EDS0065 [W], EDS0068 [W] |
| Notes | None |
| | |
| | ***Discrete IO Activity Latch*** |
| Units | Unknown |
| Range | Unknown |
| XML | `<DiscreteIO1ActivityLatch>`<br>`<DiscreteIO2ActivityLatch>`<br>`<DiscreteIO3ActivityLatch>`<br>`<DiscreteIO4ActivityLatch>`<br>`<DiscreteIO5ActivityLatch>`<br>`<DiscreteIO6ActivityLatch>`<br>`<DiscreteIO7ActivityLatch>`<br>`<DiscreteIO8ActivityLatch>` |
| State | `['owsDiscreteIO1ActivityLatch']`<br>`['owsDiscreteIO2ActivityLatch']`<br>`['owsDiscreteIO3ActivityLatch']`<br>`['owsDiscreteIO4ActivityLatch']`<br>`['owsDiscreteIO5ActivityLatch']`<br>`['owsDiscreteIO6ActivityLatch']`<br>`['owsDiscreteIO7ActivityLatch']`<br>`['owsDiscreteIO8ActivityLatch']` |
| Sensors | EDS0090 |
| Notes | None |
| | |
| | ***Discrete IO Activity Latch Reset*** |
| Units | Unknown |
| Range | Unknown |
| XML | `<DiscreteIO1ActivityLatchReset>`<br>`<DiscreteIO2ActivityLatchReset>`<br>`<DiscreteIO3ActivityLatchReset>`<br>`<DiscreteIO4ActivityLatchReset>`<br>`<DiscreteIO5ActivityLatchReset>`<br>`<DiscreteIO6ActivityLatchReset>`<br>`<DiscreteIO7ActivityLatchReset>`<br>`<DiscreteIO8ActivityLatchReset>` |
| State | `['owsDiscreteIO1ActivityLatchReset']`<br>`['owsDiscreteIO2ActivityLatchReset']`<br>`['owsDiscreteIO3ActivityLatchReset']`<br>`['owsDiscreteIO4ActivityLatchReset']`<br>`['owsDiscreteIO5ActivityLatchReset']`<br>`['owsDiscreteIO6ActivityLatchReset']`<br>`['owsDiscreteIO7ActivityLatchReset']`<br>`['owsDiscreteIO8ActivityLatchReset']` |
| Sensors | EDS0090 [W] |
| Notes | None |
| | |
| | ***Discrete IO High Alarm State*** |
| Units | Boolean |
| Range | 0, 1 |
| XML | `<DiscreteIO1HighAlarmState>`<br>`<DiscreteIO2HighAlarmState>`<br>`<DiscreteIO3HighAlarmState>`<br>`<DiscreteIO4HighAlarmState>`<br>`<DiscreteIO5HighAlarmState>`<br>`<DiscreteIO6HighAlarmState>`<br>`<DiscreteIO7HighAlarmState>`<br>`<DiscreteIO8HighAlarmState>` |
| State | `['owsDiscreteIO1HighAlarmState']`<br>`['owsDiscreteIO2HighAlarmState']`<br>`['owsDiscreteIO3HighAlarmState']`<br>`['owsDiscreteIO4HighAlarmState']`<br>`['owsDiscreteIO5HighAlarmState']`<br>`['owsDiscreteIO6HighAlarmState']`<br>`['owsDiscreteIO7HighAlarmState']`<br>`['owsDiscreteIO8HighAlarmState']` |
| Sensors | EDS0090 |
| Notes | None |
| | |
| | ***Discrete IO High Alarm Value*** |
| Units | Unknown |
| Range | Unknown |
| XML | `<DiscreteIO1HighAlarmValue>`<br>`<DiscreteIO2HighAlarmValue>`<br>`<DiscreteIO3HighAlarmValue>`<br>`<DiscreteIO4HighAlarmValue>`<br>`<DiscreteIO5HighAlarmValue>`<br>`<DiscreteIO6HighAlarmValue>`<br>`<DiscreteIO7HighAlarmValue>`<br>`<DiscreteIO8HighAlarmValue>` |
| State | `['owsDiscreteIO1HighAlarmValue']`<br>`['owsDiscreteIO2HighAlarmValue']`<br>`['owsDiscreteIO3HighAlarmValue']`<br>`['owsDiscreteIO4HighAlarmValue']`<br>`['owsDiscreteIO5HighAlarmValue']`<br>`['owsDiscreteIO6HighAlarmValue']`<br>`['owsDiscreteIO7HighAlarmValue']`<br>`['owsDiscreteIO8HighAlarmValue']` |
| Sensors | EDS0090 [W] |
| Notes | Alarms are programmed as signed integers. |
| | |
| | ***Discrete IO High Conditional Search State*** |
| Units | Unknown |
| Range | Unknown |
| XML | `<DiscreteIO1HighConditionalSearchState>`<br>`<DiscreteIO2HighConditionalSearchState>`<br>`<DiscreteIO3HighConditionalSearchState>`<br>`<DiscreteIO4HighConditionalSearchState>`<br>`<DiscreteIO5HighConditionalSearchState>`<br>`<DiscreteIO6HighConditionalSearchState>`<br>`<DiscreteIO7HighConditionalSearchState>`<br>`<DiscreteIO8HighConditionalSearchState>` |
| State | `['owsDiscreteIO1HighConditionalSearchState']`<br>`['owsDiscreteIO2HighConditionalSearchState']`<br>`['owsDiscreteIO3HighConditionalSearchState']`<br>`['owsDiscreteIO4HighConditionalSearchState']`<br>`['owsDiscreteIO5HighConditionalSearchState']`<br>`['owsDiscreteIO6HighConditionalSearchState']`<br>`['owsDiscreteIO7HighConditionalSearchState']`<br>`['owsDiscreteIO8HighConditionalSearchState']` |
| Sensors | EDS0090 [W] |
| Notes | None |
| | |
| | ***Discrete IO Input State*** |
| Units | Unknown |
| Range | Unknown |
| XML | `<DiscreteIO1InputState>`<br>`<DiscreteIO2InputState>`<br>`<DiscreteIO3InputState>`<br>`<DiscreteIO4InputState>`<br>`<DiscreteIO5InputState>`<br>`<DiscreteIO6InputState>`<br>`<DiscreteIO7InputState>`<br>`<DiscreteIO8InputState>` |
| State | `['owsDiscreteIO1InputState']`<br>`['owsDiscreteIO2InputState']`<br>`['owsDiscreteIO3InputState']`<br>`['owsDiscreteIO4InputState']`<br>`['owsDiscreteIO5InputState']`<br>`['owsDiscreteIO6InputState']`<br>`['owsDiscreteIO7InputState']`<br>`['owsDiscreteIO8InputState']` |
| Sensors | EDS0090 |
| Notes | None |
| | |
| | ***Discrete IO Low Alarm State*** |
| Units | Boolean |
| Range | 0, 1 |
| XML | `<DiscreteIO1LowAlarmState>`<br>`<DiscreteIO2LowAlarmState>`<br>`<DiscreteIO3LowAlarmState>`<br>`<DiscreteIO4LowAlarmState>`<br>`<DiscreteIO5LowAlarmState>`<br>`<DiscreteIO6LowAlarmState>`<br>`<DiscreteIO7LowAlarmState>`<br>`<DiscreteIO8LowAlarmState>` |
| State | `['owsDiscreteIO1LowAlarmState']`<br>`['owsDiscreteIO2LowAlarmState']`<br>`['owsDiscreteIO3LowAlarmState']`<br>`['owsDiscreteIO4LowAlarmState']`<br>`['owsDiscreteIO5LowAlarmState']`<br>`['owsDiscreteIO6LowAlarmState']`<br>`['owsDiscreteIO7LowAlarmState']`<br>`['owsDiscreteIO8LowAlarmState']` |
| Sensors | EDS0090 |
| Notes | None |
| | |
| | ***Discrete IO Low Alarm Value*** |
| Units | Unknown |
| Range | Unknown |
| XML | `<DiscreteIO1LowAlarmValue>`<br>`<DiscreteIO2LowAlarmValue>`<br>`<DiscreteIO3LowAlarmValue>`<br>`<DiscreteIO4LowAlarmValue>`<br>`<DiscreteIO5LowAlarmValue>`<br>`<DiscreteIO6LowAlarmValue>`<br>`<DiscreteIO7LowAlarmValue>`<br>`<DiscreteIO8LowAlarmValue>` |
| State | `['owsDiscreteIO1LowAlarmValue']`<br>`['owsDiscreteIO2LowAlarmValue']`<br>`['owsDiscreteIO3LowAlarmValue']`<br>`['owsDiscreteIO4LowAlarmValue']`<br>`['owsDiscreteIO5LowAlarmValue']`<br>`['owsDiscreteIO6LowAlarmValue']`<br>`['owsDiscreteIO7LowAlarmValue']`<br>`['owsDiscreteIO8LowAlarmValue']` |
| Sensors | EDS0090 [W] |
| Notes | Alarms are programmed as signed integers. |
| | |
| | ***Discrete IO Low Conditional Search State*** |
| Units | Unknown |
| Range | Unknown |
| XML | `<DiscreteIO1LowConditionalSearchState>`<br>`<DiscreteIO2LowConditionalSearchState>`<br>`<DiscreteIO3LowConditionalSearchState>`<br>`<DiscreteIO4LowConditionalSearchState>`<br>`<DiscreteIO5LowConditionalSearchState>`<br>`<DiscreteIO6LowConditionalSearchState>`<br>`<DiscreteIO7LowConditionalSearchState>`<br>`<DiscreteIO8LowConditionalSearchState>` |
| State | `['owsDiscreteIO1LowConditionalSearchState']`<br>`['owsDiscreteIO2LowConditionalSearchState']`<br>`['owsDiscreteIO3LowConditionalSearchState']`<br>`['owsDiscreteIO4LowConditionalSearchState']`<br>`['owsDiscreteIO5LowConditionalSearchState']`<br>`['owsDiscreteIO6LowConditionalSearchState']`<br>`['owsDiscreteIO7LowConditionalSearchState']`<br>`['owsDiscreteIO8LowConditionalSearchState']` |
| Sensors | EDS0090 [W] |
| Notes | None |
| | |
| | ***Discrete IO Output State*** |
| Units | Boolean |
| Range | 0, 1 |
| XML | `<DiscreteIO1OutputState>`<br>`<DiscreteIO2OutputState>`<br>`<DiscreteIO3OutputState>`<br>`<DiscreteIO4OutputState>`<br>`<DiscreteIO5OutputState>`<br>`<DiscreteIO6OutputState>`<br>`<DiscreteIO7OutputState>`<br>`<DiscreteIO8OutputState>` |
| State | `['owsDiscreteIO1OutputState']`<br>`['owsDiscreteIO2OutputState']`<br>`['owsDiscreteIO3OutputState']`<br>`['owsDiscreteIO4OutputState']`<br>`['owsDiscreteIO5OutputState']`<br>`['owsDiscreteIO6OutputState']`<br>`['owsDiscreteIO7OutputState']`<br>`['owsDiscreteIO8OutputState']` |
| Sensors | EDS0090 [W] |
| Notes | None |
| | |
| | ***Discrete IO Output Value*** |
| Units | Unknown |
| Range | Unknown |
| XML | `<DiscreteIO1OutputValue>`<br>`<DiscreteIO2OutputValue>`<br>`<DiscreteIO3OutputValue>`<br>`<DiscreteIO4OutputValue>`<br>`<DiscreteIO5OutputValue>`<br>`<DiscreteIO6OutputValue>`<br>`<DiscreteIO7OutputValue>`<br>`<DiscreteIO8OutputValue>` |
| State | `['owsDiscreteIO1OutputValue']`<br>`['owsDiscreteIO2OutputValue']`<br>`['owsDiscreteIO3OutputValue']`<br>`['owsDiscreteIO4OutputValue']`<br>`['owsDiscreteIO5OutputValue']`<br>`['owsDiscreteIO6OutputValue']`<br>`['owsDiscreteIO7OutputValue']`<br>`['owsDiscreteIO8OutputValue']` |
| Sensors | EDS0090 |
| Notes | None |
| | |
| | ***Discrete IO PulldownState*** |
| Units | Boolean |
| Range | 0, 1 |
| XML | `<DiscreteIO1PulldownState>`<br>`<DiscreteIO2PulldownState>`<br>`<DiscreteIO3PulldownState>`<br>`<DiscreteIO4PulldownState>`<br>`<DiscreteIO5PulldownState>`<br>`<DiscreteIO6PulldownState>`<br>`<DiscreteIO7PulldownState>`<br>`<DiscreteIO8PulldownState>` |
| State | `['owsDiscreteIO1PulldownState']`<br>`['owsDiscreteIO2PulldownState']`<br>`['owsDiscreteIO3PulldownState']`<br>`['owsDiscreteIO4PulldownState']`<br>`['owsDiscreteIO5PulldownState']`<br>`['owsDiscreteIO6PulldownState']`<br>`['owsDiscreteIO7PulldownState']`<br>`['owsDiscreteIO8PulldownState']` |
| Sensors | EDS0090 [W] |
| Notes | None |
| | |
| | ***Discrete IO Pulldown Value*** |
| Units | Unknown |
| Range | Unknown |
| XML | `<DiscreteIO1PulldownValue>`<br>`<DiscreteIO2PulldownValue>`<br>`<DiscreteIO3PulldownValue>`<br>`<DiscreteIO4PulldownValue>`<br>`<DiscreteIO5PulldownValue>`<br>`<DiscreteIO6PulldownValue>`<br>`<DiscreteIO7PulldownValue>`<br>`<DiscreteIO8PulldownValue>` |
| State | `['owsDiscreteIO1PulldownValue']`<br>`['owsDiscreteIO2PulldownValue']`<br>`['owsDiscreteIO3PulldownValue']`<br>`['owsDiscreteIO4PulldownValue']`<br>`['owsDiscreteIO5PulldownValue']`<br>`['owsDiscreteIO6PulldownValue']`<br>`['owsDiscreteIO7PulldownValue']`<br>`['owsDiscreteIO8PulldownValue']` |
| Sensors | EDS0090 |
| Notes | None |
| | |
| | ***Discrete IO Pulse Counter*** |
| Units | Unknown |
| Range | Unknown |
| XML | `<DiscreteIO1PulseCounter>`<br>`<DiscreteIO2PulseCounter>` |
| State | `['owsDiscreteIO1PulseCounter']`<br>`['owsDiscreteIO2PulseCounter']` |
| Sensors | EDS0090 |
| Notes | None |
| | |
| | ***Discrete IO Pulse Counter Reset*** |
| Units | Boolean |
| Range | 0, 1 |
| XML | `<DiscreteIO1PulseCounterReset>`<br>`<DiscreteIO2PulseCounterReset>` |
| State | `['owsDiscreteIO1PulseCounterReset']`<br>`['owsDiscreteIO2PulseCounterReset']` |
| Sensors | EDS0090 |
| Notes | None |
| | |
| | ***Family*** |
| Units | Unknown |
| Range | Unknown |
| XML | `<Family>` |
| State | `['owsFamily']` |
| Sensors | 10 (DS18S20)<br>12 (DS2406)<br>20 (DS2450)<br>26 (DS2438)<br>28 (DS18B20)<br>29 (DS2408)<br>1D (DS2423)<br>7E (EDS0064, EDS0065, EDS0066, EDS0067, EDS0068, EDS0070, EDS0071, EDS0080, EDS0082, EDS0083, EDS0085, EDS0090) |
| Notes | None |
| | |
| | ***Flip Flop A*** |
| Units | Booelan |
| Range | 0, 1 |
| XML | `<FlipFlop_A>` |
| State | `['owsFlipFlop_A']` |
| Sensors | DS2406 [W] |
| Notes | Setting a channel flip-flop to 0 will make the associated PIO-transistor conducting or on; setting the flip-flop to 1 will switch the transistor off, which is identical to the power-on default. |
| | |
| | ***Flip Flop B*** |
| Units | Boolean |
| Range | 0, 1 |
| XML | `<FlipFlop_B>` |
| State | `['owsFlipFlop_B']` |
| Sensors | DS2406 [W] |
| Notes | Setting a channel flip-flop to 0 will make the associated PIO-transistor conducting or on; setting the flip-flop to 1 will switch the transistor off, which is identical to the power-on default. |
| | |
| | ***Health*** |
| Units | Unknown |
| Range | Unknown |
| XML | `<Health>` |
| State | `['owsHealth']` |
| Sensors | DS18B20, DS18S20, DS2406, DS2408, DS2423, DS2438, DS2450, EDS0064, EDS0065, EDS0066, EDS0067, EDS0068, EDS0070, EDS0071, EDS0082, EDS0080, EDS0083, EDS0085, EDS0090 |
| Notes | Signal health of the sensor (0 - 7), higher numbers better. |
| | |
| | ***Heat Index*** |
| Units | Degrees centigrade |
| Range | Unknown |
| XML | `<HeatIndex>` |
| State | `['owsHeatIndex']` |
| Sensors | EDS0065, EDS0068 |
| Notes | None |
| | |
| | ***Heat Index High Alarm State*** |
| Units | Boolean |
| Range | 0, 1 |
| XML | `<HeatIndexHighAlarmState>` |
| State | `['owsHeatIndexHighAlarmState']` |
| Sensors | EDS0065, EDS0068 |
| Notes | None |
| | |
| | ***Heat Index High Alarm Value*** |
| Units | Degrees centigrade |
| Range | Unknown |
| XML | `<HeatIndexHighAlarmValue>` |
| State | `['owsHeatIndexHighAlarmValue']` |
| Sensors | EDS0065 [W], EDS0068 [W] |
| Notes | Alarms are programmed as signed integers. |
| | |
| | ***Heat Index High Conditional Search State*** |
| Units | Unknown |
| Range | Unknown |
| XML | `<HeatIndexHighConditionalSearchState>` |
| State | `['owsHeatIndexHighConditionalSearchState']` |
| Sensors | EDS0065 [W], EDS0068 [W] |
| Notes | None |
| | |
| | ***Heat Index Low Alarm State*** |
| Units | Boolean |
| Range | 0, 1 |
| XML | `<HeatIndexLowAlarmState>` |
| State | `['owsHeatIndexLowAlarmState']` |
| Sensors | EDS0065, EDS0068 |
| Notes | None |
| | |
| | ***Heat Index Low Alarm Value*** |
| Units | Degrees centigrade |
| Range | Unknown |
| XML | `<HeatIndexLowAlarmValue>` |
| State | `['owsHeatIndexLowAlarmValue']` |
| Sensors | EDS0065 [W], EDS0068 [W] |
| Notes | Alarms are programmed as signed integers. |
| | |
| | ***Heat Index Low Conditional Search State*** |
| Units | Unknown |
| Range | Unknown |
| XML | `<HeatIndexLowConditionalSearchState>` |
| State | `['owsHeatIndexLowConditionalSearchState']` |
| Sensors | EDS0065 [W], EDS0068 [W] |
| Notes | None |
| | |
| | ***Host Name*** |
| Units | Unknown |
| Range | Unknown |
| XML | `<HostName>` |
| State | `['owsHostName']` |
| Sensors | OWSERVER-ENET, OWSERVER-ENET2, OWServer_v2G-WiFi |
| Notes | None |
| | |
| | ***Humidex*** |
| Units | Unknown |
| Range | Unknown |
| XML | `<Humidex>` |
| State | `['owsHumidex']` |
| Sensors | EDS0065, EDS0068 |
| Notes | None |
| | |
| | ***Humidex High Alarm State*** |
| Units | Boolean |
| Range | 0, 1 |
| XML | `<HumidexHighAlarmState>` |
| State | `['owsHumidexHighAlarmState']` |
| Sensors | EDS0065, EDS0068 |
| Notes | None |
| | |
| | ***Humidex High Alarm Value*** |
| Units | Unknown |
| Range | Unknown |
| XML | `<HumidexHighAlarmValue>` |
| State | `['owsHumidexHighAlarmValue']` |
| Sensors | EDS0065 [W], EDS0068 [W] |
| Notes | Alarms are programmed as signed integers. |
| | |
| | ***Humidex High Conditional Search State*** |
| Units | Unknown |
| Range | Unknown |
| XML | `<HumidexHighConditionalSearchState>` |
| State | `['owsHumidexHighConditionalSearchState']` |
| Sensors | EDS0065 [W], EDS0068 [W] |
| Notes | None |
| | |
| | ***Humidex Low Alarm State*** |
| Units | Boolean |
| Range | 0, 1 |
| XML | `<HumidexLowAlarmState>` |
| State | `['owsHumidexLowAlarmState']` |
| Sensors | EDS0065, EDS0068 |
| Notes | None |
| | |
| | ***Humidex Low Alarm Value*** |
| Units | Unknown |
| Range | Unknown |
| XML | `<HumidexLowAlarmValue>` |
| State | `['owsHumidexLowAlarmValue']` |
| Sensors | EDS0065 [W], EDS0068 [W] |
| Notes | Alarms are programmed as signed integers. |
| | |
| | ***Humidex Low Conditional Search State*** |
| Units | Unknown |
| Range | Unknown |
| XML | `<HumidexLowConditionalSearchState>` |
| State | `['owsHumidexLowConditionalSearchState']` |
| Sensors | EDS0065 [W], EDS0068 [W] |
| Notes | None |
| | |
| | ***Humidity*** |
| Units | Percent Relative Humidity |
| Range | Unknown |
| XML | `<Humidity>` |
| State | `['owsHumidity']` |
| Sensors | DS2438, EDS0065, EDS0068 |
| Notes | The devices don't seem to report usable humidity values. |
| | |
| | ***Humidity High Alarm State*** |
| Units | Boolean |
| Range | 0, 1 |
| XML | `<HumidityHighAlarmState>` |
| State | `['owsHumidityHighAlarmState']` |
| Sensors | EDS0065, EDS0068 |
| Notes | None |
| | |
| | ***Humidity High Alarm Value*** |
| Units | Percent Relative Humidity |
| Range | Unknown |
| XML | `<HumidityHighAlarmValue>` |
| State | `['owsHumidityHighAlarmValue']` |
| Sensors | EDS0065 [W], EDS0068 [W] |
| Notes | Alarms are programmed as signed integers. |
| | |
| | ***Humidity High Conditional Search State*** |
| Units | Unknown |
| Range | Unknown |
| XML | `<HumidityHighConditionalSearchState>` |
| State | `['owsHumidityHighConditionalSearchState']` |
| Sensors | EDS0065 [W], EDS0068 [W] |
| Notes | None |
| | |
| | ***Humidity Low Alarm State*** |
| Units | Boolean |
| Range | 0, 1 |
| XML | `<HumidityLowAlarmState>` |
| State | `['owsHumidityLowAlarmState']` |
| Sensors | EDS0065, EDS0068 |
| Notes | None |
| | |
| | ***Humidity Low Alarm Value*** |
| Units | Percent Relative Humidity |
| Range | Unknown |
| XML | `<HumidityLowAlarmValue>` |
| State | `['owsHumidityLowAlarmValue']` |
| Sensors | EDS0065 [W], EDS0068 [W] |
| Notes | Alarms are programmed as signed integers. |
| | |
| | ***Humidity Low Conditional Search State*** |
| Units | Unknown |
| Range | Unknown |
| XML | `<HumidityLowConditionalSearchState>` |
| State | `['owsHumidityLowConditionalSearchState']` |
| Sensors | EDS0065 [W], EDS0068 [W] |
| Notes | None |
| | |
| | ***Input Level A*** |
| Units | Unknown |
| Range | Unknown |
| XML | `<InputLevel_A>` |
| State | `['owsInputLevel_A']` |
| Sensors | DS2406 |
| Notes | None |
| | |
| | ***Input Level B*** |
| Units | Unknown |
| Range | Unknown |
| XML | `<InputLevel_B>` |
| State | `['owsInputLevel_B']` |
| Sensors | DS2406 |
| Notes | None |
| | |
| | ***LED*** |
| Units | Boolean |
| Range | 0: Off<br>1: On |
| XML | `<LED>` |
| State | `['owsLED']` |
| Sensors | EDS0064, EDS0065, EDS0066, EDS0067, EDS0068, EDS0070, EDS0071, EDS0080, EDS0082, EDS0085, EDS0090 |
| Notes | The state of the LED is stored in non-volatile memory and is restored at power-up. Write to LEDState, this is the actual state of the LED. |
| | |
| | ***LED Function*** |
| Units | Integer |
| Range | 0: On with alarms, Off with no alarms<br>1: On with alarms, Off with clear alarms command<br>2: On/Off under command<br>3: Always Off
| XML | `<LEDFunction>` |
| State | `['owsLEDFunction']` |
| Sensors | EDS0064 [W], EDS0065 [W], EDS0066 [W], EDS0067 [W], EDS0068 [W], EDS0070 [W], EDS0071 [W], EDS0080 [W], EDS0082 [W], EDS0085 [W], EDS0090 [W] |
| Notes | None |
| | |
| | ***LED State*** |
| Units | Boolean |
| Range | 0: off<br>1: on |
| XML | `<LEDState>` |
| State | `['owsLEDState']` |
| Sensors | EDS0064 [W], EDS0065 [W], EDS0066 [W], EDS0067 [W], EDS0068 [W], EDS0070 [W], EDS0071 [W], EDS0080 [W], EDS0082 [W], EDS0085 [W], EDS0090 [W] |
| Notes | Write to this variable to control the LED. This is what the state of theLED should be. |
| | |
| | ***Light*** |
| Units | Lux |
| Range | Unknown |
| XML | `<Light>` |
| State | `['owsLight']` |
| Sensors | EDS0067, EDS0068 |
| Notes | None |
| | |
| | ***Light High Alarm State*** |
| Units | Boolean |
| Range | 0, 1 |
| XML | `<LightHighAlarmState>` |
| State | `['owsLightHighAlarmState']` |
| Sensors | EDS0067, EDS0068 |
| Notes | None |
| | |
| | ***Light High Alarm Value*** |
| Units | Lux |
| Range | Unknown |
| XML | `<LightHighAlarmValue>` |
| State | `['owsLightHighAlarmValue']` |
| Sensors | EDS0067 [W], EDS0068 [W] |
| Notes | Alarms are programmed as signed integers. |
| | |
| | ***Light High Conditional Search State*** |
| Units | Unknown |
| Range | Unknown |
| XML | `<LightHighConditionalSearchState>` |
| State | `['owsLightHighConditionalSearchState']` |
| Sensors | EDS0067 [W], EDS0068 [W] |
| Notes | None |
| | |
| | ***Light Low Alarm State*** |
| Units | Boolean |
| Range | 0, 1 |
| XML | `<LightLowAlarmState>` |
| State | `['owsLightLowAlarmState']` |
| Sensors | EDS0067, EDS0068 |
| Notes | None |
| | |
| | ***Light Low Alarm Value*** |
| Units | Lux |
| Range | Unknown |
| XML | `<LightLowAlarmValue>` |
| State | `['owsLightLowAlarmValue']` |
| Sensors | EDS0067 [W], EDS0068 [W] |
| Notes | Alarms are programmed as signed integers. |
| | |
| | ***Light Low Conditional Search State*** |
| Units | Unknown |
| Range | Unknown |
| XML | `<LightLowConditionalSearchState>` |
| State | `['owsLightLowConditionalSearchState']` |
| Sensors | EDS0067 [W], EDS0068 [W] |
| Notes | None |
| | |
| | ***Loop Time*** |
| Units | Unknown |
| Range | Unknown |
| XML | `<LoopTime>` |
| State | `['owsLoopTime']` |
| Sensors | OWSERVER-ENET, OWSERVER-ENET2, OWServer_v2G-WiFi |
| Notes | The time, in seconds, it takes for the server to cycle through polling all of the devices and receive a response. As more devices are added, each individual device gets read less frequently since only a single device can be read at a time. This value is useful for determining how frequently each sensor gets read. |
| | |
| | ***MAC Address*** |
| Units | Unknown |
| Range | Unknown |
| XML | `<MACAddress>` |
| State | `['owsMACAddress']` |
| Sensors | OWSERVER-ENET, OWSERVER-ENET2, OWServer_v2G-WiFi |
| Notes | None |
| | |
| | ***Name*** |
| Units | Unknown |
| Range | Unknown |
| XML | `<Name>` |
| State | `['owsSensorType']` |
| Sensors | DS18B20 - ("Programmable resolution thermometer")<br>DS18S20 - ("Parasite power thermometer")<br>DS2406 - ("Dual addressable switch plus memory")<br>DS2408 - ("8-Channel Addressable Switch")<br>DS2423 - ("RAM with counters")<br>DS2438 - ("Smart battery monitor")<br>DS2450 - ("Quad A/D Converter")<br>XXXXXX - (Light Sensor)<br>EDS0064 - ("Temperature Sensor")<br>EDS0065 - ("Temperature and Humidity Sensor")<br>EDS0066 - ("Temperature and Barometric Pressure Sensor")<br>EDS0067 - ("Temperature and Light Sensor")<br>EDS0068 - ("Temperature, Humidity, Barometric Pressure and Light Sensor")<br>EDS0070 - ("Vibration Sensor")<br>EDS0071 - ("RTD Interface, 4 wire")<br>EDS0080 - ("Octal 4-20 Milliamp Input")<br>EDS0082 - ("Octal Current Input")<br>EDS0083 - ("Quad 4-20 Milliamp Input")<br>EDS0085 - ("Quad 0-10 Volt Input")<br>EDS0090 - ("Octal Discrete IO") |
| Notes | None |
| | |
| | ***Number Of Channels*** |
| Units | Unknown |
| Range | Unknown |
| XML | `<NumberOfChannels>` |
| State | `['owsNumberOfChannels']` |
| Sensors | DS2406
| Notes | None |
| | |
| | ***PIO Activity Latch State*** |
| Units | Unknown |
| Range | 0 - 255 |
| XML | `<PIOActivityLatchState>` |
| State | `['owsPIOActivityLatchState']` |
| Sensors | DS2408 [W]
| Notes | None |
| | |
| | ***PIO Logic State*** |
| Units | Unknown |
| Range | Unknown |
| XML | `<PIOLogicState>` |
| State | `['owsPIOLogicState']` |
| Sensors | DS2408
| Notes | None |
| | |
| | ***PIO Output Latch State*** |
| Units | Unknown |
| Range | 0 - 255 |
| XML | `<PIOOutputLatchState>` |
| State | `['owsPIOOutputLatchState']` |
| Sensors | DS2408 [W]
| Notes | None |
| | |
| | ***Primary Value*** |
| Units | Unknown |
| Range | Unknown |
| XML | `<PrimaryValue>` |
| State | `['owsPrimaryValue']` |
| Sensors | DS18B20<br>DS18S20<br>DS2406<br>DS2408<br>DS2423<br>DS2438<br>DS2450<br>EDS0064<br>EDS0065<br>EDS0066<br>EDS0067<br>EDS0068<br>EDS0070<br>EDS0071<br>EDS0082<br>EDS0083<br>EDS0085<br>EDS0090
| Notes | None |
| | |
| | ***Poll Count*** |
| Units | Unknown |
| Range | Unknown |
| XML | `<PollCount>` |
| State | `['owsPollCount']` |
| Sensors | OWSERVER-ENET<br>OWSERVER-ENET2<br>OWServer_v2G-WiFi |
| Notes | The number of times the server has cycled through polling all of the connected devices. |
| | |
| | ***Power On Reset*** |
| Units | Boolean |
| Range | 0, 1 |
| XML | `<PowerOnReset>` |
| State | `['owsPowerOnReset']` |
| Sensors | DS2450 [W] |
| Notes | None |
| | |
| | ***Power On Reset Latch*** |
| Units | Boolean |
| Range | 0, 1 |
| XML | `<PowerOnResetLatch>` |
| State | `['owsPowerOnResetLatch']` |
| Sensors | DS2408 [W] |
| Notes | None |
| | |
| | ***Power Source*** |
| Units | Unknown |
| Range | Unknown |
| XML | `<PowerSource>` |
| State | `['owsSensorPowerSource']` |
| Sensors | DS18B20, DS2406 |
| Notes | None |
| | |
| | ***Raw Data*** |
| Units | Unknown |
| Range | Unknown |
| XML | `<RawData>` |
| State | `['owsRawData']` |
| Sensors | DS18B20<br>DS18S20<br>DS2406<br>DS2408<br>DS2423<br>DS2438<br>DS2450<br>EDS0064<br>EDS0065<br>EDS0066<br>EDS0067<br>EDS0068<br>EDS0070<br>EDS0071<br>EDS0080<br>EDS0082<br>EDS0083<br>EDS0085<br>EDS0090
| Notes | None |
| | |
| | ***Relay*** |
| Units | Boolean |
| Range | 0: Off<br>1: On |
| XML | `<Relay>` |
| State | `['owsRelay']` |
| Sensors | EDS0064<br>EDS0065<br>EDS0066<br>EDS0067<br>EDS0068<br>EDS0070<br>EDS0071<br>EDS0080<br>EDS0082<br>EDS0085<br>EDS0090 |
| Notes | The relay is latching; its state￼remains the same, even when power is removed. |
| | |
| | ***Relay Function*** |
| Units | Integer |
| Range | 0: On with alarms, Off with no alarms<br>1: On with alarms, Off with clear alarms command<br>2: On/Off under command<br>3: Always Off |
| XML | `<RelayFunction>` |
| State | `['owsRelayFunction']` |
| Sensors | EDS0064 [W]<br>EDS0065 [W]<br>EDS0066 [W]<br>EDS0067 [W]<br>EDS0068 [W]<br>EDS0070 [W]<br>EDS0071 [W]<br>EDS0080 [W]<br>EDS0082 [W]<br>EDS0085 [W]<br>EDS0090 [W] |
| Notes | None |
| | |
| | ***Relay State*** |
| Units | Boolean |
| Range | 0: Off<br>1: On |
| XML | `<RelayState>` |
| State | `['owsRelayState']` |
| Sensors | EDS0064 [W]<br>EDS0065 [W]<br>EDS0066 [W]<br>EDS0067 [W]<br>EDS0068 [W]<br>EDS0070 [W]<br>EDS0071 [W]<br>EDS0080 [W]<br>EDS0082 [W]<br>EDS0085 [W]<br>EDS0090 [W] |
| Notes | None |
| | |
| | ***Resolution*** |
| Units | Sensor resolution (8 bit, 12 bit) |
| Range | Unknown |
| XML | `<Resolution>` |
| State | `['owsSensorResolution']` |
| Sensors | DS18B20 - 12<br>DS18S20 - Does not support |
| Notes | None |
| | |
| | ***ROM ID*** |
| Units | Unknown |
| Range | Unknown |
| XML | `<ROMId>` |
| State | `['owsSensorRomID']` |
| Sensors | DS18B20<br>DS18S20<br>DS2406<br>DS2408<br>DS2423<br>DS2438<br>DS2450<br>EDS0064<br>EDS0065<br>EDS0066<br>EDS0067<br>EDS0068<br>EDS0070<br>EDS0071<br>EDS0082<br>EDS0080<br>EDS0083<br>EDS0085<br>EDS0090 |
| Notes | Serial number of the sensor's ROM. |
| | |
| | ***RSTZ configuration*** |
| Units | Boolean |
| Range | 0, 1 |
| XML | `<RSTZconfiguration>` |
| State | `['owsRSTZconfiguration']` |
| Sensors | DS2408 [W] |
| Notes | None |
| | |
| | ***RTD Fault*** |
| Units | units? |
| Range | Unknown |
| XML | `<RTDFault>` |
| State | `['owsRTDFault']` |
| Sensors | EDS0071 |
| Notes | None |
| | |
| | ***RTD Fault Conditional Search State*** |
| Units | Unknown |
| Range | Unknown |
| XML | `<RTDFaultConditionalSearchState>` |
| State | `['owsRTDFaultConditionalSearchState']` |
| Sensors | EDS0071 |
| Notes | None |
| | |
| | ***RTD Read Delay*** |
| Units | Integer |
| Range | 0 - 5 ******|
| XML | `<RTDReadDelay>` |
| State | `['owsRTDReadDelay']` |
| Sensors | EDS0071 [W] |
| Notes | None |
| | |
| | ***RTD Resistance High Alarm State*** |
| Units | Boolean |
| Range | 0, 1 |
| XML | `<RTDResistanceHighAlarmState>` |
| State | `['owsRTDResistanceHighAlarmState']` |
| Sensors | EDS0071 |
| Notes | None |
| | |
| | ***RTD Resistance High Alarm Value*** |
| Units | Ohms |
| Range | Unknown |
| XML | `<RTDResistanceHighAlarmValue>` |
| State | `['owsRTDResistanceHighAlarmValue']` |
| Sensors | EDS0071 [W] |
| Notes | Alarms are programmed as signed integers. |
| | |
| | ***RTD Resistance High Conditional Search State*** |
| Units | Unknown |
| Range | Unknown |
| XML | `<RTDResistanceHighConditionalSearchState>` |
| State | `['owsRTDResistanceHighConditionalSearchState']` |
| Sensors | EDS0071 [W] |
| Notes | None |
| | |
| | ***RTD Resistance Low Alarm State*** |
| Units | Boolean |
| Range | 0, 1 |
| XML | `<RTDResistanceLowAlarmState>` |
| State | `['owsRTDResistanceLowAlarmState']` |
| Sensors | EDS0071 | |
| Notes | None |
| | |
| | ***RTD Resistance High Alarm Value*** |
| Units | Ohms |
| Range | Unknown |
| XML | `<RTDResistanceHighAlarmValue>` |
| State | `['owsRTDResistanceHighAlarmValue']` |
| Sensors | EDS0071 [W] |
| Notes | Alarms are programmed as signed integers. |
| | |
| | ***RTD Resistance Low Conditional Search State*** |
| Units | Unknown |
| Range | Unknown |
| XML | `<RTDResistanceLowConditionalSearchState>` |
| State | `['owsRTDResistanceLowConditionalSearchState']` |
| Sensors | EDS0071 [W]
| Notes | None |
| | |
| | ***RTD Ohms*** |
| Units | Ohms |
| Range | Unknown |
| XML | `<RTDOhms>` |
| State | `['owsRTDOhms']` |
| Sensors | EDS0071
| Notes | None |
| | |
| | ***Temperature*** |
| Units | Degrees centigrade |
| Range | Unknown |
| XML | `<Temperature>` |
| State | `['owsTemperature']` |
| Sensors | DS18B20<br>DS18S20<br>DS2438<br>EDS0064<br>EDS0065<br>EDS0066<br>EDS0067<br>EDS0068<br>EDS0071 |
| Notes | None |
| | |
| | ***Temperature High Alarm State*** |
| Units | Boolean |
| Range | 0, 1 |
| XML | `<TemperatureHighAlarmState>` |
| State | `['owsTemperatureHighAlarmState']` |
| Sensors | EDS0064<br>EDS0065<br>EDS0066<br>EDS0067<br>EDS0068<br>EDS0071 |
| Notes | None |
| | |
| | ***Temperature High Alarm Value*** |
| Units | Degrees centigrade |
| Range | Unknown |
| XML | `<TemperatureHighAlarmValue>` |
| State | `['owsTemperatureHighAlarmValue']` |
| Sensors | EDS0064 [W]<br>EDS0065 [W]<br>EDS0066 [W]<br>EDS0067 [W]<br>EDS0068 [W]<br>EDS0071 [W] |
| Notes | Alarms are programmed as signed integers. |
| | |
| | ***Temperature High Conditional Search State*** |
| Units | Unknown |
| Range | Unknown |
| XML | `<TemperatureHighConditionalSearchState>` |
| State | `['TemperatureHighConditionalSearchState']` |
| Sensors | EDS0064 [W]<br>EDS0065 [W]<br>EDS0066 [W]<br>EDS0067 [W]<br>EDS0068 [W]<br>EDS0071 [W] |
| Notes | None |
| | |
| | ***Temperature Low Alarm State*** |
| Units | Boolean |
| Range | 0, 1 |
| XML | `<TemperatureLowAlarmState>` |
| State | `['owsTemperatureLowAlarmState']` |
| Sensors | EDS0064<br>EDS0065<br>EDS0066<br>EDS0067<br>EDS0068<br>EDS0071 |
| Notes | None |
| | |
| | ***Temperature Low Alarm Value*** |
| Units | Degrees centigrade |
| Range | Unknown |
| XML | `<TemperatureLowAlarmValue>` |
| State | `['owsTemperatureLowAlarmValue']` |
| Sensors | EDS0064 [W]<br>EDS0065 [W]<br>EDS0066 [W]<br>EDS0067 [W]<br>EDS0068 [W]<br>EDS0071 [W] |
| Notes | Alarms are programmed as signed integers. |
| | |
| | ***Temperature Low Conditional Search State*** |
| Units | Unknown |
| Range | Unknown |
| XML | `<TemperatureLowConditionalSearchState>` |
| State | `['owsTemperatureLowConditionalSearchState']` |
| Sensors | EDS0064 [W]<br>EDS0065 [W]<br>EDS0066 [W]<br>EDS0067 [W]<br>EDS0068 [W]<br>EDS0071 [W] |
| Notes | None |
| | |
| | ***User Byte 1*** |
| Units | Two bit storage register. |
| Range | Any value that will fit in a two bit register. |
| XML | `<UserByte1>` |
| State | `['owsSensorUserByte1']` |
| Sensors | DS18B20 [W]<br>DS18S20 [W] |
| Notes | None |
| | |
| | ***User Byte 2*** |
| Units | Two bit storage register. |
| Range | Any value that will fit in a two bit register. |
| XML | `<UserByte2>` |
| State | `['owsSensorUserByte2']` |
| Sensors | DS18B20 [W]<br>DS18S20 [W] |
| Notes | None |
| | |
| | ***0 to 10 Volt Input High Alarm State (1-4) or (1-8)*** |
| Units | Boolean |
| Range | 0, 1 |
| XML | `<v0to10VoltInput1HighAlarmState>`<br>`<v0to10VoltInput2HighAlarmState>`<br>`<v0to10VoltInput3HighAlarmState>`<br>`<v0to10VoltInput4HighAlarmState>`<br>`<v0to10VoltInput5HighAlarmState>`<br>`<v0to10VoltInput6HighAlarmState>`<br>`<v0to10VoltInput7HighAlarmState>`<br>`<v0to10VoltInput8HighAlarmState>` |
| State | `['owsv0to10VoltInput1HighAlarmState']` (1-8) (1-4)<br>`['owsv0to10VoltInput2HighAlarmState']` (1-8) (1-4)<br>`['owsv0to10VoltInput3HighAlarmState']` (1-8) (1-4)<br>`['owsv0to10VoltInput4HighAlarmState']` (1-8) (1-4)<br>`['owsv0to10VoltInput5HighAlarmState']` (1-8)<br>`['owsv0to10VoltInput6HighAlarmState']` (1-8)<br>`['owsv0to10VoltInput7HighAlarmState']` (1-8)<br>`['owsv0to10VoltInput8HighAlarmState']` (1-8)
| Sensors | EDS0082<br>EDS0085 |
| Notes | None |
| | |
| | ***0 to 10 Volt Input High Alarm Value (1-4) or (1-8)*** |
| Units | Unknown |
| Range | Unknown |
| XML | `<v0to10VoltInput1HighAlarmValue>`<br>`<v0to10VoltInput2HighAlarmValue>`<br>`<v0to10VoltInput3HighAlarmValue>`<br>`<v0to10VoltInput4HighAlarmValue>`<br>`<v0to10VoltInput5HighAlarmValue>`<br>`<v0to10VoltInput6HighAlarmValue>`<br>`<v0to10VoltInput7HighAlarmValue>`<br>`<v0to10VoltInput8HighAlarmValue>` |
| State | `['owsv0to10VoltInput1HighAlarmValue']` (1-8) (1-4)<br>`['owsv0to10VoltInput2HighAlarmValue']` (1-8) (1-4)<br>`['owsv0to10VoltInput3HighAlarmValue']` (1-8) (1-4)<br>`['owsv0to10VoltInput4HighAlarmValue']` (1-8) (1-4)<br>`['owsv0to10VoltInput5HighAlarmValue']` (1-8)<br>`['owsv0to10VoltInput6HighAlarmValue']` (1-8)<br>`['owsv0to10VoltInput7HighAlarmValue']` (1-8)<br>`['owsv0to10VoltInput8HighAlarmValue']` (1-8)
| Sensors | EDS0082 [W], EDS0085 [W] |
| Notes | Alarms are programmed as signed integers. |
| | |
| | ***0 to 10 Volt Input High Conditional Search State (1-4) or (1-8)*** |
| Units | Volts |
| Range | Unknown |
| XML | `<v0to10VoltInput1HighConditionalSearchState>`<br>`<v0to10VoltInput2HighConditionalSearchState>`<br>`<v0to10VoltInput3HighConditionalSearchState>`<br>`<v0to10VoltInput4HighConditionalSearchState>`<br>`<v0to10VoltInput5HighConditionalSearchState>`<br>`<v0to10VoltInput6HighConditionalSearchState>`<br>`<v0to10VoltInput7HighConditionalSearchState>`<br>`<v0to10VoltInput8HighConditionalSearchState>`
| State | `['owsv0to10VoltInput1HighConditionalSearchState']` (1-8) (1-4)<br>`['owsv0to10VoltInput2HighConditionalSearchState']` (1-8) (1-4)<br>`['owsv0to10VoltInput3HighConditionalSearchState']` (1-8) (1-4)<br>`['owsv0to10VoltInput4HighConditionalSearchState']` (1-8) (1-4)<br>`['owsv0to10VoltInput5HighConditionalSearchState']` (1-8)<br>`['owsv0to10VoltInput6HighConditionalSearchState']` (1-8)<br>`['owsv0to10VoltInput7HighConditionalSearchState']` (1-8)<br>`['owsv0to10VoltInput8HighConditionalSearchState']` (1-8)
| Sensors | EDS0082 [W], EDS0085 [W] |
| Notes | None |
| | |
| | ***0 to 10 Volt Input Low Alarm State (1-4) or (1-8)*** |
| Units | Boolean |
| Range | 0 ,1 |
| XML | `<v0to10VoltInput1LowAlarmState>`<br>`<v0to10VoltInput2LowAlarmState>`<br>`<v0to10VoltInput3LowAlarmState>`<br>`<v0to10VoltInput4LowAlarmState>`<br>`<v0to10VoltInput5LowAlarmState>`<br>`<v0to10VoltInput6LowAlarmState>`<br>`<v0to10VoltInput7LowAlarmState>`<br>`<v0to10VoltInput8LowAlarmState>`
| State | `['owsv0to10VoltInput1LowAlarmState']` (1-8) (1-4)<br>`['owsv0to10VoltInput2LowAlarmState']` (1-8) (1-4)<br>`['owsv0to10VoltInput3LowAlarmState']` (1-8) (1-4)<br>`['owsv0to10VoltInput4LowAlarmState']` (1-8) (1-4)<br>`['owsv0to10VoltInput5LowAlarmState']` (1-8)<br>`['owsv0to10VoltInput6LowAlarmState']` (1-8)<br>`['owsv0to10VoltInput7LowAlarmState']` (1-8)<br>`['owsv0to10VoltInput8LowAlarmState']` (1-8)
| Sensors | EDS0082, EDS0085 |
| Notes | None |
| | |
| | ***0 to 10 Volt Input Low Alarm Value (1-4) or (1-8)*** |
| Units | Volts |
| Range | Unknown |
| XML | `<v0to10VoltInput1LowAlarmValue>`<br>`<v0to10VoltInput2LowAlarmValue>`<br>`<v0to10VoltInput3LowAlarmValue>`<br>`<v0to10VoltInput4LowAlarmValue>`<br>`<v0to10VoltInput5LowAlarmValue>`<br>`<v0to10VoltInput6LowAlarmValue>`<br>`<v0to10VoltInput7LowAlarmValue>`<br>`<v0to10VoltInput8LowAlarmValue>` |
| State | `['owsv0to10VoltInput1LowAlarmValue']` (1-8) (1-4)<br>`['owsv0to10VoltInput2LowAlarmValue']` (1-8) (1-4)<br>`['owsv0to10VoltInput3LowAlarmValue']` (1-8) (1-4)<br>`['owsv0to10VoltInput4LowAlarmValue']` (1-8) (1-4)<br>`['owsv0to10VoltInput5LowAlarmValue']` (1-8)<br>`['owsv0to10VoltInput6LowAlarmValue']` (1-8)<br>`['owsv0to10VoltInput7LowAlarmValue']` (1-8)<br>`['owsv0to10VoltInput8LowAlarmValue']` (1-8)
| Sensors | EDS0082 [W], EDS0085 [W] |
| Notes | Alarms are programmed as signed integers. |
| | |
| | ***0 to 10 Volt Input Low Conditional Search State (1-4) or (1-8)*** |
| Units | Volts |
| Range | Unknown |
| XML | `<v0to10VoltInput1LowConditionalSearchState>`<br>`<v0to10VoltInput2LowConditionalSearchState>`<br>`<v0to10VoltInput3LowConditionalSearchState>`<br>`<v0to10VoltInput4LowConditionalSearchState>`<br>`<v0to10VoltInput5LowConditionalSearchState>`<br>`<v0to10VoltInput6LowConditionalSearchState>`<br>`<v0to10VoltInput7LowConditionalSearchState>`<br>`<v0to10VoltInput8LowConditionalSearchState>` |
| State | `['owsv0to10VoltInput1LowConditionalSearchState']` (1-8) (1-4)<br>`['owsv0to10VoltInput2LowConditionalSearchState']` (1-8) (1-4)<br>`['owsv0to10VoltInput3LowConditionalSearchState']` (1-8) (1-4)<br>`['owsv0to10VoltInput4LowConditionalSearchState']` (1-8) (1-4)<br>`['owsv0to10VoltInput5LowConditionalSearchState']` (1-8)<br>`['owsv0to10VoltInput6LowConditionalSearchState']` (1-8)<br>`['owsv0to10VoltInput7LowConditionalSearchState']` (1-8)<br>`['owsv0to10VoltInput8LowConditionalSearchState']` (1-8)
| Sensors | EDS0082 [W], EDS0085 [W] |
| Notes | None |
| | |
| | ***0 to 10 Volt Input Instant (1-4) or (1-8)*** |
| Units | Volts |
| Range | Unknown |
| XML | `<v0to10VoltInput1Instant>`<br>`<v0to10VoltInput2Instant>`<br>`<v0to10VoltInput3Instant>`<br>`<v0to10VoltInput4Instant>`<br>`<v0to10VoltInput5Instant>`<br>`<v0to10VoltInput6Instant>`<br>`<v0to10VoltInput7Instant>`<br>`<v0to10VoltInput8Instant>` |
| State | `['owsv0to10VoltInput1Instant']` (1-8) (1-4)<br>`['owsv0to10VoltInput2Instant']` (1-8) (1-4)<br>`['owsv0to10VoltInput3Instant']` (1-8) (1-4)<br>`['owsv0to10VoltInput4Instant']` (1-8) (1-4)<br>`['owsv0to10VoltInput5Instant']` (1-8)<br>`['owsv0to10VoltInput6Instant']` (1-8)<br>`['owsv0to10VoltInput7Instant']` (1-8)<br>`['owsv0to10VoltInput8Instant']` (1-8)
| Sensors | EDS0082, EDS0085 |
| Notes | None |
| | |
| | ***0 to 10 Volt Input Maximum (1-4) or (1-8)*** |
| Units | Volts |
| Range | Unknown |
| XML | `<v0to10VoltInput1Maximum>`<br>`<v0to10VoltInput2Maximum>`<br>`<v0to10VoltInput3Maximum>`<br>`<v0to10VoltInput4Maximum>`<br>`<v0to10VoltInput5Maximum>`<br>`<v0to10VoltInput6Maximum>`<br>`<v0to10VoltInput7Maximum>`<br>`<v0to10VoltInput8Maximum>` |
| State | `['owsv0to10VoltInput1Maximum']` (1-8) (1-4)<br>`['owsv0to10VoltInput2Maximum']` (1-8) (1-4)<br>`['owsv0to10VoltInput3Maximum']` (1-8) (1-4)<br>`['owsv0to10VoltInput4Maximum']` (1-8) (1-4)<br>`['owsv0to10VoltInput5Maximum']` (1-8)<br>`['owsv0to10VoltInput6Maximum']` (1-8)<br>`['owsv0to10VoltInput7Maximum']` (1-8)<br>`['owsv0to10VoltInput8Maximum']` (1-8)
| Sensors | EDS0082, EDS0085 |
| Notes | None |
| | |
| | ***0 to 10 Volt Input Minimum (1-4) or (1-8)*** |
| Units | Volts |
| Range | Unknown |
| XML | `<v0to10VoltInput1Minimum>`<br>`<v0to10VoltInput2Minimum>`<br>`<v0to10VoltInput3Minimum>`<br>`<v0to10VoltInput4Minimum>`<br>`<v0to10VoltInput5Minimum>`<br>`<v0to10VoltInput6Minimum>`<br>`<v0to10VoltInput7Minimum>`<br>`<v0to10VoltInput8Minimum>` |
| State | `['owsv0to10VoltInput1Minimum']` (1-8) (1-4)<br>`['owsv0to10VoltInput2Minimum']` (1-8) (1-4)<br>`['owsv0to10VoltInput3Minimum']` (1-8) (1-4)<br>`['owsv0to10VoltInput4Minimum']` (1-8) (1-4)<br>`['owsv0to10VoltInput5Minimum']` (1-8)<br>`['owsv0to10VoltInput6Minimum']` (1-8)<br>`['owsv0to10VoltInput7Minimum']` (1-8)<br>`['owsv0to10VoltInput8Minimum']` (1-8)
| Sensors | EDS0082, EDS0085 |
| Notes | None |
| | |
| | ***4 to 20 Milliamp High Alarm State (1-4) or (1-8)*** |
| Units | Boolean |
| Range | 0, 1 |
| XML | `<v4to20mAInput1HighAlarmState>` (1-8) (1-4)<br>`<v4to20mAInput2HighAlarmState>` (1-8) (1-4)<br>`<v4to20mAInput3HighAlarmState>` (1-8) (1-4)<br>`<v4to20mAInput4HighAlarmState>` (1-8) (1-4)<br>`<v4to20mAInput5HighAlarmState>` (1-8)<br>`<v4to20mAInput6HighAlarmState>` (1-8)<br>`<v4to20mAInput7HighAlarmState>` (1-8)<br>`<v4to20mAInput8HighAlarmState>` (1-8)
| Sensors | EDS0080 (1-8), EDS0083 (1-4) |
| Notes | None |
| | |
| | ***4 to 20 Milliamp High Alarm Value (1-4) or (1-8)*** |
| Units | Milliamps |
| Range | Unknown |
| XML | `<v4to20mAInput1HighAlarmValue>` (1-8) (1-4)<br>`<v4to20mAInput2HighAlarmValue>` (1-8) (1-4)<br>`<v4to20mAInput3HighAlarmValue>` (1-8) (1-4)<br>`<v4to20mAInput4HighAlarmValue>` (1-8) (1-4)<br>`<v4to20mAInput5HighAlarmValue>` (1-8)<br>`<v4to20mAInput6HighAlarmValue>` (1-8)<br>`<v4to20mAInput7HighAlarmValue>` (1-8)<br>`<v4to20mAInput8HighAlarmValue>` (1-8)
| Sensors | EDS0080 (1-8), EDS0083 (1-4) |
| Notes | Alarms are programmed as signed integers. |
| | |
| | ***4 to 20 Milliamp High Conditional Search State (1-4) or (1-8)*** |
| Units | Milliamps |
| Range | Unknown |
| XML | `<v4to20mAInput1HighConditionalSearchState>` (1-8) (1-4)<br>`<v4to20mAInput2HighConditionalSearchState>` (1-8) (1-4)<br>`<v4to20mAInput3HighConditionalSearchState>` (1-8) (1-4)<br>`<v4to20mAInput4HighConditionalSearchState>` (1-8) (1-4)<br>`<v4to20mAInput5HighConditionalSearchState>` (1-8)<br>`<v4to20mAInput6HighConditionalSearchState>` (1-8)<br>`<v4to20mAInput7HighConditionalSearchState>` (1-8)<br>`<v4to20mAInput8HighConditionalSearchState>` (1-8)
| Sensors | EDS0080 [W] (1-8), EDS0083 [W] (1-4) |
| Notes | None |
| | |
| | ***4 to 20 Milliamp Input Instant (1-4) or (1-8)*** |
| Units | Milliamps |
| Range | Unknown |
| XML | `<v4to20mAInput1Instant>` (1-8) (1-4)<br>`<v4to20mAInput2Instant>` (1-8) (1-4)<br>`<v4to20mAInput3Instant>` (1-8) (1-4)<br>`<v4to20mAInput4Instant>` (1-8) (1-4)<br>`<v4to20mAInput5Instant>` (1-8)<br>`<v4to20mAInput6Instant>` (1-8)<br>`<v4to20mAInput7Instant>` (1-8)<br>`<v4to20mAInput8Instant>` (1-8)
| Sensors | EDS0080 (1-8), EDS0083 (1-4) |
| Notes | None |
| | |
| | ***4 to 20 Milliamp Low Alarm State (1-4) or (1-8)*** |
| Units | Boolean |
| Range | 0, 1 |
| XML | `<v4to20mAInput1LowAlarmState>` (1-8) (1-4)<br>`<v4to20mAInput2LowAlarmState>` (1-8) (1-4)<br>`<v4to20mAInput3LowAlarmState>` (1-8) (1-4)<br>`<v4to20mAInput4LowAlarmState>` (1-8) (1-4)<br>`<v4to20mAInput5LowAlarmState>` (1-8)<br>`<v4to20mAInput6LowAlarmState>` (1-8)<br>`<v4to20mAInput7LowAlarmState>` (1-8)<br>`<v4to20mAInput8LowAlarmState>` (1-8)
| Sensors | EDS0080 (1-8), EDS0083 (1-4) |
| Notes | None |
| | |
| | ***4 to 20 Milliamp Low Alarm Value (1-4) or (1-8)*** |
| Units | Milliamps |
| Range | Unknown |
| XML | `<v4to20mAInput1LowAlarmValue>` (1-8) (1-4)<br>`<v4to20mAInput2LowAlarmValue>` (1-8) (1-4)<br>`<v4to20mAInput3LowAlarmValue>` (1-8) (1-4)<br>`<v4to20mAInput4LowAlarmValue>` (1-8) (1-4)<br>`<v4to20mAInput5LowAlarmValue>` (1-8)<br>`<v4to20mAInput6LowAlarmValue>` (1-8)<br>`<v4to20mAInput7LowAlarmValue>` (1-8)<br>`<v4to20mAInput8LowAlarmValue>` (1-8)
| Sensors | EDS0080 (1-8) [W], EDS0083 (1-4) [W] |
| Notes | Alarms are programmed as signed integers. |
| | |
| | ***4 to 20 Milliamp Low Conditional Search State (1-4) or (1-8)*** |
| Units | Milliamps |
| Range | Unknown |
| XML | `<v4to20mAInput1LowConditionalSearchState>` (1-8) (1-4)<br>`<v4to20mAInput2LowConditionalSearchState>` (1-8) (1-4)<br>`<v4to20mAInput3LowConditionalSearchState>` (1-8) (1-4)<br>`<v4to20mAInput4LowConditionalSearchState>` (1-8) (1-4)<br>`<v4to20mAInput5LowConditionalSearchState>` (1-8)<br>`<v4to20mAInput6LowConditionalSearchState>` (1-8)<br>`<v4to20mAInput7LowConditionalSearchState>` (1-8)<br>`<v4to20mAInput8LowConditionalSearchState>` (1-8)
| Sensors | EDS0080 [W] (1-8), EDS0083 [W] (1-4) |
| Notes | None |
| | |
| | ***4 to 20 Milliamp Input Maximum (1-4) or (1-8)*** |
| Units | Milliamps |
| Range | Unknown |
| XML | `<v4to20mAInput1Maximum>` (1-8) (1-4)<br>`<v4to20mAInput2Maximum>` (1-8) (1-4)<br>`<v4to20mAInput3Maximum>` (1-8) (1-4)<br>`<v4to20mAInput4Maximum>` (1-8) (1-4)<br>`<v4to20mAInput5Maximum>` (1-8)<br>`<v4to20mAInput6Maximum>` (1-8)<br>`<v4to20mAInput7Maximum>` (1-8)<br>`<v4to20mAInput8Maximum>` (1-8)
| Sensors | EDS0080 (1-8), EDS0083 (1-4) |
| Notes | None |
| | |
| | ***4 to 20 Milliamp Input Minimum (1-4) or (1-8)*** |
| Units | Milliamps |
| Range | Unknown |
| XML | `<v4to20mAInput1Minimum>` (1-8) (1-4)<br>`<v4to20mAInput2Minimum>` (1-8) (1-4)<br>`<v4to20mAInput3Minimum>` (1-8) (1-4)<br>`<v4to20mAInput4Minimum>` (1-8) (1-4)<br>`<v4to20mAInput5Minimum>` (1-8)<br>`<v4to20mAInput6Minimum>` (1-8)<br>`<v4to20mAInput7Minimum>` (1-8)<br>`<v4to20mAInput8Minimum>` (1-8)
| Sensors | EDS0080 (1-8), EDS0083 (1-4) |
| Notes | None |
| | |
| | ***Vad*** |
| Units | Millivolts |
| Range | Unknown |
| XML | `<Vad>` |
| State | `['owsVad']` |
| Sensors | DS2438 |
| Notes | None |
| | |
| | ***VCC Control*** |
| Units | Unknown |
| Range | Unknown |
| XML | `<VCCControl>` |
| State | `['owsVCCControl']` |
| Sensors | DS2450 [W]
| Notes | None |
| | |
| | ***Vcc Power Status*** |
| Units | Unknown |
| Range | Unknown |
| XML | `<VccPowerStatus>` |
| State | `['owsVccPowerStatus']` |
| Sensors | DS2408 |
| Notes | None |
| | |
| | ***Vdd*** |
| Units | Volts |
| Range | Unknown |
| XML | `<Vdd>` |
| State | `['owsVdd']` |
| Sensors | DS2438 |
| Notes | None |
| | |
| | ***Version*** |
| Units | Unknown |
| Range | Unknown |
| XML | `<Version>` |
| State | `['owsVersion']` |
| Sensors | EDS0064, EDS0065, EDS0066, EDS0067, EDS0068, EDS0070, EDS0071, EDS0080, EDS0082, EDS0085, EDS0090 |
| Notes | None |
| | |
| | ***Vibration High Alarm State*** |
| Units | Boolean |
| Range | 0, 1 |
| XML | `<VibrationHighAlarmState>` |
| State | `['owsVibrationHighAlarmState']` |
| Sensors | EDS0070 |
| Notes | None |
| | |
| | ***Vibration High Alarm Value*** |
| Units | Relative Vibration Level |
| Range | Min: 0 Max: 1023 | 
| XML | `<VibrationHighAlarmValue>` |
| State | `['owsVibrationHighAlarmValue']` |
| Sensors | EDS0070 |
| Notes | Alarms are programmed as signed integers. |
| | |
| | ***Vibration High Conditional Search State*** |
| Units | units? |
| Range | Unknown |
| XML | `<VibrationHighConditionalSearchState>` |
| State | `['owsVibrationHighConditionalSearchState']` |
| Sensors | EDS0070 [W] |
| Notes | None |
| | |
| | ***Vibration Instant*** |
| Units | Relative Vibration Level |
| Range | Min: 0 Max: 1023|
| XML | `<VibrationInstant>` |
| State | `['owsVibrationInstant']` |
| Sensors | EDS0070 |
| Notes | None |
| | |
| | ***Vibration Low Alarm State*** |
| Units | Boolean |
| Range | 0, 1 |
| XML | `<VibrationLowAlarmState>` |
| State | `['owsVibrationLowAlarmState']` |
| Sensors | EDS0070 |
| Notes | None |
| | |
| | ***Vibration Low Alarm Value*** |
| Units | Relative Vibration Level |
| Range | Min: 0 Max: 1023 |
| XML | `<VibrationLowAlarmValue>` |
| State | `['owsVibrationLowAlarmValue']` |
| Sensors | EDS0070 |
| Notes | Alarms are programmed as signed integers. |
| | |
| | ***Vibration Low Conditional Search State*** |
| Units | units? |
| Range | Unknown |
| XML | `<VibrationLowConditionalSearchState>` |
| State | `['owsVibrationLowConditionalSearchState']` |
| Sensors | EDS0070 [W] |
| Notes | None |
| | |
| | ***Vibration Maximum*** |
| Units | Relative Vibration Level |
| Range | Min: 0 Max: 1023|
| XML | `<VibrationMaximum>` |
| State | `['owsVibrationMaximum']` |
| Sensors | EDS0070 |
| Notes | None |
| | |
| | ***Vibration Minimum*** |
| Units | Relative Vibration Level |
| Range | Min: 0 Max: 1023|
| XML | `<VibrationMinimum>` |
| State | `['owsVibrationMinimum']` |
| Sensors | EDS0070 |
| Notes | None |
| | |
| | ***Vibration Peak*** |
| Units | Relative Vibration Level |
| Range | Min: 0 Max: 1023|
| XML | `<VibrationPeak>` |
| State | `['owsVibrationPeak']` |
| Sensors | EDS0070 |
| Notes | None |
| | |
| | ***Vsense*** |
| Units | Millivolts |
| Range | Unknown |
| XML | `<Vsense>` |
| State | `['owsVsense']` |
| Sensors | DS2438 |
| Notes | None |
| | |
| | ***Voltage Channel (1-3)*** |
| Units | Unknown |
| Range | Unknown |
| XML | `<VoltageChannel1>`<br>`<VoltageChannel2>`<br>`<VoltageChannel3>` |
| State | `['owsVoltageChannel1']`<br>`['owsVoltageChannel2']`<br>`['owsVoltageChannel3']` |
| Sensors | OWSERVER-ENET2, OWServer_v2G-WiFi |
| Notes | None |
| | |
| | ***Voltage Power*** |
| Units | Volts |
| Range | Unknown |
| XML | `<VoltagePower>` |
| State | `['owsVoltagePower']` |
| Sensors | OWSERVER-ENET2, OWServer_v2G-WiFi |
| Notes | The voltage of the power supply |

- ***HA7Net:***  
Under development.
