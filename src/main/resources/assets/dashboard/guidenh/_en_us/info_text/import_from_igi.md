---
navigation:
  title: Import from IGI
  parent: ./info_text.md
  icon: minecraft:hopper
  position: 10
  keywords:
    - InGame Info XML
    - IGI
    - import
---

# Import from IGI

If you used the mod **InGame Info XML**, or IGI for short, you can turn your lines into Info Text blocks.

1. Open the HUD editor and click **Info Text**.
2. <Color color="#FFAA00">Click</Color> **Import IGI**.

You get one block for each part of the screen that had lines. The block has about the same place and size as
before.
The blocks you already have stay as they are.

## Required files

You only need the files from IGI. The mod doesn't have to be installed.

- Your lines, in the folder `config/InGameInfoXML`. Only `.xml` files work.
- The settings of IGI, `config/InGameInfoXML.cfg`. The settings have the name of the file with your lines, and the place
  of the lines. When you don't have this file, Dashboard uses `InGameInfo.xml`.

If you also have an `InGameInfo2.xml`, the lines of that file go into your next [layout](/hud_editor/layouts.md), so you
can still switch between the two layouts.

## Checking the result

Most values, colors, ifs, maths, and icons are converted. A part that can't be converted becomes `{igi:...}`, and that
line gets a red frame. Move your mouse over the line to see what is wrong.

> [!NOTE]
> If IGI is still installed, hide the text of IGI, or you see your lines twice.
