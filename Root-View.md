Use `RootView` as the app shell and set `MainContent` to your app view. The shell includes app-wide dialog hosts and places snackbar and toast layers above them.

```xml
<controls:RootView xmlns="https://github.com/avaloniaui"
                   xmlns:controls="clr-namespace:Okisioli.Teacups.UI.Controls.Avalonia;assembly=Okisioli.Teacups.UI.Controls.Avalonia">
  <controls:RootView.MainContent>
    <TextBlock Text="App content" />
  </controls:RootView.MainContent>
</controls:RootView>
```

See the [Avalonia demo startup](https://github.com/okisioli/teacups-ui/blob/main/demo/Okisioli.Teacups.UI.Demo.Avalonia/App.axaml.cs) for the shell with dialog and popup services.

## App setup

Use `RootView` as your Avalonia app shell. It supplies the dialog host beneath the snackbar and toast layers, and your app view can still use its own drawers.

```csharp
var root = new RootView { MainContent = appView };
var dialogs = new DialogService(
    root.DialogNavigationPage, root.DialogSheet, confirmOnBackNavigation: false);
var popups = new PopupService(root);
```

See the [Avalonia demo startup](https://github.com/okisioli/teacups-ui/blob/main/demo/Okisioli.Teacups.UI.Demo.Avalonia/App.axaml.cs) for the complete setup.

To build your own shell, layer the app content (or its dialog sheet), an interactive snackbar presenter, and a toast presenter with hit testing disabled in a `Grid`, in that order. A custom shell supplies its own popup wiring because `PopupService` takes a `RootView`.

Both WPF and Avalonia provide `IDispatcherService` for queuing work on the UI thread and `IDialogService` for showing dialogs. Use `ShowDialogAsync` for a message or embedded view with standard buttons. Avalonia also provides `ShowFullScreenDialogAsync` for a page whose view owns its actions.
