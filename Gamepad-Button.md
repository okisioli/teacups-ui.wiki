`GamepadButton` offers three choices in one control. Click or tap to confirm the center choice, or press and drag left or right, then release to confirm a side. To cancel, drag up or down and release, or press Escape during the gesture.

```xml
<controls:GamepadButton xmlns:controls="clr-namespace:Okisioli.Teacups.UI.Controls.Avalonia;assembly=Okisioli.Teacups.UI.Controls.Avalonia"
                        Confirmed="OnGamepadConfirmed" />
```

In the view's code-behind, give `OnGamepadConfirmed` the signature `void OnGamepadConfirmed(object? sender, GamepadButtonConfirmedEventArgs e)`. Use `e.Selection` to handle `GamepadButtonSelection.Left`, `Center`, or `Right`. Subscribe to `Cancelled` if the view needs to respond to a cancelled gesture.

Set `CenterBrush`, `LeftBrush`, and `RightBrush` to customize the choice colors.
