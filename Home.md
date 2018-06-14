# TankUtility

This [Indigo](http://www.indigodomo.com/) plugin integrates [TankUtility](http://www.tankutility.com) sensors as [Indigo](http://www.indigodomo.com/docs/overview) devices. 

Install the plugin as normal for Indigo plugins.  Enter your TankUtility username and password in the plugin configuration dialog box.  The plugin will automatically create Indigo devices for each TankUtility sensor as needed.

The plugin does not poll the TankUtility server on an internal schedule.  All polls are done by using Indigo Actions.  Since the TankUtility sensor only sends updates to the server once a day, frequent polls are un-necessary.  Set up an Indigo scheduled event to run once per day to run the "DailyUpdate" action.

The DailyUpdate action downloads the most current readings from the TankUtility servers, and calculates usage data since the last DailyUpdate.  This data is available in the sensor custom states.

You can also set up a monthly schedule for the "MonthlyUpdate" action.  This will calculate monthly usage data.

Warning:  At present, the plugin does not do anything special when the tank is filled, so you will get negative usage numbers for that period (both daily and monthly).  Suggestions on how to handle tank fills (manual action or auto-detection) are welcome.  Please use the GitHub Issues page for the plugin project.
