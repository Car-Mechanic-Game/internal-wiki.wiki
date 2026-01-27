This page is to give an introduction as to how networking in Unreal works. There are some really valuable resources on Networking in the Unreal docs that would be worth reading first:
* https://dev.epicgames.com/documentation/en-us/unreal-engine/networking-overview-for-unreal-engine
* https://dev.epicgames.com/documentation/en-us/unreal-engine/remote-procedure-calls-in-unreal-engine
* https://dev.epicgames.com/documentation/en-us/unreal-engine/replicate-actor-properties-in-unreal-engine

## General Networking Concepts
- We use a Client-Server model, where the server acts as the authoritive system and then replicates results to the connected clients.
- We use a Listen-server which is just where the server also displays a graphical interface for a connected client (eg. a player hosts the session)
- Think of it like a client generally proposes to the server something they want to do, the server then validates and updates its state, then tells all the other clients about the action. _(Eg. Client tries to pick up object -> Server confirms if they are in range and can pick it up -> Server then puts the object in the player's hands -> Server tells all the clients that X player is now holding that object)_.

## Remote Procedure Calls (RPCs)
### Server RPCs
Server RPCs are functions that only execute on the server, not clients. They are still written in the same classes as other functions but can only be called on a server. These are typically for unreliable events that don't really matter, like animation properties and playing sounds. They do have the option to perform reliable actions though (_although these should be used sparingly and avoided where ever possible_). **Server RPCs are unreliable by default**.

The `Reliable` setting basically means that the sender will keep resending the request until the receiver acknowledges it. This is useful for keeping execution order. However, any reliable RPC calls are added to the actor's queue (size 256). If they add too much to the queue and overflow, everything explodes. This is why you have to be really careful using these. **Do not be afraid of them as they can be really useful**, but be conscious of how you call them (_eg. don't call it every frame if you don't need too_).

```cpp
// MyCharacter.h
public:
    // Unreliable Server RPC
    UFUNCTION(Server)
    void Server_UpdateCameraPitch(float NewPitch);

    // Reliable Server RPC
    UFUNCTION(Server, Reliable)
    void Server_AttemptPickup(AActor* Target);
```

```cpp
// MyCharacter.cpp

void AMyCharacter::Server_UpdateCameraPitch_Implementation(float NewPitch) { ... }

void AMyCharacter::Server_AttemptPickup_Implementation(AActor* Target) { ... }
```

## Property Replication
When replicating properties on an Actor, we have a few options. Either we can use `Replicated` or `ReplicatedUsing`, where the later allows us to trigger some code when the property has been replicated.

For any of this to work, you must set `bReplicates = true;` in your actor's constructor.

Whichever type you use, you need to override the AActor's `GetLifetimeReplicatedProps()` to declare your replication property to the server. The `DOREPLIFETIME()` macro is used to declare a new property to be replicated. With `DOREPLIFETIME_CONDITION()` You can also add conditions such as `COND_SkipOwner` which means that the server won't send the value back to the original actor that the replication initially came from. This can have some useful optimisation applications.

When using the `Replicated` property, anytime the value changes, it is sent to the server who broadcasts it to all the other clients.
```cpp
// MyCharacter.h
public:
    // Property replication
    void GetLifetimeReplicatedProps(TArray<FLifetimeProperty>& OutLifetimeProps) const override;

protected:
    UPROPERTY(Replicated)
    int CurrentHealth;
```

```cpp
// MyCharacter.cpp
void AMyCharacter::GetLifetimeReplicatedProps(TArray<FLifetimeProperty>& OutLifetimeProps) const {
	Super::GetLifetimeReplicatedProps(OutLifetimeProps);

	// Replicated props
	DOREPLIFETIME(AMyCharacter, CurrentHealth);
}
```

When using `ReplicateUsing` you define a RepNotify function that triggers when a client receives some replicated data. This allows us to handle the replicated data on the other clients when a value changes.
```cpp
// MyCharacter.h
public:
    // Property replication
    void GetLifetimeReplicatedProps(TArray<FLifetimeProperty>& OutLifetimeProps) const override;

protected:
    UPROPERTY(ReplicatedUsing = OnRep_CurrentHealth)
    int CurrentHealth;

    UFUNCTION()
    void OnRep_CurrentHealth();
```

```cpp
// MyCharacter.cpp
void AMyCharacter::GetLifetimeReplicatedProps(TArray<FLifetimeProperty>& OutLifetimeProps) const {
	Super::GetLifetimeReplicatedProps(OutLifetimeProps);

	// Replicated props
	DOREPLIFETIME(AMyCharacter, CurrentHealth);
}

// Calls a function that handles health updates (like working out if the player is dead)
void AMyCharacter::OnRep_CurrentHealth() {
    OnHealthUpdate();
}
```
