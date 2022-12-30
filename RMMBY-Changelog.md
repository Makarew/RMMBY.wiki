_Current released version of RMMBY Core: 0.7.1_

# 0.8.0
* Added catches to "LoadModMenu".
* Added "FindAllObjectsEndsWithName" to ObjectFinders".
* Added "FindAllObjectsStartsWithName" to ObjectFinders".
* Added "FindAllObjectsContainingName" to ObjectFinders".
* Added "FindAllObjectsContainingNameInList" to ObjectFinders".
* Added an event called "onSettingsChanged" that other mods can use to reload their settings once changed.
* Changed the GameBanana 1-Click Installer to be a universal application. All games using RMMBY should now use "rmmby://" for their schema on GameBanana, and the installer will use a separate schema [(All schemas found here)](https://raw.githubusercontent.com/Makarew/RMMBYInstallers/main/installers.txt) in the registry to install to the game's mod folder.
* Changed the registry key added by RMMBY Core.
* Changed the GameBanana 1-Click installer to use 7Zip for extraction, allowing the installer to install archives that aren't .zip files.
* Changed most methods to be public.
* Changed "MetadataBase" to not require modules if the .json isn't for a plugin type.
* Fixed a softlock that would occur if you loaded the mod menu without any mods installed.

# 0.7.1
* Added "ObjectFinders" to the "RMMBY.Helpers" namespace.
* Select and back will no longer run every frame the button is held down.
* Mod options now get properly reset.
* Removed unnecessary variables.

# 0.7.0
* Added automatic resolution scaling to the mod menu.
* Added reference resolution to the data file.
* Added console toggle key to InputHandler.
* Added datapath to the data file.
* Added horizontal offset option to mod menu buttons.
* Added horizontal scrolling to mod menu buttons.
* Added input options for left and right for mod menu buttons.
* Added info menu.
* Added "RequiresRestartToUnload" to mod metadata.
* Changed "ModMenu" scene name to "RMMBYModMenu".
* Changed "LoadModMenu.CheckForBundle" to now require a scene name.
* Fixed names for ModListSelectionPeak and ModListSelectionValley.
* Game will now restart if a mod can't unload properly without it.
* All mods will now be disabled if the game folder is moved.
* Console is now hidden when RMMBY is loaded.
* Console can be toggled on and off with a key press.
* DataReader will now return "INVALID DATA TYPE" if there's an error reading the data file.
* The mod menu will now display an error if the data file is missing any required values.
* "UnHighlight" on mod buttons now gets disabled when highlighted.
* "ChoiceBack" on mod options now gets disabled when highlighted.
* "WriteToFile" has been moved to the "RMMBY.Helpers" namespace.

# 0.6.1
* Added ModListSelectionPeak to the data file.
* Added ModListSelectionValley to the data file.

# 0.6.0
* Added GameBanana 1-Click support.
* Added mod list starting position to the data file.
* Added vertical distance between buttons on the mod list to the data file.
* Added horizontal distance between buttons on the mod list to the data file.
* Added mod setting starting position to the data file.
* Added vertical distance between options in mod settings to the data file.
* Added RMMBYVariant tag to the data file.
* RMMBY will no longer try to load mods that don't exist.

# 0.5.0
* Initial Release