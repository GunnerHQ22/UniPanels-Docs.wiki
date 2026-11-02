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