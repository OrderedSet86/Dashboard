---
navigation:
  title: Example Lines
  parent: ./info_text.md
  icon: minecraft:enchanted_book
  position: 30
  keywords:
    - examples
    - presets
    - ideas
---

# Example Lines

Copy these lines, and change them to your taste. Click the copy button at the top right of a line, then paste the text
into a line in the editor with <Color color="#FFAA00">Ctrl + V</Color>.

More lines are under **Preset Lines** in the editor.

## Position and direction

```text
{icon:compass} {x}, {y}, {z} facing {facing_name}
```

## Day and time

```text
{gold}Day {day}{gray}, {time_24}{if is_night} {red}(night){end_if}
```

## Low health

You only see this line when your health is low:

```text
{if health < 8}{red}{bold}Low health: {health|round}{end_if}
```

## FPS in color

Red for a low FPS, yellow for a medium FPS, and green for a high FPS:

```text
FPS: {if fps < 30}{red}{else_if fps < 60}{yellow}{else}{green}{end_if}{fps}
```

## The item in your hand

The name of the item, how many are in your hand, and how many you have in total:

```text
{icon:held} {held_name} x{held_count} ({held_total} in total)
```

## Light

Red when it is dark enough for mobs at night:

```text
{if light < 8}{red}{else}{green}{end_if}Light: {light}
```

## Speed effect

You only see this line and the time left while you have the effect:

```text
{if speed_time > 0}{icon:effect:speed} Speed {speed_level}: {speed_time|time}{end_if}
```

## Full inventory

```text
{if free_slots == 0}{red}Inventory full!{end_if}
```
