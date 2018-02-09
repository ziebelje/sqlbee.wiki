## Heat Pump & Electric Heat Strip Auxiliary

These are the recommended settings for a system with a heat pump (compressor) as the primary with electric heat strips as auxiliary. If a setting is not present on this list it is not related to this configuration. You may also have more or less settings available to you depending on your specific equipment. For example: your compressor may only have a single stage and thus the compressor stage 2 settings would be hidden on your ecobee.

### Auto Heat/Cool [(?)](Threshold-Definitions#auto-heatcool)
Enable

### Heat/Cool Min Delta [(?)](Threshold-Definitions#heatcool-min-delta)
5°F

You may set this as low as 2°F for maximum comfort, although the difference will be minimal.

### Compressor Min Cycle Off Time [(?)](Threshold-Definitions#compressor-min-cycle-off-time)
600 seconds

### Compressor Min Outdoor Temperature [(?)](Threshold-Definitions#compressor-min-outdoor-temperature)
Disabled

### AC Overcool Max [(?)](Threshold-Definitions#ac-overcool-max)
Disabled

### Aux Heat Max Outdoor Temperature [(?)](Threshold-Definitions#aux-heat-max-outdoor-temperature)
Variable

This is something that you will need to determine on your own. To minimize aux usage you will want to set this value to 0°F and watch your system monitor on the ecobee website. Find the outdoor temperature at which your compressor can no longer heat your home to the requested setpoint.

Here's an example of what to look for. Notice how the indoor temperature (white line) begins to drop when the outdoor temperature reaches about 13°F even though the compressor is running. This is the value you should use here. If you are ok with your home getting a few degrees cooler then you can set this value even lower to save money.

[![test](https://i.imgur.com/QP2SwHX.png)](https://i.imgur.com/QP2SwHX.png)

On the other hand, for maximum comfort and cost, set this value to 70°F. This will allow the aux heat to turn on frequently to rapidly heat your home when you want a temperature increase.

### Heat Differential Temperature [(?)](Threshold-Definitions#heat-differential-temperature)
2°F

Lower this slightly for more comfort.

### Heat Dissipation Time [(?)](Threshold-Definitions#heat-dissipation-time)
30 seconds

### Aux Min On Time [(?)](Threshold-Definitions#aux-min-on-time)
5 minutes

### Cool Differential Temperature [(?)](Threshold-Definitions#cool-differential-temperature)
2°F

Lower this slightly for more comfort.

### Cool Dissipation Time [(?)](Threshold-Definitions#cool-dissipation-time)
30 seconds

### Compressor Min On Time [(?)](Threshold-Definitions#compressor-min-on-time)
5 minutes

### Compressor Reverse Staging [(?)](Threshold-Definitions#compressor-reverse-staging)
todo

### Compressor Stage 2 Temperature Delta [(?)](Threshold-Definitions#compressor-stage-2-temperature-delta)
todo

### Compressor Stage 1 Max Runtime [(?)](Threshold-Definitionscompressor-stage-1-max-runtime)
todo

### Compressor to Aux Temperature Delta [(?)](Threshold-Definitions#compressor-to-aux-temperature-delta)
todo

### Compressor to Aux Runtime [(?)](Threshold-Definitions#compressor-to-aux-runtime)
todo

### Aux Reverse Staging [(?)](Threshold-Definitions#aux-reverse-staging)
todo

### Temperature Correction [(?)](Threshold-Definitions#temperature-correction)
todo

### Humidity Correction [(?)](Threshold-Definitions#humidity-correction)
todo

### Thermal Protect [(?)](Threshold-Definitions#thermal-protect)
todo