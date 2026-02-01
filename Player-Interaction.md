Players are able to interact with the physics props around them. These physics props can include anything, from props around the world to car parts that have been disassembled. Once an object has been picked up, the player is able to drop or throw the object.

## Picking up an object
When picking up an object, replication needs to be considered and thus the interaction should follow the key rules of networking:

- **Player** requests to perform an action -> **Server** then validates if the action is allowed -> **Player/Object** performs the action.

With this in-mind ...