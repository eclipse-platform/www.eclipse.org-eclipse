# Platform and Equinox API - 4.43

A special thanks to everyone who [contributed to Eclipse-Platform](acknowledgements.md#eclipse-platform) or [contributed to Equinox](acknowledgements.md#equinox) in this release!

<!--
---
## Platform Changes
-->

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

<!--
---
## API Deprecation and Removal

Occasionally API becomes obsolete and is deprecated according to the [Deprecation Policy](https://github.com/eclipse-platform/eclipse.platform/blob/master/docs/Eclipse_API_Central_Deprecation_Policy.md) or even removed according to the API [removal process](https://github.com/eclipse-platform/eclipse.platform/blob/master/docs/ApiRemovalProcess.md).
-->
