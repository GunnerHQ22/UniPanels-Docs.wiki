# Data Display Probe

The Data Display Probe links remote source blocks to Advanced Panels and copies or pastes panel configurations.

## Modes

Right-click the air **without sneaking** to cycle between:

- **Link Sources**
- **Copy Panel**
- **Paste Panel**

The probe's tooltip shows its current mode, recorded sources or stored configuration, and applicable controls.

## Link Sources

The probe records up to **four source slots** for an Advanced Panel.

| Action | Result |
| --- | --- |
| Shift-scroll | Select a source slot. |
| Right-click a source block | Record it in the selected slot. |
| Shift-right-click a source block | Record it in the first empty slot. |
| Shift-right-click an Advanced Panel | Apply the recorded source slots to that panel. |
| Shift-right-click the air | Clear the probe's recorded source slots. |

Clearing recorded slots requires Link Sources mode. It does not erase the probe's copied panel configuration.

Each slot can record a different source block. The clicked side is recorded as well, which can matter for sided capabilities.

## Range

A source block can be linked within:

**32 blocks**

of the Advanced Panel.

## Basic Workflow

1. Switch the probe to **Link Sources** mode.
2. Record the source blocks you want to monitor in its slots.
3. Check all four recorded slots, including empty slots, before applying them to an existing panel.
4. Shift-right-click the Advanced Panel to apply the recorded slots. The panel editor opens.
5. Open **Sources**, inspect the desired slot and choose **Configure Source...**.
6. Select the values to display, or use numerical values when configuring [[Indicators]] or [[Charts]].

Applying the recorded set updates the panel's source slots; it does not simply append one source. Use the Sources page to inspect the resulting links. Basic Panels read their local source without probe linking, and decorative panels do not use block sources.

## Copy Panel

1. Right-click the air to select **Copy Panel** mode.
2. Shift-scroll to choose a copy scope.
3. Right-click a panel to store that scope's configuration in the probe.

Available scopes are:

| Scope | Includes |
| --- | --- |
| **All** | Appearance, content, groups and dimensions; excludes Sources. |
| **Appearance** | Supported surface colors/textures/mapping, body and border visibility, light setting, and decorative collision. |
| **Content** | Selected entries and their supported formatting, including chart and indicator settings. |
| **Groups** | Group settings and supported membership assignments. |
| **Sources** | Advanced Panel source slots and Normal/Eco polling settings. |
| **Dimensions** | Supported face expansion and thickness. |

Source links and polling settings are copied only through the **Sources** scope, which is available for Advanced Panels. **All** deliberately leaves those settings out.

Copied content includes configuration, not live chart history. The Content-only scope does not copy group definitions or retain membership in uncopied groups.

## Paste Panel

1. Switch the probe to **Paste Panel** mode.
2. Check its tooltip for the stored panel type and scope.
3. Right-click the destination panel to apply the stored configuration.

The destination must be the **same panel type** as the source. Pasting applies the copied scope to the destination; it can replace that part of its existing configuration.

The copied scope is stored with the configuration. Changing the Copy scope afterward does not change an already stored clipboard until you copy again.

When pasting Sources, the copied sources must belong to the destination's dimension and remain within range. Expansions must also fit at the destination. Invalid configurations are rejected with a message.

After copying content, check the destination's source assignments so its indicators and charts refer to the intended values.

## Source Data

Once a source is linked, UniPanels discovers the information exposed by that block.

See:

- [[Data Sources]]
- [[Source Data Categories]]
- [[Compatibility]]
- [[Content Entries]]
- [[Indicators]]
- [[Charts]]
- [[Dimensions]]
