---
navigation:
  title: Formats and Icons
  parent: ./info_text.md
  icon: minecraft:clock
  position: 40
  keywords:
    - format
    - round
    - decimals
    - percent
    - icon
    - copy
    - command button
    - run
---

# Formats and Icons

Change how a value is written, make it clickable, or put a small picture in your text.

## Formats

Write a `|` and a format after the tag. You can use more than one format:

```text
{speed|decimals=1}   {xp_progress|percent|round}
```

You can use these formats:

<table width="340" widths="90,130,120" cellpadding="4">
  <tr>
    <th>Format</th>
    <th>What it does</th>
    <th>Example</th>
  </tr>
  <tr>
    <td><code>round</code></td>
    <td>Rounds to a whole number</td>
    <td>13 for 12.6</td>
  </tr>
  <tr>
    <td><code>floor</code></td>
    <td>Rounds down</td>
    <td>12 for 12.9</td>
  </tr>
  <tr>
    <td><code>decimals=2</code></td>
    <td>This many decimals, 0 to 10</td>
    <td>20.00 for 20</td>
  </tr>
  <tr>
    <td><code>short</code></td>
    <td>Shortens big numbers</td>
    <td>12.35K for 12345</td>
  </tr>
  <tr>
    <td><code>separators</code></td>
    <td>Splits big numbers</td>
    <td>12,345 for 12345</td>
  </tr>
  <tr>
    <td><code>percent</code></td>
    <td>As a percent</td>
    <td>25% for 0.25</td>
  </tr>
  <tr>
    <td><code>time</code></td>
    <td>Seconds as a time</td>
    <td>1:30 for 90</td>
  </tr>
  <tr>
    <td><code>roman</code></td>
    <td>As a Roman number</td>
    <td>II for 2</td>
  </tr>
  <tr>
    <td><code>lowercase</code></td>
    <td>In small letters</td>
    <td>rain for Rain</td>
  </tr>
  <tr>
    <td><code>uppercase</code></td>
    <td>In capital letters</td>
    <td>RAIN for Rain</td>
  </tr>
  <tr>
    <td><code>capitalize</code></td>
    <td>Starts with a capital letter</td>
    <td>Rain for rain</td>
  </tr>
</table>

## Copying a value

Add `|copy` to a value you want to copy:

```text
{x|copy} {y|copy} {z|copy}
```

While you play, the value looks normal. When you open the chat, the value is underlined.
<Color color="#FFAA00">Click</Color> the value to copy it, or
<Color color="#FFAA00">Shift + click</Color> to copy the whole line.

## Running a command

Add `|run=` and a command to make a button:

```text
{"Home"|run=/home}
```

When you open the chat, the button has a green underline. Move your mouse over the button to see the command, and
<Color color="#FFAA00">click</Color> to run the command.

The command runs as if you typed it, so you can only run commands that you are allowed to use.

## Icons

An icon is a small picture in your line. The easiest icon is an item, by id:

```text
{icon:clock} {time_24}
```

You can use these icons:

<table width="340" widths="150,190" cellpadding="4">
  <tr>
    <th>Write</th>
    <th>Icon</th>
  </tr>
  <tr>
    <td><code>{icon:minecraft:clock}</code></td>
    <td>An item. For items from other mods, start with the mod's id.</td>
  </tr>
  <tr>
    <td><code>{icon:wool:14}</code></td>
    <td>A variant of an item, here red wool</td>
  </tr>
  <tr>
    <td><code>{icon:held}</code></td>
    <td>The item in your hand</td>
  </tr>
  <tr>
    <td><code>{icon:look_block}</code></td>
    <td>The block you look at</td>
  </tr>
  <tr>
    <td><code>{icon:helmet}</code></td>
    <td>The helmet you wear. Use chestplate, leggings, or boots for the other pieces.</td>
  </tr>
  <tr>
    <td><code>{icon:hotbar_1}</code></td>
    <td>The item in a hotbar slot, 1 to 9</td>
  </tr>
  <tr>
    <td><code>{icon:effect:speed}</code></td>
    <td>The icon of a potion effect</td>
  </tr>
  <tr>
    <td><code>{icon:effects}</code></td>
    <td>All effects you have right now</td>
  </tr>
  <tr>
    <td><code>{icon:ping}</code></td>
    <td>Your connection bars</td>
  </tr>
</table>

Icons can be buttons too: `{icon:clock|run=/time set day}`.

> [!TIP]
> To see the id of the item in your hand, use `{held_id}`. To see the id of the block you look at, use
> `{look_block_id}`.
