Any GameObject i have tweeked with or messed about with i turn into a prefab. That means that i can reuse it in different scenes should i need to, and any changes i make to a single prefab will automatically be updated to the rest. 

You make a prefab by dragging a GameObject off the scene view and into the project view. It then highlights it in blue. A good example of a prefab being used well is the ItemSlot prefab in the UI folder. The item slot gameobject itself is literally a blank object with a transform. It has several children- a text element, a background, an image and a button.

if i make a change to any one item slot, i can press the prefab 'apply' button to apply that change to all the other prefabs. If for example, i realise that i want another button - maybe a 'drop item' button, i can add that button to one, put it where i want it, set it up with somthing it does, and hit apply, and suddenly, all the item slots in my game have buttons. 

Another good thing about prefabs is i can instantiate a prefab into a scene as it runs - and it will have all the settings and components the same. For instance, later on i want to write code which randomly assigns different characters to the player when the game starts. I can do this, because all my character piece objects are prefabs.  


