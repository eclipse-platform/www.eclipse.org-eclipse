# Plug-in Development Environment - 4.43

A special thanks to everyone who [contributed to PDE](acknowledgements.md#plug-in-development-environment) in this release!

<!--
## Editors
-->

<!--
## API Tools
-->

## PDE Compiler 

### Quick Fix to Add Public Modifier to Injectable Constructors
<!-- https://github.com/eclipse-pde/eclipse.pde/pull/2582 -->
<details>
<summary>Contributors</summary>

- [Elsa Zacharia](https://github.com/elsazac)
</details>

For Declarative Services (DS) 1.4 specification and later versions, an injectable constructor annotated with `@Activate` must be declared with the public modifier.
Constructors that are not public are not considered valid injectable constructors.
PDE already reports an error marker when an `@Activate` annotated constructor does not have the required public modifier.
A new quick fix has been introduced to address the issue by automatically adding the public modifier to the constructor for the error.

![DS Annotations error](images/ds_accessmod1.png) 
![Upgrade DS Annotation Version quick fix](images/ds_accessmod2.png)

<!--
---
## API Deprecation and Removal

Occasionally API becomes obsolete and is deprecated according to the [Deprecation Policy](https://github.com/eclipse-platform/eclipse.platform/blob/master/docs/Eclipse_API_Central_Deprecation_Policy.md) or even removed according to the API [removal process](https://github.com/eclipse-platform/eclipse.platform/blob/master/docs/ApiRemovalProcess.md).
-->
