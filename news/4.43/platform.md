# Platform and Equinox - 4.43 

A special thanks to everyone who [contributed to Eclipse-Platform](acknowledgements.md#eclipse-platform) or [contributed to Equinox](acknowledgements.md#equinox) in this release!

<!--
---
## Views, Dialogs and Toolbar
-->

---
## Text Editors

### Block End Code Minings
<!-- https://github.com/eclipse-platform/eclipse.platform.ui/pull/4226 -->
<details>
<summary>Contributors</summary>

- [Lars Vogel](https://github.com/vogella)
</details>

Text editors can now show which block a closing brace belongs to.
At the closing `}` of a long block, a code mining repeats the opening line of that block, prefixed with `//`,
so it reads like the closing brace comment people write by hand.

![Block end code minings in a Java editor](images/block-end-code-mining-java.png)

Braces are matched structurally, independent of the language,
so this also works in generic editors, for example for JavaScript.

![Block end code minings in a JavaScript file](images/block-end-code-mining-javascript.png)

Braces in comments and string literals are skipped when the editor marks them with its document partitioning.
Editors without such partitioning, for example those based on TextMate, may show a wrong label for braces inside comments or strings.

The feature is off by default.
Enable it with `Show block end code minings` in `Preferences > General > Editors > Text Editors`.
With `Minimum block size (lines)` you set how many lines a block must span before it is annotated, 20 by default.
These settings and the existing settings for problem annotation code minings are now grouped in a new `Code Minings` section.

![Code Minings settings on the Text Editors preference page](images/block-end-code-mining-preferences.png)

### Folding Submenu in the Ruler Context Menu
<!-- https://github.com/eclipse-platform/eclipse.platform.ui/pull/4547 -->
<details>
<summary>Contributors</summary>

- [Lars Vogel](https://github.com/vogella)
</details>

Text editors that support folding but have no ruler menu of their own,
such as the Generic Editor used by Wild Web Developer,
now offer a `Folding` submenu in the ruler context menu.
It contains `Enable Folding`, `Expand All` and `Collapse All`.
The `Toggle Folding` key binding now works in these editors too.
Editors that have their own ruler context menu, such as the Java editor, are not affected.

<!--
---
## Preferences
-->

---
## Themes and Styling

### Theme Controls on the Appearance Page Follow the Enable Theming Checkbox
<!-- https://github.com/eclipse-platform/eclipse.platform.ui/pull/4520 -->
<details>
<summary>Contributors</summary>

- [Neha Burnwal](https://github.com/nburnwal09)
</details>

The theme controls in `Preferences > General > Appearance` are now shown or hidden as you toggle `Enable theming`.
After re-enabling theming, you can pick a theme right away.
The selection is saved even if theming was disabled at startup, so a single restart is enough to apply it.

![Theme controls shown and hidden by the Enable theming checkbox](images/enable-theme.gif)

<!--
---
## Views, Dialogs and Toolbar
-->

<!--
---
## General Updates
-->
