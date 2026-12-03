# Content Entries

The **Content** page controls which entries appear on a UniPanels panel and how they are arranged.

Available entry types depend on the panel:

Entry type | Basic Panel | Advanced Panel | Color / Texture Panels
--- | --- | --- | ---
Custom text | Yes | Yes | Yes
Item icons | Yes | Yes | Yes
Source-based values | Yes | Yes | No
Linear and radial indicators | Yes | Yes | No
Line and bar charts | No | Yes | No

Scrolling and synchronized groups control how eligible entries move; they are not separate entry types.

## Content List

The Content page opens by default and shows the entries currently configured on the panel. **Home** returns here; **Overview** remains available at the end of the main category list.

From here you can:

- add supported entry types;

- open an entry’s editor;

- move entries up or down;

- remove entries.

Entry order is preserved. You can reorganize a panel without deleting and recreating its entries.

## Adding Content

The available buttons are:

- **+ Text** — creates a custom Text Entry.

- **+ Icon** — creates an Icon Entry.

- **+ Indicator** — creates an Indicator Entry on Basic and Advanced Panels.

- **+ Chart** — creates a Chart Entry on Advanced Panels.

New entries open in their dedicated editors.

Source-based data entries are added by browsing the values available under **Sources**. Once selected for display, they also appear in the Content list.

See [[Data Sources]] and [[Source Data Categories]].

## Text Entries

Text Entries display custom text such as headings, labels, descriptions and signs.

Available controls include:

- text content;

- size and color;

- alignment and placement;

- optional word wrapping;

- horizontal or vertical scrolling;

- scrolling speed;

- synchronized group membership.

See [[Text Entries]].

## Icon Entries

Icon Entries display item icons selected through a searchable browser.

Supported controls include icon selection, label settings, size, alignment, placement, scrolling and group membership.

See [[Icon Entries]].

## Source-Based Values

Source-based entries display values exposed by a connected block.

The Basic Panel reads its local source. The Advanced Panel can use values from up to four linked source slots.

Formatting controls depend on the selected value and include labels, prefixes, suffixes, numerical precision and supported display options.

Available values depend on the source block and installed data providers.

See [[Data Sources]].

## Chart Entries

Chart Entries are available on **Advanced Panels**.

They display a selected numerical source value over time as a **line chart** or **bar chart**.

Supported settings include:

- **1-, 5- or 30-minute** history windows;

- automatic or fixed Y-axis ranges;

- chart size, placement and colors;

- line width, marker size or bar width, where applicable;

- axes, labels and grid visibility;

- line-chart marker visibility;

- optional current-value display.

Each chart retains up to **60 samples** and uses its own sampling schedule for the selected history window.

Charts do not participate in synchronized scrolling groups.

See [[Charts]] for source selection, sampling schedules and chart settings.

## Indicator Entries

Indicator Entries are available on **Basic and Advanced Panels**.

They display a numerical source value within a configured minimum and maximum range.

Choose between:

- **Linear indicators** — horizontal or vertical bars.

- **Radial indicators** — **180°, 270° or 360°** arcs with configurable rotation, fill direction and an optional needle.

Minimum and maximum bounds can be entered manually or selected from numerical source values.

Indicator editors also provide:

- continuous or segmented fills;

- tick marks;

- background and border controls;

- value-label formatting and placement;

- size and geometry controls;

- gradients for fills, backgrounds, borders and radial needles.

Gradient controls include adjustable color points, positions, opacity, smooth or stepped transitions, reversal and supported mapping options.

See [[Indicators]] for linear/radial options, range bounds, gradients and value formatting.

## Editing Entries

Selecting an entry opens its editor inside the UniPanels workspace.

Text and Icon entries use **Data / Style / Layout** tabs. Charts use **Data / Shape / Style / Scale / View / Layout**. Indicators use **Data / Shape / Style / Value / Layout**, with component selection in the center and the selected component’s properties on the right. These controls remain within the workspace; colors, gradients, alignment and groups use integrated inspectors.

Use **Back** and **Forward** to navigate between pages. Pressing **Escape** from an entry editor returns to Content before closing the panel GUI.

## Scrolling

Eligible entries can scroll independently, with their own direction and speed.

Custom text also supports optional word wrapping.

Entries assigned to synchronized groups use the group’s movement settings while grouped.

See [[Groups and Synchronized Scrolling]].

## Groups

Eligible text, icon and source-data entries can be combined into synchronized scrolling groups.

Grouped entries preserve their relative positions and alignment while moving together, including when their sizes differ.

Individual settings are retained and become active again when an entry leaves the group.

## Live Preview

The left-side navigation area can be switched to **Live Preview** while editing.

Use it to inspect supported visual changes, including:

- text and icon selection;

- size, color and alignment;

- scrolling;

- chart appearance;

- indicator geometry, labels and gradients.

The preview lets you review the display without closing the configuration GUI.

## Overview

The **Overview** page summarizes the panel’s configured content.

It shows separate counts for text, icons, source data, charts and indicators where applicable. Additional chart, indicator and gradient details appear when those entries are present.

---

See:

- [[Text Entries]]

- [[Icon Entries]]

- [[Data Sources]]

- [[Source Data Categories]]

- [[Groups and Synchronized Scrolling]]

- [[Basic Panel]]

- [[Advanced Panel]]
- [[Indicators]]
- [[Charts]]
