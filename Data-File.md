_Page last updated for RMMBY Core Version 0.6.1_

The data file provides an easy way to change various values without having to rebuild the RMMBY .dll. 

You can also update the data file while your game is running. Reload the mod menu and the changes will take effect. 

The data file will also store enabled mods. Make sure to remove those when you release your version of RMMBY.

The rest of this page will describe the available options for the data file.

# RMMBY Data

### RMMBYVariant
This is the name of your version of RMMBY. This is only used by the GameBanana 1-Click Application. The GameBanana 1-Click Application will display this value in multiple places.

You can remove "RMMBYVariant" if you don't include the GameBanana 1-Click Application.

# GB Data

### GBOneClick
> **Required Value**

This lets RMMBY know if the GameBanana 1-Click Application is included. If the GameBanana 1-Click Application is included, set the value to "Enabled". If it is not included, set the value to anything else.

### GBSchema
This is what GameBanana will include at the beginning of the 1-Click url to let Windows know it needs to launch your GameBanana 1-Click Application. This must be unique to your game.

You can remove "GBSchema" if you don't include the GameBanana 1-Click Application.

### GBRegDefault
This is the name associated with "GBSchema" in the registry. It doesn't do anything, it just helps to let you know what this is for when looking at the registry.

You can remove "GBRegDefault" if you don't include the GameBanana 1-Click Application.

### GBOneClickExe
This is the name of the GameBanana 1-Click Application's executable. In most cases, this should stay as "RMMBYGB.exe". Changing it should only be necessary if you gave the executable file a new name.

You can remove "GBOneClickExe" if you don't include the GameBanana 1-Click Application.

# ModList Data

### ModListStartPosition
> **Required Value**

This contains the X and Y positions of the first created mod button in the mod menu.

### ModListYDistance
> **Required Value**

This contains the vertical distance between mod buttons.

### ModListSelectionPeak
> **Required Value**

This contains the value for the highest position the currently selected mod button can be at.

### ModListSelectionValley
> **Required Value**

This contains the value for the lowest position the currently selected mod button can be at.

# ModSetting Data

### ModSettingStartPosition
> **Required Value**

This contains the X and Y positions of the first created option in the mod's settings.

### ModSettingYDistance
> **Required Value**

This contains the vertical distance between mod options.