Player health is a value that is calculated in the background to add a sense of consequence to the world. Although the player doesn't need to be concerned with their health, if they take damage (eg. car crash, falling too far) they will have a damage value. If their health reaches zero, they will die and have to respawn.

Health has a regen delay but after a player hasn't taken damage for the delay period, their health quickly regenerates back to full. This means that if a player repeatedly sustains damage they won't regen but if they get away from the damage source for long enough, their health will restore. This also still means that if the player receives a large enough damage amount, they will die straight away (eg. a high speed crash).

To cause damage to a player, you can call the `UGameplayStatics::ApplyDamage();` supplying the references to the player (_Examples can be found in the code_).

## Death & Respawning
When a player dies, their body mesh becomes a ragdoll (As physics are not calculated centrally and then replicated, there is a slight desync here between clients).The player enters the death camera briefly to observe themselves and then they are respawned.

Respawn in controlled by the GameMode class and utilises the configured CMRespawnPoint actors to select where to spawn. Spawn points are selected based on their distance from the player's death location, and whether they have been unlocked. Player death also triggers a fine to the company balance. 