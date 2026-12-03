# Color Panel

The Color Panel is intended for custom displays where surface color is part of the design.

It does not connect to a block data source.

Physical collision is optional and **Off by default**. Enable it under **Dimensions → Collision** when needed.

## Size

Color Panels can be resized up to:

**9 × 9 blocks**

Thickness can be adjusted between:

**1 and 16 pixels**

## Content

Color Panels support:

- custom text;
- item icons;
- configurable entry size;
- entry color;
- alignment;
- scrolling;
- synchronized groups;
- optional word wrapping for custom text.

See [[Content Entries]].

## Appearance

Each supported surface can use its own color. The Appearance page’s default right pane summarizes Face, Border, Left, Right, Top, Bottom and Back with square swatches and spaced labels. Select a color property to use the integrated right-side inspector.

Body and border visibility can also be controlled.

See [[Appearance]].

## Placement and Collision

Color Panels support wall, floor and ceiling placement.

When Collision is enabled, the main block and expanded panel parts follow the configured thickness. Collision is independent of body and border visibility: hiding a surface does not turn collision off.

Color Panels support text and icons; source values, indicators and charts require a data-driven panel. Indicator gradients are configured on [[Indicators]], rather than on Color Panel surfaces.

See [[Dimensions]] and [[Panel Types]].

## Copying Settings

The [[Data Display Probe]] can copy and paste supported settings between Color Panels. The destination must be the same panel type.

## Typical Uses

Examples include:

- signs;
- labels;
- information boards;
- decorative displays;
- large status boards;
- colored control-room panels.

---

See:

- [[Content Entries]]
- [[Dimensions]]
- [[Appearance]]
- [[Compatibility]]
