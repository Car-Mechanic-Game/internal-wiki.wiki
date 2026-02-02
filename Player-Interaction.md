Players are able to interact with the physics props around them. These physics props can include anything, from props around the world to car parts that have been disassembled. Once an object has been picked up, the player is able to drop or throw the object.

## Picking up an object
When picking up an object, replication needs to be considered and thus the interaction should follow the key rules of networking:

- **Player** requests to perform an action -> **Server** then validates if the action is allowed -> **Player/Object** performs the action.

With this in-mind the following is the flow for picking up an object:

1. Every tick we fire a line trace from the player to identify if they are looking at an intractable actor.
2. If we find an intractable, we enable a highlight material on it and display a UI prompt.
3. When a player attempts to pickup an object, an initial check is done on the player with a line trace again.
4. The player then requests the server's RPC for handling picking up objects, this RPC performs validation (object within range, player looking at it, not held by another etc).
5. Once the server has validated the request, it informs the object's class to execute the pickup logic
6. The object disables physics and movement replication, parenting itself to the player that picked it up (and thus will be replicated by the player now).
7. The final aspect is the player animation, once an object has been held by the player some animation logic attempts to attach the hand bones to the object's target sockets using [inverse kinematics](https://dev.epicgames.com/documentation/en-us/unreal-engine/ik-setups?application_version=4.27)