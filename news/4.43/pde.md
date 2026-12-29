# Plug-in Development Environment - 4.43

A special thanks to everyone who [contributed to PDE](acknowledgements.md#plug-in-development-environment) in this release!

<!--
## Editors
-->

<!--
## API Tools
-->


## PDE Compiler 

### Quick Fix to Upgrade DS Annotation Version for Injectable Constructors
<!-- https://github.com/eclipse-pde/eclipse.pde/pull/2546 -->
<details>
<summary>Contributors</summary>

- [Elsa Zacharia](https://github.com/elsazac)
</details>

In Declarative Services (DS) specification versions prior to 1.4, the `@Activate` annotation is supported only on methods and cannot be used on constructors.
When a constructor is annotated with `@Activate` in a project configured to use DS version 1.3 or earlier, PDE reports an `Only allowed for methods` error.
A new quick fix has now been introduced that opens the DS Annotations preference page, where users can manually update the configured DS annotation version to 1.4 or later.

![DS Annotations error](images/ds_quick_fix1.png) 
![Upgrade DS Annotation Version quick fix](images/ds_quick_fix2.png)


<!--
---
## API Deprecation and Removal

Occasionally API becomes obsolete and is deprecated according to the [Deprecation Policy](https://github.com/eclipse-platform/eclipse.platform/blob/master/docs/Eclipse_API_Central_Deprecation_Policy.md) or even removed according to the API [removal process](https://github.com/eclipse-platform/eclipse.platform/blob/master/docs/ApiRemovalProcess.md).
-->
