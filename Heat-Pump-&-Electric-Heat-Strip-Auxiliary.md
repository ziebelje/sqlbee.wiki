## Heat Pump & Electric Heat Strip Auxiliary

These are the recommended settings for a system with a heat pump (compressor) as the primary with electric heat strips as auxiliary. If a setting is not present on this list it is not related to this configuration. You may also have more or less settings available to you depending on your specific equipment. For example: your compressor may only have a single stage and thus the compressor stage 2 settings would be hidden on your ecobee.

To get to these settings, you will need to use the Ecobee itself; they are not available in the app or web portal. Touch the menu icon on the bottom left > Settings (Preferences & Defaults) > Installation settings > Thresholds.

**These are recommendations only and may not be the optimal settings for your home. Please take time to understand each setting and consult with a professional if necessary.**

### A Note About Aux Heat
These settings are meant to provide acceptable comfort while minimizing aux heat usage (because it's expensive). In general your house will maintain your setpoint when the outdoor temperature is above 25°F or so. Below that temperature your home may be a bit cooler on average and take longer to warm up. You may wish to tweak some settings to allow the aux heat to run more often in these situations if you desire more comfort.

### Compressor Min Cycle Off Time [(?)](Threshold-Definitions#compressor-min-cycle-off-time)
600 seconds  
_Require the compressor to remain off for 10 minutes before turning back on._

### Compressor Min Outdoor Temperature [(?)](Threshold-Definitions#compressor-min-outdoor-temperature)
Disabled  
_Always use the compressor no matter how cold it is outside. Your aux heat may kick on to supplement when it's too cold._

### AC Overcool Max [(?)](Threshold-Definitions#ac-overcool-max)
Disabled  
_Don't cool past the setpoint for extra dehumidification._

### Aux Heat Max Outdoor Temperature [(?)](Threshold-Definitions#aux-heat-max-outdoor-temperature)
Variable

This is something that you will need to determine on your own. To minimize aux usage you will want to set this value to 0°F and watch your system monitor on the ecobee website. Find the outdoor temperature at which your compressor can no longer heat your home to the requested setpoint.

Here's an example of what to look for. Notice how the indoor temperature (white line) begins to drop when the outdoor temperature reaches about 13°F even though the compressor is running. The outdoor temperature at this point is the value you should use here (this is often referred to as your "balance point"). If you are ok with your home getting a few degrees cooler then you can set this value even lower to save money.

[![test](https://i.imgur.com/QP2SwHX.png)](https://i.imgur.com/QP2SwHX.png)

On the other hand, for maximum comfort and cost, set this value to 70°F. This will allow the aux heat to turn on frequently to rapidly heat your home when you want a temperature increase.

### Heat Differential Temperature [(?)](Threshold-Definitions#heat-differential-temperature)
2°F  
_Let your home get 2°F cooler than the setpoint before enabling heat. Lower this slightly for more comfort._

### Heat Dissipation Time [(?)](Threshold-Definitions#heat-dissipation-time)
30 seconds  
_Run the fan for 30 seconds after the heat turns off to blow the remaining hot air out of the ductwork._

### Aux Min On Time [(?)](Threshold-Definitions#aux-min-on-time)
5 minutes  
_Require the aux heat to run for at least 5 minutes at a time._

### Cool Differential Temperature [(?)](Threshold-Definitions#cool-differential-temperature)
2°F  
_Let your home get 2°F warmer than the setpoint before enabling AC. Lower this slightly for more comfort._

### Cool Dissipation Time [(?)](Threshold-Definitions#cool-dissipation-time)
30 seconds  
_Run the fan for 30 seconds after the AC turns off to blow the remaining cool  air out of the ductwork._

### Compressor Min On Time [(?)](Threshold-Definitions#compressor-min-on-time)
5 minutes  
_Require the compressor to run for at least 5 minutes at a time._

### Compressor Reverse Staging [(?)](Threshold-Definitions#compressor-reverse-staging)
On  
_Start the compressor in stage 1, ramp up to further stages if necessary, then drop back to stage 1 to finish._

### Compressor Stage 2 Temperature Delta [(?)](Threshold-Definitions#compressor-stage-2-temperature-delta)
3°F  
_Enable stage 2 when the actual temperature is 3°F below the desired temperature._

### Compressor Stage 1 Max Runtime [(?)](Threshold-Definitionscompressor-stage-1-max-runtime)
Not Used  
_Compressor staging is done via temperature delta, not time run._

### Compressor to Aux Temperature Delta [(?)](Threshold-Definitions#compressor-to-aux-temperature-delta)
5°F  
_Enable aux heat when the actual temperature is 5°F below the desired temperature._

### Compressor to Aux Runtime [(?)](Threshold-Definitions#compressor-to-aux-runtime)
Not Used  
_Compressor staging is done via temperature delta, not time run._

### Aux Reverse Staging [(?)](Threshold-Definitions#aux-reverse-staging)
On  
_Start the compressor in stage 1, ramp up to further stages and then aux if necessary, then drop back to stage 1 to finish._