The economy system is responsible for handling the shared money and any changes to it. The current system works through the following architecture.

1. Something wants to request a purchase to be made (eg. shop UI)
2. The player controller holds the server RPC for spending money
3. The RPC then calls a WorldSubsystem that is responsible for the economy
4. The Subsystem calls the final GameState that actually makes the modifications and replicates the balance
5. Finally, the Server RPC on the player controller triggers a client RPC on the controller that can contain the next logic

The reason we do this flow (`Purchaser -> PC Server RPC -> Econ Subsystem -> Econ GameState`) means we gain a number of key benefits:
- Any system can request a purchase as long as it knows the player making the purchase
- The player controller holds the RPC which is a degree of separation from the player character (which is a non-persistent pawn - destroyed on player death)
- The subsystem ensures that validation is performed on the transaction, acting like a gatekeeper for the actual data
- The game state is automatically replicated so its a good place to store the data