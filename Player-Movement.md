Player movement is built via a fairly system system. The player is controlled by a C++ class called `CMPlayerCharacter`, this character class essentially controls any methods and properties of the player, including movement.

## From Keyboard to Code
<img width="837" height="352" alt="image" src="https://github.com/user-attachments/assets/0db6f1ed-a45c-4f7a-96e4-940ccc733fe2" />

The flow for taking a user input and converting it into movement is rather straight forwards using the `EnhancedInput` system.
1. The `InputMappingContext` associated with the character holds all the keybinds and which `InputAction`'s they trigger. (_This is also where any modifiers can be set eg. negating the value or accounting for dead zones_)
2. The `CMPlayerCharacter::SetupPlayerInputComponent()` is called at instance creation and binds an `InputAction` to a handler function.
3. When a user triggers an `InputAction`, the handler function gets called and uses the passed value, this value is then used as a `FVector2D` to apply the `X` & `Y` movements to the player.

## Adding a new control
1. Create the `InputAction` and configure its value type
2. Add it to the `InputMappingContext` with the desired keybinds / controller binds
3. Add the bind to the character class
4. Create the handler function if needed