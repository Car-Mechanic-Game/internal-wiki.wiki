The UI system has been built to decouple the UI management from the data controllers. The system works as:
1. A caller (eg. player character) holds a `TSoftClassPtr` to a UI Widget.
2. The caller attempts to push the widget to a specific UI layer by calling the CMUIManagerSubsystem.
3. The subsystem passes this call onto the primary layout (which is where the UI layers are controlled).
4. The primary layout passes the call onto the specific layer.
5. The layer then adds the new widget to the top of its stack and shows it.

This system means that anything (as long as it can get the player controller) can add or remove UI from the player.

In addition to this, we are using events to drive data changes in the UI. 
For example: Handling the throw charge for when a player changes it.
1. The player character exposes a multicast delegate for when the value changes:
```c++
DECLARE_MULTICAST_DELEGATE_OneParam(FOnThrowChargeChanged, float);
FOnThrowChargeChanged OnThrowChargeChanged;
```
2. Then when the player character changes the throw charge value, we also broadcast it's new value
```c++
void ACMPlayerCharacter::ChangeThrowCharge(const FInputActionValue& Value) {
	CurrentThrowCharge = FMath::Clamp(CurrentThrowCharge + (Value.Get<float>() / 10), 0.f, 1.f);
	OnThrowChargeChanged.Broadcast(CurrentThrowCharge);
}
```
3. Inside the widget class, we create a method for updating the UI element (in this case a progress bar) and ensure we have the constructor and destructor
```c++
class CARMECHANICGAME_API UCMDropThrowWidget : public UUserWidget
{
	GENERATED_BODY()

public:
	virtual void NativeConstruct() override;
	virtual void NativeDestruct() override;

	void SetThrowCharge(const float ThrowCharge) const;
```
4. Our SetThrowCharge function handles the actual changes to the UI
```c++
void UCMDropThrowWidget::SetThrowCharge(const float ThrowCharge) const
{
	if (Pb_ThrowCharge)
	{
		Pb_ThrowCharge->SetPercent(ThrowCharge);
	}
}
```
5. We need to make sure that the function is then called whenever that broadcasted value changes. We add this bind to the constructor
```c++
void UCMDropThrowWidget::NativeConstruct()
{
	Super::NativeConstruct();

	if (APlayerController* PC = GetOwningPlayer())
	{
		if (ACMPlayerCharacter* Char = Cast<ACMPlayerCharacter>(PC->GetCharacter()))
		{
			Char->OnThrowChargeChanged.AddUObject(this, &UCMDropThrowWidget::SetThrowCharge);
			SetThrowCharge(Char->GetCurrentThrowCharge());  // optionally add a sync immediately

		}
	}
}
```
6. Finally, we make sure to unsubscribe when we destroy this widget
```c++
void UCMDropThrowWidget::NativeDestruct()
{
	if (APlayerController* PC = GetOwningPlayer())
	{
		if (ACMPlayerCharacter* Char = Cast<ACMPlayerCharacter>(PC->GetCharacter()))
		{
			Char->OnThrowChargeChanged.RemoveAll(this);
		}
	}

	Super::NativeDestruct();
}
```