# Basic Panel

The Basic Panel is the simplest data-driven panel in UniPanels.

It automatically reads information from the block directly behind it.

## Size

The Basic Panel has a fixed face size of:

**1 × 1 block**

Its thickness can be adjusted between:

**1 and 16 pixels**

## Source

No Data Display Probe is required.

The block immediately behind the Basic Panel acts as its source.

Available values depend on what that block exposes.

Possible categories can include:

- block state;
- block entity data;
- item capabilities;
- fluid capabilities;
- energy capabilities;
- supported NBT;
- optional mod-specific data.

See [[Data Sources]] and [[Source Data Categories]].

## Typical Uses

Examples include:

- machine status displays;
- storage information;
- energy readouts;
- tank information;
- block-state indicators;
- compact local monitoring.

---

# Advanced Panel

The Advanced Panel is intended for larger and more complex data displays.

Unlike the Basic Panel, its source blocks do not need to be directly behind it.

## Size

The Advanced Panel can be resized up to:

**3 × 3 blocks**

Thickness can be adjusted between:

**1 and 16 pixels**

See [[Dimensions]].

## Sources

The Advanced Panel supports up to:

**4 linked source slots**

Sources are recorded using the [[Data Display Probe]].

The maximum linking range is:

**32 blocks**

Each source slot can point to a different source block.

## Content

The Advanced Panel can display text and item icons using information discovered from its linked sources.

See:

- [[Content Entries]]
- [[Data Sources]]
- [[Source Data Categories]]

## Groups

Content entries can participate in synchronized scrolling groups.

See [[Groups and Synchronized Scrolling]].

## Typical Uses

Examples include:

- machine rooms;
- storage monitoring;
- factory dashboards;
- multiblock status displays;
- centralized information panels.

---

# Color Panel

The Color Panel is intended for custom displays where surface color is part of the design.

It does not require a block data source.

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
- synchronized groups.

See [[Content Entries]].

## Appearance

The panel surface can use configurable colors.

Body and border visibility can also be controlled.

See [[Appearance]].

## Typical Uses

Examples include:

- signs;
- labels;
- information boards;
- decorative displays;
- large status boards;
- colored control-room panels.

---

# Texture Panel

The Texture Panel provides custom text and icon displays while allowing panel surfaces to use Minecraft block textures.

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
- synchronized groups.

## Texture Browser

Textures are selected through the built-in Texture Browser.

The browser allows you to:

- search block textures;
- select a texture;
- inspect the current selection;
- use Live Preview.

## Texture Mapping

Individual panel surfaces can use configurable texture mapping.

Mapping controls include:

- tiling;
- zoom;
- offset.

See [[Texture Mapping]].

## Typical Uses

Texture Panels are useful when a display should visually integrate with a build while still showing configurable information.

---

# Data Display Probe

The Data Display Probe is used to connect remote source blocks to an Advanced Panel.

## Purpose

The Advanced Panel supports up to four source slots.

The Data Display Probe records the source blocks that are assigned to those slots.

## Range

A source block can be linked within:

**32 blocks**

of the Advanced Panel.

## Basic Workflow

1. Use the Data Display Probe on the block you want to monitor.
2. Open the Advanced Panel.
3. Open **Sources**.
4. Select the source slot you want to configure.
5. Assign the recorded source.
6. Open the Source Data Browser.
7. Choose the value you want to display.

Each source slot is independent.

## Source Data

Once a source is linked, UniPanels discovers the information exposed by that block.

See:

- [[Data Sources]]
- [[Source Data Categories]]
- [[Compatibility]]