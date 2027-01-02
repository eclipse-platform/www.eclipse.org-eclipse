# Platform and Equinox API - 4.43

A special thanks to everyone who [contributed to Eclipse-Platform](acknowledgements.md#eclipse-platform) or [contributed to Equinox](acknowledgements.md#equinox) in this release!

---
## Platform Changes

### Skip the Restart Prompt After a Theme Switch
<!-- https://github.com/eclipse-platform/eclipse.platform.ui/pull/4665 -->
<details>
<summary>Contributors</summary>

- [Lars Vogel](https://github.com/vogella)
</details>

If your RCP product restyles all of its parts at runtime,
you can now switch off the restart prompt that appears after a theme switch.
Add this line to the `plugin_customization.ini` of your product:

```ini
org.eclipse.ui.workbench/promptRestartOnThemeChange=false
```

The preference applies to the `Appearance` preference page and to the theme menu.
It defaults to `true`, so nothing changes unless you opt out.
Enabling or disabling theming, changing the icon pack and changing the rescale setting still prompt for a restart.

---
## SWT Changes

### Own Window Class for Top-Level Shells (Windows)
<!-- https://github.com/eclipse-platform/eclipse.platform.swt/pull/3898 -->
<details>
<summary>Contributors</summary>

- [Heiko Klare](https://github.com/HeikoKlare)
</details>

On Windows, the taskbar now keeps showing a shell's icon while the UI thread is busy,
instead of falling back to a generic icon.
For this, every top-level shell that SWT creates with a taskbar button now has a window class of its own,
named `SWT_WindowShell<n>_<m>`.
Before, these shells shared the window class `SWT_Window<n>`.

Shells with a parent (such as dialogs), tool shells, controls and SWT's hidden message window keep their window classes.
Composites, for example, still use `SWT_Window<n>`.

If you use UI automation tools that find the top-level windows of an SWT application by the class name `SWT_Window0`,
for example AutoHotkey with `ahk_class SWT_Window0` or pywinauto,
match the class name prefix `SWT_WindowShell` instead, or identify the windows by their process.

### Per-Item Background Colors in `CTabFolder`
<!-- https://github.com/eclipse-platform/eclipse.platform.swt/pull/3866 -->
<details>
<summary>Contributors</summary>

- [Lars Vogel](https://github.com/vogella)
</details>

You can now color single tabs of a `CTabFolder`,
for example to mark the editors that belong to a production database.
`CTabItem.setBackground()` fills a tab while it is not selected,
and `CTabItem.setSelectionBackground()` fills it while it is selected,
including the line between the tabs and the content.
`CTabItem.getBackground()` and `CTabItem.getSelectionBackground()` return the color of the item,
or `null` if the tab uses the colors of its folder.
You no longer need a custom renderer for this.

![Tabs of a CTabFolder with red, yellow and green backgrounds, the selected Production tab in a stronger red](images/ctabitem-background-colors.png)

<!--
---
## API Deprecation and Removal

Occasionally API becomes obsolete and is deprecated according to the [Deprecation Policy](https://github.com/eclipse-platform/eclipse.platform/blob/master/docs/Eclipse_API_Central_Deprecation_Policy.md) or even removed according to the API [removal process](https://github.com/eclipse-platform/eclipse.platform/blob/master/docs/ApiRemovalProcess.md).
-->
