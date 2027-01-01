# Omnemo Memory, a bar widget for Omarchy

Shows how many memories your machine holds, and how many it learned today.

![The widget on a stock Omarchy bar](preview.png)

`𝍇 128 +6` means 128 memories, 6 of them from today. With nothing new today
there is no `+`, only `𝍇 128`. The widget asks Omnemo once a minute. Click it
to ask now.

## It needs Omnemo

This is only the widget. The memory itself is
[Omnemo](https://github.com/GuyMannDude/omnemo), a separate program that keeps
one shared memory for the AI helpers on your computer. The widget runs
`omnemo stats` to get its two numbers and does nothing else. It sends nothing
anywhere.

**Without Omnemo the widget shows `𝍇 ?`.** That is all it does: no pop-up, and
it keeps asking once a minute, so the number appears by itself after Omnemo is
installed.

## Turn it on

### You already have Omnemo

Then you already have this widget. Omnemo's setup puts a copy on your machine,
switched off. Turn it on:

```bash
omarchy plugin enable omnemo.memory --section right
```

Do not add this repository as well. Omarchy will refuse, because the widget is
already there.

### You do not have Omnemo yet

1. Add the widget:

   ```bash
   omarchy plugin add https://github.com/GuyMannDude/omarchy-omnemo.git
   ```

   Omarchy asks if you want to add it, if you want it enabled, and where on the
   bar it goes. We suggest `right`. To move it later:
   `omarchy plugin enable omnemo.memory --section right`.
2. Install Omnemo by following its
   [INSTALL.md](https://github.com/GuyMannDude/omnemo/blob/main/INSTALL.md).

The places you can name are `left`, `centerBegin`, `center`, `centerEnd`,
`tray` and `right`. On a bar at the side of the screen there is no room for the
numbers, so the widget shows only its mark, with Omnemo or without it.

## Remove it

```bash
omarchy plugin remove omnemo.memory
```

This takes the widget off the bar. If you added it from this repository, its
folder is deleted. If it is the copy that came with Omnemo, Omarchy keeps the
folder and renames it to `~/.config/omarchy/plugins/.omnemo.memory.bak.` plus
the date. You can delete that folder.

Your memories stay where they are. Removing the widget does not remove Omnemo.

To hide the widget and keep it installed:

```bash
omarchy plugin disable omnemo.memory
```

## Good to know

- Running `omnemo setup` again puts the widget's files back in
  `~/.config/omarchy/plugins/omnemo.memory/`, writing over the ones there.
- `omnemo disconnect --all-pieces`, which is part of removing Omnemo, deletes
  that folder too, even if you added the widget from this repository. Run
  `omarchy plugin disable omnemo.memory` first, or the widget's name stays
  behind in the bar settings (`~/.config/omarchy/shell.json`).

## Tested on

Omarchy 4.6.1 with Omnemo 0.2.2, on a bar at the top and on a bar at the left.

## License

MIT, see [LICENSE](LICENSE).
