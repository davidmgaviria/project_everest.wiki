## Player & Camera

### Player Controls
The player is 2D Rigidbody prefab, implementing via the Unity game engine.  It contains a sprite renderer, collider, and various scripts to control its behavior. Player controls resemble those of the classic 2D platformer game.  The A and D keys control the players left and right movement respectively, while pressing the Space Bar will cause the player to jump.  Note that that character can only jump when touching the ground (ie. no double jumps).

### Player Death
Player death is managed through the _PlayerDeath_ script.  This script implements a _Die()_ function, which resets the current scene upon been called.  The _Die()_ function is itself called whenever the player has a collision with an gameObject with the "Death" tag.

### Camera



## Obstacles

### Spikes & Void
The spike and void obstacles are two stationary obstacles that kill the player upon contact.  Both have the "Death" gameObject tag, which triggers the _PlayerDeath_ script.

### Moving Platforms
The moving platforms are a more complicated obstacle which moves back and forth across the map.  The entire object is composed of the platform itself, the waypoints, and the _WaypointFollower_ script.  The waypoints are invisible points that can be placed anywhere on the map, and moved around in the scene editor.  Additional waypoints can be added, though one must make sure to update the _Waypoints_ serialized field in the _WaypointFollower_ script if done so.  The _WaypointFollower_ script simply instructs the platform to follow a waypoint; switching to the next waypoint in the list whenever a waypoint is reached.


