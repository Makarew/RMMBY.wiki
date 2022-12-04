_Page last updated for RMMBY Core Version 0.6.1_

Creating a mod menu should be an easy task. There's just a couple of things that need to be named and placed correctly. It is recommended to download the Mod Menu Maker Unity Project from releases. This includes an example mod menu you can edit, along with an exporter. The project is made with Unity 2021.3.5f1. You should make a new project for the version of Unity your game uses. Don't forget to add the Editor folder from the included project to your new project.

# Scene Setup
To start, you'll need a new empty scene. It needs to be named "ModMenu". Add a new canvas to the scene. At this point, add anything you want for the background, 2D or 3D. You should also add the RMMBY logo to the canvas at this point.

# Mod List

To begin creating the mod list, make a new empty game object, name it "ModSelectionMenu", and make it a child of the canvas. 

Create another empty game object, name it "Info", and make it a child of "ModSelectionMenu". This new object needs four text objects as children. These text objects should be named "ModName", "Author", "Description", and "Version". These will show the corresponding information from a mod's mod.json file. 

You can also add a background to the Info panel by making an image object that's a child of the Info panel. Setting up a background like this will cause it to only show up when the player is in the mod list.

### Creating Mod List Buttons
To begin designing the buttons, you'll first need to create a new empty game object called "Buttons", and make it a child of "ModSelectionMenu". If you want buttons to become invisible before reaching the end of the screen, you can instead create a mask object, make that a child of "ModSelectionMenu", and set "Buttons" as a child of the mask object.

Now we'll start making the actual button. Create a new empty game object called "ButtonPrefab", and make it a child of the "ModMenu" canvas.

Create two image objects as children of "ButtonPrefab". Name the higher object "UnHighlight" and the second object "Highlight". "UnHighlight" is what will be seen when the button isn't the currently selected button. "Highlight" is what will be seen when the button is currently selected. You can make these single images, or add children to "Highlight" and "UnHighlight" to make more complex designs. *(As of RMMBY Core Version 0.5.0, "UnHighlight" doesn't disappear when the button is selected. This will be fixed in a later release.)*

Now create a Text object as a child of "ButtonPrefab". (Don't use TextMeshPro) This object should be called "Text (Legacy)". This text object will display the name of the mod it's assigned to.

### Setting Button Positions
Changing the button positions requires changing a few values in the data file [(available in the latest reference files download)](https://github.com/Makarew/RMMBY/releases). Here is a list of the required values:
* "ModListStartPosition" : Contains the X and Y values for the position of the first button.
* "ModListYDistance" : The vertical distance between each button.
* "ModListSelectionPeak" : The highest Y value the currently selected button can be at. If the current button's Y position is higher than this value, all buttons will be moved down in intervals of "ModListYDistance".
* "ModListSelectionVallery" : Same as "ModListSelectionPeak", but for the lowest position.

# Individual Mod Settings Menu
*As of RMMBY Core Version 0.6.1, individual mod settings don't scroll. This will be changed in a future release.*

To begin making the individual mod settings menu, create a new empty game object called "ModSettingsMenu" and make it a child of the "ModMenu" canvas. Create a Text object called "SettingsModName" and make it a child of "ModSettingsMenu". (Don't use TextMeshPro) Create an empty game object called "Settings" and make it a child of "ModSettingsMenu".

From here, you can add children to "ModSettingsMenu" to add decoration. Make sure to leave "Settings" as the last child of "ModSettingsMenu"

### Creating Settings Options
To create the options, we'll first make a new empty game object called "OptionPrefab", and make it a child of the "ModMenu" canvas. Create two Text objects, and call them "OptionName" and "ChoiceText". (Don't use TextMeshPro) "OptionName" will be the name of the setting, and "ChoiceText" will be the currently selected option. 

Add two new empty game objects as children of "OptionPrefab". Name the higher object "ChoiceBack" and the second object "Highlight". You can now add children to those two objects. "Choiceback" will be shown when the setting isn't currently selected, and "Highlight" will be shown when the setting is selected. *(As of RMMBY Core Version 0.6.1, "ChoiceBack" doesn't disappear when the option is selected. This will be fixed in a later release.)*

### Setting Option Positions
Changing the option positions requires changing a few values in the data file [(available in the latest reference files download)](https://github.com/Makarew/RMMBY/releases). Here is a list of the required values:
* "ModSettingStartPosition" : Contains the X and Y values for the position of the Enabled option.
* "ModSettingYDistance" : The vertical distance between each option.

# Preparing for export
To begin preparing the menu for export, make sure the children of the "ModMenu" canvas are in the following order: "ButtonPrefab", "OptionPrefab", any background UI objects, RMMBY logo, "ModSelectionMenu", "ModSettingsMenu"

Also make sure that all objects are enabled and visible.

If you have a camera in the scene, either delete it, or tag it as "EditorOnly".

Locate your "ModMenu" scene in the project, and give it the AssetBundle label "rmmby".

Your mod menu should now be ready to export. Look at Unity's top ribbon, press "RMMBY", and then press "Export Mod Menu". If it exported correctly, you should have a file called "rmmby" located in "Assets/Exported Mod Menu". Congratulations! Your mod menu is finished. You can now place the newly created "rmmby" file into the "RMMBY" folder in your game installation.