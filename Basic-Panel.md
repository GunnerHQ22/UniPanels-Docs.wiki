# Basic Panel

The Basic Panel is a compact data-driven display in UniPanels.

It reads information from the block directly behind it and can combine source values, custom text, item icons, and linear or radial indicators on a single face.

## Size and Placement

The Basic Panel has a fixed face size of:

**1 × 1 block**

Its thickness can be adjusted between:

**1 and 16 pixels**

Use **Dimensions** in the panel GUI to change its thickness.

Basic Panels support **wall, floor and ceiling placement**.

## Source

No Data Display Probe is required to connect a source.

The block immediately behind the Basic Panel acts as its source. Open **Sources** to inspect the block and browse its available values.

Available values depend on what that block exposes. Possible categories include:

- block states;
- block entity data;
- item capabilities;
- fluid capabilities;
- energy capabilities;
- supported NBT;
- optional mod-specific data.

Additional providers support **Applied Energistics 2**, **Mekanism** and **Ars Nouveau** when installed. These integrations are optional.

See [[Data Sources]] and [[Source Data Categories]].

## Display Content

A Basic Panel can contain:

- **Source data** — selected values exposed by its source block.
- **Custom text** — headings, labels, descriptions or signs.
- **Item icons** — selected through the searchable icon browser.
- **Indicators** — linear bars or radial displays linked to numerical source values.

Use **Content** to add, edit, reorder or remove entries.

Entry controls include size, color, labels, formatting and alignment where applicable.

## Indicators

Indicators display a numerical source value within a configured minimum and maximum range.

The current value comes from the Basic Panel’s source block. Minimum and maximum bounds can be entered manually or selected from numerical values exposed by that same source.

### Linear Indicators

Linear indicators support:

- horizontal or vertical fill directions;
- configurable length and thickness;
- continuous or segmented fills;
- optional tick marks;
- background and border controls;
- configurable value labels.

### Radial Indicators

Radial indicators support:

- **180°, 270° or 360°** coverage;
- adjustable diameter and ring thickness;
- rotation;
- clockwise or counterclockwise fill;
- fill visibility controls;
- an optional needle with adjustable size and color.

### Value Labels

Indicator labels can show:

- a percentage;
- the current value;
- the current and maximum values;
- no value label.

Additional controls include compact or full number formatting, decimal precision, prefixes, suffixes, label size, color and position.

## Indicator Gradients

Gradients can be configured separately for indicator fills, backgrounds, borders and radial needles.

Available controls include:

- adjustable color points and opacity;
- direct editing or dragging of point positions;
- smooth or stepped transitions;
- gradient reversal;
- spatial or value-based mapping where supported.

Radial indicators also support angular gradients on applicable parts.

## Scrolling and Groups

Supported entries can scroll horizontally or vertically. Custom text also supports optional word wrapping.

Text, icons and data entries can be placed in synchronized groups so they move together while preserving their relative positions and alignment.

## Data Updates

The Basic Panel provides two update options:

- **Regular polling** — refresh source data at the selected interval.
- **Eco mode** — refresh when source block-state changes are detected.

Update settings control data refreshes. Available information still depends on the source block and its supported data providers.

Energy, fluid or inventory values may change without a block-state change. Use Normal polling for timed updates to those values and their indicators. See [[Refresh Rate and Eco Mode]].

## Configuration GUI

Right-click the Basic Panel to open its configuration.

The interface includes:

- **Content** for managing display entries;
- **Sources** for browsing the attached block’s data and configuring updates;
- **Dimensions** for adjusting thickness;
- **Groups** for managing synchronized entries;
- **Overview** for reviewing the panel’s configuration;
- a toggleable **live preview**;
- Back, Forward and Home navigation.

The Overview includes content counts, source information, groups and appearance settings. Indicator shapes, range settings, source assignments and gradient details appear when applicable.

## Basic or Advanced?

Choose the Basic Panel for a **single local source on a fixed 1 × 1 face**.

Choose an [[Advanced Panel]] when you need:

- remote sources linked with the Data Display Probe;
- up to four source slots;
- an expandable face up to 3 × 3 blocks;
- line or bar charts with history.

## Typical Uses

Examples include:

- machine status displays;
- storage information;
- energy readouts and indicators;
- tank information;
- block-state readouts;
- compact local monitoring;
- labeled displays combining source data, text and icons.

---

See:

- [[Data Sources]]
- [[Source Data Categories]]
- [[Advanced Panel]]
- [[Compatibility]]
- [[Indicators]]
- [[Refresh Rate and Eco Mode]]
