---
navigation:
  title: Writing Lines
  parent: ./info_text.md
  icon: minecraft:paper
  position: 50
  keywords:
    - tags
    - colors
    - if
    - maths
    - gradient
    - rainbow
---

# Writing Lines

Normal text looks the same in game. Between `{` and `}`, you write tags, colors, ifs, and maths.

## Tags

A **tag** is a name in braces. In game, you see the value in place of the tag, and the value stays up to date:

```text
Biome: {biome}
```

This line can become "Biome: Plains" in game.

The tags are in the **Tags** list in the editor and on [Every Tag](./every_tag.md). When a value isn't known right now,
you see `{?}`.

> [!NOTE]
> To put a brace in your text, write `\{` or `\}`.

## Colors and styles

A color changes the text after the color, until the next color:

```text
{gold}Biome: {white}{biome}
```

You can use the 16 chat colors: black, <Color color="#0000AA">dark_blue</Color>,
<Color color="#00AA00">dark_green</Color>, <Color color="#00AAAA">dark_aqua</Color>,
<Color color="#AA0000">dark_red</Color>, <Color color="#AA00AA">dark_purple</Color>,
<Color color="#FFAA00">gold</Color>, <Color color="#AAAAAA">gray</Color>, <Color color="#555555">dark_gray</Color>,
<Color color="#5555FF">blue</Color>, <Color color="#55FF55">green</Color>, <Color color="#55FFFF">aqua</Color>,
<Color color="#FF5555">red</Color>, <Color color="#FF55FF">light_purple</Color>,
<Color color="#FFFF55">yellow</Color>, and <Color color="#FFFFFF">white</Color>.

The styles are `{bold}`, `{italic}`, `{underline}`, `{strikethrough}`, and `{obfuscated}`. Use `{reset}` to go back to
normal white text.

A color also ends the styles before the color, so write the color first, then the style: `{red}{bold}Danger`.

### Angelica colors and styles

These colors and styles need the Angelica mod, with Angelica's font renderer turned on:

<table width="340" widths="170,170" cellpadding="4">
  <tr>
    <th>Write</th>
    <th>The text after it</th>
  </tr>
  <tr>
    <td><code>{#FF8800}</code></td>
    <td>Gets a color, by hex code</td>
  </tr>
  <tr>
    <td><code>{gradient #FF0000 #00FF00}</code></td>
    <td>Fades from one color to the other</td>
  </tr>
  <tr>
    <td><code>{rainbow}</code></td>
    <td>Goes through all colors</td>
  </tr>
  <tr>
    <td><code>{wave}</code></td>
    <td>Moves up and down</td>
  </tr>
  <tr>
    <td><code>{upside_down}</code></td>
    <td>Is upside down</td>
  </tr>
  <tr>
    <td><code>{shadow #FF0000}</code></td>
    <td>Gets a shadow in this color</td>
  </tr>
</table>

## Conditions

Use an **if** to show a part of the line only when something is true:

```text
{if health < 10}{red}Low health!{end_if}
```

An if starts with `{if ...}` and ends with `{end_if}`. Use `{else_if ...}` and `{else}` to show something else instead:

```text
{if light < 8}Dark{else_if light < 12}Dim{else}Bright{end_if}
```

When the ifs leave a line empty, the line is hidden and the lines below move up.

You can use these checks:

- `<` smaller, `>` bigger, `<=` smaller or the same, `>=` bigger or the same
- `==` the same, `!=` different. Both work for text in quotes too: `{if biome == "Plains"}`
- `and`, `or`, and `not` to combine them: `{if health < 10 and not flying}`

Some tags are already true or false, like `is_night` or `sneaking`. For those tags, `{if is_night}` is enough.

## Maths

You can do maths with tags and numbers in braces. Write the tags without their braces here:

```text
Hearts: {health / 2}
```

You can use these signs and functions:

- `+`, `-`, `*`, and `/` to add, subtract, multiply, and divide
- `%` for what is left after dividing
- `( )` for the part that goes first
- `max(a, b)` and `min(a, b)` for the biggest or the smallest
- `round(a)` for a whole number, `round(a, 2)` for 2 decimals
