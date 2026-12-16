# Java Development Tools - 4.43

A special thanks to everyone who [contributed to JDT](acknowledgements.md#java-development-tools) in this release!

<!--
---
## Java&trade; XX Support 
-->

<!--
---
## JUnit
-->

<!--
---
## Java Editor
-->

<!--
---
## Java Views and Dialogs
-->

<!--
---
## Java Compiler
-->

<!--
---
## Java Formatter
-->

## Debugger

### Step Out of Loops, Statements, and Other Code Blocks

<details>
<summary>Contributors</summary>

- [Sougandh S](https://github.com/SougandhS)
</details>

The Java debugger now provides a `Step Out of Code Block` operation
that lets you step out of the block currently being executed
and continue execution at the next relevant executable location.

![Step out of code block in debug tool bar](images/step-out-of-code-block-button.png)

![Step out of code block in context](images/step-out-of-code-block-context.png)

This works with a wide range of Java constructs, including __control-flow statements, looping constructs, try/catch/finally blocks,  standalone and nested code blocks__, and more.

![Step out of code block in context](images/step-out-code-block.gif)

If the operation is not valid or a suitable target location cannot be determined, it behaves like the standard `Step Return` operation.

Users can invoke this operation using the `Shift+F7` keyboard shortcut, from the `Debug view toolbar`, or through the relevant `Run` and editor's context menus.

*Note : This operation uses run-to-line functionality to reach the target location. 
Therefore, the __Skip breakpoints during Run to Line operations__ preference also applies when using this feature.*


<!--
### JDT Developers
--> 

<!--
---
## API Deprecation and Removal

Occasionally API becomes obsolete and is deprecated according to the [Deprecation Policy](https://github.com/eclipse-platform/eclipse.platform/blob/master/docs/Eclipse_API_Central_Deprecation_Policy.md) or even removed according to the API [removal process](https://github.com/eclipse-platform/eclipse.platform/blob/master/docs/ApiRemovalProcess.md).
-->
