# Plug-in Development Environment - 4.43

A special thanks to everyone who [contributed to PDE](acknowledgements.md#plug-in-development-environment) in this release!

<!--
## Editors
-->

<!--
## API Tools
-->

<!--
---
## PDE Compiler 
-->

## Target Platform

### Automatic Reload of the Active Target Platform
<!-- https://github.com/eclipse-pde/eclipse.pde/pull/2354 -->
<details>
<summary>Contributors</summary>

- [Lars Vogel](https://github.com/vogella)
</details>

PDE can now reload the active target platform automatically when its `.target` file in the workspace changes,
so you no longer have to trigger `Reload Target Platform` yourself after you edit the file or pull a new version with Git.
Changes made while the IDE was closed are detected on the next startup.
For a `.target` file outside the workspace, changes are only detected on startup.

To use it, enable `Reload the active target definition automatically when its file changes` in `Preferences > Plug-in Development > Target Platform`.
The option is off by default because every reload resolves the target, which can take a while for large targets.
The reload runs in the background and does not cancel a load that you started yourself.

<!--
---
## API Deprecation and Removal

Occasionally API becomes obsolete and is deprecated according to the [Deprecation Policy](https://github.com/eclipse-platform/eclipse.platform/blob/master/docs/Eclipse_API_Central_Deprecation_Policy.md) or even removed according to the API [removal process](https://github.com/eclipse-platform/eclipse.platform/blob/master/docs/ApiRemovalProcess.md).
-->
