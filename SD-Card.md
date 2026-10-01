# SD Card

The StampPLC has a microSD slot. Today the firmware uses the card for **one thing: menu packs**, which
swap the panel's whole menu without reflashing. With no card, or nothing usable on it, the device runs
the menu built into the firmware, so a card is never required.

> ⚠️ **Not finished yet — tracked as `N-g` in `docs/active_work/open_decisions.md`.** The device can
> read and select packs, but there is **no command yet that builds a `.uipack` from the designer**: the
> pack writer (`web/mockup/tools/exporter/packEmitter.ts`) is only called by a test. Until that lands,
> this page describes the format the firmware reads, not something you can produce.

## File layout

Format the card as **FAT32** and put everything in one folder:

```
/ui/
├── active            which pack to load: a text file holding one file name
├── default.uipack    a menu pack
└── other.uipack      as many packs as you like
```

| File | What it is |
| --- | --- |
| `/ui/<name>.uipack` | One complete menu in a single binary file. At most **64 KB**, and the file name must be under **64 characters**. Only files ending in `.uipack` are listed |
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
