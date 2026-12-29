# Platform and Equinox - 4.43 

A special thanks to everyone who [contributed to Eclipse-Platform](acknowledgements.md#eclipse-platform) or [contributed to Equinox](acknowledgements.md#equinox) in this release!


---
## Views, Dialogs and Toolbar

### Image Viewer with Zoom and Pan
<!-- https://github.com/eclipse-platform/eclipse.platform.ui/pull/4558 -->
<details>
<summary>Contributors</summary>

- [Deepika Udayagiri](https://github.com/deepika-u)
</details>

Image files (such as **PNG, JPEG, GIF, BMP, ICO,** and **TIFF**) now open in a dedicated `Image Viewer` editor,
which provides interactive zoom and pan directly within the workbench.

![Image Viewer editor showing an opened image](images/image-viewer-editor.png)

When zoomed in, you can scroll the image with the scrollbars or with the arrow, `Page Up`, `Page Down`, `Home` and `End` keys.

![Image Viewer editor showing a zoomed-in image](images/image-viewer-zoomed-in.png)

You can zoom in and out interactively:
- `Left-click` zooms in, and `Ctrl+click` (`Cmd+click` on macOS) zooms out.
- `Ctrl+mouse wheel` (`Cmd+mouse wheel` on macOS) zooms continuously, centered on the mouse pointer.
- A trackpad pinch gesture zooms in and out.
- The editor's context menu offers `Zoom In`, `Zoom Out`, `Fit to Window`, and `Actual Size`.

![Zooming and panning an image in the Image Viewer editor](images/image-viewer-zoom-pan.gif)

*Note : SVG files, and images that SWT cannot decode will be opened in embedded browser editor.*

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

### Theme Switches Apply to Open Windows (Windows)
<!-- https://github.com/eclipse-platform/eclipse.platform.swt/pull/3931 -->
<!-- https://github.com/eclipse-platform/eclipse.platform.swt/pull/3945 -->
<!-- https://github.com/eclipse-platform/eclipse.platform.swt/pull/4023 -->
<!-- https://github.com/eclipse-platform/eclipse.platform.swt/pull/4024 -->
<!-- https://github.com/eclipse-platform/eclipse.platform.swt/pull/3944 -->
<!-- https://github.com/eclipse-platform/eclipse.platform.swt/pull/3956 -->
<!-- https://github.com/eclipse-platform/eclipse.platform.ui/pull/4662 -->
<details>
<summary>Contributors</summary>

- [Lars Vogel](https://github.com/vogella)
</details>

On Windows, switching between the Light and Dark themes in a running Eclipse now also updates the windows that are already open.
Before, several native parts kept the look of the theme they were created in until the next restart.
Now the following switch in place:
the title bar, the menu bar and its menus,
scroll bars, text fields, table and tree headers and tooltips,
and the borders of text fields and tables.
In the Dark theme, tree headers now draw their column separators in the same dark color as table headers.

In the Dark theme, push buttons now use the native dark Windows button,
so they match other dark Windows applications.

![Preferences dialog in the Dark theme on Windows with native dark push buttons](images/windows-dark-theme-native-buttons.png)

<!--
---
## Views, Dialogs and Toolbar
-->

<!--
---
## General Updates
-->