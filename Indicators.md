# Indicators

Indicators turn numerical source values into **linear bars or radial displays**.

They are available on:

- **Basic Panels**
- **Advanced Panels**

An indicator displays a current value within a configured minimum and maximum range.

## Adding an Indicator

1. Open the panel's configuration.
2. Go to **Content**.
3. Select **+ Indicator**.
4. Select a numerical source for the current value.
5. Configure the range, shape, appearance and value label.

On a Basic Panel, values come from the block behind it.

On an Advanced Panel, values can come from any of its linked source slots. The current value, minimum and maximum can reference different linked slots.

See [[Data Sources]] and [[Source Data Categories]].

## Editor Tabs and Components

Use **Data**, **Shape**, **Style**, **Value** and **Layout** above the center/right workspace.

- **Data:** select Current Value, Minimum or Maximum, then edit that component on the right. Bounds offer Manual or Source modes.
- **Shape:** choose the indicator type and its applicable dimensions, direction or radial geometry.
- **Style:** select Fill, Background, Border, Needle or Ticks where applicable; edit that component’s settings on the right.
- **Value:** configure the label, placement and number formatting, including precision, prefix and suffix.
- **Layout:** position the entry within the panel.

Component summaries show the current configuration. A disabled graphical part can still be selected to edit or enable it. Component selection and fine controls have independent scrolling. Color and gradient controls replace the right inspector’s contents rather than opening a floating window; use **Properties** to return when offered.

## Range Settings

Each indicator has three value settings:

- **Current value** — the numerical source value being displayed.
- **Minimum** — the beginning of the indicator's range.
- **Maximum** — the end of the indicator's range.

Minimum and maximum bounds each support:

- **Manual** — enter a fixed number.
- **Source** — select a numerical value exposed by a source block.

For example, an energy indicator could use stored energy as its current value, a manual minimum of zero, and exposed energy capacity as its maximum.

Available choices depend on what the source block exposes.

## Linear Indicators

Linear indicators display values as bars.

### Direction

Available fill directions are:

- left to right;
- right to left;
- bottom to top;
- top to bottom.

### Size and Appearance

Linear indicators provide controls for:

- length and thickness;
- continuous or segmented fills;
- segment count;
- tick marks;
- fill color;
- background color and visibility;
- border color, thickness and visibility;
- opacity.

## Radial Indicators

Radial indicators display values around a circular arc.

### Coverage

Choose between:

- **180°** — a half-circle;
- **270°** — a three-quarter circle;
- **360°** — a full circle.

### Shape and Direction

Radial settings include:

- diameter;
- ring thickness;
- rotation;
- clockwise or counterclockwise fill;
- fill visibility.

### Needle

An optional needle can show the current position within the range.

Needle controls include:

- visibility;
- length;
- width;
- color;
- gradient settings.

The fill and needle have separate visibility controls.

## Value Labels

Indicator labels can display:

- **Percentage**
- **Current value**
- **Current and maximum values**
- **Hidden**

Additional formatting options include:

- compact or full numbers;
- decimal precision;
- prefix and suffix;
- text color and size;
- label position.

Label positions include inside, above, below, left and right of the indicator.

## Gradients

Gradients can be configured separately for:

- fill;
- background;
- border;
- radial needle.

Each supported part can use a solid color or a gradient.

Gradient controls include:

- multiple color points;
- individual point colors and opacity;
- adjustable point positions;
- smooth or stepped transitions;
- reversal;
- rotation and direction controls where applicable;
- Fixed, Stretch or Value mapping where supported.

Point positions can be entered directly or adjusted by dragging in the gradient editor.

Radial fills, backgrounds and borders also support angular gradients. Needle gradients use the Linear type.

## Layout and Preview

Use the indicator's layout controls to position it within the panel.


Enable **Live Preview** to inspect its size, shape, label, colors and gradients while editing.

The panel's **Overview** shows indicator counts, shapes, radial coverage, source assignments, range-bound modes and configured gradients when applicable.

## Data Updates

Indicators use the panel's refreshed source data. In Normal mode this follows the selected refresh interval. Eco mode responds to source block-state changes; numerical energy, fluid or inventory changes without a block-state change need Normal polling for timed indicator updates.

See [[Refresh Rate and Eco Mode]].
## Copying Settings

Indicator settings can be transferred to compatible panels using the [[Data Display Probe]].

After pasting, check that the destination panel's source slots expose the values referenced by the indicator.

Pasting requires the same panel type. The **All** copy scope excludes source links and polling settings; use the dedicated Sources scope when transferring Advanced Panel links.

## Typical Uses

Examples include:

- stored energy and capacity;
- fluid tank levels;
- machine progress;
- source-provided percentages;
- compact radial gauges;
- larger dashboard bars.

---

See:

- [[Content Entries]]
- [[Basic Panel]]
- [[Advanced Panel]]
- [[Data Sources]]
- [[Source Data Categories]]
- [[Data Display Probe]]
