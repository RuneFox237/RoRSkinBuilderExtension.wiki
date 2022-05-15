You've likely installed the Skin Builder Extension alongside another Extension that requires it to function. Here I'll go over how to set up the Skin Builder Extension and common issues with it.

### Setting up the Main Extension
For ease of use we'll be setting up the Skin Builder Extension in it's own game object in the Scene. This will make it easy to find later.
Just create a new Game Object in the scene view and name it something like "Skin Builder Extension Manager." On this Game Object you'll need to add the 'Skin Builder Extension' component. Finally in the extension component make sure you add the ModInfo for the Skin Mod this extension will be for. You can do this by clicking on the target symbol on the right side of the input field and selecting the ModInfo from the popup, or you can drag and drop the ModInfo from your assets folder onto the input field.

### Adding Extensions
For each of the extensions you're going to be adding to the Mod you're going to want to create a new empty Game Object as a child of the Game Object you made above. You can do this by right clicking on the object above and selecting create empty. Add the extension as a component of the object and rename the object to reflect the extension you added to it.

When you are done creating and adding all the extensions you want to add to the mod, go back to the parent Game Object and add all the Extensions to the Extensions list in the Skin Builder Extension component.

You can hit build at this step but there will likely be errors in console as you likely haven't fully set up and built the Extensions that you just added. The best course of action to minimize unnecessary errors clogging up the console is to wait until you've set up all the child extensions and then build all of them at once including the main skin builder extension (I'm working on setting it up so all you have to do is hit build on the main Extension, but that is still a WIP). 