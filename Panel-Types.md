# Panel Types

UniPanels provides several panel types designed for different uses.

Panel | Purpose | Maximum face size
--- | --- | ---
Basic Panel | Local source readouts and indicators from the block behind it. | 1 × 1
Advanced Panel | Up to four linked sources, indicators and historical charts. | 3 × 3
Color Panel | Displays custom text and icons on configurable colored surfaces. | 9 × 9
Texture Panel | Displays custom text and icons on surfaces using block textures. | 9 × 9

UniPanels also includes the **Data Display Probe**, which links source blocks to Advanced Panels and copies or pastes supported panel settings.

## Content and Collision Support

| Feature | Basic | Advanced | Color | Texture |
| --- | --- | --- | --- | --- |
| Custom text and item icons | Yes | Yes | Yes | Yes |
| Source-based readouts | Local block | Up to 4 linked slots | No | No |
| Linear and radial indicators | Yes | Yes | No | No |
| Line and bar charts | No | Yes | No | No |
| Optional decorative collision toggle | No | No | Yes, Off by default | Yes, Off by default |

The decorative Collision toggle does not change Basic or Advanced Panel collision behavior.

See [[Content Entries]], [[Indicators]], [[Charts]] and [[Dimensions]].

## Common Panel Features

Depending on the panel type, UniPanels supports:

- custom text;

- item icons;

- entry alignment;

- configurable entry size;

- scrolling;

- synchronized scrolling groups;

- horizontal or vertical scrolling and optional word wrapping for custom text;

- chart history and indicator gradients on supporting panel types;

- body and border visibility;

- adjustable thickness;

- wall, floor and ceiling placement;

- live configuration preview.

## Basic Panel

The Basic Panel is designed for simple local machine or block readouts.

It automatically uses the block directly behind it as its source.

It supports numerical linear and radial indicators on its fixed 1 × 1 face. No probe linking is required.

See [[Basic Panel]].

## Advanced Panel

The Advanced Panel is intended for larger information displays and remote data collection.

It can use up to four sources linked with a Data Display Probe.

It supports linear and radial indicators and is the panel type that offers line/bar chart history. Its face can expand up to 3 × 3 blocks; linked sources must be within 32 blocks.

See [[Advanced Panel]].

## Color Panel

The Color Panel focuses on custom text and icon displays with configurable surface colors.

Its face can expand up to 9 × 9 blocks, and optional physical collision is controlled under Dimensions independently of body/border visibility.

See [[Color Panel]].

## Texture Panel

The Texture Panel allows custom text and icons to be displayed on surfaces using Minecraft block textures.

Its face can expand up to 9 × 9 blocks with per-surface texture mapping and optional physical collision under Dimensions.

See [[Texture Panel]].

## Data Display Probe

The Data Display Probe provides Link Sources, Copy Panel and Paste Panel modes. Copy scopes include All, Appearance, Content, Groups, Sources and Dimensions. Pasting requires the same panel type; All excludes source links and polling settings.

See [[Data Display Probe]].
