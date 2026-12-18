# Hacker Blue

A free dark and light theme for [Obsidian](https://obsidian.md): deep navy surfaces,
steel-blue text and a cyan accent in dark, and a cool white with the same blue in light.
It is built from Obsidian's own CSS variables, and it makes no network requests.

![Hacker Blue, dark](screenshot.png)

![Hacker Blue, light](screenshots/light.png)

## Features

**Dark and light, side by side.** Dark is deep navy with steel-blue text and a cyan accent. Light is a cool white with the same blue.

![Dark and light side by side](screenshots/light-dark.png)

**Obsidian's default theme next to Hacker Blue, dark.**

![Default and Hacker Blue, dark](screenshots/compare.png)

**The same comparison in light.**

![Default and Hacker Blue, light](screenshots/compare-light.png)

**Code blocks, inline code and callouts.**

![Code and callouts](screenshots/code-callouts.png)

**Graph view.**

![Graph view](screenshots/graph.png)

**Canvas.**

![Canvas](screenshots/canvas.png)

**On your phone.** The mobile layout is themed too.

<p>
<img src="screenshots/phone-note.png" alt="A note on a phone" width="32%">
<img src="screenshots/phone-callouts.png" alt="Callouts on a phone" width="32%">
<img src="screenshots/phone-files.png" alt="The file list on a phone" width="32%">
</p>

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

## Light and dark

Choose Light or Dark under **Settings → Appearance → Base color scheme**. In the Light
scheme every text and accent colour reaches WCAG AA contrast (4.5:1 or more). The Dark
scheme does too, except code comments, which are kept a little dimmer on purpose (about 3.3:1).

## Notes

- Both colour schemes are themed. Every colour is an Obsidian CSS variable under
  `.theme-dark` or `.theme-light`, so snippets and plugins can override any part of it.
- No fonts, images or scripts are loaded from the network, and there is no telemetry.

## Changes

See the [changelog](CHANGELOG.md) for what changed in each version; 1.1.0 shows each change with before and after pictures.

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
