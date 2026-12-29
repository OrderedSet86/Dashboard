---
navigation:
  title: HUD Editor
  parent: /index.md
  icon: minecraft:item_frame
  position: 90
  keywords:
    - editor menu
    - grid
    - preview
    - labels
    - elements list
    - mods list
---

# HUD Editor

In the HUD editor, you arrange your HUD. Each element has a box, and the menu in the middle has the buttons.

If you haven't opened the editor before, see [Getting Started](/getting_started.md) first.

## Box colors and icons

- **Green:** the element is on your screen right now.
- **Gray:** the element isn't on your screen right now, like the air bubbles while you are on land.
- **Red:** you have hidden the element.

Small icons in the corner of a box mean that the element is locked, attached to another element, or making room for
another element.

Move your mouse over a box to see the name, the size, and the mod of the element.

## Menu buttons

<table width="340" widths="80,260" cellpadding="4">
  <tr>
    <th>Button</th>
    <th>What it does</th>
  </tr>
  <tr>
    <td>Done</td>
    <td>Saves and closes the editor. <Color color="#FFAA00">Esc</Color> saves too.</td>
  </tr>
  <tr>
    <td>Reset</td>
    <td>Resets the position, size, visibility, and attachment of the unlocked elements in the editor.</td>
  </tr>
  <tr>
    <td>Customize</td>
    <td>Changes how the HUD looks, like the bars and the crosshair.</td>
  </tr>
  <tr>
    <td>Info Text</td>
    <td>Adds text to the HUD, like your position or FPS.</td>
  </tr>
  <tr>
    <td>Elements</td>
    <td>A searchable list of the elements in the editor. <Color color="#FFAA00">Click</Color> a row to pick the element up, or <Color color="#FFAA00">right-click</Color> a row to hide or show the element.</td>
  </tr>
  <tr>
    <td>Mods</td>
    <td>Tick the mods to see in the editor. Elements of unticked mods are still on your screen in game.</td>
  </tr>
  <tr>
    <td>Grid</td>
    <td>Turns on a grid to line elements up with.</td>
  </tr>
  <tr>
    <td>Preview</td>
    <td>Turns on sample content for elements that aren't on your screen, so you see what you are moving.</td>
  </tr>
  <tr>
    <td>Labels</td>
    <td>Turns on the name of each element.</td>
  </tr>
  <tr>
    <td>Position</td>
    <td>Turns on the distance of each element from the middle of the screen.</td>
  </tr>
</table>

> [!TIP]
> If the menu is in your way, <Color color="#FFAA00">drag</Color> the menu somewhere else, or press
> <Color color="#FFAA00"><KeyBind id="key.dashboard.hide_menu" /></Color> to hide the menu. Press the key again to
> bring the menu back.

> [!WARNING]
> The **Reset** button works without a confirmation. To reset the position of only one element, move your mouse over the
> element and press <Color color="#FFAA00"><KeyBind id="key.dashboard.reset" /></Color>.

The keys on this page are your keys from **Options > Controls**, under **Dashboard Editor**.

## Pages

<SubPages />
