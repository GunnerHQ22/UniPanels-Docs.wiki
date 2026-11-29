# Advanced Panel

The Advanced Panel combines information from multiple linked blocks into a configurable in-world display.

Use source values, custom text, item icons, charts, and linear or radial indicators to build anything from a compact machine readout to a larger information dashboard.

Unlike the Basic Panel, its source blocks do not need to be directly behind it.

## Size and Placement

The Advanced Panel can be expanded up to:

**3 × 3 blocks**

Its thickness can be adjusted between:

**1 and 16 pixels**

Use **Dimensions** in the panel GUI to expand or contract the face and adjust its thickness.

Advanced Panels support **wall, floor and ceiling placement**.

See [[Dimensions]].

## Sources

The Advanced Panel supports:

**Up to 4 linked source slots**

Sources are recorded and linked using the [[Data Display Probe]] in **Link Sources** mode.

The maximum linking range is:

**32 blocks**

Each slot can point to a different source block. Open **Sources** to inspect linked blocks, browse their available values and configure data updates.

Available data depends on what each block exposes. Possible categories include:

- block states;
- block entity data;
- item capabilities;
- fluid capabilities;
- energy capabilities;
- supported NBT;
- optional mod-specific data.

Additional providers support **Applied Energistics 2**, **Mekanism** and **Ars Nouveau** when installed. These integrations are optional.

Missing or broken source blocks appear as **No Source**.

See [[Data Sources]] and [[Source Data Categories]].

## Display Content

An Advanced Panel can contain:

- **Source data** — selected values exposed by linked blocks.
- **Custom text** — headings, labels, descriptions or signs.
- **Item icons** — selected through the searchable icon browser.
- **Charts** — numerical source values displayed over time.
- **Indicators** — linear bars or radial displays showing numerical values within a configured range.

Use **Content** to add, edit, reorder or remove entries.

Entry controls include size, color, labels, formatting and alignment where applicable.

See [[Content Entries]].

## Charts

Charts display the history of a selected numerical source value.

Choose between:

- **Line charts**
- **Bar charts**

Available history windows are:

- **1 minute**
- **5 minutes**
- **30 minutes**

Each chart retains up to **60 samples**. Charts use their own sampling schedules for the selected history window; Eco mode does not change that window.

Chart controls include:

- automatic or fixed Y-axis ranges;
- line width, marker size or bar width, where applicable;
- chart, axis and value colors;
- label sizing;
- axes, axis labels and grid visibility;
- line-chart marker visibility;
- optional current-value display;
- size and placement within the panel.

Multiple chart entries can display different numerical values from the linked sources.

## Indicators

Indicators display a numerical source value within a configured minimum and maximum range.

Select the current value from a linked source. Minimum and maximum bounds can be entered manually or selected from numerical source values.

The current value and range bounds can reference different linked source slots.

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

Text, icons and data entries can participate in synchronized scrolling groups. Grouped entries move together while preserving their relative positions and alignment, including when they have different sizes.

See [[Groups and Synchronized Scrolling]].

## Data Updates

The Advanced Panel provides two update options:

- **Regular polling** — refresh source data at the selected interval.
- **Eco mode** — refresh when source block-state changes are detected.

Charts maintain their own sampling schedules for their selected history windows.

Use Normal polling when ordinary readouts or indicators must follow energy, fluid or inventory changes that do not change the source's block state. Charts continue their scheduled numerical sampling in either mode. See [[Refresh Rate and Eco Mode]].

## Configuration GUI

Right-click the Advanced Panel to open its configuration.

The interface includes:

- **Content** for managing display entries;
- **Sources** for inspecting linked blocks, browsing values and configuring updates;
- **Dimensions** for resizing the panel and adjusting thickness;
- **Groups** for managing synchronized entries;
- **Overview** for reviewing the panel’s configuration;
- a toggleable **live preview**;
- Back, Forward and Home navigation.

The Overview summarizes content counts, linked sources, groups and appearance. Additional chart, indicator and gradient details appear when applicable.

## Copying Settings

The [[Data Display Probe]] also provides **Copy Panel** and **Paste Panel** modes with selectable copy scopes.

Use these modes to reuse configurations on compatible panels.

The **All** scope excludes source links and polling settings. Copying settings does not duplicate live chart history. Pasting requires the same panel type; use the dedicated Sources scope when transferring Advanced Panel links.

## Typical Uses

Examples include:

- machine-room information boards;
- storage and energy monitoring;
- factory dashboards;
- tank indicators;
- multiblock status displays;
- historical charts for changing source values;
- centralized displays combining information from several blocks.

---

See:

- [[Dimensions]]
- [[Data Display Probe]]
- [[Content Entries]]
- [[Data Sources]]
- [[Source Data Categories]]
- [[Groups and Synchronized Scrolling]]
- [[Compatibility]]
- [[Indicators]]
- [[Charts]]
- [[Refresh Rate and Eco Mode]]
