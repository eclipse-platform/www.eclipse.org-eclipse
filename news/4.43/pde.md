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

---
## API deprecation and removalVersionRange

Occasionally API becomes obsolete and is deprecated according to the [Deprecation Policy](https://github.com/eclipse-platform/eclipse.platform/blob/master/docs/Eclipse_API_Central_Deprecation_Policy.md) or even removed according to the API [removal process](https://github.com/eclipse-platform/eclipse.platform/blob/master/docs/ApiRemovalProcess.md).

### findModel() and PluginFilter removed from PluginRegistry
<!-- https://github.com/eclipse-pde/eclipse.pde/pull/2613 -->

From the `org.eclipse.pde.core.plugin.PluginRegistry` class the deprecated `findModel()` and `findModels()` method as well as the deprecated nested type `PluginFilter` were removed after the completion of the deprecation period.
The removal avoids the need for disambiguation with other, still relevant overloads of `findModel()`.

### unused fields removed from TargetBundle and IModelProviderEvent
<!-- https://github.com/eclipse-pde/eclipse.pde/pull/2614 -->

From the class `org.eclipse.pde.core.target.TargetBundle` the field `STATUS_INVALID_MANIFEST`
and from `org.eclipse.pde.core.IModelProviderEvent`the fields `TARGET_CHANGED` and `ENVIRONMENT_CHANGED` were removed after the completion of the deprecation period.
All of them are unused for a long time.

### resolver.VersionRange factories removed from project model
<!-- https://github.com/eclipse-pde/eclipse.pde/pull/2615 -->

The following deprecated methods from the project model were removed after the completion of the deprecation period:
- `org.eclipse.pde.core.project.IHostDescription#getVersionRange()`
- `org.eclipse.pde.core.project.IPackageImportDescription#getVersionRange()`
- `org.eclipse.pde.core.project.IRequiredBundleDescription#getVersionRange()`
- `org.eclipse.pde.core.project.IBundleProjectService#newHost(VersionRange )`
- `org.eclipse.pde.core.project.IBundleProjectService#newPackageImport(String, VersionRange, boolean)`
- `org.eclipse.pde.core.project.IBundleProjectService#newRequiredBundle(String, VersionRange, boolean, boolean)`

All of them used the `org.eclipse.osgi.service.resolver.VersionRange` class, from the discouraged `org.eclipse.osgi.service.resolver` API.
