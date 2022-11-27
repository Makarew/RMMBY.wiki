_Page last updated for RMMBY Core version 0.5.0_

Adding RMMBY to a new game is made to be as simple as possible. Only the two files in RMMBY.Editable are required to edit. The files do contain some code specific to RWBY: Arrowfell.

# ListenToLoadMenu
Listen To Load Menu simply loads RMMBY's mod menu. In the RWBY: Arrowfell example code, it replaces text on a button in the settings, and uses a Harmony patch to load the mod menu when that button is pressed.

The first thing you'll want to do is remove and replace the two RWBY: Arrowfell namespaces; RWBY.UI.Title, and RTLTMPro. 

### Static Variables

Change sceneToListen to the name of the scene that will contain the button that you want to load into the mod menu. For RWBY: Arrowfell, this button is located in the settings which are a part of the scene called "Title".

Only set runOnUpdate to true if you need to modify something every frame. When this is true, OnSceneUpdate will run on every frame.

Change sceneToReturnTo to the name of the scene you want the player to go to after they leave the mod menu. This should typically be the same as sceneToListen.

### OnSceneStart

OnSceneStart is called once when the scene of the same name as sceneToListen is loaded. In RWBY: Arrowfell, this goes unused, but you should typically do all your setup in here. You can use this space to create a new button that will load into the mod menu, or replace text on a button you're changing to load the mod menu.

### OnSceneUpdate

OnSceneUpdate is called every frame if runOnUpdate is true. RWBY: Arrowfell uses this to replace the text on a button called "ControllerConfigButton" every frame to say "Mods". This is because the game can automatically update the text on this button. You should only use this if the game will overwrite a change you want.

### Loading The Mod Menu

To load the mod menu, you only need to run LoadModMenu.CheckForBundle(). In RWBY: Arrowfell, this is achieved through a Harmony patch replacing the functionality used by one button in the game. If you're creating a new button, you may need to add an onClick event to it that loads the mod menu, or use a Harmony patch that can check if your new button is selected

# InputHandler

Games will all handle input differently. The InputHandler script will convert the game's inputs into something RMMBY can understand. The included code is specific to RWBY: Arrowfell. 

### Namespaces and Variables

The only required namespace is UnityEnigne. You can remove the two RWBY: Arrowfell namespaces, and replace them with the namespaces containing your game's input system.

For variables, leave the booleans and remove the PlayerInput. You can replace the PlayerInput with whatever variables you need to access the player's inputs.

### Start

You shouldn't need much in the Start method. For RWBY: Arrowfell, it just gets a reference to player one's inputs.

### OnSceneLoaded

OnSceneLoaded will run one time when the RMMBY mod menu is loaded. If you need to add any objects for inputs to work properly, do it here. For RWBY: Arrowfell, a TitleHandler is required for inputs to be properly passed to the PlayerInput reference.

### Update

This is where inputs get converted for RMMBY. Don't edit the !active if statement. This is setup to make the InputHandler work properly. Also don't add any code before that if statement. 

You will want to replace all of the if statements after the !active if statement. Change each of the playerInputs in the if statements to your game's input system's corresponding action. You will want to keep the same formatting though.

# Finishing Touches

At this point, RMMBY should be working in your game. You should finish up by changing the Assembly Info. 

## MelonInfo

In MelonInfo, you have three strings to change.

The first string should say "RMMBY". Change this to whatever you're calling RMMBY for your game, just remember that "RMMBY" must be included somewhere in the title.

The second string is the version number. By default, it's set to the main RMMBY release's version number. Change this and update it to be specific to your game's version of RMMBY. 

The third string should say "Makarew". Change this to also include anyone who worked on bringing RMMBY to the new game. "Makarew" must be included in this string.