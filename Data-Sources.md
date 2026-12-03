# Data Sources

Data Sources allow supported UniPanels panels to display information retrieved from blocks in the world.

The exact values available depend on what the selected block exposes.

## Which Panels Use Sources?

### Basic Panel

The Basic Panel automatically uses the block directly behind it as its source.

No probe or manual linking is required.

### Advanced Panel

The Advanced Panel can use up to **four linked source slots**.

Sources are linked using the [[Data Display Probe]].

### Decorative Panels

Color Panels and Texture Panels do not use block data sources.

## Sources Page

Open:

**Sources**

to manage the source configuration for the current panel.

The page displays the available source slots and their current state.

Depending on the panel type, you can:

- select a source slot;
- remove a source;
- inspect source information;
- configure which value should be used.

## Source Slots

Advanced Panels support up to:

**4 source slots**

Each slot is independent.

A slot may contain a different source block and can be configured separately from the others.

The selected slot determines which source is being inspected or configured. A linked source offers **Configure Source...** and, on Advanced Panels, **Remove** near the top of the right details pane. There are no Add or Change buttons: remote linking uses the probe.

An empty slot shows linking instructions and copy/paste guidance instead of source actions. In Link Sources mode, Shift-scroll chooses a slot, right-click records a source there, Shift-right-click a source uses the first empty slot, and Shift-right-click the Advanced Panel applies the probe’s recorded set. Copy/Paste transfers compatible settings; All deliberately preserves destination source links and polling. See [[Data Display Probe]].

## Linking a Source

Remote sources for an Advanced Panel are linked using the [[Data Display Probe]].

The maximum linking range is:

**32 blocks**

Once a source has been linked, it becomes available from the corresponding source slot.

## Source Details

Selecting a source displays information about it in the details area.

Depending on the available data, this may include:

- source name;
- source/provider type;
- block position;
- source slot;
- other existing source information.

## Configuring Source Data

Use **Configure Source** to open the Source Data Browser for the selected slot.

The browser allows you to inspect the values UniPanels discovers from that block.

See [[Source Data Categories]].

## Choosing a Value

The Source Data Browser displays discovered values and their metadata.

Selecting a value can show information such as:

- name;
- category;
- key/path;
- type;
- current value;
- category, value-type and field explanations where available.

Capability rows include inventory/fluid/energy view numbers to distinguish overlapping interfaces. A view number is not a side number; do not sum overlapping views. Descriptions explain known fields without guessing the meaning of arbitrary mod-specific NBT.

Use **Use This Value** to assign the selected value using the existing source configuration.

The selected value remains associated with the current source slot.

## Values, Indicators and Charts

The value browser can be used to add a source value to Content or select a value for an entry being configured.

- Ordinary source entries display the selected value and its supported formatting.
- [[Indicators]] use a numerical current value, with manually entered or source-selected range bounds. They are available on Basic and Advanced Panels.
- [[Charts]] use a numerical value from an Advanced Panel's linked sources and record it over a selected history window.

When choosing a chart or indicator source, select a numerical value. A text, boolean or otherwise unsupported value cannot serve as a numerical chart/indicator input. The selected source can still offer such values for ordinary readouts.

Advanced Panel indicators can use current, minimum and maximum values from different linked slots. Basic Panel indicators use the local source slot.

## Searching Source Data

The Source Data Browser includes search.

Search results keep their category context, making it easier to distinguish similarly named values from different systems.

For example:

- `AE2 > Stored Energy`
- `Block Entity > Energy`
- `NBT > energy`

may all represent different data paths.

## Nested Categories

Source values are organized into categories instead of being shown as one large flat list.

Typical categories include:

- Block State
- Block Entity
- Capabilities
- NBT

Additional categories may appear when supported compatibility mods are installed.

## Multiple Sources

An Advanced Panel can combine information from several linked blocks.

For example:

- Slot 1 — energy storage
- Slot 2 — fluid tank
- Slot 3 — item storage
- Slot 4 — machine status

Each slot can be configured independently.

## Refresh Behavior

Data-driven panels use configurable refresh behavior.

This includes:

- refresh interval;
- Normal mode;
- Eco mode.

See [[Refresh Rate and Eco Mode]].

Normal mode refreshes at the selected interval. Eco mode reacts to detected source **block-state changes**, so changing energy, inventory or fluid values without a state change need Normal polling for ordinary source readouts and indicators. Charts use their own sampling schedules in either mode.

## Missing, Replaced or Unloaded Sources

Missing or broken source blocks appear as **No Source**. Inspect the linked slot, source position and available categories when a previously selected value becomes unavailable.

A linked position does not keep a source chunk loaded. Data collection requires the source to be loaded and expose the requested value.

Link Sources mode on the probe applies its recorded slot set to an Advanced Panel. Check all recorded slots before replacing an existing set. Copying **All** panel settings does not copy source links or polling; the probe's dedicated **Sources** copy scope does.

## Data Availability

UniPanels can only display information that the source block exposes through a supported system.

If a value does not appear in the Source Data Browser, the block may not expose that information in a form UniPanels currently supports.

## Optional Integrations

Additional source data may become available when supported mods are installed.

Current optional integrations include:

- Applied Energistics 2
- Mekanism
- Ars Nouveau

See [[Compatibility]].
