# Refresh Rate and Eco Mode

Data-driven UniPanels panels can control how frequently their source information is refreshed.

These settings are useful for balancing responsiveness with the amount of source checking performed by the panel.

## Refresh Interval

The refresh interval controls how often UniPanels checks the configured source for updated information.

The available range is:

**1 to 200 ticks**

Minecraft normally runs at:

**20 ticks per second**

This means:

- 20 ticks ≈ 1 second
- 40 ticks ≈ 2 seconds
- 100 ticks ≈ 5 seconds
- 200 ticks ≈ 10 seconds

## Lower Refresh Values

A lower refresh interval causes the panel to check its source more frequently.

This is useful for information that changes rapidly, such as:

- machine progress;
- energy levels;
- fluid amounts;
- rapidly changing status values.

Very frequent refreshes may perform more source checks.

## Higher Refresh Values

A higher refresh interval reduces how often the panel checks its source.

This is useful for information that:

- changes slowly;
- does not need immediate visual updates;
- is primarily informational.

## Normal Mode

In **Normal Mode**, the panel refreshes according to the configured refresh interval.

Example:

If the interval is set to:

**20 ticks**

the panel normally checks for updates approximately once per second.

## Eco Mode

**Eco Mode** refreshes ordinary source data when UniPanels detects a source **block-state change**, without waiting for the Normal refresh interval.

The Refresh Interval setting applies to **Normal mode only**. Its saved value is retained when switching modes.

This can reduce unnecessary refresh work for sources that remain unchanged for long periods.

Energy, fluid or inventory contents can change without changing the block state. Eco mode does not guarantee ordinary source entries or indicator values update for those changes. Use **Normal mode** when monitoring such values.

A block-state change includes a source changing state such as powered/active; it is different from a numerical value changing inside a block entity.

## Choosing Between Normal and Eco

Use **Normal Mode** when:

- predictable timed updates are important;
- the source changes frequently;
- you want the panel to refresh at a fixed interval.

Use **Eco Mode** when:

- the source changes infrequently;
- constant polling is unnecessary;
- the changes you need to monitor are reflected in the source's block state.

## Where to Configure Polling

Open **Sources** and use the **Polling** controls. In compact layouts, select **Polling...** to open them.

Choose **Mode: Normal** or **Mode: Eco**. The refresh slider is for Normal mode and ranges from 1 to 200 ticks.

These controls apply to Basic and Advanced Panels. Color and Texture Panels do not poll block data sources.

## Charts Use Their Own Schedule

Advanced Panel [[Charts]] have independent history sampling:

| History window | Sample interval |
| --- | --- |
| 1 minute | 20 ticks, normally 1 second |
| 5 minutes | 100 ticks, normally 5 seconds |
| 30 minutes | 600 ticks, normally 30 seconds |

Chart sampling continues in Eco mode and does not use the Normal refresh slider. It can acquire numerical data even when no block-state change occurs, so charts still perform scheduled source checks in Eco mode.

Each chart retains up to 60 valid samples. Chart intervals are based on game ticks; if the server runs slowly, the same number of ticks takes longer in real time.

## Refresh Rate and FPS

Polling controls source-data acquisition on the server. Drawing visible entries is separate client work.

Eco mode or a slower Normal interval can reduce data-update work, but neither stops populated panels from being drawn each frame. A low server tick cost therefore does not guarantee high FPS when many panels are visible.

## Existing Settings

Refresh Interval and Eco Mode settings are stored as part of the panel's existing configuration.

Reopening the panel editor preserves the configured values.

## Notes

The best refresh interval depends on the type of data being displayed.

A fast-changing machine value may benefit from a lower interval, while a storage total or status indicator may work perfectly well with a slower refresh rate.

## Related Pages

- [[Data Sources]]
- [[Source Data Categories]]
- [[Compatibility]]
- [[Charts]]
- [[Indicators]]
