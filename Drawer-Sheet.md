`DrawerSheet` overlays optional `SheetContent` and scrolls it when it exceeds the available space.

```xml
<controls:DrawerSheet xmlns:controls="clr-namespace:Okisioli.Teacups.UI.Controls.Avalonia;assembly=Okisioli.Teacups.UI.Controls.Avalonia"
                      SheetVerticalAlignment="Bottom"
                      IsExpanded="{Binding IsSomethingOpen}">
  <controls:DrawerSheet.SheetContent>
    <SomeArbitraryControl />
  </controls:DrawerSheet.SheetContent>

  <MainPageContent />
</controls:DrawerSheet>
```

Both axes stretch by default. The example uses `SheetVerticalAlignment="Bottom"` to keep the sheet at the bottom and size its height to its content. Set `Placement` to choose the slide direction.
