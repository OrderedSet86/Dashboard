---
navigation:
  title: Info Text
  parent: /index.md
  icon: minecraft:writable_book
  position: 70
  keywords:
    - info text
    - own text
    - coordinates
    - FPS
    - tags
    - InGame Info XML
---

# Info Text

Put text on the screen, like your position, FPS, the biome, a warning when your health is low, or a note to yourself.

## Your first block

A **block** is a group of lines that belong together. Each block is an element, so you can move, resize, and hide a
block like any other element.

1. Open the HUD editor and click **Info Text** in the menu.
2. <Color color="#FFAA00">Click</Color> **Add new block**, then **Add a line**.
3. Type something, for example:

```text
X: {x}  Y: {y}  Z: {z}
```

In the preview below, you see your position in place of the parts in braces. Go back to the HUD editor to put the block
where you want it.

> [!TIP]
> To add a ready-made line, open **Preset Lines** and <Color color="#FFAA00">click</Color> a line.

## Editor buttons

- **Tags:** a searchable list of the tags you can put in braces. Move your mouse over a tag to see what the tag does, or
  <Color color="#FFAA00">click</Color> to add the tag where you are typing.
- **Preset Lines:** a searchable list of ready-made lines.
- **Colored squares, B, I, U, and R:** add a color, bold, italic, or underline, or go back to normal.
- **Arrows and cross next to a line:** move the line up or down, or remove the line.
- **Align:** lines up the text on the left, in the center, or on the right.
- **Expanded view:** splits long lines with ifs over several rows, so the lines are easier to read.
- **Copy from layout:** copies a block from one of your other [layouts](/hud_editor/layouts.md). Each layout has
  separate blocks.

A line with a red frame has a mistake. Move your mouse over the line to see what is wrong.

## Typing shortcuts

<table width="340" widths="130,210" cellpadding="4">
  <tr>
    <th>Do this</th>
    <th>To</th>
  </tr>
  <tr>
    <td><Color color="#FFAA00">Ctrl + Z</Color></td>
    <td>Undo, also for removed lines</td>
  </tr>
  <tr>
    <td><Color color="#FFAA00">Ctrl + Y</Color></td>
    <td>Redo</td>
  </tr>
  <tr>
    <td><Color color="#FFAA00">Double-click</Color></td>
    <td>Select a word, or a whole part in braces</td>
  </tr>
  <tr>
    <td><Color color="#FFAA00">Shift + scroll</Color></td>
    <td>Move a long line sideways</td>
  </tr>
  <tr>
    <td><Color color="#FFAA00">Shift + click</Color></td>
    <td>Copy a tag or a preset line without adding the text</td>
  </tr>
</table>

## Pages

<SubPages />
