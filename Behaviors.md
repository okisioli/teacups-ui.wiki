A collection of lightweight, reusable **UI behaviors** available for **both Avalonia and WPF**.

## Packages

- `Okisioli.Teacups.UI.Behaviors.Avalonia`
- `Okisioli.Teacups.UI.Behaviors.WPF`

The Escape, double-click, and long-press event examples require a package version that includes [PR #211](https://github.com/okisioli/teacups-ui/pull/211).

### XAML namespaces

**Avalonia**

```xml
xmlns:i="using:Avalonia.Xaml.Interactivity"
xmlns:b="using:Okisioli.Teacups.UI.Behaviors.Avalonia"
```

**WPF**

```xml
xmlns:i="http://schemas.microsoft.com/xaml/behaviors"
xmlns:b="clr-namespace:Okisioli.Teacups.UI.Behaviors.WPF;assembly=Okisioli.Teacups.UI.Behaviors.WPF"
```

## [ClearTextOnEscapeBehavior](https://github.com/okisioli/teacups-ui/blob/main/src/Okisioli.Teacups.UI.Behaviors.Avalonia/ClearTextOnEscapeBehavior.cs)

Clears the contents of a text input when the user presses Escape.

```xml
<TextBox Text="{Binding SearchText}">
    <i:Interaction.Behaviors>
        <b:ClearTextOnEscapeBehavior SelectAllFirst="True"
                                     AllTextSelected="OnAllTextSelected"
                                     TextCleared="OnTextCleared" />
    </i:Interaction.Behaviors>
</TextBox>
```

- By default, the first Escape press selects all text and the second clears it.
- Supports `AutoCompleteBox` in Avalonia and editable `ComboBox` in WPF, automatically closing their dropdowns.
- Ignores read-only inputs and Escape pressed with modifier keys.
- Preserves existing text bindings when clearing.
- Raises `AllTextSelected` after selecting all text and `TextCleared` after clearing it. The clearing handler receives the previous text in `EventArgs<string>.Item`.

## [ListBoxDoubleClickBehavior](https://github.com/okisioli/teacups-ui/blob/main/src/Okisioli.Teacups.UI.Behaviors.Avalonia/ListBoxDoubleClickBehavior.cs)

Runs a command or raises an event when the user double-clicks or double-taps a list item.

```xml
<ListBox ItemsSource="{Binding Items}">
    <i:Interaction.Behaviors>
        <b:ListBoxDoubleClickBehavior ItemDoubleClicked="OnItemDoubleClicked" />
    </i:Interaction.Behaviors>
</ListBox>
```

- Attaches directly to the `ListBox`, without modifying individual item templates.
- Passes the clicked item's `DataContext` as the command parameter and as `EventArgs<object?>.Item` in the `ItemDoubleClicked` event, independently of `SelectedItem`.
- Ignores double-clicks on empty list space.

## [LongPressBehavior](https://github.com/okisioli/teacups-ui/blob/main/src/Okisioli.Teacups.UI.Behaviors.Avalonia/LongPressBehavior.cs)

Runs a command or raises an event after the user presses and holds a control.

```xml
<Button Content="Hold to confirm">
    <i:Interaction.Behaviors>
        <b:LongPressBehavior Command="{Binding ConfirmCommand}"
                             LongPressed="OnLongPressed"
                             Duration="00:00:00.500" />
    </i:Interaction.Behaviors>
</Button>
```

- Passes the associated control's `DataContext` as the command parameter and as `EventArgs<object?>.Item` in the `LongPressed` event.
- Runs when the duration elapses, before release.
- Both gesture events support command-only, event-only, or combined use. When both are set, the command runs first. If its `CanExecute` returns false, the command and event are skipped.
- Cancels on early release, pointer exit or loss of pointer capture.
- Marks release as handled after a successful long press.

## [SelectOnFocusBehavior](https://github.com/okisioli/teacups-ui/blob/main/src/Okisioli.Teacups.UI.Behaviors.Avalonia/SelectOnFocusBehavior.cs)

Selects the entire contents of a text box whenever it gains focus.

```xml
<TextBox Text="{Binding Value}">
    <i:Interaction.Behaviors>
        <b:SelectOnFocusBehavior />
    </i:Interaction.Behaviors>
</TextBox>
```

- Works with both mouse and keyboard navigation.
- Accounts for pointer-induced caret positioning that might otherwise override the selection.
- Defers selection through the UI dispatcher when necessary.

## [TaggingTextBoxBehavior](https://github.com/okisioli/teacups-ui/blob/main/src/Okisioli.Teacups.UI.Behaviors.Avalonia/TaggingTextBoxBehavior.cs)

Extends `TextBoxSubmitBehavior` to submit text when the user enters a delimiter or presses Enter.

```xml
<TextBox>
    <i:Interaction.Behaviors>
        <b:TaggingTextBoxBehavior Command="{Binding AddTagCommand}"
                                  Submitted="OnTextSubmitted"
                                  Delimiter=","
                                  ClearOnSubmit="True" />
    </i:Interaction.Behaviors>
</TextBox>
```

- Matches committed text input, respecting keyboard layouts and IME character entry.
- Consumes the delimiter without inserting it into the text box.
- Supports any single-character delimiter, including a space (`Delimiter="&#32;"`).
- Does not automatically split pasted or multi-character input into multiple tags.
- Inherits the submission, validation and binding-preservation semantics of `TextBoxSubmitBehavior`. Its `Submitted` event uses the same handler signature shown below.

## [TextBoxSubmitBehavior](https://github.com/okisioli/teacups-ui/blob/main/src/Okisioli.Teacups.UI.Behaviors.Avalonia/TextBoxSubmitBehavior.cs)

Submits the contents of a text box when the user presses Enter without modifier keys.

```xml
<TextBox>
    <i:Interaction.Behaviors>
        <b:TextBoxSubmitBehavior Command="{Binding SubmitCommand}"
                                 Submitted="OnTextSubmitted"
                                 ClearOnSubmit="False" />
    </i:Interaction.Behaviors>
</TextBox>
```

Both behaviors pass the submitted text to the handler in `TextSubmittedEventArgs.Text`. Import the behavior namespace for your UI framework in the code-behind.

```csharp
private void OnTextSubmitted(object? sender, TextSubmittedEventArgs e)
{
    System.Diagnostics.Debug.WriteLine(e.Text);
}
```

- Passes the exact text as a `string`, without trimming whitespace or rejecting empty strings.
- When a command is assigned, its `CanExecute` method determines whether submission proceeds.
- Runs the optional command before raising `Submitted`. Both happen before optional clearing. You can omit `Command` to handle submission entirely in code-behind.
- Preserves existing bindings and restores focus when clearing the input.
- Consumes confirmation input even when the command rejects submission.
- In Avalonia, supports mobile keyboard confirmation, requests the `Done` return key and prevents premature submission during active IME composition.
