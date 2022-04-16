# Player
The player is 2D Rigidbody prefab, implementing via the Unity game engine.  It contains a sprite renderer, collider, and various scripts to control its behavior.

### Player Stats
The stats of the user is kept across Scenes in a script called _PlayerStats_.  This script is never inserted into any scene, but rather holds several static fields that can be accessed from anywhere in the game (via PlayerStats._fieldname_).  

### Player Controls
Player controls resemble those of the classic 2D platformer game.  The A and D keys control the players left and right movement respectively, while pressing the Space Bar will cause the player to jump.  Note that that character can only jump when touching the ground (ie. no double jumps).

### Player Death
Player death is managed through the _PlayerDeath_ script.  This script implements a _Die()_ function, which resets the Player and Camera location to the spawn point of the Scene (which is initialized upon the first loading of the Scene).  _Die()_ also incorporates a score penalty, which lowers the Player's score whenever they die.  The _Die()_ function is itself called whenever the player has a collision with an gameObject with the "Death" or "Boulder" tag.



# Coins 
Coins are implemented in three parts: the Coin prefab, the _CoinCollector_ script, and the CoinGUI.

### Coin Prefab & Script
The Coin prefab is a basic prefab with a sprite and 2D Collider.  It also has a "Coin" tag, which allows the player to test if it collides with the Coin.  On contact with the Coin, the Coin object is destroyed and _PlayerStat.gameScore_ is incremented by one.  The CoinGUI is then reloaded to display the new value.

### Coin GUI
The CoinGUI is a text renderer that displays the current score of the player.  The CoinGUI is first initialized at the start of a Scene, set to the value of _PlayerStat.gameScore_.  The GUI does not move, but rather is rendered in a way to always appear in the same spot of the Camera view- ie the top left corner of the screen.  To ensure the CoinGUI works properly, the CoinGUI prefab must be dragged into the level (it will appear strange in the SceneViewer, but will render properly once the game starts).  Then, the TotalCoins.txt file must be added to the _CoinCollector_ script of the Player in that Scene. 




# Avalanche 

### Avalanche Spawning
The avalanche spawner consists of an immobile, non-collider bar situated at the top of the screen (which also becomes invisible upon start).  This bar can be adjusted in size by simply physically stretching or shrinking its shape.  Boulder objects will spawn at random along the length of the bar, after the given _respawnDelay_ has expired.  The amount of boulders that spawn every "Avalanche" is given by the _boulderNumber_ field.

### Boulder Object
The Boulder Object is a simple 2D circle Rigidbody, with a collider and a script.  Boulders are spawned by the _Avalanche_ script, and then fall according to the gravity value applied to their Rigidbody.  Upon collision with a non-boulder object (including the void), the boulder will despawn.  The boulder also has an autodespawn feature, the time of which can be modified in the _despawnTime_ field, in order to make sure the Boulder despawns even if it does not collied into anything.



# Obstacles

### Spikes & Void
The spike and void obstacles are two stationary obstacles that kill the player upon contact.  Both have the "Death" gameObject tag, which triggers the _PlayerDeath_ script.

### Moving Platforms
The moving platforms are a more complicated obstacle which moves back and forth across the map.  The entire object is composed of the platform itself, the waypoints, and the _WaypointFollower_ script.  The waypoints are invisible points that can be placed anywhere on the map, and moved around in the scene editor.  Additional waypoints can be added, though one must make sure to update the _Waypoints_ serialized field in the _WaypointFollower_ script if done so.  The _WaypointFollower_ script simply instructs the platform to follow a waypoint; switching to the next waypoint in the list whenever a waypoint is reached.



# Camera
The Camera is a Mario-style implementation, whereby the Camera follows the player only after the player moves a certain distance away from the center.  This is implemented via the _CameraFollow_ script, the details of which follow.

### CameraFollow Script
The _CameraFollow_ script has two parts.  In part 1, the script first calculates the threshold (the player movement boundary) by first taking the using the Aspect Ratio of the user's screen, then subtracting the chosen offset from this value.  In part 2, the script checks periodically how far the Player has moved from the center of the screen, if it has moved past the threshold, the Camera is instructed to follow the player at the Player's current speed, or at a given default speed if the Player is standing still.  The Camera will continue to follow the Player until its center has reached the Player's current position.


### Camera Gizmo & Offset
Upon opening the screen editor, you will notice a red box around the Player.  This is the Camera threshold, or the boundary the player can move within before the Camera begins moving with the Player.  The threshold is drawn by a Gizmo, and its size can be changed in real time by editing the _followOffset_ serialized field under the _CameraFollow_ script.


# Level Transition
###Level End Prefab
The Level End prefab is a simple trigger (box) collider that activates the _LevelTransition_ script when the Player comes into contact with it.  The scene which the Level End prefab will transition to can be changed by altering the name in the _Next Level_ public field under the _LevelTransition_ script.

###Build Setting
In order for Unity to be able to transition to your scene, you have to ensure it was added to the Build Setting.  To open the Scene you want to add, then go to **File->Build Settings** in the top left corner, then click "Add Open Scene."  The name of your should now pop up under "Scenes in Build".  After that, just exit out of Build Settings (no need to click **Build **or **Build and Run**).