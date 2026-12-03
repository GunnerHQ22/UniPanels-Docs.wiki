# FAQ and Troubleshooting

This page covers common questions and basic troubleshooting for UniPanels.

UniPanels is currently in **beta / active development**, so some issues or incomplete behavior may still occur.

## Do I need Applied Energistics 2, Mekanism or Ars Nouveau?

No.

These integrations are optional.

UniPanels can be used without them.

When supported compatibility mods are installed, additional source data may become available automatically.

See [[Compatibility]].

## Why can't I see a particular value from a source block?

UniPanels can only display information that the selected source exposes through a supported system.

Check the available categories in the Source Data Browser.

Possible categories include:

- Block State
- Block Entity
- Capabilities
- NBT
- mod-specific provider categories

If the value does not appear, the block may not expose it in a supported form.

See [[Source Data Categories]].

## Why does the Basic Panel not have source slots?

The Basic Panel always uses the block directly behind it as its source.

It does not require the Data Display Probe.

Use an Advanced Panel if you need remote or multiple source blocks.

## How many sources can an Advanced Panel use?

An Advanced Panel supports up to:

**4 source slots**

Each slot can be configured independently.

## How far away can a source be?

Probe-linked Advanced Panel sources can be linked within:

**32 blocks**

of the panel.

## Why isn't my source updating immediately?

Check:

- Refresh Interval
- Normal / Eco mode
- whether the source value itself is actually changing

The refresh interval can be configured from:

**1 to 200 ticks**

See [[Refresh Rate and Eco Mode]].

## Why do energy or inventory values stop changing in Eco mode?

Eco mode detects source block-state changes. A stored energy amount, fluid level or inventory count can change without a block-state change.

Switch to **Normal** polling for timed updates to ordinary readouts and indicators. Charts have their own sampling schedules in either mode. See [[Refresh Rate and Eco Mode]].

## Which panels support charts and indicators?

- **Basic Panel** — linear and radial indicators using its local source.
- **Advanced Panel** — linear and radial indicators, plus line and bar charts using linked sources.
- **Color and Texture Panels** — decorative text and icons.

Charts use 1-, 5- or 30-minute history windows with up to 60 samples. See [[Indicators]], [[Charts]] and [[Panel Types]].

## Why is a new chart empty or not showing a full history window?

Select an available numerical source value and allow time for samples to accumulate. A full chart is not created immediately from past machine activity.

Check that the linked source is loaded, still exposes the selected value and is within the Advanced Panel's linking range. Changing the source configuration can reset the corresponding history.

## Can I copy a panel's settings?

Yes. Use the [[Data Display Probe]] in Copy Panel and Paste Panel modes. Shift-scroll in Copy mode selects All, Appearance, Content, Groups, Sources or Dimensions.

The destination must be the same panel type. All excludes source links and polling; the dedicated Sources scope transfers those Advanced Panel settings. Chart history is not duplicated.

## Why does selecting an icon or texture not change the panel yet?

Browser selection is a preview. Choose **Use Icon** or **Use Texture** to confirm the candidate. The browser’s enlarged preview is independent of panel size, label and alignment. Leaving without using it keeps the configured choice.

## Where are the editor pop-ups?

Color, gradient, alignment, mapping and group controls are integrated into the workspace. Select an option or Indicator component, then edit its properties on the right. Text, Icon and Chart retain their direct property tabs.

## Why does Home open Content instead of Overview?

Content is now the default home page. Overview remains the last main-navigation category and summarizes the current configuration.

## Why is an entry using a different scroll speed?

Check whether the entry belongs to a synchronized group.

Grouped entries use the group's:

- Scroll state
- Speed

while they remain members of the group.

Their individual settings are preserved underneath.

See [[Groups and Synchronized Scrolling]].

## Does joining a group automatically enable scrolling?

No.

Creating or joining a group does not automatically enable group scrolling.

Scrolling must be enabled separately for that group.

## Does leaving a group erase the entry's old settings?

No.

Individual entry settings remain stored while the entry belongs to a group.

When the entry leaves the group, its normal individual settings become active again.

## Can Text Entries and Icon Entries scroll together?

Yes.

Text and Icon Entries can belong to the same synchronized scrolling group.

They move together while preserving their relative positions.

## Can entries scroll vertically or wrap text?

Eligible entries and synchronized groups support Left, Right, Up and Down scrolling. Custom Text Entries also support optional word wrapping and multiline editing.

Wrapping does not enlarge the panel; check text size and placement in Live Preview. See [[Text Entries]] and [[Groups and Synchronized Scrolling]].

## Can I resize every panel?

Not every panel supports face resizing.

Current maximum sizes are:

- Basic Panel — 1 × 1
- Advanced Panel — 3 × 3
- Color Panel — 9 × 9
- Texture Panel — 9 × 9

All current panel types support adjustable thickness from **1 to 16 pixels**.

See [[Dimensions]].

## Why did the panel resize in only one direction?

UniPanels resizing is anchored to the **main placed block**.

The panel does not resize outward from its geometric center.

This means asymmetric layouts such as 1 × 9 or 9 × 1 can keep the main block near one edge.

See [[Dimensions]].

## Why is a resize arrow disabled?

A resize operation can be unavailable when:

- the minimum size has been reached;
- the maximum size has been reached;
- the main-block anchor prevents that contraction;
- another existing resize validation rule blocks the change.

Hover the control for more information where available.

## Can I use Minecraft block textures on a panel?

Yes.

Use a **Texture Panel**.

The Texture Browser lets you search available block textures and configure their mapping.

See [[Texture Mapping]].

## Does the Texture Panel require external image files?

No.

Texture Panels use Minecraft block textures.

No browser, website or external image host is required.

## Why does a texture look stretched or repeated incorrectly?

Check the selected surface's texture mapping.

Available controls include:

- Tile X
- Tile Y
- Zoom X
- Zoom Y
- Offset X
- Offset Y

See [[Texture Mapping]].

## Can I hide the panel body or border?

Yes, where supported.

Open:

**Appearance**

and use the Body and Border visibility controls.

See [[Appearance]].

## Can Color and Texture Panels have physical collision?

Yes. Enable **Dimensions → Collision**. It is Off by default and follows the configured thickness across expanded panel parts.

Body and border visibility are independent: hiding the body does not disable enabled collision. Basic and Advanced Panels retain their existing collision behavior.

See [[Dimensions]].

## Why does FPS drop even when server tick performance is good?

Drawing visible content is client work; collecting source values is server work. A large number of populated panels can be expensive to draw even when server tick times are low.

Eco mode reduces some data-update work, but does not stop visible content from being drawn. Compare the same scene while looking toward and away from the panels, and include visible panel count, entry types, graphics settings and a client/render-thread profile when reporting the issue.

More Overlays light scanning can also cause severe slowdowns near large installations. See [[Known Issues]].

## Why is the Live Preview not showing the navigation menu?

The left-side area can switch between:

- main navigation;
- Live Preview.

Hide the preview to restore the normal navigation sidebar.

Back, Forward and Home remain available at the top.

## Does UniPanels use a browser or external webpage?

No.

UniPanels renders its panels natively inside Minecraft.

## The GUI looks wrong or overlaps another mod. What should I check?

Try:

- increasing window height, especially for detailed inspectors;
- resizing the game window;
- checking whether a recipe/item browser such as REI or EMI is visible;
- reopening the panel editor.

UniPanels keeps workspace proportions across GUI scales and reserves space for common item-browser layouts. Minimum sizes and compact fallback still apply; a very short window can require more height for detailed inspectors. Unusual overlays may need adjustment.

## A setting disappeared after reopening the game. What should I do?

If a configuration does not persist:

1. note which panel type was used;
2. note which setting was changed;
3. close and reopen the panel;
4. save and reload the world;
5. check whether the issue still occurs.

If the problem is reproducible, report it as a bug.

## What information should I include in a bug report?

Please include:

- UniPanels version
- Minecraft version
- NeoForge version
- panel type
- installed compatibility mods
- affected compatibility-mod versions
- steps to reproduce
- what you expected to happen
- what actually happened
- screenshots where useful
- relevant log output if available

For rendering or GUI issues, screenshots are especially helpful.

For persistence issues, mention whether the problem survives:

- reopening the GUI;
- reloading the world;
- restarting Minecraft.

## Where should I report bugs?

Use the issue tracker linked from the UniPanels CurseForge or documentation page.

When possible, check whether the problem has already been reported before opening a new issue.

## Is UniPanels finished?

UniPanels is currently in **beta / active development**.

The existing feature set is usable, but:

- bugs may still be found;
- compatibility may improve;
- interface behavior may be refined;
- additional features may be added in future releases.

## Related Pages

- [[Getting Started]]
- [[Data Sources]]
- [[Source Data Categories]]
- [[Groups and Synchronized Scrolling]]
- [[Appearance]]
- [[Texture Mapping]]
- [[Dimensions]]
- [[Compatibility]]
- [[Known Issues]]
- [[Indicators]]
- [[Charts]]
- [[Data Display Probe]]
- [[Refresh Rate and Eco Mode]]
