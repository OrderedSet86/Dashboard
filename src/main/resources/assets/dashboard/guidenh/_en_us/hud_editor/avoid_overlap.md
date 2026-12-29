---
navigation:
  title: Avoid Overlap
  parent: ./hud_editor.md
  icon: minecraft:minecart
  position: 20
  keywords:
    - overlap
    - make room
    - move aside
    - cover
---

# Avoid Overlap

Elements can make room for each other. When two elements would cover each other, one element moves aside, and moves back
once the other element is gone.

For example, Waila's box at the top of the screen can move below the boss bar while a boss is near.

The keys on this page are your keys from **Options > Controls**, under **Dashboard Editor**.

## Settings

Avoid Overlap is off by default. In the editor, click **Customize** and open **Placement**:

- **Avoid Overlap:** only the elements that you or their mod set up move aside.
- **All Elements:** the other elements can move aside too. The element that appears last makes room. If two elements
  appear together, the smaller element makes room. **Avoid Overlap** has to be on too.

When **All Elements** is on, Minecraft's elements and attached elements still don't move aside, unless you or
their mod set them up.

## Setting up an element

1. Move your mouse over the element that should move aside.
2. Press <Color color="#FFAA00"><KeyBind id="key.dashboard.avoid" /></Color>.
3. <Color color="#FFAA00">Click</Color> the element to make room for.

To undo this, move your mouse over the element and press
<Color color="#FFAA00"><KeyBind id="key.dashboard.avoid" /></Color> again.

## Direction

An element moves to a free spot by itself. To choose the direction for an element that you or the element's mod set up,
move your mouse over the element and press
<Color color="#FFAA00"><KeyBind id="key.dashboard.avoid_direction" /></Color>. Each press goes to the next direction:
down, up, right, left, and back to automatic.

If the element doesn't fit on that side, the element moves to another side with room. Some mods allow only
certain sides.

## Preview in the editor

Elements don't move aside while you are in the editor. Move your mouse over an element to see a blue line to the element
to make room for, and a faint outline of the new place.

> [!NOTE]
> A locked element never moves aside.
