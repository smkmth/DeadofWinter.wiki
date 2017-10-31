The folder labled custom assets contains anything that would be considered data - so thats mainly items, characters and lists. 

They are scriptable objects - which means a whole bunch of things, but most importantly, they are edited in unity through the inspector. 

If you want to change the name of a particular item in the game, or change the image it displays, or its description you must find it inside this folder, and then click on the item's asset, and the inspector window will change to display the item's properties. Any time you are editing a spefic asset, you should be editing it from inside the inspector. 

Scriptable objects are referenced in the scene by gameobjects, but remain outside the scene themselves. This means that if you change the details of an item - for example 'Tin of Beans' - the change will apply to all the "Tin of Beans" in the game. 

This is good, because for example, if you want to change the GUI inventory image which displays for a tin of beans, you can just change the picture in the asset and it will just work. 
 
Lastly you can create new assets and add new items to the game by right clicking in the project window, opening the create submenu and then the assets submenu, then clicking what you want. You can create a weapon, equipment, food and tools at the moment, but will probably add more types of items as we go on. 

One small note, do not add a generic item - that asset dosnt make sence - all items must have a type. if you want to add an item which dosnt fit into the current types, we need to create another inherreted script for that item. just message me or whatever.

For some more specific info on how scriptable objects work and how they are made check these tutorials.

https://unity3d.com/learn/tutorials/topics/scripting/overthrowing-monobehaviour-tyranny-glorious-scriptableobject  
https://unity3d.com/learn/tutorials/modules/beginner/live-training-archive/scriptable-objects 