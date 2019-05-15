![Plugin Configuration](img/img_plugin_config_dialog.png)

All settings that affect the plugin’s overall operations are found in the 
Plugin Configuration dialog. The settings are divided into four sections: 
Plugin Settings, Update Notification Settings, Debug Settings and Data 
Upload Settings. There is a fair bit of stuff that is happening behind the 
scenes when you choose to open the plugin configuration menu. You may even 
see a beach ball briefly—this is normal. Please be patient and try not to 
force something to happen. Are you ready to look at the settings? Good. 
Then we’ll begin.

#### Plugin Settings  
WUnderstation Plugin Settings control the way in which the plugin 
interacts with the PWS system. There are only three main plugin settings: 
the Station ID, Password and Upload Frequency. The Station ID and 
Password are obtained from WU directly, through its PWS portal. Users 
must obtain their own Station ID and Password, and enter these values 
into the appropriate fields. Users should also select their preferred 
upload setting. This controls how often the plugin will upload your PWS 
data. The value is in seconds. Presently, the plugin doesn’t directly 
support the RapidFire protocol.

- *Update Notifications*  
The plugin update notification settings tell the plugin to alert you 
when a new version of the plugin is available. To enable notifications, 
check the appropriate box and enter a valid email address. This facility 
also requires that the user enable Indigo’s ability to send and receive 
email messages. The plugin does not send messages on its own or collect 
any information about usage. All personal information is stored on the 
user’s machine.

- *Debugging*  
If things aren’t working the way that you expect them to, turning on the 
debugging facility within the plugin can help us isolate the cause, and 
the output is tremendously useful when reporting bugs. There are three 
levels of debug logging—Low, Medium and High. Selecting Low, provides a 
minimal amount of debug logging (still a lot, really.) Medium provides 
for a pretty massive amount of logging (but keeps all sensitive data like 
Station ID, Password, and email address from being displayed.) A setting 
of High will allow this sensitive information to be logged, so use with 
care when posting log results to a public place.

That’s the extent of the settings that affect the overall operation of 
the plugin. But we’re still not done setting up our WUnderstation 
Plugin implementation. Now we must select the data that we want to 
upload.

#### Data Upload Settings  
The plugin supports uploading data that are stored in Indigo Variables. 
Therefore, in order to upload any data, they must first be stored in a 
variable—it is recommended that users choose a naming convention (and 
probably a special folder) to make identifying these values easier. I 
recommend starting variable names with “WU”; for example, WUtemp1, 
WUtemp2, WUhumidity, etc. Once that’s done (you can always add more 
later, but you need at least one to get started) you’re ready to move 
on to the next step.

There are presently over 50 data elements that users can choose to 
upload for their individual PWS implementation. These values are broken 
down into two sub-categories within the plugin: Weather Data and Air 
Quality Data. All settings are controlled with drop-down menus which 
are automatically pre-populated with all Indigo Variables. Simply 
select the PWS value you want to assign by clicking the appropriate 
drop-down menu, and selecting the appropriate Indigo Variable. You 
“own” the data that you select—in other words, if you select a 
humidity variable under a temperature field, that is what the plugin 
will try to upload. There is very little error-checking in this regard 
so please choose wisely. There are more variables than can easily be 
shown with a simple screen shot, but I’ll highlight a few points below 
that are of particular note:

- *Weather Data*  
Some weather fields have options for multiples of the same type of 
data—for example, the PWS network support up to four values for outdoor 
temperature, soil temperature, soil moisture, and so on. In instances 
where you are uploading fewer values, always start with the first one. 
For example, always populate Outdoor Temperature 1 before populating 
Outdoor Temperature 2.

    *Barometric Pressure*  
    [barometric pressure inches]   
    Float, must be greater than zero.

    *Current Clouds*  
    [Text - SKC, FEW, SCT, BKN, OVC]  
    String.
    
    *Current Weather*  
    [metar style (+RA)]  
    String.
    
    *Indoor Humidity*  
    [% indoor humidity 0-100]  
    Float. Must be between 0 and 100 inclusive.
    
    *Indoor Temperature*  
    [F indoor temperature F]  
    Float.
    
    *Leaf Wetness 1*  
    [%]  
    Float. Must be between 0 and 100 inclusive.
    
    *Leaf Wetness 2*  
    [%]  
    Float. Must be between 0 and 100 inclusive.
    
    *Outdoor Dewpoint*  
    [F outdoor dewpoint F]  
    Float.
    
    *Outdoor Humidity*  
    [% outdoor humidity 0-100%]  
    Float, must be between 0 and 100 inclusive.
    
    *Outdoor Temperature 1*  
    [F outdoor temperature]  
    Float.
    
    *Outdoor Temperature 2*  
    [F outdoor temperature]  
    Float.
    
    *Outdoor Temperature 3*  
    [F outdoor temperature]  
    Float.
    
    *Outdoor Temperature 4*  
    [F outdoor temperature]  
    Float.
    
    *Rain All Day*  
    [rain inches so far today in local time]  
    Float, must be greater than or equal to zero.
    
    *Rain Last Hour*  
    [rain inches over the past hour]  
    Float, must be greater than or equal to zero.
    
    *Soil Moisture 1*  
    [%]  
    Float. Must be between 0 and 100 inclusive.
    
    *Soil Moisture 2*  
    [%]  
    Float. Must be between 0 and 100 inclusive.
    
    *Soil Moisture 3*  
    [%]  
    Float. Must be between 0 and 100 inclusive.
    
    *Soil Moisture 4*  
    [%]  
    Float. Must be between 0 and 100 inclusive.
    
    *Soil Temperature 1*  
    [F soil temperature]  
    Float.
    
    *Soil Temperature 2*  
    [F soil temperature]  
    Float.
    
    *Soil Temperature 3*  
    [F soil temperature]  
    Float.
    
    *Soil Temperature 4*  
    [F soil temperature]  
    Float.
    
    *Solar Radiation*  
    [Watts per square meter. W/m^2]  
    Float. Must be greater than or equal to zero.
    
    *Ultra Violet Index*  
    [Index]  
    Integer. Must be greater than or equal to zero.
    
    *Visibility*  
    [nautical miles visibility]  
    Float. Must be greater than or equal to zero.
    
    *Wind Direction*  
    [0-360 instantaneous wind direction]  
    Integer, must be greater than or equal to zero.
    
    *Wind Direction Average 10 Minutes*  
    [0-360 past 10 minutes wind gust direction]  
    Integer, must be between 0 and 360 inclusive.
    
    *Wind Direction Average 2 Minutes*  
    [0-360 2 minute average wind direction]  
    Integer, must be between 0 and 360 inclusive.
    
    *Wind Speed*  
    [mph instantaneous wind speed]  
    Float, must be greater than or equal to zero.
    
    *Wind Speed Average 10 Minutes*  
    [mph past 10 minutes wind gust mph]  
    Float, must be greater than or equal to zero.
    
    *Wind Speed Average 2 Minutes*  
    [mph 2 minute average wind speed mph]  
    Float, must be greater than or equal to zero.
    
    *Wind Speed Gust*  
    [mph current wind gust, using software specific time period]  
    Float, must be greater than or equal to zero.
    
    *Wind Speed Gust Direction*  
    [0-360 using software specific time period] 
    Integer, must be between 0 and 360 inclusive.

- *Air Quality Data*  
There is a high degree of likelihood that you will not use most of the 
air quality fields that are supported by the PWS network. That said, 
the plugin is completely agnostic about this and supports all available 
fields.

    [NO2 computed, NOx-NO PPB]
    
    [NO2 computed, NOy-NO PPB]
    
    [NO3 ion (nitrate, not adjusted for ammonium ion) UG/M3]
    
    [PM10 mass - PM10 mass]
    
    [PM2.5 mass - UG/M3]
    
    [SO4 ion (sulfate, not adjusted for ammonium ion) UG/M3]
    
    [trace levels PPB]
    
    *Aethalometer*  
    [UV-AETH (second channel of Aethalometer at 370 nm for aromatic organic compounds) UG/M3]
    
    *Black Carbon*  
    [BC (black carbon at 880 nm) UG/M3]
    
    *Carbon Monoxide*  
    [CO (carbon monoxide), conventional ppm]
    
    *Carbon Monoxide Trace*  
    [CO trace levels PPB]
    
    *Elemental Carbon*  
    [EC (elemental carbon) – PM2.5 UG/M3]
    
    *Nitric Oxide*  
    [NO (nitric oxide) PPB]
    
    *Nitrogen Dioxide*  
    [(nitrogen dioxide), true measure PPB]
    
    *Nitrogen Oxides*  
    [NOx (nitrogen oxides) - PPB]
    
    *Organic Carbon*  
    [OC (organic carbon, not adjusted for oxygen and hydrogen) – PM2.5 UG/M3]
    
    *Ozone*  
    [Ozone - PPB]
    
    *Sulfur Dioxide*  
    [(sulfur dioxide), conventional PPB]
    
    *Total Reactive Nitrogen*  
    [NOy (total reactive nitrogen) - PPB]

***IMPORTANT NOTE  
It is important to note that you are responsible for the data you 
upload to Weather Underground. For example, it's possible that you 
could report the brightness of a light as the outside temperature. 
So be careful and choose wisely. Please do not upload data that's 
obtained from another service. In other words, don’t take data from 
your national weather bureau and upload it as your own. Please use 
the plugin to upload only data that you have generated through sensors, 
math, and personal weather stations. Uploading others’ data is 
completely and totally uncool.***
