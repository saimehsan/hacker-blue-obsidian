# Hacker Blue

A free dark and light theme for [Obsidian](https://obsidian.md): deep navy surfaces,
steel-blue text and a cyan accent in dark, and a cool white with the same blue in light.
It is built from Obsidian's own CSS variables, and it makes no network requests.

![Hacker Blue in Obsidian](screenshot.png)

Dark, Obsidian default on the left and Hacker Blue on the right:

![Default and Hacker Blue, dark](screenshots/compare.png)

Light:

![Default and Hacker Blue, light](screenshots/compare-light.png)

Also: [light and dark side by side](screenshots/light-dark.png), [the default theme alone](screenshots/default.png), [Hacker Blue light](screenshots/light.png).

More views: [code and callouts](screenshots/code-callouts.png),
[graph](screenshots/graph.png), [canvas](screenshots/canvas.png) and
[phone layout](screenshots/phone-note.png).

## Install

**From Obsidian:** open **Settings → Appearance → Themes → Manage**, search for
**Hacker Blue** and choose **Install and use**.

**By hand:**

1. Open **Settings → Appearance → Themes → Manage → Open themes folder** (inside your
   vault this is `.obsidian/themes/`).
2. Create a folder named `Hacker Blue` and copy `manifest.json` and `theme.css` from the
   latest release on this repository's Releases page into it.
3. In **Settings → Appearance → Themes**, pick **Hacker Blue**.

Checked on Obsidian 1.15 on desktop and in the app's phone layout.

## Colours

Choose Light or Dark under **Settings → Appearance → Base color scheme**. In the Light
scheme every text and accent colour reaches WCAG AA contrast (4.5:1 or more). The Dark
scheme does too, except code comments, which are kept a little dimmer on purpose (about 3.3:1).

### Dark

| Token | Value | Used for |
|---|---|---|
| Background | `#070b12` | Editor and workspace |
| Background alt. | `#0b111a` | Menus, dialogs, title bar |
| Panel | `#0f1722` | Secondary surfaces |
| Sidebar | `#09101a` | Ribbon, file explorer, side bars |
| Text | `#d7e3f4` | Body text |
| Text muted | `#7f93ab` | Secondary text, icons |
| Text faint | `#6f8399` | Hints, finished tasks, file-type tags |
| Code comment | `#55677c` | Comments in code blocks |
| Accent | `#38bdf8` | Links, selection, focus |
| Accent hover | `#22d3ee` | Hover and active states |
| Accent deep | `#0ea5e9` | Pressed states |
| Green | `#34d399` | Strings, success |
| Border | `#1d2b3d` | Dividers and outlines |

### Light

| Token | Value | Used for |
|---|---|---|
| Background | `#f4f8fc` | Editor and workspace |
| Panel | `#ffffff` | Cards and menus |
| Sidebar | `#e9f0f7` | Ribbon, file explorer, side bars |
| Text | `#0b1b2e` | Body text |
| Text muted | `#47607a` | Secondary text, icons |
| Text faint | `#52677d` | Hints, finished tasks, file-type tags |
| Accent | `#0369a1` | Links, selection, focus |
| Accent hover | `#0e7490` | Hover and active states |
| Inline code | `#0b5f75` | Inline code and code properties |
| Tags | `#075985` | Tags, headings 1, table headers |
| Green | `#047857` | Strings, success |
| Border | `#c9d7e5` | Dividers and outlines |

## Notes

- Both colour schemes are themed. Every colour is an Obsidian CSS variable under
  `.theme-dark` or `.theme-light`, so snippets and plugins can override any part of it.
- No fonts, images or scripts are loaded from the network, and there is no telemetry.

## Changes in 1.1.0

- New light colour scheme.
- The active tab joins the note below it with clean curved corners.
- Inline code in Live Preview, keyboard keys, callouts, the graph and canvas were refined
  in both schemes.

Found a view that looks off? Open an issue with a screenshot.

## Support

The theme is free. If you like it, you can [support Hacker Blue](https://whop.com/checkout/plan_2HJqlRHkHVJGh).

## About the other Hacker Blue themes

This Obsidian theme is free and needs no account. It is one of a set of Hacker Blue
themes for terminals, editors and other apps; **those are paid** and are not in this
repository. See [hackerblue.dev](https://hackerblue.dev) for the full list and prices.
Nothing in this theme requires them.

## Licence

[MIT](LICENSE). The licence covers the files in this repository only.
