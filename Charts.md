# Charts

Charts display how a numerical source value changes over time.

They are available on **Advanced Panels**.

Choose between **line charts** and **bar charts**, with configurable history windows, scale, colors, labels and placement.

## Adding a Chart

1. Open an Advanced Panel's configuration.
2. Go to **Content**.
3. Select **+ Chart**.
4. Select a numerical value from a linked source.
5. Choose the chart type and history window.
6. Adjust its scale, appearance and layout.

An Advanced Panel can contain multiple chart entries using values from its linked source slots.

See [[Data Sources]] and [[Source Data Categories]].

## Editor Tabs

The Chart editor keeps direct property controls:

| Tab | Controls |
| --- | --- |
| Data | Numerical Source and History window. |
| Shape | Line/Bars, Size, line/marker sizing or bar width as applicable. |
| Style | Plot, axes/grid and value-label colors. Grid styling derives from the axes color. |
| Scale | Automatic or Fixed range; fixed minimum and maximum appear when needed. |
| View | Label size and supported visibility options. |
| Layout | Alignment and placement. |

Select a history preset to see its sampling explanation. Numerical source browsing uses an explicit **Use for Chart** action; selecting a result first shows its details.

## Source Values

Charts require a supported numerical source value.

Examples can include:

- stored energy;
- fluid amounts;
- item counts;
- machine progress;
- source-provided percentages;
- other exposed numerical values.

Available values depend on the source block and installed data providers.

## Chart Types

### Line Chart

A line chart connects recorded samples.

It is useful for following trends and changes over time.

Line-specific controls include:

- line width;
- marker visibility;
- marker size.

### Bar Chart

A bar chart displays recorded samples as individual bars.

It is useful for comparing values across the selected history window.

Bar-specific controls include bar width.

## History Windows

Each chart retains up to **60 samples**.

| History window | Sampling interval |
| --- | --- |
| **1 minute** | Once per second |
| **5 minutes** | Once every 5 seconds |
| **30 minutes** | Once every 30 seconds |

Intervals are measured in game ticks: 20, 100 or 600 ticks. At the normal 20 ticks per second these correspond to the times above; a slow server takes longer in real time.

As new samples are recorded, the oldest samples are replaced.

A newly configured chart needs time to accumulate its history.

## Y-Axis Range

Charts provide two range modes.

### Automatic

The displayed Y-axis range follows the available chart samples.

Use this when you want the chart to adapt to the recorded values.

### Fixed

Enter a manual minimum and maximum.

Use this when you want a consistent range, such as zero to a known storage capacity.

The minimum must be lower than the maximum.

## Appearance

Chart controls include:

- overall size;
- line or bar color;
- axis color;
- value-label color;
- label size;
- line width, marker size or bar width where applicable.

These settings change the chart's presentation without changing its sampling schedule.

## Visibility Options

The following elements can be shown or hidden:

- axes;
- axis labels;
- grid lines;
- markers on line charts;
- the current-value display.

Use these options to create a detailed graph or a simpler dashboard readout.

## Layout and Preview

Charts can be positioned within the panel alongside text, icons, indicators and other charts.

Enable **Live Preview** to inspect chart appearance and placement while editing.

Charts do not participate in synchronized scrolling groups.

The panel's **Overview** shows chart counts, chart styles, history windows, automatic or fixed range modes, and source assignments when applicable.

## Sampling and Eco Mode

Charts use their own sampling schedules for their selected history windows.

The panel's normal refresh interval and **Eco mode** do not replace those chart sampling schedules. Charts continue acquiring their selected numerical values on schedule even when no source block-state change occurs.

Eco mode therefore does not change a 1-minute chart into a slower history window. This differs from ordinary source readouts and indicators, which need Normal polling for numerical changes without a block-state change. See [[Refresh Rate and Eco Mode]].

## Saved History and Copying

Recorded chart history is saved with the panel.

The [[Data Display Probe]] can copy chart configuration as part of supported panel settings, but it does not duplicate live chart history.

Pasting requires the same panel type. After pasting, check the destination panel's source assignments. The **All** copy scope excludes source links and polling settings; use the dedicated Sources scope to transfer Advanced Panel links.

## Typical Uses

Examples include:

- energy storage trends;
- tank-level history;
- changing inventory counts;
- machine progress over time;
- comparisons between several exposed source values.

---

See:

- [[Content Entries]]
- [[Advanced Panel]]
- [[Data Sources]]
- [[Source Data Categories]]
- [[Data Display Probe]]
