# Source Data Categories

UniPanels organizes discovered source values into categories so large amounts of block data remain manageable.

The exact categories available depend on the selected source block and on which compatibility mods are installed.

## Block State

The **Block State** category contains properties exposed directly by the Minecraft block state.

Possible examples include:

- facing direction;
- powered state;
- active state;
- open/closed state;
- other block-state properties.

The exact values depend on the block.

## Block Entity

The **Block Entity** category contains values exposed by the block entity behind the selected block.

Possible data may include:

- stored values;
- machine state;
- progress values;
- inventories;
- internal status information.

Availability depends entirely on what the block exposes.

## Capabilities

UniPanels can discover supported capability data from compatible blocks.

Possible categories include:

- item storage;
- fluid storage;
- energy storage.

Capability values are only shown when the selected source exposes them.

## NBT

Supported NBT values can also appear in the Source Data Browser.

The generic NBT provider exposes supported **top-level** scalar fields and limited scalar-list previews; it is not a complete nested NBT explorer. Field meanings, units and numeric mode codes belong to the owning mod. A value may repeat information exposed by a dedicated provider.

## Mod-Specific Categories

Additional categories can appear when supported mods are installed.

Current optional integrations include:

- Applied Energistics 2
- Mekanism
- Ars Nouveau

These integrations can expose additional source values beyond the generic discovery system.

See [[Compatibility]].

## Similar Names and Capability Views

Different categories can expose the same underlying field. **Mekanism > Redstone** is a named integer alias of the saved `redstone` field also visible as **NBT Redstone**; it is not a separate live signal-strength measurement. **NBT Current Redstone** is the different `currentRedstone` key. UniPanels does not assume those keys are interchangeable. The owning mod defines numeric mode codes.

Capabilities can expose distinct or overlapping inventory, fluid and energy views. View labels distinguish those interfaces; view numbers do not identify a particular face. Identical current amounts alone do not prove that two views are the same storage. Existing source keys remain valid; do not add overlapping views together.

For inventory data, Slots means total exposed slots, Non Empty Slots counts occupied slots, and Detailed Slots is the number with individual details exposed (up to 54). A slot’s Count is its stack amount. Generic fluid quantities use mB and generic energy capability quantities use FE; capacity is not transfer rate.

## Nested Categories

Some data sources contain multiple levels of nested information.

The Source Data Browser allows you to move through these nested categories without creating extra navigation-history entries.

This keeps the browser-style Back and Forward controls reserved for actual page navigation.

## Search

The Source Data Browser includes a search field.

Searching can match values from different categories while preserving their category context.

For example:

```text
AE2 > Stored Energy
Block Entity > Energy Stored
NBT > energy
```

This helps distinguish values that may have similar names but come from different systems.

## Selected Value Details

Selecting a value displays more information in the details pane.

Depending on what the source exposes, this can include:

- display name;
- category;
- source key or path;
- value type;
- current value;
- explanations of the category, value type and supported field meaning.

## Using a Value

Select a value and use the action in its details pane. When adding an ordinary readout, it becomes a Content entry associated with the current source slot. When the browser was opened from a chart or indicator editor, it selects that entry's source field instead.

## Numerical Values for Charts and Indicators

[[Charts]] and [[Indicators]] require supported numerical values. A category may contain both numerical values and text or boolean values; not every row is suitable for a chart or indicator.

Choose the actual numerical field, such as stored energy, amount or capacity, rather than a formatted description containing extra text. Dedicated integrations can expose numerical values alongside other information.

Charts are available on Advanced Panels. Indicators are available on Basic and Advanced Panels.

## Data Availability

Not every block exposes the same information.

If a value is missing, that does not necessarily indicate a bug. The source block may simply not expose that information through a system currently supported by UniPanels.

## Generic vs Dedicated Integration

UniPanels can often discover useful information without a dedicated compatibility module through:

- block states;
- block entities;
- capabilities;
- supported NBT.

Dedicated integrations can provide additional structured values when available.
