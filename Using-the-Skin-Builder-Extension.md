You've likely installed the Skin Builder Extension alongside another Extension that requires it to function. Here I'll go over how to set up the Skin Builder Extension and common issues with it.

### Importing the Skin Builder Extension Package

To import the package you'll need to open the Unity Package Manager. On the Top Bar of Unity Navigate to Window->"Package Manager" A separate window should appear.

Hit the "*+*" in the top left of this window and select "Add package from Git URL". 

![](https://i.imgur.com/HIdQ9Ju.png)

Copy and Paste the link below into the field and hit add

`https://github.com/RuneFox237/RoRSkinBuilderExtension.git`

Unity will import the package. There will likely be errors in the console upon importing the package. This is normal and we will go over how to fix them below.

Go to the top bar of Unity and open Edit->Project Settings. Navigate to Player->"Other Settings"->"Api Compatibility" and set it to ".NET 4.X". Exit out of that window when finished

![](https://i.imgur.com/mKQxODQ.png)
![](https://i.imgur.com/BFzMrJV.png)

Check the Console for Errors, if you hit clear and the only errors that show up are errors that look like the ones below then we are good to move on to the next step.

* Errors that state "Could not load signature of ___ due to: Could not load file or assembly ____"
* Errors that state "Unloading broken assembly ___, this assembly can cause crashes at runtime"
These errors are from KEB's skinbuilder and do not cause any issues. In my testing there has usually been around 5 of them.

### Setting up the Main Extension
For ease of use we'll be setting up the Skin Builder Extension in it's own game object in the Scene. This will make it easy to find later.
Just create a new Game Object in the scene view and name it something like "Skin Builder Extension Manager." On this Game Object you'll need to add the 'Skin Builder Extension' component. Finally in the extension component make sure you add the ModInfo for the Skin Mod this extension will be for. You can do this by clicking on the target symbol on the right side of the input field and selecting the ModInfo from the popup, or you can drag and drop the ModInfo from your assets folder onto the input field.

### Adding Extensions
For each of the extensions you're going to be adding to the Mod you're going to want to create a new empty Game Object as a child of the Game Object you made above. You can do this by right clicking on the object above and selecting create empty. Add the extension as a component of the object and rename the object to reflect the extension you added to it.

When you are done creating and adding all the extensions you want to add to the mod, go back to the parent Game Object and add all the Extensions to the Extensions list in the Skin Builder Extension component.

You can hit build at this step but there will likely be errors in console as you likely haven't fully set up and built the Extensions that you just added. The best course of action to minimize unnecessary errors clogging up the console is to wait until you've set up all the child extensions and then build all of them at once including the main skin builder extension (I'm working on setting it up so all you have to do is hit build on the main Extension, but that is still a WIP). 

## **Known Issues:**
* Skin definitions that start with a lower case letter will generate Extension code with an incorrect function name for interfacing with KEB's Skinbuilder's generated code resulting in an error. To resolve this, just make sure that your Skin Definitions don't start with a lower case letter