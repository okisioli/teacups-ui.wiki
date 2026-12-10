Add a dialog to an existing WPF or Avalonia app. Install `Okisioli.Teacups.UI.Core.WPF` for WPF or `Okisioli.Teacups.UI.Core.Avalonia` for Avalonia from NuGet.

## Show a dialog from your view model

`ShowDialogAsync` accepts a title and shows an **OK** button by default. Put the short message in the title for this example.

```csharp
using System.Threading.Tasks;
using Okisioli.Teacups.UI.Core;

public sealed class MainViewModel(IDialogService dialogs)
{
    public async Task ShowSavedAsync()
    {
        await dialogs.ShowDialogAsync("Your changes were saved.");
    }
}
```

Call `ShowSavedAsync` from an existing async command or after a save completes. Create the platform service in the UI and pass it to the view model directly.

### WPF

In your main window constructor, after `InitializeComponent()`, use the window's `Dispatcher`.

```csharp
DataContext = new MainViewModel(new Okisioli.Teacups.UI.Core.WPF.DialogService(Dispatcher));
```

### Avalonia

At desktop startup, wrap your app view in `RootView` so it can host the dialog. Here `mainWindow` is your app window and `appView` is the view it displays.

```csharp
using Okisioli.Teacups.UI.Controls.Avalonia;
using Okisioli.Teacups.UI.Core.Avalonia;

var root = new RootView { MainContent = appView };
var dialogs = new DialogService(
    root.DialogNavigationPage, root.DialogSheet, confirmOnBackNavigation: false);
appView.DataContext = new MainViewModel(dialogs);
mainWindow.Content = root;
```

See [Root View](https://github.com/okisioli/teacups-ui/wiki/Root-View) for more about the Avalonia app shell.
