---
navigation:
  title: Moving and Resizing
  parent: ./hud_editor.md
  icon: minecraft:piston
  position: 40
  keywords:
    - resize
    - scale
    - hide
    - lock
    - see-through
    - opacity
    - reset
---

# Moving and Resizing

Move your mouse over an element first, then use the controls on this page.

The keys on this page are your keys from **Options > Controls**, under **Dashboard Editor**.

## Moving

<Color color="#FFAA00">Drag</Color> the element to a new place. The element snaps to the edges and the middle of the
screen when you get close. Hold <Color color="#FFAA00"><KeyBind id="key.dashboard.free_move_modifier" /></Color> while
dragging to stop the snapping.

For the last few pixels, use the <Color color="#FFAA00">arrow keys</Color>. Each press moves the element by 1 pixel.

## Hiding

<Color color="#FFAA00">Right-click</Color> an element to hide or show the element. A hidden element still has a red
box in the editor, so you can get the element back.

## Resizing

Hold <Color color="#FFAA00"><KeyBind id="key.dashboard.size_modifier" /></Color> and
<Color color="#FFAA00">scroll</Color>.

You can make an element up to 5 steps bigger or smaller. The size changes in whole steps, so the element stays sharp.
The smallest size depends on your **GUI Scale** in the video settings.

## See-through background

Hold <Color color="#FFAA00"><KeyBind id="key.dashboard.opacity_modifier" /></Color> and
<Color color="#FFAA00">scroll</Color>. Only some elements have a background that you can change, like the
Inventory element.

## Locking

Press <Color color="#FFAA00"><KeyBind id="key.dashboard.lock" /></Color> to lock an element, so you can't change the
element by accident. Press the key again to unlock the element.

A locked element also stays the same when you click **Reset** in the menu.

## Resetting

<table width="340" widths="140,200" cellpadding="4">
  <tr>
    <th>Press</th>
    <th>To reset</th>
  </tr>
  <tr>
    <td><Color color="#FFAA00"><KeyBind id="key.dashboard.reset" /></Color></td>
    <td>The position, the attachment, and the Avoid Overlap setup</td>
  </tr>
  <tr>
    <td><Color color="#FFAA00"><KeyBind id="key.dashboard.size_modifier" /> + <KeyBind id="key.dashboard.reset" /></Color></td>
    <td>The size</td>
  </tr>
  <tr>
    <td><Color color="#FFAA00"><KeyBind id="key.dashboard.opacity_modifier" /> + <KeyBind id="key.dashboard.reset" /></Color></td>
    <td>The see-through background</td>
  </tr>
</table>

> [!NOTE]
> Some mods have a setting for the position of their element. Once you move the element here, that setting is ignored
> until you reset the position.
