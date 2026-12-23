# Changelog

Each release of Hacker Blue for Obsidian, newest first. Versions follow semantic
versioning: a major version changes the look noticeably, a minor version supports new parts
of the app, and a patch fixes things.

## 1.1.1 (23 December 2026)

Links to notes that do not exist yet are now easy to read, in both schemes.

### Links to missing notes

Obsidian fades a link when its note does not exist yet. With this theme's colours that
took it below the WCAG AA contrast level (4.5:1). These links now show at full strength
in a greyer colour than normal links, so you can still tell them apart.

![Links to missing notes in Light, before and after](changes/missing-links-light.png)

![Links to missing notes in Dark, before and after](changes/missing-links-dark.png)

### Other text that was too faint

- Light: links under the pointer, the selected row in the command palette and quick
  switcher, and the title bar text.
- Dark: annotations in code blocks.
- Both: namespaces in code.

### A correction

The notes for 1.1.0 said that every text colour reached WCAG AA contrast. That was wrong:
the check behind it did not count fading. It does now, and with this release the text in
both schemes reaches 4.5:1, except comments in Dark, in code and in the editor, which stay a
little dimmer on purpose.

## 1.1.0 (18 December 2026)

A light colour scheme, and a round of fixes to the parts of Obsidian the theme did not
yet cover well.

### New light colour scheme

The theme now follows Obsidian's Light and Dark appearance. Light is a cool white with the
same blue, with text colours picked for WCAG AA contrast (4.5:1). Links to notes that do not
exist yet, and a few smaller details, fell short of that until 1.1.1. Comments in Dark
stay a little dimmer on purpose. Below, Obsidian's default
light theme on the left and Hacker Blue on the right.

![Obsidian's default light theme beside Hacker Blue light](changes/light-scheme.png)

### The active tab joins the note

Before, the active tab showed two filled squares where it met the note. Now it joins the
note below it with clean curved corners.

![Active tab, before and after](changes/active-tab.png)

### Inline code and keyboard keys

Inline code in Live Preview now has the teal text and outlined chip it has in Reading
view, and keyboard keys look like key caps.

![Inline code in Live Preview, before and after](changes/inline-code.png)

![Keyboard keys, before and after](changes/key-caps.png)

### Callouts

Callouts take their colours from the theme colours in both schemes.

![Callouts, before and after](changes/callouts.png)

### Graph and canvas

The graph view and canvas cards, groups and edges use the theme colours too.

![Canvas, before and after](changes/canvas.png)

![Graph view, before and after](changes/graph.png)

### Also

- Added a Support Hacker Blue link in the theme details. The theme stays free.

## 1.0.1 (23 September 2026)

Maintenance release with no visible changes.

## 1.0.0 (22 September 2026)

First release.
