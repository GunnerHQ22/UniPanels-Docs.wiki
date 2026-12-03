# Text Entries

Text Entries display configurable text on a UniPanels panel.

They can be used for:

- custom labels;
- machine information;
- source-based values;
- status messages;
- scrolling text;
- grouped text/icon compositions.

## Creating a Text Entry

Open the panel editor and go to:

**Content → + Text**

A new Text Entry is added to the panel and can then be configured from its editor.

**+ Text** creates custom text. To display a changing block value, browse **Sources** and add that source value instead. Source-based text offers formatting for the selected value; it does not turn the source into freely editable custom text.

## Editor Tabs

Use **Data** for custom text or source-value settings, **Style** for size/color and supported formatting, and **Layout** for alignment and eligible scrolling/group controls. Detailed controls stay inside the workspace.

The Data section contains the main text value.

You can edit the displayed text directly from the Text Entry workspace.

Depending on the panel type and entry configuration, the text may be:

- custom text;
- a label;
- a value associated with a configured source.

## Word Wrap

Custom Text Entries support optional **Wrap** and a paragraph editor for multiline text.

Word wrapping breaks long custom text across multiple lines within the available display area. It does not enlarge the panel; size and placement still determine how much text fits inside the face.

Source-based value entries do not use the custom-text word-wrap option.

## Size

Text size can be adjusted from the **Style** section.

Changing the size affects how large the text appears on the panel.

The Live Preview can be used to check the result before leaving the editor.

## Color

Text color can be edited from the contextual Color inspector.

The color editor provides:

- preset colors;
- Red, Green and Blue controls;
- the current color value.

Changes are applied to the selected Text Entry.

## Alignment

Text position is controlled through the Alignment inspector.

Horizontal alignment supports:

- Left
- Center
- Right

Vertical alignment supports:

- Top
- Center
- Bottom

Fine horizontal and vertical positioning can also be adjusted using the alignment controls.

## Scrolling

Eligible Text Entries can scroll horizontally or vertically.

Scrolling settings include:

- Scroll enabled/disabled;
- scrolling speed;
- scrolling direction.

Available directions are **Left**, **Right**, **Up** and **Down**, relative to the panel face.

When the entry is not part of a group, these settings belong to the individual Text Entry.

## Synchronized Groups

A Text Entry can be assigned to a scrolling group.

While grouped:

- the group's Scroll setting controls whether the group moves;
- the group's Speed setting controls the shared movement speed;
- all members move by the same physical displacement;
- relative spacing between group members is preserved.

The Text Entry's individual scroll settings remain stored underneath the group configuration.

If the entry leaves the group, its individual settings become active again.

See [[Groups and Synchronized Scrolling]].

## Label Visibility

Where supported, the entry's label can be shown or hidden from the Text Entry editor.

This uses the same existing label behavior as other supported content entries.

## Live Preview

The Text Entry editor supports the UniPanels **Live Preview**.

Use Preview mode to inspect changes to:

- text;
- size;
- color;
- alignment;
- scrolling;
- group behavior.

The preview can be zoomed and rotated without closing the editor.

## Returning to Content

Use **Back**, or press **Escape** from the entry editor, to return to the Content list.

The browser-style navigation system also allows you to use **Forward** to return to the Text Entry editor if needed.

Your entry settings remain associated with the panel while navigating between pages.

See [[Content Entries]] and [[Data Sources]].
