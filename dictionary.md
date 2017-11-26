Read URL: `http://IP-ADDRESS/details.xml`  
Write URL: `http://IP-ADDRESS/devices.htm?rom=ROM-ID-NUMBER&variable=VARIABLE-NAME&value=VALUE-TO-WRITE`
   
`ROM` — the ROM ID of the device to modify, alpha characters must be upper case  
`VARIABLE` — the name of the variable to modify. The name is the same as the XML field name, only XML 
fields with attributes of ‘Writable=”True”’ may be written, (e.g., XML: `<UserByte....)`  
`VALUE` — the new decimal value to write to the 1-Wire device

#### Key:
- *Name (units if applicable)*  
XML: `<VariableName>`  
State: `['OWServer state name']`  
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
|XML | `<ActivityLatchReset>` |
|State | `['owsActivityLatchReset']` |
|Sensors | DS2406 [W] |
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

- *Barometric Pressure Low Alarm Value (Hg)*  
Alarms are programmed as signed integers.  
XML: `<BarometricPressureHgLowAlarmValue>`  
State: `['owsBarometricPressureHgLowAlarmValue']`  
Sensors: EDS0066 [W], EDS0068 [W]  

- *Barometric Pressure Low Conditional Search State (Hg)*  
XML: `<BarometricPressureHgLowConditionalSearchState>`  
State: `['owsBarometricPressureHgLowConditionalSearchState']`  
Sensors: EDS0066 [W], EDS0068 [W]  

- *Barometric Pressure (Mb)*  
XML: `<BarometricPressureMb>`  
State: `['owsBarometricPressureMb']`  
Sensors: EDS0066, EDS0068

- *Barometric Pressure High Alarm State (Mb)*  
XML: `<BarometricPressureMbHighAlarmState>`  
State: `['owsBarometricPressureMbHighAlarmState']`  
Sensors: EDS0066, EDS0068

- *Barometric Pressure High Alarm Value (Mb)*  
Alarms are programmed as signed integers.  
XML: `<BarometricPressureMbHighAlarmValue>`  
State: `['owsBarometricPressureMbHighAlarmValue']`  
Sensors: EDS0066 [W], EDS0068 [W]  

- *Barometric Pressure High Conditional Search State (Mb)*  
XML: `<BarometricPressureMbHighConditionalSearchState>`  
State: `['owsBarometricPressureMbHighConditionalSearchState']`  
Sensors: EDS0066 [W], EDS0068 [W]  

- *Barometric Pressure Low Alarm State (Mb)*  
XML: `<BarometricPressureMbLowAlarmState>`  
State: `['owsBarometricPressureMbLowAlarmState']`  
Sensors: EDS0066, EDS0068

- *Barometric Pressure Low Alarm Value (Mb)*  
Alarms are programmed as signed integers.  
XML: `<BarometricPressureMbLowAlarmValue>`  
State: `['owsBarometricPressureMbLowAlarmValue']`  
Sensors: EDS0066 [W], EDS0068 [W]  

- *Barometric Pressure Low Conditional Search State*  
XML: `<BarometricPressureMbLowConditionalSearchState>`  
State: `['owsBarometricPressureMbLowConditionalSearchState']`  
Sensors: EDS0066 [W], EDS0068 [W]  

- *Calibration Key*  
XML: `<CalibrationKey>`  
State: `['owsCalibrationKey']`  
Sensors: EDS0071 [W]  

- *Calibration Value*  
XML: `<CalibrationValue>`  
State: `['owsCalibrationValue']`  
Sensors: EDS0071

- *Channel*  
The channel location of the sensor (i.e., 1, 2, or 3). (Applies only when connected to 
OW-SERVER-ENET2, OW-SERVER-WiFi-2G.)  
XML: `<Channel>`  
State: `['owsChannel']`  
Sensors: DS18B20, DS2406, DS2423, DS2450, EDS0064, EDS0065, EDS0066, EDS0067, EDS0068  
  EDS0070  
  EDS0071  
  EDS0080  
  EDS0082  
  EDS0083  
  EDS0085  
  EDS0090  

- *Channel Conversion Value (A-D) (Volts)*    
XML: `<ChannelAConversionValue>`  
State: `['owsChannelAConversionValue']`  
XML: `<ChannelBConversionValue>`  
State: `['owsChannelBConversionValue']`  
XML: `<ChannelCConversionValue>`  
State: `['owsChannelCConversionValue']`  
XML: `<ChannelDConversionValue>`  
State: `['owsChannelDConversionValue']`  
  DS2450

- *Channel Conversion Range (A-D)*  
XML: `<ChannelAConversionRange>`  
State: `['owsChannelAConversionRange']`  
XML: `<ChannelBConversionRange>`  
State: `['owsChannelBConversionRange']`  
XML: `<ChannelCConversionRange>`  
State: `['owsChannelCConversionRange']`  
XML: `<ChannelDConversionRange>`  
State: `['owsChannelDConversionRange']`  
  DS2450 [W]  

- *Channel Conversion Resolution (A-D) (Bits)*    
XML: `<ChannelAConversionResolution>`  
State: `['owsChannelAConversionResolution']`  
XML: `<ChannelBConversionResolution>`  
State: `['owsChannelBConversionResolution']`  
XML: `<ChannelCConversionResolution>`  
State: `['owsChannelCConversionResolution']`  
XML: `<ChannelDConversionResolution>`  
State: `['owsChannelDConversionResolution']`  
  DS2450 [W]  

- *Channel Output Control (A-D)*  
XML: `<ChannelAOutputControl>`  
State: `['owsChannelAOutputControl']`  
XML: `<ChannelBOutputControl>`  
State: `['owsChannelBOutputControl']`  
XML: `<ChannelCOutputControl>`  
State: `['owsChannelCOutputControl']`  
XML: `<ChannelDOutputControl>`  
State: `['owsChannelDOutputControl']`  
  DS2450 [W]  

- *Channel Output Enable (A-D)*  
XML: `<ChannelAOutputEnable>`  
State: `['owsChannelAOutputEnable']`  
XML: `<ChannelAOutputEnable>`  
State: `['owsChannelBOutputEnable']`  
XML: `<ChannelAOutputEnable>`  
State: `['owsChannelCOutputEnable']`  
XML: `<ChannelAOutputEnable>`  
State: `['owsChannelDOutputEnable']`  
  DS2450 [W]  

- *Clear Alarms*  
Alarm bits can only be cleared by sending the clear alarms command, which clears all alarm bits. 
No provision is made to clear individually selected alarm bits.  
XML: `<ClearAlarms>`  
State: `['owsClearAlarms']`  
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

- *Conversion Counter*  
XML: `<ConversionCounter>`  
State: `['owsConversionCounter']`  
  EDS0071

- *Counter*  
XML: `<Counter>`  
State: `['owsCounter']`  
  EDS0070  
  EDS0071  
  EDS0080  
  EDS0082  
  EDS0085  
  EDS0090

- *Counter A*  
XML: `<CounterA>`  
State: `['owsCounterA']`  
  DS2423

- *Counter B*  
XML: `<CounterB>`  
State: `['owsCounterB']`  
  DS2423

- *Counter 1*  
These counters are set to zero at power up, and increment approximately once per second.  
XML: `<Counter1>`  
State: `['owsCounter1']`  
  EDS0064  
  EDS0065  
  EDS0066  
  EDS0067  
  EDS0068  

- *Counter 2*  
These counters are set to zero at power up, and increment approximately once per second.  
XML: `<Counter2>`  
State: `['owsCounter2']`  
  EDS0064  
  EDS0065  
  EDS0066  
  EDS0067  
  EDS0068

- *Data Errors*  
XML: `<DataErrors>`  
State: `['owsDataErrors']`  
  OWSERVER-ENET

- *Data Errors Channels (1-3)*  
XML: `<DataErrorsChannel1>`  
State: `['owsDataErrorsChannel1']`  
XML: `<DataErrorsChannel2>`  
State: `['owsDataErrorsChannel2']`  
XML: `<DataErrorsChannel3>`  
State: `['owsDataErrorsChannel3']`  
  OWSERVER-ENET2  
  OWServer_v2G-WiFi

- *Date / Time*  
Date and Time are not available in all firmware versions. Therefore, we can't use this as a 
valid value for all installations.  
XML: `<DateTime>` 
State: `['owsDateTime']`  
  OWSERVER-ENET  
  OWSERVER-ENET2  
  OWServer_v2G-WiFi

- *Device Name*  
XML: `<DeviceName>`  
State: `['owsDeviceName']`  
  OWSERVER-ENET  
  OWSERVER-ENET2  
  OWServer_v2G-WiFi

- *Devices Connected*  
XML: `<DevicesConnected>`  
State: `['owsDevicesConnected']`  
  OWSERVER-ENET  
  OWSERVER-ENET2

- *Devices Connected Channel (1-3)*  
The Total number of devices connected to the EDS Server.  
XML: `<DevicesConnectedChannel1>`  
State: `['owsDevicesConnectedChannel1']`  
XML: `<DevicesConnectedChannel2>`  
State: `['owsDevicesConnectedChannel2']`  
XML: `<DevicesConnectedChannel3>`  
State: `['owsDevicesConnectedChannel3']`  
  OWSERVER-ENET2  
  OWServer_v2G-WiFi

- *Dew Point (Degrees centigrade)*    
XML: `<DewPoint>` -State: `['owsDewPoint']`  
  EDS0065  
  EDS0068

- *DewPoint High Alarm State*  
XML: `<DewPointHighAlarmState>`  
State: `['owsDewPointHighAlarmState']`  
  EDS0065  
  EDS0068

- *Dew Point High Alarm Value (Degrees centigrade)*  
Alarms are programmed as signed integers.  
XML: `<DewPointHighAlarmValue>`  
State: `['owsDewPointHighAlarmValue']`  
  EDS0065 [W]  
  EDS0068 [W]  

- *Dew Point High Conditional Search State*  
XML: `<DewPointHighConditionalSearchState>`  
State: `['owsDewPointHighConditionalSearchState']`  
  EDS0065 [W]  
  EDS0068 [W]  

- *Dew Point Low Alarm State*  
XML: `<DewPointLowAlarmState>`  
State: `['owsDewPointLowAlarmState']`  
  EDS0065  
  EDS0068

- *Dew Point Low Alarm Value (Degrees centigrade)*  
Alarms are programmed as signed integers.  
XML: `<DewPointLowAlarmValue>`  
State: `['owsDewPointLowAlarmValue']`  
  EDS0065 [W]  
  EDS0068 [W]  

- *Dew Point Low Conditional Search State*  
XML: `<DewPointLowConditionalSearchState>`  
State: `['owsDewPointLowConditionalSearchState']`  
  EDS0065 [W]  
  EDS0068 [W]  

- *Discrete IO Activity Latch*  
XML: `<DiscreteIO1ActivityLatch>`  
State: `['owsDiscreteIO1ActivityLatch']`  
XML: `<DiscreteIO2ActivityLatch>`  
State: `['owsDiscreteIO2ActivityLatch']`  
XML: `<DiscreteIO3ActivityLatch>`  
State: `['owsDiscreteIO3ActivityLatch']`  
XML: `<DiscreteIO4ActivityLatch>`  
State: `['owsDiscreteIO4ActivityLatch']`  
XML: `<DiscreteIO5ActivityLatch>`  
State: `['owsDiscreteIO5ActivityLatch']`  
XML: `<DiscreteIO6ActivityLatch>`  
State: `['owsDiscreteIO6ActivityLatch']`  
XML: `<DiscreteIO7ActivityLatch>`  
State: `['owsDiscreteIO7ActivityLatch']`  
XML: `<DiscreteIO8ActivityLatch>`  
State: `['owsDiscreteIO8ActivityLatch']`  
  EDS0090

- *Discrete IO Activity Latch Reset*  
XML: `<DiscreteIO1ActivityLatchReset>`  
State: `['owsDiscreteIO1ActivityLatchReset']`  
XML: `<DiscreteIO2ActivityLatchReset>`  
State: `['owsDiscreteIO2ActivityLatchReset']`  
XML: `<DiscreteIO3ActivityLatchReset>`  
State: `['owsDiscreteIO3ActivityLatchReset']`  
XML: `<DiscreteIO4ActivityLatchReset>`  
State: `['owsDiscreteIO4ActivityLatchReset']`  
XML: `<DiscreteIO5ActivityLatchReset>`  
State: `['owsDiscreteIO5ActivityLatchReset']`  
XML: `<DiscreteIO6ActivityLatchReset>`  
State: `['owsDiscreteIO6ActivityLatchReset']`  
XML: `<DiscreteIO7ActivityLatchReset>`  
State: `['owsDiscreteIO7ActivityLatchReset']`  
XML: `<DiscreteIO8ActivityLatchReset>`  
State: `['owsDiscreteIO8ActivityLatchReset']`  
  EDS0090 [W]  

- *Discrete IO High Alarm State*  
XML: `<DiscreteIO1HighAlarmState>`  
State: `['owsDiscreteIO1HighAlarmState']`  
XML: `<DiscreteIO2HighAlarmState>`  
State: `['owsDiscreteIO2HighAlarmState']`  
XML: `<DiscreteIO3HighAlarmState>`  
State: `['owsDiscreteIO3HighAlarmState']`  
XML: `<DiscreteIO4HighAlarmState>`  
State: `['owsDiscreteIO4HighAlarmState']`  
XML: `<DiscreteIO5HighAlarmState>`  
State: `['owsDiscreteIO5HighAlarmState']`  
XML: `<DiscreteIO6HighAlarmState>`  
State: `['owsDiscreteIO6HighAlarmState']`  
XML: `<DiscreteIO7HighAlarmState>`  
State: `['owsDiscreteIO7HighAlarmState']`  
XML: `<DiscreteIO8HighAlarmState>`  
State: `['owsDiscreteIO8HighAlarmState']`  
  EDS0090

- *Discrete IO High Alarm Value*  
Alarms are programmed as signed integers.    
XML: `<DiscreteIO1HighAlarmValue>`  
State: `['owsDiscreteIO1HighAlarmValue']`  
XML: `<DiscreteIO2HighAlarmValue>`  
State: `['owsDiscreteIO2HighAlarmValue']`  
XML: `<DiscreteIO3HighAlarmValue>`  
State: `['owsDiscreteIO3HighAlarmValue']`  
XML: `<DiscreteIO4HighAlarmValue>`  
State: `['owsDiscreteIO4HighAlarmValue']`  
XML: `<DiscreteIO5HighAlarmValue>`  
State: `['owsDiscreteIO5HighAlarmValue']`  
XML: `<DiscreteIO6HighAlarmValue>`  
State: `['owsDiscreteIO6HighAlarmValue']`  
XML: `<DiscreteIO7HighAlarmValue>`  
State: `['owsDiscreteIO7HighAlarmValue']`  
XML: `<DiscreteIO8HighAlarmValue>`  
State: `['owsDiscreteIO8HighAlarmValue']`  
  EDS0090 [W]  

- *Discrete IO High Conditional Search State*  
XML: `<DiscreteIO1HighConditionalSearchState>`  
State: `['owsDiscreteIO1HighConditionalSearchState']`  
XML: `<DiscreteIO2HighConditionalSearchState>`  
State: `['owsDiscreteIO2HighConditionalSearchState']`  
XML: `<DiscreteIO3HighConditionalSearchState>`  
State: `['owsDiscreteIO3HighConditionalSearchState']`  
XML: `<DiscreteIO4HighConditionalSearchState>`  
State: `['owsDiscreteIO4HighConditionalSearchState']`  
XML: `<DiscreteIO5HighConditionalSearchState>`  
State: `['owsDiscreteIO5HighConditionalSearchState']`  
XML: `<DiscreteIO6HighConditionalSearchState>`  
State: `['owsDiscreteIO6HighConditionalSearchState']`  
XML: `<DiscreteIO7HighConditionalSearchState>`  
State: `['owsDiscreteIO7HighConditionalSearchState']`  
XML: `<DiscreteIO8HighConditionalSearchState>`  
State: `['owsDiscreteIO8HighConditionalSearchState']`  
  EDS0090 [W]  

- *Discrete IO Input State*  
XML: `<DiscreteIO1InputState>`  
State: `['owsDiscreteIO1InputState']`  
XML: `<DiscreteIO2InputState>`  
State: `['owsDiscreteIO2InputState']`  
XML: `<DiscreteIO3InputState>`  
State: `['owsDiscreteIO3InputState']`  
XML: `<DiscreteIO4InputState>`  
State: `['owsDiscreteIO4InputState']`  
XML: `<DiscreteIO5InputState>`  
State: `['owsDiscreteIO5InputState']`  
XML: `<DiscreteIO6InputState>`  
State: `['owsDiscreteIO6InputState']`  
XML: `<DiscreteIO7InputState>`  
State: `['owsDiscreteIO7InputState']`  
XML: `<DiscreteIO8InputState>`  
State: `['owsDiscreteIO8InputState']`  
  EDS0090

- *Discrete IO Low Alarm State*  
XML: `<DiscreteIO1LowAlarmState>`  
State: `['owsDiscreteIO1LowAlarmState']`  
XML: `<DiscreteIO2LowAlarmState>`  
State: `['owsDiscreteIO2LowAlarmState']`  
XML: `<DiscreteIO3LowAlarmState>`  
State: `['owsDiscreteIO3LowAlarmState']`  
XML: `<DiscreteIO4LowAlarmState>`  
State: `['owsDiscreteIO4LowAlarmState']`  
XML: `<DiscreteIO5LowAlarmState>`  
State: `['owsDiscreteIO5LowAlarmState']`  
XML: `<DiscreteIO6LowAlarmState>`  
State: `['owsDiscreteIO6LowAlarmState']`  
XML: `<DiscreteIO7LowAlarmState>`  
State: `['owsDiscreteIO7LowAlarmState']`  
XML: `<DiscreteIO8LowAlarmState>`  
State: `['owsDiscreteIO8LowAlarmState']`  
  EDS0090

- *Discrete IO Low Alarm Value*  
Alarms are programmed as signed integers.  
XML: `<DiscreteIO1LowAlarmValue>`  
State: `['owsDiscreteIO1LowAlarmValue']`  
XML: `<DiscreteIO2LowAlarmValue>`  
State: `['owsDiscreteIO2LowAlarmValue']`  
XML: `<DiscreteIO3LowAlarmValue>`  
State: `['owsDiscreteIO3LowAlarmValue']`  
XML: `<DiscreteIO4LowAlarmValue>`  
State: `['owsDiscreteIO4LowAlarmValue']`  
XML: `<DiscreteIO5LowAlarmValue>`  
State: `['owsDiscreteIO5LowAlarmValue']`  
XML: `<DiscreteIO6LowAlarmValue>`  
State: `['owsDiscreteIO6LowAlarmValue']`  
XML: `<DiscreteIO7LowAlarmValue>`  
State: `['owsDiscreteIO7LowAlarmValue']`  
XML: `<DiscreteIO8LowAlarmValue>`  
State: `['owsDiscreteIO8LowAlarmValue']`  
  EDS0090 [W]  

- *Discrete IO Low Conditional Search State*  
XML: `<DiscreteIO1LowConditionalSearchState>`  
State: `['owsDiscreteIO1LowConditionalSearchState']`  
XML: `<DiscreteIO2LowConditionalSearchState>`  
State: `['owsDiscreteIO2LowConditionalSearchState']`  
XML: `<DiscreteIO3LowConditionalSearchState>`  
State: `['owsDiscreteIO3LowConditionalSearchState']`  
XML: `<DiscreteIO4LowConditionalSearchState>`  
State: `['owsDiscreteIO4LowConditionalSearchState']`  
XML: `<DiscreteIO5LowConditionalSearchState>`  
State: `['owsDiscreteIO5LowConditionalSearchState']`  
XML: `<DiscreteIO6LowConditionalSearchState>`  
State: `['owsDiscreteIO6LowConditionalSearchState']`  
XML: `<DiscreteIO7LowConditionalSearchState>`  
State: `['owsDiscreteIO7LowConditionalSearchState']`  
XML: `<DiscreteIO8LowConditionalSearchState>`  
State: `['owsDiscreteIO8LowConditionalSearchState']`  
  EDS0090 [W]  

- *Discrete IO Output State*  
XML: `<DiscreteIO1OutputState>`  
State: `['owsDiscreteIO1OutputState']`  
XML: `<DiscreteIO2OutputState>`  
State: `['owsDiscreteIO2OutputState']`  
XML: `<DiscreteIO3OutputState>`  
State: `['owsDiscreteIO3OutputState']`  
XML: `<DiscreteIO4OutputState>`  
State: `['owsDiscreteIO4OutputState']`  
XML: `<DiscreteIO5OutputState>`  
State: `['owsDiscreteIO5OutputState']`  
XML: `<DiscreteIO6OutputState>`  
State: `['owsDiscreteIO6OutputState']`  
XML: `<DiscreteIO7OutputState>`  
State: `['owsDiscreteIO7OutputState']`  
XML: `<DiscreteIO8OutputState>`  
State: `['owsDiscreteIO8OutputState']`  
  EDS0090 [W]  

- *Discrete IO Output Value*  
XML: `<DiscreteIO1OutputValue>`  
State: `['owsDiscreteIO1OutputValue']`  
XML: `<DiscreteIO2OutputValue>`  
State: `['owsDiscreteIO2OutputValue']`  
XML: `<DiscreteIO3OutputValue>`  
State: `['owsDiscreteIO3OutputValue']`  
XML: `<DiscreteIO4OutputValue>`  
State: `['owsDiscreteIO4OutputValue']`  
XML: `<DiscreteIO5OutputValue>`  
State: `['owsDiscreteIO5OutputValue']`  
XML: `<DiscreteIO6OutputValue>`  
State: `['owsDiscreteIO6OutputValue']`  
XML: `<DiscreteIO7OutputValue>`  
State: `['owsDiscreteIO7OutputValue']`  
XML: `<DiscreteIO8OutputValue>`  
State: `['owsDiscreteIO8OutputValue']`  
  EDS0090

- *Discrete IO PulldownState*  
XML: `<DiscreteIO1PulldownState>`  
State: `['owsDiscreteIO1PulldownState']`  
XML: `<DiscreteIO2PulldownState>`  
State: `['owsDiscreteIO2PulldownState']`  
XML: `<DiscreteIO3PulldownState>`  
State: `['owsDiscreteIO3PulldownState']`  
XML: `<DiscreteIO4PulldownState>`  
State: `['owsDiscreteIO4PulldownState']`  
XML: `<DiscreteIO5PulldownState>`  
State: `['owsDiscreteIO5PulldownState']`  
XML: `<DiscreteIO6PulldownState>`  
State: `['owsDiscreteIO6PulldownState']`  
XML: `<DiscreteIO7PulldownState>`  
State: `['owsDiscreteIO7PulldownState']`  
XML: `<DiscreteIO8PulldownState>`  
State: `['owsDiscreteIO8PulldownState']`  
  EDS0090 [W]  

- *Discrete IO Pulldown Value*  
XML: `<DiscreteIO1PulldownValue>`  
State: `['owsDiscreteIO1PulldownValue']`  
XML: `<DiscreteIO2PulldownValue>`  
State: `['owsDiscreteIO2PulldownValue']`  
XML: `<DiscreteIO3PulldownValue>`  
State: `['owsDiscreteIO3PulldownValue']`  
XML: `<DiscreteIO4PulldownValue>`  
State: `['owsDiscreteIO4PulldownValue']`  
XML: `<DiscreteIO5PulldownValue>`  
State: `['owsDiscreteIO5PulldownValue']`  
XML: `<DiscreteIO6PulldownValue>`  
State: `['owsDiscreteIO6PulldownValue']`  
XML: `<DiscreteIO7PulldownValue>`  
State: `['owsDiscreteIO7PulldownValue']`  
XML: `<DiscreteIO8PulldownValue>`  
State: `['owsDiscreteIO8PulldownValue']`  
  EDS0090

- *Discrete IO Pulse Counter*  
XML: `<DiscreteIO1PulseCounter>`  
State: `['owsDiscreteIO1PulseCounter']`  
XML: `<DiscreteIO2PulseCounter>`  
State: `['owsDiscreteIO2PulseCounter']`  
  EDS0090

- *Discrete IO Pulse Counter Reset*  
XML: `<DiscreteIO1PulseCounterReset>`  
State: `['owsDiscreteIO1PulseCounterReset']`  
XML: `<DiscreteIO2PulseCounterReset>`  
State: `['owsDiscreteIO2PulseCounterReset']`  
  EDS0090

- *Family*  
XML: `<Family>`  
State: `['owsFamily']`  
	10 (DS18S20)  
	12 (DS2406)  
	20 (DS2450)  
	26 (DS2438)  
	28 (DS18B20)  
	29 (DS2408)  
	1D (DS2423)  
	7E (EDS0064, EDS0065, EDS0066, EDS0067, EDS0068, EDS0070, EDS0071,
    EDS0080, EDS0082, EDS0083, EDS0085, EDS0090)

- *Flip Flop A*  
Setting a channel flip-flop to 0 will make the associated PIO-transistor conducting or on; 
setting the flip-flop to 1 will switch the transistor off, which is identical to the power-on 
default.  
XML: `<FlipFlop_A>`  
State: `['owsFlipFlop_A']`  
  DS2406 [W]  

- *Flip Flop B*  
Setting a channel flip-flop to 0 will make the associated PIO-transistor conducting or on; setting 
the flip-flop to 1 will switch the transistor off, which is identical to the power-on default.  
XML: `<FlipFlop_B>`  
State: `['owsFlipFlop_B']`  
  DS2406 [W]  

- *Health*  
Signal health of the sensor (0 - 7), higher numbers better.  
XML: `<Health>`  
State: `['owsHealth']`  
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

- *Heat Index (Degrees centigrade)*    
XML: `<HeatIndex>`  
State: `['owsHeatIndex']`  
  EDS0065  
  EDS0068

- *Heat Index High Alarm State*  
XML: `<HeatIndexHighAlarmState>`  
State: `['owsHeatIndexHighAlarmState']`  
  EDS0065  
  EDS0068

- *Heat Index High Alarm Value (Degrees centigrade)*  
Alarms are programmed as signed integers.  
XML: `<HeatIndexHighAlarmValue>`  
State: `['owsHeatIndexHighAlarmValue']`  
  EDS0065 [W]  
  EDS0068 [W]  

- *Heat Index High Conditional Search State*  
XML: `<HeatIndexHighConditionalSearchState>`  
State: `['owsHeatIndexHighConditionalSearchState']`  
  EDS0065 [W]  
  EDS0068 [W]  

- *Heat Index Low Alarm State*  
XML: `<HeatIndexLowAlarmState>`  
State: `['owsHeatIndexLowAlarmState']`  
  EDS0065  
  EDS0068

- *Heat Index Low Alarm Value (Degrees centigrade)*  
Alarms are programmed as signed integers.  
XML: `<HeatIndexLowAlarmValue>`  
State: `['owsHeatIndexLowAlarmValue']`  
  EDS0065 [W]  
  EDS0068 [W]  

- *Heat Index Low Conditional Search State*  
XML: `<HeatIndexLowConditionalSearchState>`  
State: `['owsHeatIndexLowConditionalSearchState']`  
  EDS0065 [W]  
  EDS0068 [W]  

- *Host Name*  
XML: `<HostName>`  
State: `['owsHostName']`  
  OWSERVER-ENET  
  OWSERVER-ENET2  
  OWServer_v2G-WiFi

- *Humidex*  
XML: `<Humidex>`  
State: `['owsHumidex']`  
  EDS0065  
  EDS0068

- *Humidex High Alarm State*  
XML: `<HumidexHighAlarmState>`  
State: `['owsHumidexHighAlarmState']`  
  EDS0065  
  EDS0068

- *Humidex High Alarm Value*  
Alarms are programmed as signed integers.  
XML: `<HumidexHighAlarmValue>`  
State: `['owsHumidexHighAlarmValue']`  
  EDS0065 [W]  
  EDS0068 [W]  

- *Humidex High Conditional Search State*  
XML: `<HumidexHighConditionalSearchState>`  
State: `['owsHumidexHighConditionalSearchState']`  
  EDS0065 [W]  
  EDS0068 [W]  

- *Humidex Low Alarm State*  
XML: `<HumidexLowAlarmState>`  
State: `['owsHumidexLowAlarmState']`  
  EDS0065  
  EDS0068

- *Humidex Low Alarm Value*  
Alarms are programmed as signed integers.  
XML: `<HumidexLowAlarmValue>`  
State: `['owsHumidexLowAlarmValue']`  
  EDS0065 [W]  
  EDS0068 [W]  

- *Humidex Low Conditional Search State*  
XML: `<HumidexLowConditionalSearchState>`  
State: `['owsHumidexLowConditionalSearchState']`  
  EDS0065 [W]  
  EDS0068 [W]  

- *Humidity
Percent Relative Humidity*  
The devices don't seem to report usable humidity values.
XML: `<Humidity>`  
State: `['owsHumidity']`  
  DS2438  
  EDS0065  
  EDS0068

- *Humidity High Alarm State*  
XML: `<HumidityHighAlarmState>`  
State: `['owsHumidityHighAlarmState']`  
  EDS0065  
  EDS0068

- *Humidity High Alarm Value (Percent Relative Humidity)*  
Alarms are programmed as signed integers.  
XML: `<HumidityHighAlarmValue>`  
State: `['owsHumidityHighAlarmValue']`  
  EDS0065 [W]  
  EDS0068 [W]  

- *Humidity High Conditional Search State*  
XML: `<HumidityHighConditionalSearchState>`  
State: `['owsHumidityHighConditionalSearchState']`  
  EDS0065 [W]  
  EDS0068 [W]  

- *Humidity Low Alarm State*  
XML: `<HumidityLowAlarmState>`  
State: `['owsHumidityLowAlarmState']`  
  EDS0065  
  EDS0068

- *Humidity Low Alarm Value (Percent Relative Humidity)*  
Alarms are programmed as signed integers.  
XML: `<HumidityLowAlarmValue>`  
State: `['owsHumidityLowAlarmValue']`  
  EDS0065 [W]  
  EDS0068 [W]  

- *Humidity Low Conditional Search State*  
XML: `<HumidityLowConditionalSearchState>`  
State: `['owsHumidityLowConditionalSearchState']`  
  EDS0065 [W]  
  EDS0068 [W]  

- *Input Level A*  
XML: `<InputLevel_A>`  
State: `['owsInputLevel_A']`  
  DS2406

- *Input Level B*  
XML: `<InputLevel_B>`  
State: `['owsInputLevel_B']`  
  DS2406

- *LED (Boolean)* 
The state of the LED is stored in non-volatile memory and is restored at power-up. Write to 
LEDState, this is the actual state of the LED.
0: Off  
1: On  
XML: `<LED>`  
State: `['owsLED']`  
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

- *LED Function*
0: On with alarms, Off with no alarms  
1: On with alarms, Off with clear alarms command  
2: On/Off under command  
3: Always Off  
INTEGER    
XML: `<LEDFunction>`  
State: `['owsLEDFunction']`  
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

- *LED State (Boolean)*
Write to this variable to control the LED. This is what the state of the  LED should be.  
0: off  
1: on  
XML: `<LEDState>`  
State: `['owsLEDState']`  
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

- *Light*  
XML: `<Light>`  
State: `['owsLight']`  
  EDS0067  
Lux  
  EDS0068  
Lux

- *Light High Alarm State*  
XML: `<LightHighAlarmState>`  
State: `['owsLightHighAlarmState']`  
  EDS0067  
  EDS0068

- *Light High Alarm Value (Lux)*
Alarms are programmed as signed integers.  

XML: `<LightHighAlarmValue>`  
State: `['owsLightHighAlarmValue']`  
  EDS0067 [W]  
  EDS0068 [W]  

- *Light High Conditional Search State*  
XML: `<LightHighConditionalSearchState>`  
State: `['owsLightHighConditionalSearchState']`  
  EDS0067 [W]  
  EDS0068 [W]  

- *Light Low Alarm State*  
XML: `<LightLowAlarmState>`  
State: `['owsLightLowAlarmState']`  
  EDS0067  
  EDS0068

- *Light Low Alarm Value (Lux)*  
Alarms are programmed as signed integers.  
XML: `<LightLowAlarmValue>`  
State: `['owsLightLowAlarmValue']`  
  EDS0067 [W]  
  EDS0068 [W]  

- *Light Low Conditional Search State*  
XML: `<LightLowConditionalSearchState>`  
State: `['owsLightLowConditionalSearchState']`  
  EDS0067 [W]  
  EDS0068 [W]  

- *Loop Time*  
The time, in seconds, it takes for the server to cycle through polling all of the devices and 
receive a response. As more devices are added, each individual device gets read less frequently 
since only a single device can be read at a time. This value is useful for determining how 
frequently each sensor gets read.  
XML: `<LoopTime>`  
State: `['owsLoopTime']`  
  OWSERVER-ENET  
  OWSERVER-ENET2  
  OWServer_v2G-WiFi

- *MAC Address*  
XML: `<MACAddress>`  
State: `['owsMACAddress']`  
  OWSERVER-ENET  
  OWSERVER-ENET2  
  OWServer_v2G-WiFi

- *Name*  
XML: `<Name>`  
State: `['owsSensorType']`  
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

- *Number Of Channels*  
XML: `<NumberOfChannels>`  
State: `['owsNumberOfChannels']`  
  DS2406

- *PIO Activity Latch State*  
XML: `<PIOActivityLatchState>`  
State: `['owsPIOActivityLatchState']`  
  DS2408 [W]  

- *PIO Logic State*  
XML: `<PIOLogicState>`  
State: `['owsPIOLogicState']`  
  DS2408

- *PIO Output Latch State*  
XML: `<PIOOutputLatchState>`  
State: `['owsPIOOutputLatchState']`  
  DS2408 [W]  

- *Primary Value*  
XML: `<PrimaryValue>`  
State: `['owsPrimaryValue']`  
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

- *Poll Count*  
The number of times the server has cycled through polling all of the connected devices.    
XML: `<PollCount>`  
State: `['owsPollCount']`  
  OWSERVER-ENET  
  OWSERVER-ENET2  
  OWServer_v2G-WiFi

- *Power On Reset*  
XML: `<PowerOnReset>`  
State: `['owsPowerOnReset']`  
  DS2450 [W]  

- *Power On Reset Latch*  
XML: `<PowerOnResetLatch>`  
State: `['owsPowerOnResetLatch']`  
  DS2408 [W]  

- *Power Source*  
XML: `<PowerSource>`  
State: `['owsSensorPowerSource']`  
  DS18B20  
  DS2406

- *Raw Data*  
XML: `<RawData>`  
State: `['owsRawData']`  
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

- *Relay (Boolean)*  
The relay is latching; its state￼remains the same, even when power is removed.  
0: Off  
1: On    
XML: `<Relay>`  
State: `['owsRelay']`  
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

- *Relay Function (Integer)*
0: On with alarms, Off with no alarms  
1: On with alarms, Off with clear alarms command  
2: On/Off under command  
3: Always Off  
XML: `<RelayFunction>`  
State: `['owsRelayFunction']`    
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

- *Relay State (Boolean)*  
0: Off  
1: On  
XML: `<RelayState>`  
State: `['owsRelayState']`    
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

- *Resolution*  
Sensor resolution (8 bit, 12 bit)
XML: `<Resolution>`  
State: `['owsSensorResolution']`  
  DS18B20 - 12  
  DS18S20 - Does not support

- *ROM ID*  
Serial number of the sensor's ROM.
XML: `<ROMId>`  
State: `['owsSensorRomID']`  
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

- *RSTZ configuration*  
XML: `<RSTZconfiguration>`  
State: `['owsRSTZconfiguration']`  
  DS2408 [W]  

- *RTD Fault*
(units?)  
XML: `<RTDFault>`  
State: `['owsRTDFault']`  
  EDS0071

- *RTD Fault Conditional Search State*  
XML: `<RTDFaultConditionalSearchState>`  
State: `['owsRTDFaultConditionalSearchState']`  
  EDS0071

- *RTD Read Delay*  
XML: `<RTDReadDelay>`  
State: `['owsRTDReadDelay']`  
  EDS0071 [W]  

- *RTD Resistance High Alarm State (Ohms)*  
XML: `<RTDResistanceHighAlarmState>`  
State: `['owsRTDResistanceHighAlarmState']`  
  EDS0071

- *RTD Resistance High Alarm Value (Ohms)*  
Alarms are programmed as signed integers.  
XML: `<RTDResistanceHighAlarmValue>`  
State: `['owsRTDResistanceHighAlarmValue']`  
  EDS0071 [W]  

- *RTD Resistance High Conditional Search State*  
XML: `<RTDResistanceHighConditionalSearchState>`  
State: `['owsRTDResistanceHighConditionalSearchState']`  
  EDS0071 [W]  

- *RTD Resistance Low Alarm State (Ohms)*  
XML: `<RTDResistanceLowAlarmState>`  
State: `['owsRTDResistanceLowAlarmState']`  
  EDS0071

- *RTD Resistance High Alarm Value (Ohms)*  
Alarms are programmed as signed integers.  
XML: `<RTDResistanceHighAlarmValue>`  
State: `['owsRTDResistanceHighAlarmValue']`  
  EDS0071 [W]  

- *RTD Resistance Low Conditional Search State*  
XML: `<RTDResistanceLowConditionalSearchState>`  
State: `['owsRTDResistanceLowConditionalSearchState']`  
  EDS0071 [W]  

- *RTD Ohms (Ohms)*  
XML: `<RTDOhms>`  
State: `['owsRTDOhms']`  
  EDS0071

- *Temperature (Degrees centigrade)*  
XML: `<Temperature>`  
State: `['owsTemperature']`  
  DS18B20   
  DS18S20  
  DS2438  
  EDS0064  
  EDS0065  
  EDS0066  
  EDS0067  
  EDS0068  
  EDS0071

- *Temperature High Alarm State*  
XML: `<TemperatureHighAlarmState>`  
State: `['owsTemperatureHighAlarmState']`  
  EDS0064  
  EDS0065  
  EDS0066  
  EDS0067  
  EDS0068  
  EDS0071

- *Temperature High Alarm Value (Degrees centigrade)*  
Alarms are programmed as signed integers.  
XML: `<TemperatureHighAlarmValue>`  
State: `['owsTemperatureHighAlarmValue']`  
  EDS0064 [W]  
  EDS0065 [W]  
  EDS0066 [W]  
  EDS0067 [W]  
  EDS0068 [W]  
  EDS0071 [W]  

- *Temperature High Conditional Search State*  
XML: `<TemperatureHighConditionalSearchState>`  
State: `['TemperatureHighConditionalSearchState']`  
  EDS0064 [W]  
  EDS0065 [W]  
  EDS0066 [W]  
  EDS0067 [W]  
  EDS0068 [W]  
  EDS0071 [W]  

- *Temperature Low Alarm State*  
XML: `<TemperatureLowAlarmState>`  
State: `['owsTemperatureLowAlarmState']`  
  EDS0064  
  EDS0065  
  EDS0066  
  EDS0067  
  EDS0068  
  EDS0071

- *Temperature Low Alarm Value (Degrees centigrade)*  
Alarms are programmed as signed integers.  
XML: `<TemperatureLowAlarmValue>`  
State: `['owsTemperatureLowAlarmValue']`  
  EDS0064 [W]  
  EDS0065 [W]  
  EDS0066 [W]  
  EDS0067 [W]  
  EDS0068 [W]  
  EDS0071 [W]  

- *Temperature Low Conditional Search State*  
XML: `<TemperatureLowConditionalSearchState>`  
State: `['owsTemperatureLowConditionalSearchState']`  
  EDS0064 [W]  
  EDS0065 [W]  
  EDS0066 [W]  
  EDS0067 [W]  
  EDS0068 [W]  
  EDS0071 [W]  

- *User Byte 1*  
Two bit storage register.
XML: `<UserByte1>`  
State: `['owsSensorUserByte1']`  
  DS18B20 [W]  
  DS18S20 [W]  

- *User Byte 2*    
Two bit storage register.
XML: `<UserByte2>`  
State: `['owsSensorUserByte2']`  
  DS18B20 [W]  
  DS18S20 [W]  

- *0 to 10 Volt Input High Alarm State (1-4) or (1-8) (Volts)*  
XML: `<v0to10VoltInput1HighAlarmState>`  
State: `['owsv0to10VoltInput1HighAlarmState']`   (1-8) (1-4)  
XML: `<v0to10VoltInput2HighAlarmState>`  
State: `['owsv0to10VoltInput2HighAlarmState']`   (1-8) (1-4)  
XML: `<v0to10VoltInput3HighAlarmState>`  
State: `['owsv0to10VoltInput3HighAlarmState']`   (1-8) (1-4)  
XML: `<v0to10VoltInput4HighAlarmState>`  
State: `['owsv0to10VoltInput3HighAlarmState']`   (1-8) (1-4)  
XML: `<v0to10VoltInput5HighAlarmState>`  
State: `['owsv0to10VoltInput3HighAlarmState']`   (1-8)  
XML: `<v0to10VoltInput6HighAlarmState>`  
State: `['owsv0to10VoltInput3HighAlarmState']`   (1-8)  
XML: `<v0to10VoltInput7HighAlarmState>`  
State: `['owsv0to10VoltInput3HighAlarmState']`   (1-8)  
XML: `<v0to10VoltInput8HighAlarmState>`  
State: `['owsv0to10VoltInput3HighAlarmState']`   (1-8)  
  EDS0082  
  EDS0085

- *0 to 10 Volt Input High Alarm Value (1-4) or (1-8)*  
Alarms are programmed as signed integers.  
XML: `<v0to10VoltInput1HighAlarmValue>`  
State: `['owsv0to10VoltInput1HighAlarmValue']`   (1-8) (1-4)  
XML: `<v0to10VoltInput2HighAlarmValue>`  
State: `['owsv0to10VoltInput2HighAlarmValue']`   (1-8) (1-4)  
XML: `<v0to10VoltInput3HighAlarmValue>`  
State: `['owsv0to10VoltInput3HighAlarmValue']`   (1-8) (1-4)  
XML: `<v0to10VoltInput4HighAlarmValue>`  
State: `['owsv0to10VoltInput3HighAlarmValue']`   (1-8) (1-4)  
XML: `<v0to10VoltInput5HighAlarmValue>`  
State: `['owsv0to10VoltInput3HighAlarmValue']`   (1-8)  
XML: `<v0to10VoltInput6HighAlarmValue>`  
State: `['owsv0to10VoltInput3HighAlarmValue']`   (1-8)  
XML: `<v0to10VoltInput7HighAlarmValue>`  
State: `['owsv0to10VoltInput3HighAlarmValue']`   (1-8)  
XML: `<v0to10VoltInput8HighAlarmValue>`  
State: `['owsv0to10VoltInput3HighAlarmValue']`   (1-8)  
  EDS0082 [W]  
  EDS0085 [W]  

- *0 to 10 Volt Input High Conditional Search State (1-4) or (1-8) (Volts)*  
XML: `<v0to10VoltInput1HighConditionalSearchState>`  
State: `['owsv0to10VoltInput1HighConditionalSearchState']`   (1-8) (1-4)  
XML: `<v0to10VoltInput2HighConditionalSearchState>`  
State: `['owsv0to10VoltInput2HighConditionalSearchState']`   (1-8) (1-4)  
XML: `<v0to10VoltInput3HighConditionalSearchState>`  
State: `['owsv0to10VoltInput3HighConditionalSearchState']`   (1-8) (1-4)  
XML: `<v0to10VoltInput4HighConditionalSearchState>`  
State: `['owsv0to10VoltInput3HighConditionalSearchState']`   (1-8) (1-4)  
XML: `<v0to10VoltInput5HighConditionalSearchState>`  
State: `['owsv0to10VoltInput3HighConditionalSearchState']`   (1-8)  
XML: `<v0to10VoltInput6HighConditionalSearchState>`  
State: `['owsv0to10VoltInput3HighConditionalSearchState']`   (1-8)  
XML: `<v0to10VoltInput7HighConditionalSearchState>`  
State: `['owsv0to10VoltInput3HighConditionalSearchState']`   (1-8)  
XML: `<v0to10VoltInput8HighConditionalSearchState>`  
State: `['owsv0to10VoltInput3HighConditionalSearchState']`   (1-8)  
  EDS0082 [W]  
  EDS0085 [W]  

- *0 to 10 Volt Input Low Alarm State (1-4) or (1-8)*  
XML: `<v0to10VoltInput1LowAlarmState>`  
State: `['owsv0to10VoltInput1LowAlarmState']`   (1-8) (1-4)  
XML: `<v0to10VoltInput2LowAlarmState>`  
State: `['owsv0to10VoltInput2LowAlarmState']`   (1-8) (1-4)  
XML: `<v0to10VoltInput3LowAlarmState>`  
State: `['owsv0to10VoltInput3LowAlarmState']`   (1-8) (1-4)  
XML: `<v0to10VoltInput4LowAlarmState>`  
State: `['owsv0to10VoltInput3LowAlarmState']`   (1-8) (1-4)  
XML: `<v0to10VoltInput5LowAlarmState>`  
State: `['owsv0to10VoltInput3LowAlarmState']`   (1-8)  
XML: `<v0to10VoltInput6LowAlarmState>`  
State: `['owsv0to10VoltInput3LowAlarmState']`   (1-8)  
XML: `<v0to10VoltInput7LowAlarmState>`  
State: `['owsv0to10VoltInput3LowAlarmState']`   (1-8)  
XML: `<v0to10VoltInput8LowAlarmState>`  
State: `['owsv0to10VoltInput3LowAlarmState']`   (1-8)  
  EDS0082  
  EDS0085

- *0 to 10 Volt Input Low Alarm Value (1-4) or (1-8) (Volts)*
Alarms are programmed as signed integers.  
XML: `<v0to10VoltInput1LowAlarmValue>`  
State: `['owsv0to10VoltInput1LowAlarmValue']`   (1-8) (1-4)  
XML: `<v0to10VoltInput2LowAlarmValue>`  
State: `['owsv0to10VoltInput2LowAlarmValue']`   (1-8) (1-4)  
XML: `<v0to10VoltInput3LowAlarmValue>`  
State: `['owsv0to10VoltInput3LowAlarmValue']`   (1-8) (1-4)  
XML: `<v0to10VoltInput4LowAlarmValue>`  
State: `['owsv0to10VoltInput3LowAlarmValue']`   (1-8) (1-4)  
XML: `<v0to10VoltInput5LowAlarmValue>`  
State: `['owsv0to10VoltInput3LowAlarmValue']`   (1-8)  
XML: `<v0to10VoltInput6LowAlarmValue>`  
State: `['owsv0to10VoltInput3LowAlarmValue']`   (1-8)  
XML: `<v0to10VoltInput7LowAlarmValue>`  
State: `['owsv0to10VoltInput3LowAlarmValue']`   (1-8)  
XML: `<v0to10VoltInput8LowAlarmValue>`  
State: `['owsv0to10VoltInput3LowAlarmValue']`   (1-8)  
  EDS0082 [W]  
  EDS0085 [W]  

- *0 to 10 Volt Input Low Conditional Search State (1-4) or (1-8) (Volts)*    
XML: `<v0to10VoltInput1LowConditionalSearchState>`  
State: `['owsv0to10VoltInput1LowConditionalSearchState']`   (1-8) (1-4)  
XML: `<v0to10VoltInput2LowConditionalSearchState>`  
State: `['owsv0to10VoltInput2LowConditionalSearchState']`   (1-8) (1-4)  
XML: `<v0to10VoltInput3LowConditionalSearchState>`  
State: `['owsv0to10VoltInput3LowConditionalSearchState']`   (1-8) (1-4)  
XML: `<v0to10VoltInput4LowConditionalSearchState>`  
State: `['owsv0to10VoltInput3LowConditionalSearchState']`   (1-8) (1-4)  
XML: `<v0to10VoltInput5LowConditionalSearchState>`  
State: `['owsv0to10VoltInput3LowConditionalSearchState']`   (1-8)  
XML: `<v0to10VoltInput6LowConditionalSearchState>`  
State: `['owsv0to10VoltInput3LowConditionalSearchState']`   (1-8)  
XML: `<v0to10VoltInput7LowConditionalSearchState>`  
State: `['owsv0to10VoltInput3LowConditionalSearchState']`   (1-8)  
XML: `<v0to10VoltInput8LowConditionalSearchState>`  
State: `['owsv0to10VoltInput3LowConditionalSearchState']`   (1-8)  
  EDS0082 [W]  
  EDS0085 [W]  

- *0 to 10 Volt Input Instant (1-4) or (1-8) (Volts)*  
XML: `<v0to10VoltInput1Instant>`  
State: `['owsv0to10VoltInput1Instant']`   (1-8) (1-4)  
XML: `<v0to10VoltInput2Instant>`  
State: `['owsv0to10VoltInput2Instant']`   (1-8) (1-4)  
XML: `<v0to10VoltInput3Instant>`  
State: `['owsv0to10VoltInput3Instant']`   (1-8) (1-4)  
XML: `<v0to10VoltInput4Instant>`  
State: `['owsv0to10VoltInput3Instant']`   (1-8) (1-4)  
XML: `<v0to10VoltInput5Instant>`  
State: `['owsv0to10VoltInput3Instant']`   (1-8)  
XML: `<v0to10VoltInput6Instant>`  
State: `['owsv0to10VoltInput3Instant']`   (1-8)  
XML: `<v0to10VoltInput7Instant>`  
State: `['owsv0to10VoltInput3Instant']`   (1-8)  
XML: `<v0to10VoltInput8Instant>`  
State: `['owsv0to10VoltInput3Instant']`   (1-8)  
  EDS0082  
  EDS0085

- *0 to 10 Volt Input Maximum (1-4) or (1-8) (Volts)*    
XML: `<v0to10VoltInput1Maximum>`  
State: `['owsv0to10VoltInput1Maximum']`   (1-8) (1-4)  
XML: `<v0to10VoltInput2Maximum>`  
State: `['owsv0to10VoltInput2Maximum']`   (1-8) (1-4)  
XML: `<v0to10VoltInput3Maximum>`  
State: `['owsv0to10VoltInput3Maximum']`   (1-8) (1-4)  
XML: `<v0to10VoltInput4Maximum>`  
State: `['owsv0to10VoltInput3Maximum']`   (1-8) (1-4)  
XML: `<v0to10VoltInput5Maximum>`  
State: `['owsv0to10VoltInput3Maximum']`   (1-8)  
XML: `<v0to10VoltInput6Maximum>`  
State: `['owsv0to10VoltInput3Maximum']`   (1-8)  
XML: `<v0to10VoltInput7Maximum>`  
State: `['owsv0to10VoltInput3Maximum']`   (1-8)  
XML: `<v0to10VoltInput8Maximum>`  
State: `['owsv0to10VoltInput3Maximum']`   (1-8)  
  EDS0082  
  EDS0085

- *0 to 10 Volt Input Minimum (1-4) or (1-8) (Volts)*  
XML: `<v0to10VoltInput1Minimum>`  
State: `['owsv0to10VoltInput1Minimum']`   (1-8) (1-4)  
XML: `<v0to10VoltInput2Minimum>`  
State: `['owsv0to10VoltInput2Minimum']`   (1-8) (1-4)  
XML: `<v0to10VoltInput3Minimum>`  
State: `['owsv0to10VoltInput3Minimum']`   (1-8) (1-4)  
XML: `<v0to10VoltInput4Minimum>`  
State: `['owsv0to10VoltInput3Minimum']`   (1-8) (1-4)  
XML: `<v0to10VoltInput5Minimum>`  
State: `['owsv0to10VoltInput3Minimum']`   (1-8)  
XML: `<v0to10VoltInput6Minimum>`  
State: `['owsv0to10VoltInput3Minimum']`   (1-8)  
XML: `<v0to10VoltInput7Minimum>`  
State: `['owsv0to10VoltInput3Minimum']`   (1-8)  
XML: `<v0to10VoltInput8Minimum>`  
State: `['owsv0to10VoltInput3Minimum']`   (1-8)
  EDS0082
  EDS0085

- *4 to 20 Milliamp High Alarm State (1-4) or (1-8) (Milliamps)*    
XML: `<v4to20mAInput1HighAlarmState>` (1-8) (1-4)  
XML: `<v4to20mAInput2HighAlarmState>` (1-8) (1-4)  
XML: `<v4to20mAInput3HighAlarmState>` (1-8) (1-4)  
XML: `<v4to20mAInput4HighAlarmState>` (1-8) (1-4)  
XML: `<v4to20mAInput5HighAlarmState>` (1-8)  
XML: `<v4to20mAInput6HighAlarmState>` (1-8)  
XML: `<v4to20mAInput7HighAlarmState>` (1-8)  
XML: `<v4to20mAInput8HighAlarmState>` (1-8)  
  EDS0080 (1-8)  
  EDS0083 (1-4)

- *4 to 20 Milliamp High Alarm Value (1-4) or (1-8) (Milliamps)*  
Alarms are programmed as signed integers.  
XML: `<v4to20mAInput1HighAlarmValue>` (1-8) (1-4)  
XML: `<v4to20mAInput2HighAlarmValue>` (1-8) (1-4)  
XML: `<v4to20mAInput3HighAlarmValue>` (1-8) (1-4)  
XML: `<v4to20mAInput4HighAlarmValue>` (1-8) (1-4)  
XML: `<v4to20mAInput5HighAlarmValue>` (1-8)  
XML: `<v4to20mAInput6HighAlarmValue>` (1-8)  
XML: `<v4to20mAInput7HighAlarmValue>` (1-8)  
XML: `<v4to20mAInput8HighAlarmValue>` (1-8)  
  EDS0080 (1-8)  
  EDS0083 (1-4)

- *4 to 20 Milliamp High Conditional Search State (1-4) or (1-8) (Milliamps)*    
XML: `<v4to20mAInput1HighConditionalSearchState>` (1-8) (1-4)  
XML: `<v4to20mAInput2HighConditionalSearchState>` (1-8) (1-4)  
XML: `<v4to20mAInput3HighConditionalSearchState>` (1-8) (1-4)  
XML: `<v4to20mAInput4HighConditionalSearchState>` (1-8) (1-4)  
XML: `<v4to20mAInput5HighConditionalSearchState>` (1-8)  
XML: `<v4to20mAInput6HighConditionalSearchState>` (1-8)  
XML: `<v4to20mAInput7HighConditionalSearchState>` (1-8)  
XML: `<v4to20mAInput8HighConditionalSearchState>` (1-8)  
  EDS0080 [W]   (1-8)  
  EDS0083 [W]   (1-4)

- *4 to 20 Milliamp Input Instant (1-4) or (1-8) (Milliamps)*    
XML: `<v4to20mAInput1Instant>` (1-8) (1-4)  
XML: `<v4to20mAInput2Instant>` (1-8) (1-4)  
XML: `<v4to20mAInput3Instant>` (1-8) (1-4)  
XML: `<v4to20mAInput4Instant>` (1-8) (1-4)  
XML: `<v4to20mAInput5Instant>` (1-8)  
XML: `<v4to20mAInput6Instant>` (1-8)  
XML: `<v4to20mAInput7Instant>` (1-8)  
XML: `<v4to20mAInput8Instant>` (1-8)  
  EDS0080 (1-8)  
  EDS0083 (1-4)

- *4 to 20 Milliamp Low Alarm State (1-4) or (1-8) (Milliamps)*    
XML: `<v4to20mAInput1LowAlarmState>` (1-8) (1-4)  
XML: `<v4to20mAInput2LowAlarmState>` (1-8) (1-4)  
XML: `<v4to20mAInput3LowAlarmState>` (1-8) (1-4)  
XML: `<v4to20mAInput4LowAlarmState>` (1-8) (1-4)  
XML: `<v4to20mAInput5LowAlarmState>` (1-8)  
XML: `<v4to20mAInput6LowAlarmState>` (1-8)  
XML: `<v4to20mAInput7LowAlarmState>` (1-8)  
XML: `<v4to20mAInput8LowAlarmState>` (1-8)  
  EDS0080 (1-8)  
  EDS0083 (1-4)

- *4 to 20 Milliamp Low Alarm Value (1-4) or (1-8) (Milliamps)*  
Alarms are programmed as signed integers.  
XML: `<v4to20mAInput1LowAlarmValue>` (1-8) (1-4)  
XML: `<v4to20mAInput2LowAlarmValue>` (1-8) (1-4)  
XML: `<v4to20mAInput3LowAlarmValue>` (1-8) (1-4)  
XML: `<v4to20mAInput4LowAlarmValue>` (1-8) (1-4)  
XML: `<v4to20mAInput5LowAlarmValue>` (1-8)  
XML: `<v4to20mAInput6LowAlarmValue>` (1-8)  
XML: `<v4to20mAInput7LowAlarmValue>` (1-8)  
XML: `<v4to20mAInput8LowAlarmValue>` (1-8)  
  EDS0080 (1-8) [W]  
  EDS0083 (1-4) [W]  

- *4 to 20 Milliamp Low Conditional Search State (1-4) or (1-8) (Milliamps)*  
XML: `<v4to20mAInput1LowConditionalSearchState>` (1-8) (1-4)  
XML: `<v4to20mAInput2LowConditionalSearchState>` (1-8) (1-4)  
XML: `<v4to20mAInput3LowConditionalSearchState>` (1-8) (1-4)  
XML: `<v4to20mAInput4LowConditionalSearchState>` (1-8) (1-4)  
XML: `<v4to20mAInput5LowConditionalSearchState>` (1-8)  
XML: `<v4to20mAInput6LowConditionalSearchState>` (1-8)  
XML: `<v4to20mAInput7LowConditionalSearchState>` (1-8)  
XML: `<v4to20mAInput8LowConditionalSearchState>` (1-8)  
  EDS0080 [W]   (1-8)  
  EDS0083 [W]   (1-4)

- *4 to 20 Milliamp Input Maximum (1-4) or (1-8) (Milliamps)*  
XML: `<v4to20mAInput1Maximum>` (1-8) (1-4)  
XML: `<v4to20mAInput2Maximum>` (1-8) (1-4)  
XML: `<v4to20mAInput3Maximum>` (1-8) (1-4)  
XML: `<v4to20mAInput4Maximum>` (1-8) (1-4)  
XML: `<v4to20mAInput5Maximum>` (1-8)  
XML: `<v4to20mAInput6Maximum>` (1-8)  
XML: `<v4to20mAInput7Maximum>` (1-8)  
XML: `<v4to20mAInput8Maximum>` (1-8)  
  EDS0080 (1-8)  
  EDS0083 (1-4)

- *4 to 20 Milliamp Input Minimum (1-4) or (1-8) (Milliamps)*  
XML: `<v4to20mAInput1Minimum>` (1-8) (1-4)  
XML: `<v4to20mAInput2Minimum>` (1-8) (1-4)  
XML: `<v4to20mAInput3Minimum>` (1-8) (1-4)  
XML: `<v4to20mAInput4Minimum>` (1-8) (1-4)  
XML: `<v4to20mAInput5Minimum>` (1-8)  
XML: `<v4to20mAInput6Minimum>` (1-8)  
XML: `<v4to20mAInput7Minimum>` (1-8)  
XML: `<v4to20mAInput8Minimum>` (1-8)  
  EDS0080 (1-8)  
  EDS0083 (1-4)

- *Vad (Millivolts)*    
XML: `<Vad>`  
State: `['owsVad']`  
  DS2438

- *VCC Control*  
XML: `<VCCControl>`  
State: `['owsVCCControl']`  
  DS2450 [W]  

- *Vcc Power Status*  
XML: `<VccPowerStatus>`  
State: `['owsVccPowerStatus']`  
  DS2408

- *Vdd (Volts)*    
XML: `<Vdd>`  
State: `['owsVdd']`  
  DS2438

- *Version*  
XML: `<Version>`  
State: `['owsVersion']`  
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

- *Vibration High Alarm State (units?)*    
XML: `<VibrationHighAlarmState>`  
State: `['owsVibrationHighAlarmState']`  
  EDS0070

- *Vibration High Alarm Value (units?)*  
Alarms are programmed as signed integers.  
Range:  Min: 0 Max: 1023   
XML: `<VibrationHighAlarmValue>`  
State: `['owsVibrationHighAlarmValue']`  
  EDS0070

- *Vibration High Conditional Search State (units?)*    
XML: `<VibrationHighConditionalSearchState>`  
State: `['owsVibrationHighConditionalSearchState']`  
  EDS0070 [W]  

- *Vibration Instant (units?)*    
XML: `<VibrationInstant>`  
State: `['owsVibrationInstant']`  
  EDS0070

- *Vibration Low Alarm State (units?)*    
XML: `<VibrationLowAlarmState>`  
State: `['owsVibrationLowAlarmState']`  
  EDS0070

- *Vibration Low Alarm Value (units?)*  
Alarms are programmed as signed integers.   
Range:  Min: 0 Max: 1023  
XML: `<VibrationLowAlarmValue>`  
State: `['owsVibrationLowAlarmValue']`  
  EDS0070

- *Vibration Low Conditional Search State (units?)*  
XML: `<VibrationLowConditionalSearchState>`  
State: `['owsVibrationLowConditionalSearchState']`  
  EDS0070 [W]  

- *Vibration Maximum- (units?)*  
XML: `<VibrationMaximum>`  
State: `['owsVibrationMaximum']`  
  EDS0070

- *Vibration Minimum (units?)*    
XML: `<VibrationMinimum>`  
State: `['owsVibrationMinimum']`  
  EDS0070

- *Vibration Peak (units?)*    
XML: `<VibrationPeak>`  
State: `['owsVibrationPeak']`  
  EDS0070

- *Vsense (Millivolts)*    
XML: `<Vsense>`  
State: `['owsVsense']`  
  DS2438

- *Voltage Channel (1-3)*  
XML: `<VoltageChannel1>`  
State: `['owsVoltageChannel1']`  
XML: `<VoltageChannel2>`  
State: `['owsVoltageChannel2']`  
XML: `<VoltageChannel3>`  
State: `['owsVoltageChannel3']`  
  OWSERVER-ENET2  
  OWServer_v2G-WiFi

- *Voltage Power*  
The voltage of the power supply  
XML: `<VoltagePower>`  
State: `['owsVoltagePower']`  
  OWSERVER-ENET2  
  OWServer_v2G-WiFi

- *HA7Net:*  
Under development.
