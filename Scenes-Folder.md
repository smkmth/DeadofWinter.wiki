This folder is where i am keeping all my scenes. Scenes are like levels. Each scene has a few GameObjects inside it, which i layout how i want the player to see, and when i save the scene in unity, a scene asset is created. 

If you double click on a scene asset you will be prompted to save your current scene (do it) and then unity will change to display the newly selected scene. 

The two scenes in my game are preload and Game. preload has a bunch of gameobjects with scripts in. This is where i put my managers - code which handle stuff, and need to be referenced a lot, and should not be destroyed when a player transitions to a new scene. These managers are attached to a script called _app.

The Game scene is filled with objects, like the players pieces, and locations and all that kind of stuff. If you want to edit that junk, you have to switch to the Game scene. 

ALWAYS RUN THE GAME FROM THE PRELOAD SCENE. If you are working in the Game scene, and you want to see how somthing looks while running, save your scene, switch to the preload scene and then press play. If you run the game from the Game scene, it will just crash back to unity. its no big deal, it dosnt like break anything,it just wont run. Stop play mode and switch to the preload scene then re enter playmode

DONT GET THIS SHIT TWISTED! objects and things you want the player to see generally go in the Game scene. Invisible stuff you want to go on in the background generally goes in the preload scene. The one exception i can immidiatly think of is the GUI, which the player should see, but actually goes in the preload scene. its wierd i know, just remember. 



