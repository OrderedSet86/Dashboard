---
navigation:
  title: Attach and Snap
  parent: ./hud_editor.md
  icon: minecraft:lead
  position: 30
  keywords:
    - attach
    - detach
    - snap
    - align
    - line up
---

# Attach and Snap

Use **Snap** to line elements up while you drag, and **Attach** to make one element follow another.

The keys on this page are your keys from **Options > Controls**, under **Dashboard Editor**.

## Snapping

Hold <Color color="#FFAA00"><KeyBind id="key.dashboard.snap" /></Color> while dragging. The element now lines up with
the edges or middles of the elements around it, or sits right next to them. You see a line at the edge or
middle that the element lines up with.

Snapping only places the element. When you move the other element later, the snapped element stays in place.

## Attaching

An attached element moves along with another element.

1. Move your mouse over the element that should follow.
2. Press <Color color="#FFAA00"><KeyBind id="key.dashboard.attach" /></Color>.
3. <Color color="#FFAA00">Click</Color> the element to follow.

The attached element stays in place until you move the other element. You can still drag the attached element to change
the distance between the two elements.

Move your mouse over one of the two elements to see a yellow line between them.

To detach the element, move your mouse over the element and press
<Color color="#FFAA00"><KeyBind id="key.dashboard.attach" /></Color> again.

> [!TIP]
> To move two elements as one, snap an element next to another element, then attach the snapped element.

## Default attachments

Some elements are attached from the start. For example, the Experience Level number follows the Experience Bar.

Press <Color color="#FFAA00"><KeyBind id="key.dashboard.attach" /></Color> to detach such an element.
Reset the position with <Color color="#FFAA00"><KeyBind id="key.dashboard.reset" /></Color> to attach the element again.
