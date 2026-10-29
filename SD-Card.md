# SD Card

The StampPLC has a microSD slot. Today the firmware uses the card for **one thing: menu packs**, which
swap the panel's whole menu without reflashing. With no card, or nothing usable on it, the device runs
the menu built into the firmware, so a card is never required.

## Building a pack

A pack is built from a menu design by the exporter in `web/mockup`, the same one that builds the menu
compiled into the firmware:

```
cd web/mockup
npm ci
npm run export:pack
```

That builds the default menu, from `web/mockup/src/data/screens.json`, into
`web/mockup/dist-pack/default.uipack`. Copy the file into `/ui/` on the card. To build another
design, or to give the pack another name, add options after `--`:

```
npm run export:pack -- --screens path/to/screens.json --emit-pack web/mockup/dist-pack/service.uipack
```

Paths are taken from the repository root, as for every exporter option. `--pack-label` sets the label
stored inside the pack, at most 20 characters, and a longer one is refused. Without it the label
is the file name without `.uipack`, cut to 20 characters, so a file name within the limit
below is never refused because of its label. The Select Menu shows the file name, not the label.

**The command refuses to write a pack the device would not load**, and says why. It runs every check
`npm run export:firmware` runs on the design (a screen, action or value the firmware does not have, an
element it cannot draw, a paging ring that does not close), then the device's own limits, which it reads
from the firmware headers each time it runs:

- at most **64 KB**;
- a file name of at most **63 characters**, ending in `.uipack` in lower case and
  using only letters, digits, `.`, `-` and `_`. The device itself refuses a space at boot;
- every button that leads to a screen leads to one that is in the pack.

The firmware compile check does not apply: a pack holds no code, and the device checks the file itself
when it loads it. **One check is not made yet:** that the pack has an editor for every setting
(`Loadable_UI_Menu_Packs.md` §5.8). The default menu is generated with one for each, but a design of your
own is not checked for it, so test a custom pack's settings pages before relying on it.

## File layout

Format the card as **FAT32** and put everything in one folder:

```
/ui/
├── active            which pack to load: a text file holding one file name
├── default.uipack    a menu pack
└── other.uipack      more packs; the Select Menu lists up to 7
```

| File | What it is |
| --- | --- |
| `/ui/<name>.uipack` | One complete menu in a single binary file, built by `npm run export:pack`. At most **64 KB**, and a file name of at most **63 characters**. Only files ending in `.uipack` are listed, and the Select Menu shows up to 7 of them, in the order the card stores them; it says so when there are more |
| `/ui/active` | Plain text: the file name of the pack to load, e.g. `default.uipack`. A trailing newline from a text editor is fine. The Select Menu writes this file for you |

## Choosing a pack

Open the **Select Menu** from the `SELECT MENU` page at the end of the root ring, or by holding
**UP + DOWN + ENTER for 3 s** from any screen. It lists the packs on the card. UP and DOWN move,
ENTER selects one and reboots into it, and a held ENTER leaves without changing anything. See
[[Screen Navigation]].

## When something is wrong

The device never gets stuck on a bad card; it boots the built-in menu instead. A pack is refused when
it is missing, larger than the limit, fails its checksum, or was built for a different firmware
version. If loading the selected pack fails on two boots in a row, the device also deletes
`/ui/active`, so the next boot starts clean.

## Not on the card yet

**WiFi and MQTT settings from a file on the card** are planned (item `N8b` in
`docs/Requirements/feature addition/WiFi_MQTT_Connectivity.md`) but **not built**. Set them up with
the configuration portal or over Modbus instead; see [[WiFi]].

The full design, including the binary format, is in
`docs/Requirements/feature addition/Loadable_UI_Menu_Packs.md`.
