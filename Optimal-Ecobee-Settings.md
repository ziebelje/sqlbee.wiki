# Introduction

Many people have questions about what the optimal settings are for their system. Since everybody's climate, home, equipment, and comfort preferences are different, your best configuration will likely differ from others.

To get to these settings, you will need to use the Ecobee itself; they are not available in the app or web portal. Touch the menu icon on the bottom left > Settings (Preferences & Defaults) > Installation settings > Thresholds.

Much of this information was sourced directly from the [ecobee user manual](https://www.ecobee.com/wp-content/uploads/2014/09/ecobee3_UserGuide1.pdf).

# Definitions

## Auto Heat/Cool
Allows you to use auto mode on the ecobee; useful in the Spring or Fall when you may want to heat or cool your home without having to manually switch between modes.

## Heat/Cool Min Delta
Used in auto mode only, this is the minimum difference in your heat/cool setpoints. When set to 5°F, if you set your heat to 65°F then you must have your cool set to at least 70°F. The lower this value the faster your system will switch modes. For example, if your home is in cool mode during the day in the Spring and the temperature begins to drop in the evening, your system will be able to enter heat mode faster (depending on your setpoints) the lower this value is.

## Compressor Min Cycle Off Time
This enforces a minimum time that the compressor must be off between cycles. This ensures the compressor does not short cycle (which could negatively affect the operating life of the system). This time is adjustable from 240–900 seconds.

In general, higher values are better for your system but will give you larger temperature swings. Lower values are worse for your system (and more expensive) but provide more comfort.

## Compressor Min Outdoor Temperature
This is the outdoor temperature where your compressor will no longer be allowed to run. Even though a heat pump becomes much less efficient and useful at temperatures below 20°F, it still works. This feature is typically used for air-to-air source heat pumps.

## AC Overcool Max
Uses the air conditioning to reduce the humidity by cooling beyond the current set point by the configured amount. Note that cooling is still determined by the set point, and the system will not resume cooling until the temperature rises above the current set point. For example, if your cooling set point is 75°F, and this value is set to 2°F, it will allow the AC to overcool to 73°F if the humidity set point has not been met.

## Aux Heat Max Outdoor Temperature
This is the maximum outdoor temperature above which the auxiliary heat will not be engaged.

## Heat Differential Temperature
## Heat Dissipation Time
## Aux Min On Time
## Cool Differential
## Cool Dissipation Time
## Compressor Min On Time
## Compressor Reverse Staging
## Compressor Stage 2 Temperature Delta
## Compressor Stage 1 Max Runtime
## Compressor to Aux Temperature Delta
## Compressor to Aux Runtime
## Aux Reverse Staging
## Temperature Correction
## Humidity Correction
## Thermal Protect
## Installer Code


# Settings

## Heat Pump + Electric Heat Strip Auxiliary


### Auto Heat/Cool
Recommendation: Enable

### Heat/Cool Min Delta
Recommendation: 5°F

You may set this as low as 2°F for maximum comfort, although the difference will be minimal.

### Compressor Min Cycle Off Time
Recommendation: 600 seconds

### Compressor Min Outdoor Temperature
Recommendation: Disabled

### AC Overcool Max
Recommendation: Disabled

### Aux Heat Max Outdoor Temperature
Recommendation: Variable
This is something that you will need to determine on your own. For maximum comfort and cost, set this value to 70°F. This will allow the aux heat to turn on frequently to rapidly heat your home when you want a temperature increase. To minimize aux usage you will want to set this value to 0°F and watch your system monitor on the ecobee website. Find the outdoor temperature at which your compressor can no longer heat your home to the requested setpoint.

Here's an example of what to look for. Notice how the indoor temperature (white line) begins to drop when the outdoor temperature reaches about 13°F even though the compressor is running. This is the value you should use here. If you are ok with your home getting a few degrees cooler then you can set this value even lower to save money.

[![test](https://i.imgur.com/QP2SwHX.png)](https://i.imgur.com/QP2SwHX.png)

### Heat Differential Temperature
### Heat Dissipation Time
### Aux Min On Time
### Cool Differential
### Cool Dissipation Time
### Compressor Min On Time
### Compressor Reverse Staging
### Compressor Stage 2 Temperature Delta
### Compressor Stage 1 Max Runtime
### Compressor to Aux Temperature Delta
### Compressor to Aux Runtime
### Aux Reverse Staging
### Temperature Correction
### Humidity Correction
### Thermal Protect
### Installer Code
