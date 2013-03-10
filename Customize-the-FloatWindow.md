Out of the box, a window that is undocked to a floating state lacks a maximize button.  Utilizing the Extender functionality of the `DockPanel` it's easy to customize the `FloatWindow` class!

The first step is to create a custom class that extends `FloatWindow`.  By default, the `FloatWindow` has a `FormBorderStyle` of `SizableToolWindow` which will only provide a close button.  To expose the maximize and minimize button, set the `FormBorderStyle` of the custom window to `Sizable`.

```csharp
    public class CustomFloatWindow : FloatWindow
    {
        public CustomFloatWindow(DockPanel dockPanel, DockPane pane)
                : base (dockPanel, pane)
        {
            FormBorderStyle = FormBorderStyle.Sizable;
        }

        public CustomFloatWindow(DockPanel dockPanel, DockPane pane, Rectangle bounds)
            : base (dockPanel, pane, bounds)
        {
            FormBorderStyle = FormBorderStyle.Sizable;
        }
    }
```

Next, create a factory class to create the `CustomFloatWindow`. This is done by implementing the `IFloatWindowFactory` interface.

```csharp
    public class CustomFloatWindowFactory : DockPanelExtender.IFloatWindowFactory
    {
        public FloatWindow CreateFloatWindow(DockPanel dockPanel, DockPane pane, Rectangle bounds)
        {
            return new CustomFloatWindow(dockPanel, pane, bounds);
        }

        public FloatWindow CreateFloatWindow(DockPanel dockPanel, DockPane pane)
        {
            return new CustomFloatWindow(dockPanel, pane);
        }
    }
```

Lastly, provide the new factory to the `DockPanel`.

```csharp
    _dockPanel.Extender.FloatWindowFactory = new CustomFloatWindowFactory();
```
## Additional Tricks

### Alt+Tab Support
To enable Alt+Tab between your undocked forms and your main form add this to your CustomFloatWindow constructors:
```csharp
    ShowInTaskbar = true;
    Owner = null;
```

### Change Double Click Behavior
By default, when a float window's title bar is double clicked it is redocked into the `DockPanel`.  This behavior can be disabled (and allow the Windows default behavior of maximizing/restoring the window) by setting the following property in your CustomFloatWindow constructor:
```csharp
    DoubleClickTitleBarToDock = false;
```
(property available starting with v2.8)