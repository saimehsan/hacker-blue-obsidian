# Hacker Blue

A free dark theme for [Obsidian](https://obsidian.md): deep navy surfaces, steel-blue
text and a cyan accent. It is built from Obsidian's own CSS variables, and it makes no
network requests.

![Hacker Blue in Obsidian](screenshot.png)

## Install

**From Obsidian:** open **Settings → Appearance → Themes → Manage**, search for
**Hacker Blue** and choose **Install and use**.

**By hand:**

1. Open **Settings → Appearance → Themes → Manage → Open themes folder** (inside your
   vault this is `.obsidian/themes/`).
2. Create a folder named `Hacker Blue` and copy `manifest.json` and `theme.css` from the
   latest release on this repository's Releases page into it.
3. In **Settings → Appearance → Themes**, pick **Hacker Blue**.

## Colours

| Token | Value | Used for |
|---|---|---|
| Background | `#070b12` | Editor and workspace |
| Background alt. | `#0b111a` | Menus, dialogs, title bar |
| Panel | `#0f1722` | Secondary surfaces |
| Sidebar | `#09101a` | Ribbon, file explorer, side bars |
| Text | `#d7e3f4` | Body text |
| Text muted | `#7f93ab` | Secondary text, icons |
| Text faint | `#55677c` | Comments, hints |
| Accent | `#38bdf8` | Links, selection, focus |
| Accent hover | `#22d3ee` | Hover and active states |
| Accent deep | `#0ea5e9` | Pressed states |
| Green | `#34d399` | Strings, success |
| Border | `#1d2b3d` | Dividers and outlines |

## Notes

- Dark colour scheme only. In a light scheme Obsidian's own palette is used.
- Every colour is an Obsidian CSS variable under `.theme-dark`, so snippets and plugins
  can override any part of it.
- No fonts, images or scripts are loaded from the network, and there is no telemetry.

## About the other Hacker Blue themes

This Obsidian theme is free and needs no account. It is one of a set of Hacker Blue
themes for terminals, editors and other apps; **those are paid** and are not in this
repository. See [hackerblue.dev](https://hackerblue.dev) for the full list and prices.
Nothing in this theme requires them.

## Licence

[MIT](LICENSE). The licence covers the files in this repository only.
