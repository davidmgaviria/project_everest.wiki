## Player & Controls

### Player 
The player is 2D Rigidbody prefab, implementing via the Unity game engine.  It contains a sprite renderer, collider, and various scripts to control its behavior.

### Controls
Player controls resemble those of the classic 2D platformer game.  The A and D keys control the players left and right movement respectively, while pressing the Space Bar will cause the player to jump.  Note that that character can only jump when touching the ground (ie. no double jumps).

### Player Death
Player death is managed through the _PlayerDeath_ script.  This script implements a _Die()_ function, which resets the current scene upon been called.  The _Die()_ function is itself called whenever the player has a collision with an gameObject with the "Death" or "Boulder" tag.



## Obstacles

### Spikes & Void
The spike and void obstacles are two stationary obstacles that kill the player upon contact.  Both have the "Death" gameObject tag, which triggers the _PlayerDeath_ script.

### Moving Platforms
The moving platforms are a more complicated obstacle which moves back and forth across the map.  The entire object is composed of the platform itself, the waypoints, and the _WaypointFollower_ script.  The waypoints are invisible points that can be placed anywhere on the map, and moved around in the scene editor.  Additional waypoints can be added, though one must make sure to update the _Waypoints_ serialized field in the _WaypointFollower_ script if done so.  The _WaypointFollower_ script simply instructs the platform to follow a waypoint; switching to the next waypoint in the list whenever a waypoint is reached.


## Avalanche 

### Avalanche Spawning
The avalanche spawner consists of an immobile, non-collider, bar situated at the top of the screen (which also becomes invisible upon start).  This bar can be adjusted in size by simply physically stretching or shrinking its shape.  Boulder objects will spawn at random along the length of the bar, after the given _respawnDelay_ has expired.  The amount of boulders that spawn every "Avalanche" is given by the _boulderCount_ field.

### Boulder Object
The Boulder Object is a simple 2D circle Rigidbody, with a collider and a script.  Boulders are spawned by the _Avalanche_ script, and then fall according to the gravity value applied to their Rigidbody.  Upon collision with a non-boulder object (including the void), the boulder will despawn.  The boulder also has an autodespawn feature, the time of which can be modified in the _despawnTime_ field, in order to make sure the Boulder despawns even if it does not collied into anything.




## Camera
The Camera is a Mario-style implementation, whereby the Camera follows the player only after the player moves a certain distance away from the center.  This is implemented via the _CameraFollow_ script, the details of which follow.

### CameraFollow Script
The _CameraFollow_ script has two parts.  In part 1, the script first calculates the threshold (the player movement boundary) by first taking the using the Aspect Ratio of the user's screen, then subtracting the chosen offset from this value.  In part 2, the script checks periodically how far the Player has moved from the center of the screen, if it has moved past the threshold, the Camera is instructed to follow the player at the Player's current speed, or at a given default speed if the Player is standing still.  The Camera will continue to follow the Player until its center has reached the Player's current position.


### Camera Gizmo & Offset
Upon opening the screen editor, you will notice a red box around the Player.  This is the Camera threshold, or the boundary the player can move within before the Camera begins moving with the Player.  The threshold is drawn by a Gizmo, and its size can be changed in real time by editing the _followOffset_ serialized field under the _CameraFollow_ script.