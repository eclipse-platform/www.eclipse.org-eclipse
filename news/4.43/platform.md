# Platform and Equinox - 4.43 

A special thanks to everyone who [contributed to Eclipse-Platform](acknowledgements.md#eclipse-platform) or [contributed to Equinox](acknowledgements.md#equinox) in this release!

<!--
---
## Views, Dialogs and Toolbar
-->

---
## Text Editors

### Syntax Colors Stay Visible in Selected Text
<!-- https://github.com/eclipse-platform/eclipse.platform.swt/pull/3938 -->
<details>
<summary>Contributors</summary>

- [Lars Vogel](https://github.com/vogella)
</details>

On Linux and Windows, selected text in editors now keeps its syntax highlighting.
Previously, every selected character was painted in the single selection foreground color,
so keywords, strings and comments became indistinguishable exactly where you were looking.
Selected text now keeps its color and font style,
and colors that would be hard to read against the selection background are adjusted toward the selection foreground.
Editors that use the default system selection colors draw the selection as a light tint of the system highlight,
which leaves room for the syntax colors.
On macOS, selected text already kept its colors, so nothing changes there.

![Selected Java code keeping its syntax colors in the light theme](images/styledtext-selection-syntax-colors-light.png)

![Selected Java code keeping its syntax colors in the dark theme](images/styledtext-selection-syntax-colors-dark.png)

<!--
---
## Preferences
-->

<!--
---
## Themes and Styling
-->

<!--
---
## Views, Dialogs and Toolbar
-->

<!--
---
## General Updates
-->
