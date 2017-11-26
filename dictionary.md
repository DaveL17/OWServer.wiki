Read URL: `http://IP-ADDRESS/details.xml`  
Write URL: `http://IP-ADDRESS/devices.htm?rom=ROM-ID-NUMBER&variable=VARIABLE-NAME&value=VALUE-TO-WRITE`
   
`ROM` — the ROM ID of the device to modify, alpha characters must be upper case  
`VARIABLE` — the name of the variable to modify. The name is the same as the XML field name, only XML 
fields with attributes of ‘Writable=”True”’ may be written, (e.g., | XML | `<UserByte....)`  
`VALUE` — the new decimal value to write to the 1-Wire device

#### Key:| *Name (units if applicable)* |
| XML | `<VariableName>`  
| State | `['OWServer state name']`  
  Sensors and /or devices supporting variable.  [W if writable]


|   |    |
|---:|:---|
| *Activity Latch A* |
| XML | `<ActivityLatch_A>` |
| State | `['owsActivityLatch_A']` |  
| Sensors | DS2406 |
| Notes: | |
| *Activity Latch B* |  
| XML | `<ActivityLatch_B>` |  
| State | `['owsActivityLatch_B']` |  
| Sensors | DS2406 |
| Notes: | |
| *Activity Latch Reset* |
| XML | `<ActivityLatchReset>` |
| State | `['owsActivityLatchReset']` |
| Sensors | DS2406 [W] |
| Notes: | |
| *Barometric Pressure* | (Hg) |
| XML | `<BarometricPressureHg>` |
| State | `['owsBarometricPressureHg']` |
| Sensors | EDS0066, EDS0068 |
| Notes: | |
| *Barometric Pressure High Alarm State* | (Hg) |
| XML | `<BarometricPressureHgHighAlarmState>` |
| State | `['owsBarometricPressureHgHighAlarmState']` |
| Sensors | EDS0066, EDS0068 |
| Notes: | |
| *Barometric Pressure High Alarm Value* | (Hg) |
| XML | `<BarometricPressureHgHighAlarmValue>` |
| State | `['owsBarometricPressureHgHighAlarmValue']` |
| Sensors | EDS0066 [W], EDS0068 [W] |
| Notes: | Alarms are programmed as signed integers. |
| *Barometric Pressure High Conditional Search State* | (Hg) |
| XML | `<BarometricPressureHgHighConditionalSearchState>` |  
| State | `['owsBarometricPressureHgHighConditionalSearchState']` |  
| Sensors | EDS0066 [W], EDS0068 [W]  |
| Notes: | |
| *Barometric Pressure Low Alarm State* | (Hg) |  
| XML | `<BarometricPressureHgLowAlarmState>` |  
| State | `['owsBarometricPressureHgLowAlarmState']` |  
| Sensors | EDS0066, EDS0068 |
| Notes: | |
| *Barometric Pressure Low Alarm Value* | (Hg) |  
| XML | `<BarometricPressureHgLowAlarmValue>` |  
| State | `['owsBarometricPressureHgLowAlarmValue']` |  
| Sensors | EDS0066 [W], EDS0068 [W] |  
| Notes: | Alarms are programmed as signed integers. |  
| *Barometric Pressure Low Conditional Search State* | (Hg) |  
| XML | `<BarometricPressureHgLowConditionalSearchState>` | 
| State | `['owsBarometricPressureHgLowConditionalSearchState']` |  
| Sensors | EDS0066 [W], EDS0068 [W] |  
| Notes: | |
| *Barometric Pressure (Mb)* ||
| XML | `<BarometricPressureMb>`  |
| State | `['owsBarometricPressureMb']`  |
| Sensors | EDS0066, EDS0068 |
| Notes: | |
| *Barometric Pressure High Alarm State (Mb)* ||
| XML | `<BarometricPressureMbHighAlarmState>`  |
| State | `['owsBarometricPressureMbHighAlarmState']`  |
| Sensors | EDS0066, EDS0068 |
| Notes: | |
| *Barometric Pressure High Alarm Value (Mb)* ||
| XML | `<BarometricPressureMbHighAlarmValue>`  |
| State | `['owsBarometricPressureMbHighAlarmValue']`  |
| Sensors | EDS0066 [W], EDS0068 [W]  |
| Notes: |Alarms are programmed as signed integers.  |
| *Barometric Pressure High Conditional Search State (Mb)* ||
| XML | `<BarometricPressureMbHighConditionalSearchState>`  |
| State | `['owsBarometricPressureMbHighConditionalSearchState']`  |
| Sensors | EDS0066 [W], EDS0068 [W]  |
| Notes: | |
| *Barometric Pressure Low Alarm State (Mb)* ||
| XML | `<BarometricPressureMbLowAlarmState>`  |
| State | `['owsBarometricPressureMbLowAlarmState']`  |
| Sensors | EDS0066, EDS0068|
| Notes: | |
| *Barometric Pressure Low Alarm Value (Mb)* ||
| Notes: | Alarms are programmed as signed integers.  |
| XML | `<BarometricPressureMbLowAlarmValue>`  |
| State | `['owsBarometricPressureMbLowAlarmValue']`  |
| Sensors | EDS0066 [W], EDS0068 [W]  
| Notes: | |
| *Barometric Pressure Low Conditional Search State* |
| XML | `<BarometricPressureMbLowConditionalSearchState>`  |
| State | `['owsBarometricPressureMbLowConditionalSearchState']`  |
| Sensors | EDS0066 [W], EDS0068 [W]  |
| Notes: | |
| *Calibration Key* |
| XML | `<CalibrationKey>`  
| State | `['owsCalibrationKey']`  
| Sensors | EDS0071 [W]  
| Notes: | |
| *Calibration Value* |
| XML | `<CalibrationValue>`  
| State | `['owsCalibrationValue']`  
| Sensors | EDS0071
| Notes: | |
| *Channel* |
| XML | `<Channel>`  
| State | `['owsChannel']`  
| Sensors | DS18B20, DS2406, DS2423, DS2450, EDS0064, EDS0065, EDS0066, EDS0067, EDS0068, EDS0070, EDS0071, EDS0080, EDS0082, EDS0083, EDS0085, EDS0090  |
| Notes: | The channel location of the sensor (i.e., 1, 2, or 3).<br>(Applies only when connected to  OW-SERVER-ENET2, OW-SERVER-WiFi-2G.) |  
| Notes: | |
| *Channel Conversion Value (A-D) (Volts)* |  
| XML | `<ChannelAConversionValue>`<br>`<ChannelBConversionValue>`<br>`<ChannelCConversionValue>`<br>`<ChannelDConversionValue>`  |
| State | `['owsChannelAConversionValue']`<br>`['owsChannelBConversionValue']`<br>`['owsChannelCConversionValue']`<br>`['owsChannelDConversionValue']` |  
| Sensors |  DS2450 |
| Notes: | |
| *Channel Conversion Range (A-D)* |
| XML | `<ChannelAConversionRange>`<br>`<ChannelBConversionRange>`<br>`<ChannelCConversionRange>`<br>`<ChannelDConversionRange>`  
| State | `['owsChannelAConversionRange']`<br>`['owsChannelBConversionRange']`<br>`['owsChannelCConversionRange']`<br>`['owsChannelDConversionRange']`  
| Sensors |  DS2450 [W] |  
| Notes: | |
| *Channel Conversion Resolution (A-D) (Bits)* |  
| XML | `<ChannelAConversionResolution>`<br>`<ChannelBConversionResolution>`<br>`<ChannelCConversionResolution>`<br>`<ChannelDConversionResolution>`  
| State | `['owsChannelAConversionResolution']`<br>`['owsChannelBConversionResolution']`<br>`['owsChannelCConversionResolution']`<br>`['owsChannelDConversionResolution']`  
| Sensors | DS2450 [W] |  
| Notes: | |
| *Channel Output Control (A-D)* |
| XML | `<ChannelAOutputControl>`  
| State | `['owsChannelAOutputControl']`  
| XML | `<ChannelBOutputControl>`  
| State | `['owsChannelBOutputControl']`  
| XML | `<ChannelCOutputControl>`  
| State | `['owsChannelCOutputControl']`  
| XML | `<ChannelDOutputControl>`  
| State | `['owsChannelDOutputControl']`  
| Sensors | DS2450 [W] |  
| Notes: | |
| *Channel Output Enable (A-D)* |
| XML | `<ChannelAOutputEnable>`  
| State | `['owsChannelAOutputEnable']`  
| XML | `<ChannelAOutputEnable>`  
| State | `['owsChannelBOutputEnable']`  
| XML | `<ChannelAOutputEnable>`  
| State | `['owsChannelCOutputEnable']`  
| XML | `<ChannelAOutputEnable>`  
| State | `['owsChannelDOutputEnable']`  
| Sensors | DS2450 [W] |  
| Notes: | |
| *Clear Alarms* |
| XML | `<ClearAlarms>`  
| State | `['owsClearAlarms']`  
| Sensors |  EDS0064 [W], EDS0065 [W], EDS0066 [W], EDS0067 [W], EDS0068 [W], EDS0070 [W], EDS0071 [W], EDS0080 [W], EDS0082 [W], EDS0085 [W], EDS0090 [W] |  
| Notes: | Alarm bits can only be cleared by sending the clear alarms command, which clears all alarm bits. No provision is made to clear individually selected alarm bits. |  
| *Conversion Counter* |
| XML | `<ConversionCounter>`  
| State | `['owsConversionCounter']`  
| Sensors |  EDS0071 |
| Notes: | |
| *Counter* |
| XML | `<Counter>`  
| State | `['owsCounter']`  
| Sensors | EDS0070, EDS0071, EDS0080, EDS0082, EDS0085, EDS0090 |
| Notes: | |
| *Counter A* |
| XML | `<CounterA>`  
| State | `['owsCounterA']`  
| Ssensors |  DS2423 |
| Notes: | |
| *Counter B* |
| XML | `<CounterB>`  
| State | `['owsCounterB']`  
| Sensors | DS2423 |
| Notes: | |
| *Counter 1* |
| XML | `<Counter1>` |
| State | `['owsCounter1']` |  
| Sensors | EDS0064, EDS0065, EDS0066, EDS0067, EDS0068 |  
| Notes: | These counters are set to zero at power up, and increment approximately once per second. |  
| Notes: | |
| *Counter 2* |
| XML | `<Counter2>`  |
| State | `['owsCounter2']` |  
| Sensors | EDS0064, EDS0065, EDS0066, EDS0067, EDS0068 |
| Notes: | These counters are set to zero at power up, and increment approximately once per second. |  
| *Data Errors* |
| XML | `<DataErrors>` |  
| State | `['owsDataErrors']` |  
| Sensors: | OWSERVER-ENET |
| Notes: | |
| *Data Errors Channels (1-3)* |
| XML | `<DataErrorsChannel1>`<br>`<DataErrorsChannel2>`<br>`<DataErrorsChannel3>` |
| State | `['owsDataErrorsChannel1']`<br>`['owsDataErrorsChannel2']`<br>`['owsDataErrorsChannel3']` |  
| Sensors: | OWSERVER-ENET2, OWServer_v2G-WiFi |
| Notes: | |
| *Date / Time* |
| XML | `<DateTime>` |
| State | `['owsDateTime']` |
| Sensors: |  OWSERVER-ENET<br>OWSERVER-ENET2<br>OWServer_v2G-WiFi |
| Notes: | Date and Time are not available in all firmware versions. Therefore, we can't use this as a valid value for all installations. |
| *Device Name* |
| XML | `<DeviceName>` |
| State | `['owsDeviceName']`  
  OWSERVER-ENET  
  OWSERVER-ENET2  
  OWServer_v2G-WiFi
| Notes: | |
| *Devices Connected* |
| XML | `<DevicesConnected>`  
| State | `['owsDevicesConnected']`  
  OWSERVER-ENET  
  OWSERVER-ENET2
| Notes: | |
| *Devices Connected Channel (1-3)* |
| XML | `<DevicesConnectedChannel1>`<br>`<DevicesConnectedChannel2>`<br>`<DevicesConnectedChannel3>`  
| State | `['owsDevicesConnectedChannel1']`<br>`['owsDevicesConnectedChannel2']`<br>`['owsDevicesConnectedChannel3']`  
  OWSERVER-ENET2  
  OWServer_v2G-WiFi
The Total number of devices connected to the EDS Server.  
| Notes: | |
| *Dew Point (Degrees centigrade)* |  
| XML | `<DewPoint>` -| State | `['owsDewPoint']`  
  EDS0065  
  EDS0068
| Notes: | |
| *DewPoint High Alarm State* |
| XML | `<DewPointHighAlarmState>`  
| State | `['owsDewPointHighAlarmState']`  
  EDS0065  
  EDS0068
| Notes: | |
| *Dew Point High Alarm Value (Degrees centigrade)* |
| XML | `<DewPointHighAlarmValue>`  
| State | `['owsDewPointHighAlarmValue']`  
  EDS0065 [W]  
  EDS0068 [W]  
Alarms are programmed as signed integers.  
| Notes: | |
| *Dew Point High Conditional Search State* |
| XML | `<DewPointHighConditionalSearchState>`  
| State | `['owsDewPointHighConditionalSearchState']`  
  EDS0065 [W]  
  EDS0068 [W]  
| Notes: | |
| *Dew Point Low Alarm State* |
| XML | `<DewPointLowAlarmState>`  
| State | `['owsDewPointLowAlarmState']`  
  EDS0065  
  EDS0068
| Notes: | |
| *Dew Point Low Alarm Value (Degrees centigrade)* |
| XML | `<DewPointLowAlarmValue>`  
| State | `['owsDewPointLowAlarmValue']`  
  EDS0065 [W]  
  EDS0068 [W]  
Alarms are programmed as signed integers.  
| Notes: | |
| *Dew Point Low Conditional Search State* |
| XML | `<DewPointLowConditionalSearchState>`  
| State | `['owsDewPointLowConditionalSearchState']`  
  EDS0065 [W]  
  EDS0068 [W]  
| Notes: | |
| *Discrete IO Activity Latch* |
| XML | `<DiscreteIO1ActivityLatch>`<br>`<DiscreteIO2ActivityLatch>`<br>`<DiscreteIO3ActivityLatch>`<br>`<DiscreteIO4ActivityLatch>`<br>`<DiscreteIO5ActivityLatch>`<br>`<DiscreteIO6ActivityLatch>`<br>`<DiscreteIO7ActivityLatch>`<br>`<DiscreteIO8ActivityLatch>` |
| State | `['owsDiscreteIO1ActivityLatch']`<br>`['owsDiscreteIO2ActivityLatch']`<br>`['owsDiscreteIO3ActivityLatch']`<br>`['owsDiscreteIO4ActivityLatch']`<br>`['owsDiscreteIO5ActivityLatch']`<br>`['owsDiscreteIO6ActivityLatch']`<br>`['owsDiscreteIO7ActivityLatch']`<br>`['owsDiscreteIO8ActivityLatch']` |
  EDS0090
| Notes: | |
| *Discrete IO Activity Latch Reset* |
| XML | `<DiscreteIO1ActivityLatchReset>`<br>`<DiscreteIO2ActivityLatchReset>`<br>`<DiscreteIO3ActivityLatchReset>`<br>`<DiscreteIO4ActivityLatchReset>`<br>`<DiscreteIO5ActivityLatchReset>`<br>`<DiscreteIO6ActivityLatchReset>`<br>`<DiscreteIO7ActivityLatchReset>`<br>`<DiscreteIO8ActivityLatchReset>` |
| State | `['owsDiscreteIO1ActivityLatchReset']`<br>`['owsDiscreteIO2ActivityLatchReset']`<br>`['owsDiscreteIO3ActivityLatchReset']`<br>`['owsDiscreteIO4ActivityLatchReset']`<br>`['owsDiscreteIO5ActivityLatchReset']`<br>`['owsDiscreteIO6ActivityLatchReset']`<br>`['owsDiscreteIO7ActivityLatchReset']`<br>`['owsDiscreteIO8ActivityLatchReset']` |  
  EDS0090 [W]  
| Notes: | |
| *Discrete IO High Alarm State* |
| XML | `<DiscreteIO1HighAlarmState>`<br>`<DiscreteIO2HighAlarmState>`<br>`<DiscreteIO3HighAlarmState>`<br>`<DiscreteIO4HighAlarmState>`<br>`<DiscreteIO5HighAlarmState>`<br>`<DiscreteIO6HighAlarmState>`<br>`<DiscreteIO7HighAlarmState>`<br>`<DiscreteIO8HighAlarmState>` |  
| State | `['owsDiscreteIO1HighAlarmState']`<br>`['owsDiscreteIO2HighAlarmState']`<br>`['owsDiscreteIO3HighAlarmState']`<br>`['owsDiscreteIO4HighAlarmState']`<br>`['owsDiscreteIO5HighAlarmState']`<br>`['owsDiscreteIO6HighAlarmState']`<br>`['owsDiscreteIO7HighAlarmState']`<br>`['owsDiscreteIO8HighAlarmState']`  
  EDS0090
| Notes: | |
| *Discrete IO High Alarm Value* |
| XML | `<DiscreteIO1HighAlarmValue>`  
| XML | `<DiscreteIO2HighAlarmValue>`  
| XML | `<DiscreteIO3HighAlarmValue>`  
| XML | `<DiscreteIO4HighAlarmValue>`  
| XML | `<DiscreteIO5HighAlarmValue>`  
| XML | `<DiscreteIO6HighAlarmValue>`  
| XML | `<DiscreteIO7HighAlarmValue>`  
| XML | `<DiscreteIO8HighAlarmValue>`  
| State | `['owsDiscreteIO1HighAlarmValue']`  
| State | `['owsDiscreteIO2HighAlarmValue']`  
| State | `['owsDiscreteIO3HighAlarmValue']`  
| State | `['owsDiscreteIO4HighAlarmValue']`  
| State | `['owsDiscreteIO5HighAlarmValue']`  
| State | `['owsDiscreteIO6HighAlarmValue']`  
| State | `['owsDiscreteIO7HighAlarmValue']`  
| State | `['owsDiscreteIO8HighAlarmValue']`  
  EDS0090 [W]  
Alarms are programmed as signed integers.    
| Notes: | |
| *Discrete IO High Conditional Search State* |
| XML | `<DiscreteIO1HighConditionalSearchState>`  
| XML | `<DiscreteIO2HighConditionalSearchState>`  
| XML | `<DiscreteIO3HighConditionalSearchState>`  
| XML | `<DiscreteIO4HighConditionalSearchState>`  
| XML | `<DiscreteIO5HighConditionalSearchState>`  
| XML | `<DiscreteIO6HighConditionalSearchState>`  
| XML | `<DiscreteIO7HighConditionalSearchState>`  
| XML | `<DiscreteIO8HighConditionalSearchState>`  
| State | `['owsDiscreteIO1HighConditionalSearchState']`  
| State | `['owsDiscreteIO2HighConditionalSearchState']`  
| State | `['owsDiscreteIO3HighConditionalSearchState']`  
| State | `['owsDiscreteIO4HighConditionalSearchState']`  
| State | `['owsDiscreteIO5HighConditionalSearchState']`  
| State | `['owsDiscreteIO6HighConditionalSearchState']`  
| State | `['owsDiscreteIO7HighConditionalSearchState']`  
| State | `['owsDiscreteIO8HighConditionalSearchState']`  
  EDS0090 [W]  
| Notes: | |
| *Discrete IO Input State* |
| XML | `<DiscreteIO1InputState>`  
| XML | `<DiscreteIO2InputState>`  
| XML | `<DiscreteIO3InputState>`  
| XML | `<DiscreteIO4InputState>`  
| XML | `<DiscreteIO5InputState>`  
| XML | `<DiscreteIO6InputState>`  
| XML | `<DiscreteIO7InputState>`  
| XML | `<DiscreteIO8InputState>`  
| State | `['owsDiscreteIO1InputState']`  
| State | `['owsDiscreteIO2InputState']`  
| State | `['owsDiscreteIO3InputState']`  
| State | `['owsDiscreteIO4InputState']`  
| State | `['owsDiscreteIO5InputState']`  
| State | `['owsDiscreteIO6InputState']`  
| State | `['owsDiscreteIO7InputState']`  
| State | `['owsDiscreteIO8InputState']`  
  EDS0090
| Notes: | |
| *Discrete IO Low Alarm State* |
| XML | `<DiscreteIO1LowAlarmState>`  
| XML | `<DiscreteIO2LowAlarmState>`  
| XML | `<DiscreteIO3LowAlarmState>`  
| XML | `<DiscreteIO4LowAlarmState>`  
| XML | `<DiscreteIO5LowAlarmState>`  
| XML | `<DiscreteIO6LowAlarmState>`  
| XML | `<DiscreteIO7LowAlarmState>`  
| XML | `<DiscreteIO8LowAlarmState>`  
| State | `['owsDiscreteIO1LowAlarmState']`  
| State | `['owsDiscreteIO2LowAlarmState']`  
| State | `['owsDiscreteIO3LowAlarmState']`  
| State | `['owsDiscreteIO4LowAlarmState']`  
| State | `['owsDiscreteIO5LowAlarmState']`  
| State | `['owsDiscreteIO6LowAlarmState']`  
| State | `['owsDiscreteIO7LowAlarmState']`  
| State | `['owsDiscreteIO8LowAlarmState']`  
  EDS0090
| Notes: | |
| *Discrete IO Low Alarm Value* |
| XML | `<DiscreteIO1LowAlarmValue>`  
| XML | `<DiscreteIO2LowAlarmValue>`  
| XML | `<DiscreteIO3LowAlarmValue>`  
| XML | `<DiscreteIO4LowAlarmValue>`  
| XML | `<DiscreteIO5LowAlarmValue>`  
| XML | `<DiscreteIO6LowAlarmValue>`  
| XML | `<DiscreteIO7LowAlarmValue>`  
| XML | `<DiscreteIO8LowAlarmValue>`  
| State | `['owsDiscreteIO1LowAlarmValue']`  
| State | `['owsDiscreteIO2LowAlarmValue']`  
| State | `['owsDiscreteIO3LowAlarmValue']`  
| State | `['owsDiscreteIO4LowAlarmValue']`  
| State | `['owsDiscreteIO5LowAlarmValue']`  
| State | `['owsDiscreteIO6LowAlarmValue']`  
| State | `['owsDiscreteIO7LowAlarmValue']`  
| State | `['owsDiscreteIO8LowAlarmValue']`  
  EDS0090 [W]  
Alarms are programmed as signed integers.  
| Notes: | |
| *Discrete IO Low Conditional Search State* |
| XML | `<DiscreteIO1LowConditionalSearchState>`  
| XML | `<DiscreteIO2LowConditionalSearchState>`  
| XML | `<DiscreteIO3LowConditionalSearchState>`  
| XML | `<DiscreteIO4LowConditionalSearchState>`  
| XML | `<DiscreteIO5LowConditionalSearchState>`  
| XML | `<DiscreteIO6LowConditionalSearchState>`  
| XML | `<DiscreteIO7LowConditionalSearchState>`  
| XML | `<DiscreteIO8LowConditionalSearchState>`  
| State | `['owsDiscreteIO1LowConditionalSearchState']`  
| State | `['owsDiscreteIO2LowConditionalSearchState']`  
| State | `['owsDiscreteIO3LowConditionalSearchState']`  
| State | `['owsDiscreteIO4LowConditionalSearchState']`  
| State | `['owsDiscreteIO5LowConditionalSearchState']`  
| State | `['owsDiscreteIO6LowConditionalSearchState']`  
| State | `['owsDiscreteIO7LowConditionalSearchState']`  
| State | `['owsDiscreteIO8LowConditionalSearchState']`  
  EDS0090 [W]  
| Notes: | |
| *Discrete IO Output State* |
| XML | `<DiscreteIO1OutputState>`  
| XML | `<DiscreteIO2OutputState>`  
| XML | `<DiscreteIO3OutputState>`  
| XML | `<DiscreteIO4OutputState>`  
| XML | `<DiscreteIO5OutputState>`  
| XML | `<DiscreteIO6OutputState>`  
| XML | `<DiscreteIO7OutputState>`  
| XML | `<DiscreteIO8OutputState>`  
| State | `['owsDiscreteIO1OutputState']`  
| State | `['owsDiscreteIO2OutputState']`  
| State | `['owsDiscreteIO3OutputState']`  
| State | `['owsDiscreteIO4OutputState']`  
| State | `['owsDiscreteIO5OutputState']`  
| State | `['owsDiscreteIO6OutputState']`  
| State | `['owsDiscreteIO7OutputState']`  
| State | `['owsDiscreteIO8OutputState']`  
  EDS0090 [W]  
| Notes: | |
| *Discrete IO Output Value* |
| XML | `<DiscreteIO1OutputValue>`  
| XML | `<DiscreteIO2OutputValue>`  
| XML | `<DiscreteIO3OutputValue>`  
| XML | `<DiscreteIO4OutputValue>`  
| XML | `<DiscreteIO5OutputValue>`  
| XML | `<DiscreteIO6OutputValue>`  
| XML | `<DiscreteIO7OutputValue>`  
| XML | `<DiscreteIO8OutputValue>`  
| State | `['owsDiscreteIO1OutputValue']`  
| State | `['owsDiscreteIO2OutputValue']`  
| State | `['owsDiscreteIO3OutputValue']`  
| State | `['owsDiscreteIO4OutputValue']`  
| State | `['owsDiscreteIO5OutputValue']`  
| State | `['owsDiscreteIO6OutputValue']`  
| State | `['owsDiscreteIO7OutputValue']`  
| State | `['owsDiscreteIO8OutputValue']`  
  EDS0090
| Notes: | |
| *Discrete IO PulldownState* |
| XML | `<DiscreteIO1PulldownState>`  
| XML | `<DiscreteIO2PulldownState>`  
| XML | `<DiscreteIO3PulldownState>`  
| XML | `<DiscreteIO4PulldownState>`  
| XML | `<DiscreteIO5PulldownState>`  
| XML | `<DiscreteIO6PulldownState>`  
| XML | `<DiscreteIO7PulldownState>`  
| XML | `<DiscreteIO8PulldownState>`  
| State | `['owsDiscreteIO1PulldownState']`  
| State | `['owsDiscreteIO2PulldownState']`  
| State | `['owsDiscreteIO3PulldownState']`  
| State | `['owsDiscreteIO4PulldownState']`  
| State | `['owsDiscreteIO5PulldownState']`  
| State | `['owsDiscreteIO6PulldownState']`  
| State | `['owsDiscreteIO7PulldownState']`  
| State | `['owsDiscreteIO8PulldownState']`  
  EDS0090 [W]  
| Notes: | |
| *Discrete IO Pulldown Value* |
| XML | `<DiscreteIO1PulldownValue>`  
| XML | `<DiscreteIO2PulldownValue>`  
| XML | `<DiscreteIO3PulldownValue>`  
| XML | `<DiscreteIO4PulldownValue>`  
| XML | `<DiscreteIO5PulldownValue>`  
| XML | `<DiscreteIO6PulldownValue>`  
| XML | `<DiscreteIO7PulldownValue>`  
| XML | `<DiscreteIO8PulldownValue>`  
| State | `['owsDiscreteIO1PulldownValue']`  
| State | `['owsDiscreteIO2PulldownValue']`  
| State | `['owsDiscreteIO3PulldownValue']`  
| State | `['owsDiscreteIO4PulldownValue']`  
| State | `['owsDiscreteIO5PulldownValue']`  
| State | `['owsDiscreteIO6PulldownValue']`  
| State | `['owsDiscreteIO7PulldownValue']`  
| State | `['owsDiscreteIO8PulldownValue']`  
  EDS0090
| Notes: | |
| *Discrete IO Pulse Counter* |
| XML | `<DiscreteIO1PulseCounter>`  
| XML | `<DiscreteIO2PulseCounter>`  
| State | `['owsDiscreteIO1PulseCounter']`  
| State | `['owsDiscreteIO2PulseCounter']`  
  EDS0090
| Notes: | |
| *Discrete IO Pulse Counter Reset* |
| XML | `<DiscreteIO1PulseCounterReset>`  
| XML | `<DiscreteIO2PulseCounterReset>`  
| State | `['owsDiscreteIO1PulseCounterReset']`  
| State | `['owsDiscreteIO2PulseCounterReset']`  
  EDS0090
| Notes: | |
| *Family* |
| XML | `<Family>`  
| State | `['owsFamily']`  
	10 (DS18S20)  
	12 (DS2406)  
	20 (DS2450)  
	26 (DS2438)  
	28 (DS18B20)  
	29 (DS2408)  
	1D (DS2423)  
	7E (EDS0064, EDS0065, EDS0066, EDS0067, EDS0068, EDS0070, EDS0071,
    EDS0080, EDS0082, EDS0083, EDS0085, EDS0090)
| Notes: | |
| *Flip Flop A* |
| XML | `<FlipFlop_A>`  
| State | `['owsFlipFlop_A']`  
  DS2406 [W]  
Setting a channel flip-flop to 0 will make the associated PIO-transistor conducting or on; setting the flip-flop to 1 will switch the transistor off, which is identical to the power-on default.  
| Notes: | |
| *Flip Flop B* |
| XML | `<FlipFlop_B>`  
| State | `['owsFlipFlop_B']`  
  DS2406 [W]  
Setting a channel flip-flop to 0 will make the associated PIO-transistor conducting or on; setting the flip-flop to 1 will switch the transistor off, which is identical to the power-on default.  
| Notes: | |
| *Health* |
| XML | `<Health>`  
| State | `['owsHealth']`  
  DS18B20  
  DS18S20  
  DS2406  
  DS2408  
  DS2423  
  DS2438  
  DS2450  
  EDS0064  
  EDS0065  
  EDS0066  
  EDS0067  
  EDS0068  
  EDS0070  
  EDS0071  
  EDS0082  
  EDS0080  
  EDS0083  
  EDS0085  
  EDS0090
Signal health of the sensor (0 - 7), higher numbers better.  
| Notes: | |
| *Heat Index (Degrees centigrade)* |  
| XML | `<HeatIndex>`  
| State | `['owsHeatIndex']`  
  EDS0065  
  EDS0068
| Notes: | |
| *Heat Index High Alarm State* |
| XML | `<HeatIndexHighAlarmState>`  
| State | `['owsHeatIndexHighAlarmState']`  
  EDS0065  
  EDS0068
| Notes: | |
| *Heat Index High Alarm Value (Degrees centigrade)* |
| XML | `<HeatIndexHighAlarmValue>`  
| State | `['owsHeatIndexHighAlarmValue']`  
  EDS0065 [W]  
  EDS0068 [W]  
Alarms are programmed as signed integers.  
| Notes: | |
| *Heat Index High Conditional Search State* |
| XML | `<HeatIndexHighConditionalSearchState>`  
| State | `['owsHeatIndexHighConditionalSearchState']`  
  EDS0065 [W]  
  EDS0068 [W]  
| Notes: | |
| *Heat Index Low Alarm State* |
| XML | `<HeatIndexLowAlarmState>`  
| State | `['owsHeatIndexLowAlarmState']`  
  EDS0065  
  EDS0068
| Notes: | |
| *Heat Index Low Alarm Value (Degrees centigrade)* |
| XML | `<HeatIndexLowAlarmValue>`  
| State | `['owsHeatIndexLowAlarmValue']`  
  EDS0065 [W]  
  EDS0068 [W]  
Alarms are programmed as signed integers.  
| Notes: | |
| *Heat Index Low Conditional Search State* |
| XML | `<HeatIndexLowConditionalSearchState>`  
| State | `['owsHeatIndexLowConditionalSearchState']`  
  EDS0065 [W]  
  EDS0068 [W]  
| Notes: | |
| *Host Name* |
| XML | `<HostName>`  
| State | `['owsHostName']`  
  OWSERVER-ENET  
  OWSERVER-ENET2  
  OWServer_v2G-WiFi
| Notes: | |
| *Humidex* |
| XML | `<Humidex>`  
| State | `['owsHumidex']`  
  EDS0065  
  EDS0068
| Notes: | |
| *Humidex High Alarm State* |
| XML | `<HumidexHighAlarmState>`  
| State | `['owsHumidexHighAlarmState']`  
  EDS0065  
  EDS0068
| Notes: | |
| *Humidex High Alarm Value* |
| XML | `<HumidexHighAlarmValue>`  
| State | `['owsHumidexHighAlarmValue']`  
  EDS0065 [W]  
  EDS0068 [W]  
Alarms are programmed as signed integers.  
| Notes: | |
| *Humidex High Conditional Search State* |
| XML | `<HumidexHighConditionalSearchState>`  
| State | `['owsHumidexHighConditionalSearchState']`  
  EDS0065 [W]  
  EDS0068 [W]  
| Notes: | |
| *Humidex Low Alarm State* |
| XML | `<HumidexLowAlarmState>`  
| State | `['owsHumidexLowAlarmState']`  
  EDS0065  
  EDS0068
| Notes: | |
| *Humidex Low Alarm Value* |
| XML | `<HumidexLowAlarmValue>`  
| State | `['owsHumidexLowAlarmValue']`  
  EDS0065 [W]  
  EDS0068 [W]  
Alarms are programmed as signed integers.  
| Notes: | |
| *Humidex Low Conditional Search State* |
| XML | `<HumidexLowConditionalSearchState>`  
| State | `['owsHumidexLowConditionalSearchState']`  
  EDS0065 [W]  
  EDS0068 [W]  
| Notes: | |
| *Humidity
Percent Relative Humidity* |
| XML | `<Humidity>`  
| State | `['owsHumidity']`  
  DS2438  
  EDS0065  
  EDS0068
The devices don't seem to report usable humidity values.
| Notes: | |
| *Humidity High Alarm State* |
| XML | `<HumidityHighAlarmState>`  
| State | `['owsHumidityHighAlarmState']`  
  EDS0065  
  EDS0068
| Notes: | |
| *Humidity High Alarm Value (Percent Relative Humidity)* |
| XML | `<HumidityHighAlarmValue>`  
| State | `['owsHumidityHighAlarmValue']`  
  EDS0065 [W]  
  EDS0068 [W]  
Alarms are programmed as signed integers.  
| Notes: | |
| *Humidity High Conditional Search State* |
| XML | `<HumidityHighConditionalSearchState>`  
| State | `['owsHumidityHighConditionalSearchState']`  
  EDS0065 [W]  
  EDS0068 [W]  
| Notes: | |
| *Humidity Low Alarm State* |
| XML | `<HumidityLowAlarmState>`  
| State | `['owsHumidityLowAlarmState']`  
  EDS0065  
  EDS0068
| Notes: | |
| *Humidity Low Alarm Value (Percent Relative Humidity)* |
| XML | `<HumidityLowAlarmValue>`  
| State | `['owsHumidityLowAlarmValue']`  
  EDS0065 [W]  
  EDS0068 [W]  
Alarms are programmed as signed integers.  
| Notes: | |
| *Humidity Low Conditional Search State* |
| XML | `<HumidityLowConditionalSearchState>`  
| State | `['owsHumidityLowConditionalSearchState']`  
  EDS0065 [W]  
  EDS0068 [W]  
| Notes: | |
| *Input Level A* |
| XML | `<InputLevel_A>`  
| State | `['owsInputLevel_A']`  
  DS2406
| Notes: | |
| *Input Level B* |
| XML | `<InputLevel_B>`  
| State | `['owsInputLevel_B']`  
  DS2406
| Notes: | |
| *LED (Boolean)* 
0: Off  
1: On  
| XML | `<LED>`  
| State | `['owsLED']`  
  EDS0064  
  EDS0065  
  EDS0066  
  EDS0067  
  EDS0068  
  EDS0070  
  EDS0071  
  EDS0080  
  EDS0082  
  EDS0085  
  EDS0090  
The state of the LED is stored in non-volatile memory and is restored at power-up. Write to 
LEDState, this is the actual state of the LED.
| Notes: | |
| *LED Function (Integer)*
0: On with alarms, Off with no alarms  
1: On with alarms, Off with clear alarms command  
2: On/Off under command  
3: Always Off  
| XML | `<LEDFunction>`  
| State | `['owsLEDFunction']`  
  EDS0064 [W]  
  EDS0065 [W]  
  EDS0066 [W]  
  EDS0067 [W]  
  EDS0068 [W]  
  EDS0070 [W]  
  EDS0071 [W]  
  EDS0080 [W]  
  EDS0082 [W]  
  EDS0085 [W]  
  EDS0090 [W]  
| Notes: | |
| *LED State (Boolean)*
0: off  
1: on  
| XML | `<LEDState>`  
| State | `['owsLEDState']`  
  EDS0064 [W]  
  EDS0065 [W]  
  EDS0066 [W]  
  EDS0067 [W]  
  EDS0068 [W]  
  EDS0070 [W]  
  EDS0071 [W]  
  EDS0080 [W]  
  EDS0082 [W]  
  EDS0085 [W]  
  EDS0090 [W]  
Write to this variable to control the LED. This is what the state of the  LED should be.  
| Notes: | |
| *Light* |
| XML | `<Light>`  
| State | `['owsLight']`  
  EDS0067  
Lux  
  EDS0068  
Lux
| Notes: | |
| *Light High Alarm State* |
| XML | `<LightHighAlarmState>`  
| State | `['owsLightHighAlarmState']`  
  EDS0067  
  EDS0068
| Notes: | |
| *Light High Alarm Value (Lux)*
| XML | `<LightHighAlarmValue>`  
| State | `['owsLightHighAlarmValue']`  
  EDS0067 [W]  
  EDS0068 [W]  
Alarms are programmed as signed integers.  
| Notes: | |
| *Light High Conditional Search State* |
| XML | `<LightHighConditionalSearchState>`  
| State | `['owsLightHighConditionalSearchState']`  
  EDS0067 [W]  
  EDS0068 [W]  
| Notes: | |
| *Light Low Alarm State* |
| XML | `<LightLowAlarmState>`  
| State | `['owsLightLowAlarmState']`  
  EDS0067  
  EDS0068
| Notes: | |
| *Light Low Alarm Value (Lux)* |
| XML | `<LightLowAlarmValue>`  
| State | `['owsLightLowAlarmValue']`  
  EDS0067 [W]  
  EDS0068 [W]  
Alarms are programmed as signed integers.  
| Notes: | |
| *Light Low Conditional Search State* |
| XML | `<LightLowConditionalSearchState>`  
| State | `['owsLightLowConditionalSearchState']`  
  EDS0067 [W]  
  EDS0068 [W]  
| Notes: | |
| *Loop Time* |
| XML | `<LoopTime>`  
| State | `['owsLoopTime']`  
  OWSERVER-ENET  
  OWSERVER-ENET2  
  OWServer_v2G-WiFi
The time, in seconds, it takes for the server to cycle through polling all of the devices and receive a response. As more devices are added, each individual device gets read less frequently since only a single device can be read at a time. This value is useful for determining how frequently each sensor gets read.  
| Notes: | |
| *MAC Address* |
| XML | `<MACAddress>`  
| State | `['owsMACAddress']`  
  OWSERVER-ENET  
  OWSERVER-ENET2  
  OWServer_v2G-WiFi
| Notes: | |
| *Name* |
| XML | `<Name>`  
| State | `['owsSensorType']`  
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
| Notes: | |
| *Number Of Channels* |
| XML | `<NumberOfChannels>`  
| State | `['owsNumberOfChannels']`  
  DS2406
| Notes: | |
| *PIO Activity Latch State* |
| XML | `<PIOActivityLatchState>`  
| State | `['owsPIOActivityLatchState']`  
  DS2408 [W]  
| Notes: | |
| *PIO Logic State* |
| XML | `<PIOLogicState>`  
| State | `['owsPIOLogicState']`  
  DS2408
| Notes: | |
| *PIO Output Latch State* |
| XML | `<PIOOutputLatchState>`  
| State | `['owsPIOOutputLatchState']`  
  DS2408 [W]  
| Notes: | |
| *Primary Value* |
| XML | `<PrimaryValue>`  
| State | `['owsPrimaryValue']`  
  DS18B20  
  DS18S20  
  DS2406  
  DS2408  
  DS2423  
  DS2438  
  DS2450  
  EDS0064  
  EDS0065  
  EDS0066  
  EDS0067  
  EDS0068  
  EDS0070  
  EDS0071  
  EDS0082  
  EDS0083  
  EDS0085  
  EDS0090
| Notes: | |
| *Poll Count* |
| XML | `<PollCount>`  
| State | `['owsPollCount']`  
  OWSERVER-ENET  
  OWSERVER-ENET2  
  OWServer_v2G-WiFi
The number of times the server has cycled through polling all of the connected devices.    
| Notes: | |
| *Power On Reset* |
| XML | `<PowerOnReset>`  
| State | `['owsPowerOnReset']`  
  DS2450 [W]  
| Notes: | |
| *Power On Reset Latch* |
| XML | `<PowerOnResetLatch>`  
| State | `['owsPowerOnResetLatch']`  
  DS2408 [W]  
| Notes: | |
| *Power Source* |
| XML | `<PowerSource>`  
| State | `['owsSensorPowerSource']`  
  DS18B20  
  DS2406
| Notes: | |
| *Raw Data* |
| XML | `<RawData>`  
| State | `['owsRawData']`  
  DS18B20  
  DS18S20  
  DS2406  
  DS2408  
  DS2423  
  DS2438  
  DS2450  
  EDS0064  
  EDS0065  
  EDS0066  
  EDS0067  
  EDS0068  
  EDS0070  
  EDS0071  
  EDS0080  
  EDS0082  
  EDS0083  
  EDS0085  
  EDS0090
| Notes: | |
| *Relay (Boolean)* |
0: Off  
1: On    
| XML | `<Relay>`  
| State | `['owsRelay']`  
  EDS0064  
  EDS0065  
  EDS0066  
  EDS0067  
  EDS0068  
  EDS0070  
  EDS0071  
  EDS0080  
  EDS0082  
  EDS0085  
  EDS0090  
The relay is latching; its state￼remains the same, even when power is removed.  
| Notes: | |
| *Relay Function (Integer)*
0: On with alarms, Off with no alarms  
1: On with alarms, Off with clear alarms command  
2: On/Off under command  
3: Always Off  
| XML | `<RelayFunction>`  
| State | `['owsRelayFunction']`    
  EDS0064 [W]  
  EDS0065 [W]  
  EDS0066 [W]  
  EDS0067 [W]  
  EDS0068 [W]  
  EDS0070 [W]  
  EDS0071 [W]  
  EDS0080 [W]  
  EDS0082 [W]  
  EDS0085 [W]  
  EDS0090 [W]  
| Notes: | |
| *Relay State (Boolean)* |
0: Off  
1: On  
| XML | `<RelayState>`  
| State | `['owsRelayState']`    
  EDS0064 [W]  
  EDS0065 [W]  
  EDS0066 [W]  
  EDS0067 [W]  
  EDS0068 [W]  
  EDS0070 [W]  
  EDS0071 [W]  
  EDS0080 [W]  
  EDS0082 [W]  
  EDS0085 [W]  
  EDS0090 [W]  
| Notes: | |
| *Resolution* |
Sensor resolution (8 bit, 12 bit)
| XML | `<Resolution>`  
| State | `['owsSensorResolution']`  
  DS18B20 - 12  
  DS18S20 - Does not support
| Notes: | |
| *ROM ID* |
Serial number of the sensor's ROM.
| XML | `<ROMId>`  
| State | `['owsSensorRomID']`  
  DS18B20  
  DS18S20  
  DS2406  
  DS2408  
  DS2423  
  DS2438  
  DS2450  
  EDS0064  
  EDS0065  
  EDS0066  
  EDS0067  
  EDS0068  
  EDS0070  
  EDS0071  
  EDS0082  
  EDS0080  
  EDS0083  
  EDS0085  
  EDS0090
| Notes: | |
| *RSTZ configuration* |
| XML | `<RSTZconfiguration>`  
| State | `['owsRSTZconfiguration']`  
  DS2408 [W]  
| Notes: | |
| *RTD Fault*
(units?)  
| XML | `<RTDFault>`  
| State | `['owsRTDFault']`  
  EDS0071
| Notes: | |
| *RTD Fault Conditional Search State* |
| XML | `<RTDFaultConditionalSearchState>`  
| State | `['owsRTDFaultConditionalSearchState']`  
  EDS0071
| Notes: | |
| *RTD Read Delay* |
| XML | `<RTDReadDelay>`  
| State | `['owsRTDReadDelay']`  
  EDS0071 [W]  
| Notes: | |
| *RTD Resistance High Alarm State (Ohms)* |
| XML | `<RTDResistanceHighAlarmState>`  
| State | `['owsRTDResistanceHighAlarmState']`  
  EDS0071
| Notes: | |
| *RTD Resistance High Alarm Value (Ohms)* |
| XML | `<RTDResistanceHighAlarmValue>`  
| State | `['owsRTDResistanceHighAlarmValue']`  
  EDS0071 [W]  
Alarms are programmed as signed integers.  
| Notes: | |
| *RTD Resistance High Conditional Search State* |
| XML | `<RTDResistanceHighConditionalSearchState>`  
| State | `['owsRTDResistanceHighConditionalSearchState']`  
  EDS0071 [W]  
| Notes: | |
| *RTD Resistance Low Alarm State (Ohms)* |
| XML | `<RTDResistanceLowAlarmState>`  
| State | `['owsRTDResistanceLowAlarmState']`  
  EDS0071
| Notes: | |
| *RTD Resistance High Alarm Value (Ohms)* |
| XML | `<RTDResistanceHighAlarmValue>`  
| State | `['owsRTDResistanceHighAlarmValue']`  
  EDS0071 [W]  
Alarms are programmed as signed integers.  
| Notes: | |
| *RTD Resistance Low Conditional Search State* |
| XML | `<RTDResistanceLowConditionalSearchState>`  
| State | `['owsRTDResistanceLowConditionalSearchState']`  
  EDS0071 [W]  
| Notes: | |
| *RTD Ohms (Ohms)* |
| XML | `<RTDOhms>`  
| State | `['owsRTDOhms']`  
  EDS0071
| Notes: | |
| *Temperature (Degrees centigrade)* |
| XML | `<Temperature>`  
| State | `['owsTemperature']`  
  DS18B20   
  DS18S20  
  DS2438  
  EDS0064  
  EDS0065  
  EDS0066  
  EDS0067  
  EDS0068  
  EDS0071
| Notes: | |
| *Temperature High Alarm State* |
| XML | `<TemperatureHighAlarmState>`  
| State | `['owsTemperatureHighAlarmState']`  
  EDS0064  
  EDS0065  
  EDS0066  
  EDS0067  
  EDS0068  
  EDS0071
| Notes: | |
| *Temperature High Alarm Value (Degrees centigrade)* |
| XML | `<TemperatureHighAlarmValue>`  
| State | `['owsTemperatureHighAlarmValue']`  
  EDS0064 [W]  
  EDS0065 [W]  
  EDS0066 [W]  
  EDS0067 [W]  
  EDS0068 [W]  
  EDS0071 [W]  
Alarms are programmed as signed integers.  
| Notes: | |
| *Temperature High Conditional Search State* |
| XML | `<TemperatureHighConditionalSearchState>`  
| State | `['TemperatureHighConditionalSearchState']`  
  EDS0064 [W]  
  EDS0065 [W]  
  EDS0066 [W]  
  EDS0067 [W]  
  EDS0068 [W]  
  EDS0071 [W]  
| Notes: | |
| *Temperature Low Alarm State* |
| XML | `<TemperatureLowAlarmState>`  
| State | `['owsTemperatureLowAlarmState']`  
  EDS0064  
  EDS0065  
  EDS0066  
  EDS0067  
  EDS0068  
  EDS0071
| Notes: | |
| *Temperature Low Alarm Value (Degrees centigrade)* |
| XML | `<TemperatureLowAlarmValue>`  
| State | `['owsTemperatureLowAlarmValue']`  
  EDS0064 [W]  
  EDS0065 [W]  
  EDS0066 [W]  
  EDS0067 [W]  
  EDS0068 [W]  
  EDS0071 [W]  
Alarms are programmed as signed integers.  
| Notes: | |
| *Temperature Low Conditional Search State* |
| XML | `<TemperatureLowConditionalSearchState>`  
| State | `['owsTemperatureLowConditionalSearchState']`  
  EDS0064 [W]  
  EDS0065 [W]  
  EDS0066 [W]  
  EDS0067 [W]  
  EDS0068 [W]  
  EDS0071 [W]  
| Notes: | |
| *User Byte 1* |
Two bit storage register.
| XML | `<UserByte1>`  
| State | `['owsSensorUserByte1']`  
  DS18B20 [W]  
  DS18S20 [W]  
| Notes: | |
| *User Byte 2* |  
Two bit storage register.
| XML | `<UserByte2>`  
| State | `['owsSensorUserByte2']`  
  DS18B20 [W]  
  DS18S20 [W]  
| Notes: | |
| *0 to 10 Volt Input High Alarm State (1-4) or (1-8) (Volts)* |
| XML | `<v0to10VoltInput1HighAlarmState>`  
| XML | `<v0to10VoltInput2HighAlarmState>`  
| XML | `<v0to10VoltInput3HighAlarmState>`  
| XML | `<v0to10VoltInput4HighAlarmState>`  
| XML | `<v0to10VoltInput5HighAlarmState>`  
| XML | `<v0to10VoltInput6HighAlarmState>`  
| XML | `<v0to10VoltInput7HighAlarmState>`  
| XML | `<v0to10VoltInput8HighAlarmState>`  
| State | `['owsv0to10VoltInput1HighAlarmState']`   (1-8) (1-4)  
| State | `['owsv0to10VoltInput2HighAlarmState']`   (1-8) (1-4)  
| State | `['owsv0to10VoltInput3HighAlarmState']`   (1-8) (1-4)  
| State | `['owsv0to10VoltInput3HighAlarmState']`   (1-8) (1-4)  
| State | `['owsv0to10VoltInput3HighAlarmState']`   (1-8)  
| State | `['owsv0to10VoltInput3HighAlarmState']`   (1-8)  
| State | `['owsv0to10VoltInput3HighAlarmState']`   (1-8)  
| State | `['owsv0to10VoltInput3HighAlarmState']`   (1-8)  
  EDS0082  
  EDS0085
| Notes: | |
| *0 to 10 Volt Input High Alarm Value (1-4) or (1-8)* |
| XML | `<v0to10VoltInput1HighAlarmValue>`  
| XML | `<v0to10VoltInput2HighAlarmValue>`  
| XML | `<v0to10VoltInput3HighAlarmValue>`  
| XML | `<v0to10VoltInput4HighAlarmValue>`  
| XML | `<v0to10VoltInput5HighAlarmValue>`  
| XML | `<v0to10VoltInput6HighAlarmValue>`  
| XML | `<v0to10VoltInput7HighAlarmValue>`  
| XML | `<v0to10VoltInput8HighAlarmValue>`  
| State | `['owsv0to10VoltInput1HighAlarmValue']`   (1-8) (1-4)  
| State | `['owsv0to10VoltInput2HighAlarmValue']`   (1-8) (1-4)  
| State | `['owsv0to10VoltInput3HighAlarmValue']`   (1-8) (1-4)  
| State | `['owsv0to10VoltInput3HighAlarmValue']`   (1-8) (1-4)  
| State | `['owsv0to10VoltInput3HighAlarmValue']`   (1-8)  
| State | `['owsv0to10VoltInput3HighAlarmValue']`   (1-8)  
| State | `['owsv0to10VoltInput3HighAlarmValue']`   (1-8)  
| State | `['owsv0to10VoltInput3HighAlarmValue']`   (1-8)  
  EDS0082 [W]  
  EDS0085 [W]  
Alarms are programmed as signed integers.  
| Notes: | |
| *0 to 10 Volt Input High Conditional Search State (1-4) or (1-8) (Volts)* |
| XML | `<v0to10VoltInput1HighConditionalSearchState>`  
| XML | `<v0to10VoltInput2HighConditionalSearchState>`  
| XML | `<v0to10VoltInput3HighConditionalSearchState>`  
| XML | `<v0to10VoltInput4HighConditionalSearchState>`  
| XML | `<v0to10VoltInput5HighConditionalSearchState>`  
| XML | `<v0to10VoltInput6HighConditionalSearchState>`  
| XML | `<v0to10VoltInput7HighConditionalSearchState>`  
| XML | `<v0to10VoltInput8HighConditionalSearchState>`  
| State | `['owsv0to10VoltInput1HighConditionalSearchState']`   (1-8) (1-4)  
| State | `['owsv0to10VoltInput2HighConditionalSearchState']`   (1-8) (1-4)  
| State | `['owsv0to10VoltInput3HighConditionalSearchState']`   (1-8) (1-4)  
| State | `['owsv0to10VoltInput3HighConditionalSearchState']`   (1-8) (1-4)  
| State | `['owsv0to10VoltInput3HighConditionalSearchState']`   (1-8)  
| State | `['owsv0to10VoltInput3HighConditionalSearchState']`   (1-8)  
| State | `['owsv0to10VoltInput3HighConditionalSearchState']`   (1-8)  
| State | `['owsv0to10VoltInput3HighConditionalSearchState']`   (1-8)  
  EDS0082 [W]  
  EDS0085 [W]  
| Notes: | |
| *0 to 10 Volt Input Low Alarm State (1-4) or (1-8)* |
| XML | `<v0to10VoltInput1LowAlarmState>`  
| XML | `<v0to10VoltInput2LowAlarmState>`  
| XML | `<v0to10VoltInput3LowAlarmState>`  
| XML | `<v0to10VoltInput4LowAlarmState>`  
| XML | `<v0to10VoltInput5LowAlarmState>`  
| XML | `<v0to10VoltInput6LowAlarmState>`  
| XML | `<v0to10VoltInput7LowAlarmState>`  
| XML | `<v0to10VoltInput8LowAlarmState>`  
| State | `['owsv0to10VoltInput1LowAlarmState']`   (1-8) (1-4)  
| State | `['owsv0to10VoltInput2LowAlarmState']`   (1-8) (1-4)  
| State | `['owsv0to10VoltInput3LowAlarmState']`   (1-8) (1-4)  
| State | `['owsv0to10VoltInput3LowAlarmState']`   (1-8) (1-4)  
| State | `['owsv0to10VoltInput3LowAlarmState']`   (1-8)  
| State | `['owsv0to10VoltInput3LowAlarmState']`   (1-8)  
| State | `['owsv0to10VoltInput3LowAlarmState']`   (1-8)  
| State | `['owsv0to10VoltInput3LowAlarmState']`   (1-8)  
  EDS0082  
  EDS0085
| Notes: | |
| *0 to 10 Volt Input Low Alarm Value (1-4) or (1-8) (Volts)*
| XML | `<v0to10VoltInput1LowAlarmValue>`  
| XML | `<v0to10VoltInput2LowAlarmValue>`  
| XML | `<v0to10VoltInput3LowAlarmValue>`  
| XML | `<v0to10VoltInput4LowAlarmValue>`  
| XML | `<v0to10VoltInput5LowAlarmValue>`  
| XML | `<v0to10VoltInput6LowAlarmValue>`  
| XML | `<v0to10VoltInput7LowAlarmValue>`  
| XML | `<v0to10VoltInput8LowAlarmValue>`  
| State | `['owsv0to10VoltInput1LowAlarmValue']`   (1-8) (1-4)  
| State | `['owsv0to10VoltInput2LowAlarmValue']`   (1-8) (1-4)  
| State | `['owsv0to10VoltInput3LowAlarmValue']`   (1-8) (1-4)  
| State | `['owsv0to10VoltInput3LowAlarmValue']`   (1-8) (1-4)  
| State | `['owsv0to10VoltInput3LowAlarmValue']`   (1-8)  
| State | `['owsv0to10VoltInput3LowAlarmValue']`   (1-8)  
| State | `['owsv0to10VoltInput3LowAlarmValue']`   (1-8)  
| State | `['owsv0to10VoltInput3LowAlarmValue']`   (1-8)  
  EDS0082 [W]  
  EDS0085 [W]  
Alarms are programmed as signed integers.  
| Notes: | |
| *0 to 10 Volt Input Low Conditional Search State (1-4) or (1-8) (Volts)* |  
| XML | `<v0to10VoltInput1LowConditionalSearchState>`  
| XML | `<v0to10VoltInput2LowConditionalSearchState>`  
| XML | `<v0to10VoltInput3LowConditionalSearchState>`  
| XML | `<v0to10VoltInput4LowConditionalSearchState>`  
| XML | `<v0to10VoltInput5LowConditionalSearchState>`  
| XML | `<v0to10VoltInput6LowConditionalSearchState>`  
| XML | `<v0to10VoltInput7LowConditionalSearchState>`  
| XML | `<v0to10VoltInput8LowConditionalSearchState>`  
| State | `['owsv0to10VoltInput1LowConditionalSearchState']`   (1-8) (1-4)  
| State | `['owsv0to10VoltInput2LowConditionalSearchState']`   (1-8) (1-4)  
| State | `['owsv0to10VoltInput3LowConditionalSearchState']`   (1-8) (1-4)  
| State | `['owsv0to10VoltInput3LowConditionalSearchState']`   (1-8) (1-4)  
| State | `['owsv0to10VoltInput3LowConditionalSearchState']`   (1-8)  
| State | `['owsv0to10VoltInput3LowConditionalSearchState']`   (1-8)  
| State | `['owsv0to10VoltInput3LowConditionalSearchState']`   (1-8)  
| State | `['owsv0to10VoltInput3LowConditionalSearchState']`   (1-8)  
  EDS0082 [W]  
  EDS0085 [W]  
| Notes: | |
| *0 to 10 Volt Input Instant (1-4) or (1-8) (Volts)* |
| XML | `<v0to10VoltInput1Instant>`  
| XML | `<v0to10VoltInput2Instant>`  
| XML | `<v0to10VoltInput3Instant>`  
| XML | `<v0to10VoltInput4Instant>`  
| XML | `<v0to10VoltInput5Instant>`  
| XML | `<v0to10VoltInput6Instant>`  
| XML | `<v0to10VoltInput7Instant>`  
| XML | `<v0to10VoltInput8Instant>`  
| State | `['owsv0to10VoltInput1Instant']`   (1-8) (1-4)  
| State | `['owsv0to10VoltInput2Instant']`   (1-8) (1-4)  
| State | `['owsv0to10VoltInput3Instant']`   (1-8) (1-4)  
| State | `['owsv0to10VoltInput3Instant']`   (1-8) (1-4)  
| State | `['owsv0to10VoltInput3Instant']`   (1-8)  
| State | `['owsv0to10VoltInput3Instant']`   (1-8)  
| State | `['owsv0to10VoltInput3Instant']`   (1-8)  
| State | `['owsv0to10VoltInput3Instant']`   (1-8)  
  EDS0082  
  EDS0085
| Notes: | |
| *0 to 10 Volt Input Maximum (1-4) or (1-8) (Volts)* |  
| XML | `<v0to10VoltInput1Maximum>`  
| XML | `<v0to10VoltInput2Maximum>`  
| XML | `<v0to10VoltInput3Maximum>`  
| XML | `<v0to10VoltInput4Maximum>`  
| XML | `<v0to10VoltInput5Maximum>`  
| XML | `<v0to10VoltInput6Maximum>`  
| XML | `<v0to10VoltInput7Maximum>`  
| XML | `<v0to10VoltInput8Maximum>`  
| State | `['owsv0to10VoltInput1Maximum']`   (1-8) (1-4)  
| State | `['owsv0to10VoltInput2Maximum']`   (1-8) (1-4)  
| State | `['owsv0to10VoltInput3Maximum']`   (1-8) (1-4)  
| State | `['owsv0to10VoltInput3Maximum']`   (1-8) (1-4)  
| State | `['owsv0to10VoltInput3Maximum']`   (1-8)  
| State | `['owsv0to10VoltInput3Maximum']`   (1-8)  
| State | `['owsv0to10VoltInput3Maximum']`   (1-8)  
| State | `['owsv0to10VoltInput3Maximum']`   (1-8)  
  EDS0082  
  EDS0085
| Notes: | |
| *0 to 10 Volt Input Minimum (1-4) or (1-8) (Volts)* |
| XML | `<v0to10VoltInput1Minimum>`  
| XML | `<v0to10VoltInput2Minimum>`  
| XML | `<v0to10VoltInput3Minimum>`  
| XML | `<v0to10VoltInput4Minimum>`  
| XML | `<v0to10VoltInput5Minimum>`  
| XML | `<v0to10VoltInput6Minimum>`  
| XML | `<v0to10VoltInput7Minimum>`  
| XML | `<v0to10VoltInput8Minimum>`  
| State | `['owsv0to10VoltInput1Minimum']`   (1-8) (1-4)  
| State | `['owsv0to10VoltInput2Minimum']`   (1-8) (1-4)  
| State | `['owsv0to10VoltInput3Minimum']`   (1-8) (1-4)  
| State | `['owsv0to10VoltInput3Minimum']`   (1-8) (1-4)  
| State | `['owsv0to10VoltInput3Minimum']`   (1-8)  
| State | `['owsv0to10VoltInput3Minimum']`   (1-8)  
| State | `['owsv0to10VoltInput3Minimum']`   (1-8)  
| State | `['owsv0to10VoltInput3Minimum']`   (1-8)
  EDS0082
  EDS0085
| Notes: | |
| *4 to 20 Milliamp High Alarm State (1-4) or (1-8) (Milliamps)* |  
| XML | `<v4to20mAInput1HighAlarmState>` (1-8) (1-4)  
| XML | `<v4to20mAInput2HighAlarmState>` (1-8) (1-4)  
| XML | `<v4to20mAInput3HighAlarmState>` (1-8) (1-4)  
| XML | `<v4to20mAInput4HighAlarmState>` (1-8) (1-4)  
| XML | `<v4to20mAInput5HighAlarmState>` (1-8)  
| XML | `<v4to20mAInput6HighAlarmState>` (1-8)  
| XML | `<v4to20mAInput7HighAlarmState>` (1-8)  
| XML | `<v4to20mAInput8HighAlarmState>` (1-8)  
  EDS0080 (1-8)  
  EDS0083 (1-4)
| Notes: | |
| *4 to 20 Milliamp High Alarm Value (1-4) or (1-8) (Milliamps)* |
| XML | `<v4to20mAInput1HighAlarmValue>` (1-8) (1-4)  
| XML | `<v4to20mAInput2HighAlarmValue>` (1-8) (1-4)  
| XML | `<v4to20mAInput3HighAlarmValue>` (1-8) (1-4)  
| XML | `<v4to20mAInput4HighAlarmValue>` (1-8) (1-4)  
| XML | `<v4to20mAInput5HighAlarmValue>` (1-8)  
| XML | `<v4to20mAInput6HighAlarmValue>` (1-8)  
| XML | `<v4to20mAInput7HighAlarmValue>` (1-8)  
| XML | `<v4to20mAInput8HighAlarmValue>` (1-8)  
  EDS0080 (1-8)  
  EDS0083 (1-4)
Alarms are programmed as signed integers.  
| Notes: | |
| *4 to 20 Milliamp High Conditional Search State (1-4) or (1-8) (Milliamps)* |  
| XML | `<v4to20mAInput1HighConditionalSearchState>` (1-8) (1-4)  
| XML | `<v4to20mAInput2HighConditionalSearchState>` (1-8) (1-4)  
| XML | `<v4to20mAInput3HighConditionalSearchState>` (1-8) (1-4)  
| XML | `<v4to20mAInput4HighConditionalSearchState>` (1-8) (1-4)  
| XML | `<v4to20mAInput5HighConditionalSearchState>` (1-8)  
| XML | `<v4to20mAInput6HighConditionalSearchState>` (1-8)  
| XML | `<v4to20mAInput7HighConditionalSearchState>` (1-8)  
| XML | `<v4to20mAInput8HighConditionalSearchState>` (1-8)  
  EDS0080 [W]   (1-8)  
  EDS0083 [W]   (1-4)
| Notes: | |
| *4 to 20 Milliamp Input Instant (1-4) or (1-8) (Milliamps)* |  
| XML | `<v4to20mAInput1Instant>` (1-8) (1-4)  
| XML | `<v4to20mAInput2Instant>` (1-8) (1-4)  
| XML | `<v4to20mAInput3Instant>` (1-8) (1-4)  
| XML | `<v4to20mAInput4Instant>` (1-8) (1-4)  
| XML | `<v4to20mAInput5Instant>` (1-8)  
| XML | `<v4to20mAInput6Instant>` (1-8)  
| XML | `<v4to20mAInput7Instant>` (1-8)  
| XML | `<v4to20mAInput8Instant>` (1-8)  
  EDS0080 (1-8)  
  EDS0083 (1-4)
| Notes: | |
| *4 to 20 Milliamp Low Alarm State (1-4) or (1-8) (Milliamps)* |  
| XML | `<v4to20mAInput1LowAlarmState>` (1-8) (1-4)  
| XML | `<v4to20mAInput2LowAlarmState>` (1-8) (1-4)  
| XML | `<v4to20mAInput3LowAlarmState>` (1-8) (1-4)  
| XML | `<v4to20mAInput4LowAlarmState>` (1-8) (1-4)  
| XML | `<v4to20mAInput5LowAlarmState>` (1-8)  
| XML | `<v4to20mAInput6LowAlarmState>` (1-8)  
| XML | `<v4to20mAInput7LowAlarmState>` (1-8)  
| XML | `<v4to20mAInput8LowAlarmState>` (1-8)  
  EDS0080 (1-8)  
  EDS0083 (1-4)
| Notes: | |
| *4 to 20 Milliamp Low Alarm Value (1-4) or (1-8) (Milliamps)* |
| XML | `<v4to20mAInput1LowAlarmValue>` (1-8) (1-4)  
| XML | `<v4to20mAInput2LowAlarmValue>` (1-8) (1-4)  
| XML | `<v4to20mAInput3LowAlarmValue>` (1-8) (1-4)  
| XML | `<v4to20mAInput4LowAlarmValue>` (1-8) (1-4)  
| XML | `<v4to20mAInput5LowAlarmValue>` (1-8)  
| XML | `<v4to20mAInput6LowAlarmValue>` (1-8)  
| XML | `<v4to20mAInput7LowAlarmValue>` (1-8)  
| XML | `<v4to20mAInput8LowAlarmValue>` (1-8)  
  EDS0080 (1-8) [W]  
  EDS0083 (1-4) [W]  
Alarms are programmed as signed integers.  
| Notes: | |
| *4 to 20 Milliamp Low Conditional Search State (1-4) or (1-8) (Milliamps)* |
| XML | `<v4to20mAInput1LowConditionalSearchState>` (1-8) (1-4)  
| XML | `<v4to20mAInput2LowConditionalSearchState>` (1-8) (1-4)  
| XML | `<v4to20mAInput3LowConditionalSearchState>` (1-8) (1-4)  
| XML | `<v4to20mAInput4LowConditionalSearchState>` (1-8) (1-4)  
| XML | `<v4to20mAInput5LowConditionalSearchState>` (1-8)  
| XML | `<v4to20mAInput6LowConditionalSearchState>` (1-8)  
| XML | `<v4to20mAInput7LowConditionalSearchState>` (1-8)  
| XML | `<v4to20mAInput8LowConditionalSearchState>` (1-8)  
  EDS0080 [W]   (1-8)  
  EDS0083 [W]   (1-4)
| Notes: | |
| *4 to 20 Milliamp Input Maximum (1-4) or (1-8) (Milliamps)* |
| XML | `<v4to20mAInput1Maximum>` (1-8) (1-4)  
| XML | `<v4to20mAInput2Maximum>` (1-8) (1-4)  
| XML | `<v4to20mAInput3Maximum>` (1-8) (1-4)  
| XML | `<v4to20mAInput4Maximum>` (1-8) (1-4)  
| XML | `<v4to20mAInput5Maximum>` (1-8)  
| XML | `<v4to20mAInput6Maximum>` (1-8)  
| XML | `<v4to20mAInput7Maximum>` (1-8)  
| XML | `<v4to20mAInput8Maximum>` (1-8)  
  EDS0080 (1-8)  
  EDS0083 (1-4)
| Notes: | |
| *4 to 20 Milliamp Input Minimum (1-4) or (1-8) (Milliamps)* |
| XML | `<v4to20mAInput1Minimum>` (1-8) (1-4)  
| XML | `<v4to20mAInput2Minimum>` (1-8) (1-4)  
| XML | `<v4to20mAInput3Minimum>` (1-8) (1-4)  
| XML | `<v4to20mAInput4Minimum>` (1-8) (1-4)  
| XML | `<v4to20mAInput5Minimum>` (1-8)  
| XML | `<v4to20mAInput6Minimum>` (1-8)  
| XML | `<v4to20mAInput7Minimum>` (1-8)  
| XML | `<v4to20mAInput8Minimum>` (1-8)  
  EDS0080 (1-8)  
  EDS0083 (1-4)
| Notes: | |
| *Vad (Millivolts)* |  
| XML | `<Vad>`  
| State | `['owsVad']`  
  DS2438
| Notes: | |
| *VCC Control* |
| XML | `<VCCControl>`  
| State | `['owsVCCControl']`  
  DS2450 [W]  
| Notes: | |
| *Vcc Power Status* |
| XML | `<VccPowerStatus>`  
| State | `['owsVccPowerStatus']`  
  DS2408
| Notes: | |
| *Vdd (Volts)* |  
| XML | `<Vdd>`  
| State | `['owsVdd']`  
  DS2438
| Notes: | |
| *Version* |
| XML | `<Version>`  
| State | `['owsVersion']`  
  EDS0064  
  EDS0065  
  EDS0066  
  EDS0067  
  EDS0068  
  EDS0070  
  EDS0071  
  EDS0080  
  EDS0082  
  EDS0085  
  EDS0090  
| Notes: | |
| *Vibration High Alarm State (units?)* |  
| XML | `<VibrationHighAlarmState>`  
| State | `['owsVibrationHighAlarmState']`  
  EDS0070
| Notes: | |
| *Vibration High Alarm Value (units?)* |
Range:  Min: 0 Max: 1023   
| XML | `<VibrationHighAlarmValue>`  
| State | `['owsVibrationHighAlarmValue']`  
  EDS0070
Alarms are programmed as signed integers.  
| Notes: | |
| *Vibration High Conditional Search State (units?)* |  
| XML | `<VibrationHighConditionalSearchState>`  
| State | `['owsVibrationHighConditionalSearchState']`  
  EDS0070 [W]  
| Notes: | |
| *Vibration Instant (units?)* |  
| XML | `<VibrationInstant>`  
| State | `['owsVibrationInstant']`  
  EDS0070
| Notes: | |
| *Vibration Low Alarm State (units?)* |  
| XML | `<VibrationLowAlarmState>`  
| State | `['owsVibrationLowAlarmState']`  
  EDS0070
| Notes: | |
| *Vibration Low Alarm Value (units?)* |
Range:  Min: 0 Max: 1023  
| XML | `<VibrationLowAlarmValue>`  
| State | `['owsVibrationLowAlarmValue']`  
  EDS0070
Alarms are programmed as signed integers.   
| Notes: | |
| *Vibration Low Conditional Search State (units?)* |
| XML | `<VibrationLowConditionalSearchState>`  
| State | `['owsVibrationLowConditionalSearchState']`  
  EDS0070 [W]  
| Notes: | |
| *Vibration Maximum- (units?)* |
| XML | `<VibrationMaximum>`  
| State | `['owsVibrationMaximum']`  
  EDS0070
| Notes: | |
| *Vibration Minimum (units?)* |  
| XML | `<VibrationMinimum>`  
| State | `['owsVibrationMinimum']`  
  EDS0070
| Notes: | |
| *Vibration Peak (units?)* |  
| XML | `<VibrationPeak>`  
| State | `['owsVibrationPeak']`  
  EDS0070
| Notes: | |
| *Vsense (Millivolts)* |  
| XML | `<Vsense>`  
| State | `['owsVsense']`  
  DS2438
| Notes: | |
| *Voltage Channel (1-3)* |
| XML | `<VoltageChannel1>`  
| State | `['owsVoltageChannel1']`  
| XML | `<VoltageChannel2>`  
| State | `['owsVoltageChannel2']`  
| XML | `<VoltageChannel3>`  
| State | `['owsVoltageChannel3']`  
  OWSERVER-ENET2  
  OWServer_v2G-WiFi
| Notes: | |
| *Voltage Power* |
| XML | `<VoltagePower>`  
| State | `['owsVoltagePower']`  
  OWSERVER-ENET2  
  OWServer_v2G-WiFi
The voltage of the power supply  

- *HA7Net:*  
Under development.
