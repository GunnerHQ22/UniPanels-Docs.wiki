# Known Issues

UniPanels is currently in **beta / active development**.

This page lists known limitations, incomplete areas and issues that may affect current builds.

## General Beta Status

The current UniPanels feature set is functional, but some behavior may still change before a stable release.

Possible changes may include:

- GUI refinements;
- compatibility improvements;
- performance tuning;
- additional source providers;
- new content/layout features;
- changes based on player feedback.

## Large Installations and FPS

Rendering has been improved through shared drawing work and reuse of unchanged content. Large numbers of populated panels can still be expensive to draw, particularly with charts, indicators, icons and text visible together.

Development stress tests used a 48 × 48 wall of 2,304 single Advanced Panels. These are extreme tests, not a recommended size or an FPS guarantee. Good server tick performance and low client FPS can occur at the same time.

Normal/Eco polling settings affect data updates, not whether visible content is drawn each frame. See [[Refresh Rate and Eco Mode]].

## More Overlays Light Scanning

More Overlays light scanning has caused severe slowdowns near large panel installations. A dedicated fix for that interaction is not included in the current update.

If investigating that slowdown, compare the same scene with its light overlay enabled and disabled.

## GUI Compatibility

UniPanels uses a wide workspace-style interface and reserves space for common item browsers such as REI or EMI.

Unusual GUI Scale values, custom UI mods or heavily modified screen layouts may still cause:

- cramped controls;
- overlapping elements;
- reduced available workspace;
- unusual preview sizing.

The workspace is normalized to keep its proportions across GUI scales, with compact/minimum-size fallback and reserved overlay space. Very short or unusually wide windows can still leave too little height for detailed color, alignment or gradient controls. A size hint is shown instead of overlapping controls; increase window height. Changing GUI Scale alone does not necessarily create more workspace. Temporarily hide conflicting overlays when investigating.

## Live Preview

The Live Preview is intended to closely represent the configured panel, but some rendering differences may still occur compared with the final panel in the world.

If you encounter a consistent discrepancy, please report it with screenshots of both the preview and the placed panel.

## Optional Mod Integrations

Applied Energistics 2, Mekanism and Ars Nouveau support depends on:

- the installed mod version;
- the selected block;
- what data that block exposes;
- the current UniPanels provider implementation.

Not every block from a supported mod is guaranteed to expose every possible value.

## Source Data Availability

UniPanels cannot display values that the source block does not expose through a supported system.

A missing value is not always a bug.

Check the available categories in the Source Data Browser before reporting missing data.

## Complex NBT

NBT structures can vary significantly between blocks and mods.

Some deeply nested or unusual values may not currently be exposed in a convenient form.

## Groups

Synchronized scrolling groups are functional, but advanced group composition features are not yet implemented.

Current Groups focus on:

- membership;
- synchronized horizontal or vertical scrolling;
- shared speed;
- preserving relative entry positions.

Features such as a dedicated freeform composition canvas or advanced group-relative layout are not currently part of the released feature set.

## Text Layout

Custom Text Entries support multiline editing and optional word wrapping.

Wrapping does not enlarge the panel. Long text can still exceed the visible face depending on size and alignment, so use Live Preview and adjust placement or scrolling as needed.

See [[Text Entries]].

## Eco Mode and Changing Values

Eco mode detects source block-state changes. Energy, fluid and inventory values can change without such a state change; use Normal polling when those ordinary readouts or indicators need timed updates.

Charts have their own sampling schedules in either mode. See [[Refresh Rate and Eco Mode]].

## Supported Entry Types

Indicators are available on Basic and Advanced Panels. Charts are available on Advanced Panels. Color and Texture Panels support decorative text and icons, rather than linked source values, indicators or charts.

See [[Panel Types]], [[Indicators]] and [[Charts]].

## Validation Scope

Focused user testing and automated checks cover the current GUI and rendering work. Multiplayer environments, Fabulous graphics and shader packs still need broader validation.

Saved-configuration and clipboard fixtures cover persistence contracts; they are not a replacement for loading a copy of a real older gameplay world. Multiplayer synchronization, optional integration combinations, targeted probe rendering and Iceberg behavior still need manual in-game regression checks. Isolated native GUI screenshots use test fixtures and should not be presented as gameplay screenshots.

## Texture Mapping

Texture mapping supports per-surface tiling, zoom and offset.

Some block textures may produce unexpected visual results depending on:

- texture structure;
- panel dimensions;
- tiling values;
- zoom settings;
- offsets.

This does not always indicate a rendering bug.

## Experimental / Future Features

Some features discussed during development may not yet be available in the current release.

Documentation should be treated as authoritative for the current public feature set.

## Reporting a Known or New Issue

If you encounter an issue that is not listed here, please report it through the UniPanels issue tracker.

Include:

- UniPanels version;
- Minecraft version;
- NeoForge version;
- panel type;
- relevant compatibility mods and versions;
- steps to reproduce;
- screenshots where useful;
- relevant logs.

For persistence issues, also mention whether the problem survives:

- reopening the panel;
- reloading the world;
- restarting Minecraft.

## Related Pages

- [[FAQ and Troubleshooting]]
- [[Compatibility]]
- [[Data Sources]]
- [[Groups and Synchronized Scrolling]]
- [[Texture Mapping]]
- [[Dimensions]]
