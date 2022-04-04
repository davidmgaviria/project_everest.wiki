## Player & Controls

### Player
The player is 2D Rigidbody prefab, implementing via the Unity game engine.  It contains a sprite renderer, collider, and various scripts to control its behavior.

### Controls
Player controls resemble those of the classic 2D platformer game.  The A and D keys control the players left and right movement respectively, while pressing the Space Bar will cause the player to jump.  Note that that character can only jump when touching the ground (ie. no double jumps).

### Death
Player death is managed through the _PlayerDeath_ script.  This script implements a _Die()_ function, which resets the current scene upon been called.  The _Die()_ function is itself called whenever the player has a collision with an gameObject with the "Death" tag.



## Obstacles
### Spikes & Void
The spike and void obstacles are two stationary obstacles that kill the player upon contact.  Both have the "Death" gameObject tag, which triggers the _PlayerDeath_ script.

### Moving Platforms


