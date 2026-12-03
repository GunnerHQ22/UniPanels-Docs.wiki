# Getting Started

UniPanels adds configurable in-world display panels for **Minecraft 1.21.1** using **NeoForge**.

Panels can display custom text, item icons and information retrieved from blocks in the world. Basic and Advanced Panels also support linear and radial indicators; Advanced Panels support line and bar charts with history. Depending on the panel type, you can configure colors, indicator gradients, block textures, dimensions and scrolling.

## Requirements

- Minecraft 1.21.1
- NeoForge 21.1.200 or newer
- UniPanels

Optional integrations are available for supported mods such as:

- Applied Energistics 2
- Mekanism
- Ars Nouveau

These mods are **not required** to use UniPanels.

## Choosing a Panel

UniPanels currently provides four main panel types:

- **Basic Panel** — reads data directly from the block behind it.
- **Advanced Panel** — displays information from up to four remotely linked source blocks.
- **Color Panel** — custom text and icons on configurable colored surfaces.
- **Texture Panel** — custom text and icons on surfaces using Minecraft block textures.

A **Data Display Probe** links remote blocks to an Advanced Panel and also provides Copy Panel and Paste Panel modes for transferring settings between panels of the same type. See [[Data Display Probe]] for its controls.

See [[Panel Types]] for a comparison.

## Opening the Editor

Interact with a placed panel to open the UniPanels configuration interface on **Content**, its default home page.

The available sections depend on the panel type.

Common sections include:

- **Content** — add and edit text, icons, indicators and charts where supported; manage the source values selected for display.
- **Appearance** — configure colors, textures and visibility.
- **Sources** — configure data sources where supported.
- **Groups** — manage synchronized scrolling groups.
- **Dimensions** — configure physical size and thickness.
- **Overview** — summary of the current panel, at the end of the category list.

## Navigation

The editor uses browser-style navigation.

At the top of the interface you can use:

- **Back**
- **Forward**
- **Home**

Subpages such as the Icon Browser, Texture Browser and Source Data Browser remain inside the main UniPanels interface instead of opening separate configuration screens.

Pressing **Escape** from an entry editor returns to Content before closing the GUI. **Home** returns to Content, closes the preview and restores the main category navigation. Breadcrumbs describe the current location; use Back and Forward to navigate history.

## Editing Workspace

The left side switches between main categories and Live Preview. Indicator tabs use the center for component selection and the right side for detailed properties. Text and Icon editors retain Data, Style and Layout tabs; Chart retains Data, Shape, Style, Scale, View and Layout. Browsers keep a wider results list with selection details on the right.

Color, gradient, alignment, group and texture-mapping controls remain integrated into the workspace. Property panes scroll independently when needed. Very short windows show a size hint when a detailed inspector cannot fit; increase the window height to continue.

Selecting an item or texture first shows an enlarged candidate preview. Choose **Use Icon** or **Use Texture** to apply it. Leaving the browser without using the candidate preserves the existing choice. Use **Apply** where offered for edited drafts; a highlighted result alone is not confirmation.

The default interface uses Roboto typography. The JVM launch option `-Dunipanels.gui.font=classic` restores Classic GUI typography without changing saved panel settings or in-world text. Workspace proportions remain consistent across Minecraft GUI scales, subject to minimum sizes, compact fallback and space reserved for overlays.

## Your First Data Display

1. Place a Basic Panel against the block you want to monitor, or use an Advanced Panel and link sources with the probe.
2. Open **Sources**, select the source and choose **Configure Source...** to browse its values.
3. Add a value for display, or create an **Indicator** from Content and select a numerical current value. Advanced Panels can also add a **Chart**.
4. Configure placement and appearance, using Live Preview to inspect the result.
5. Use **Sources → Polling** to choose Normal or Eco mode. Normal uses the configured interval. Eco reacts to detected block-state changes; changing energy, fluid or inventory values without a block-state change need Normal polling. Charts retain their own sampling schedules.
6. Review **Overview** for content counts, source assignments and applicable chart/indicator details.

For a decorative display, use a Color or Texture Panel, add text and icons, then customize Appearance and Dimensions. Their optional Collision setting is Off by default.

## Live Preview

Supported pages provide a **Live Preview**.

The preview can be:

- zoomed;
- rotated by dragging;
- updated while settings are changed.

This allows you to inspect the panel without repeatedly closing the editor.

## Where to Go Next

- [[Panel Types]]
- [[Content Entries]]
- [[Indicators]]
- [[Charts]]
- [[Data Display Probe]]
- [[Refresh Rate and Eco Mode]]
- [[Data Sources]]
- [[Groups and Synchronized Scrolling]]
- [[Appearance]]
- [[Dimensions]]
