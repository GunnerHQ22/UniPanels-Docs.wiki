# Appearance

The **Appearance** page controls how supported parts of a UniPanels panel look.

Available options depend on the panel type.

## Visibility

Supported panels can control:

- Body visibility
- Border visibility
- Light emission toggle

This makes it possible to create anything from a fully framed display to a more minimal panel where only the content remains visible.

## Color Panels

Color Panels provide configurable surface colors.

Selecting a color opens the right-side Color inspector. Compact presets sit in a distinct padded section; R, G and B labels use their channel colors, and the current-color preview stays fixed beside its code.

The Color editor provides:

- preset colors;
- Red, Green and Blue controls;
- the current color value.

Changes are reflected in the panel configuration and can be inspected using Live Preview.

## Texture Panels

Texture Panels use Minecraft block textures instead of only flat surface colors.

Selecting **Texture** opens the dedicated Texture Browser.

The Texture Browser allows you to:

- search available block textures;
- browse matching results;
- select a texture;
- inspect an enlarged candidate preview and its identifier;
- use Live Preview while editing.

Select **Use Texture** to commit the candidate. Merely highlighting a result does not replace the configured texture. Mapping remains an integrated inspector. See [[Texture Mapping]] for detailed surface-mapping controls.

## Surface-Specific Appearance

When no detailed property is selected, Color and Texture Panels show a read-only overview on the right: each surface name has a square swatch with spacing between rows. These are summaries, not buttons.

Color Panels can set individual surface colors; Texture Panels can apply texture settings to different parts of the panel.

Supported targets may include:

- Face
- Border
- Left
- Right
- Top
- Bottom
- Back

Each supported surface can retain its own texture mapping configuration.

## Body and Border

The panel body and border can be shown or hidden independently where supported.

This allows combinations such as:

- full panel with body and border;
- body only;
- minimal content-focused displays.

## Context Inspector

Appearance settings that require more detailed editing use the right-side Context Inspector.

For example:

- Color opens the Color inspector;
- texture mapping uses the mapping inspector;
- visibility controls remain directly accessible from the Appearance page.

## Indicator Appearance and Gradients

Indicators have their own appearance controls in the entry editor, opened from **Content**.

These include fill, background, border and value-label settings. Radial indicators also offer needle settings. Supported indicator parts can use solid colors or configurable gradients, with adjustable point positions, colors and opacity.

These entry settings are separate from the panel's surface colors and textures. See [[Indicators]]. Charts likewise have their own line/bar, axis and value colors; see [[Charts]].

## Collision and Visibility

On Color and Texture Panels, physical collision is controlled under **Dimensions**, separately from Appearance.

Collision is Off by default. Hiding the body or border does not change the Collision setting.

## Live Preview

The Appearance page supports the UniPanels **Live Preview**.

Use it to inspect changes to:

- surface color;
- selected texture;
- body visibility;
- border visibility;
- texture mapping.

The preview can be zoomed and rotated without closing the editor.

## Panel Type Differences

Appearance options are capability-based.

For example:

- **Basic Panel** — local panel appearance and visibility where supported;
- **Advanced Panel** — appearance and visibility alongside larger panel dimensions;
- **Color Panel** — configurable surface colors;
- **Texture Panel** — block textures and per-surface mapping.

Unsupported controls are not shown.

## Related Pages

- [[Texture Mapping]]
- [[Dimensions]]
- [[Content Entries]]
- [[Indicators]]
- [[Charts]]
