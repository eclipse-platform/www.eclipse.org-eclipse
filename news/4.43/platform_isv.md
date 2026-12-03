# Platform and Equinox API - 4.43

A special thanks to everyone who [contributed to Eclipse-Platform](acknowledgements.md#eclipse-platform) or [contributed to Equinox](acknowledgements.md#equinox) in this release!

<!--
---
## Platform Changes
-->

---
## SWT Changes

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
