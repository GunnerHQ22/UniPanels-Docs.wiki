# Texture Panel

The Texture Panel provides custom text and icon displays while allowing panel surfaces to use Minecraft block textures.

It does not connect to a block data source.

Physical collision is optional and **Off by default**. Enable it under **Dimensions → Collision** when needed.

## Size

Texture Panels can be resized up to:

**9 × 9 blocks**

Thickness can be adjusted between:

**1 and 16 pixels**

## Content

Texture Panels support:

- custom text;
- item icons;
- configurable entry size;
- entry color;
- alignment;
- scrolling;
- synchronized groups;
- optional word wrapping for custom text.

## Texture Browser

Textures are selected through the built-in Texture Browser.

The browser allows you to:

- search block textures;
- select a texture;
- inspect an enlarged candidate preview;
- use Live Preview.

Choose **Use Texture** to commit the selected candidate; browsing alone leaves the existing texture unchanged. Appearance also shows a read-only overview of all seven surface textures with square previews.

## Texture Mapping

Individual panel surfaces can use configurable texture mapping.

Mapping controls include:

- tiling;
- zoom;
- offset.

See [[Texture Mapping]].

## Placement, Visibility and Collision

Texture Panels support wall, floor and ceiling placement, with separate body and border visibility controls.

When Collision is enabled, the main block and expanded panel parts follow the configured thickness. Collision is independent of body and border visibility.

Texture Panels support text and icons; source values, indicators and charts require a data-driven panel.

See [[Dimensions]], [[Appearance]] and [[Panel Types]].

## Copying Settings

The [[Data Display Probe]] can copy supported content, appearance, texture mapping and dimensions between Texture Panels using the appropriate copy scope. The destination must be the same panel type.

## Typical Uses

Texture Panels are useful when a display should visually integrate with a build while still showing configurable information.

---

See:

- [[Content Entries]]
- [[Dimensions]]
- [[Appearance]]
- [[Compatibility]]
