---
title: The main view
description: Playback, switching between recordings, display options, saving, and settings.
permalink: /docs/user-guide/main-view
---

# The main view

<!-- TODO: one sentence; link to the [Interface tour]({{ site.baseurl }}/docs/getting-started/interface-tour) for an overview of the screen. -->

## Playback

<!-- TODO: play/pause button or Space; click a waveform to jump there in all recordings; Left/Right to seek (Shift: 5 s, Shift+Alt: 1 s). -->

## Switching recordings

<!-- TODO: what you hear is marked with a glow; click a name in the sidebar or use Up/Down; 1–9, 0 jump to the first ten loaded; Alt+number for the visible ones; show/hide recordings in the sidebar. -->

{% include placeholder.html kind="GIF" text="Switching recordings mid-phrase" %}

## View options

### Zoom and scrolling

<!-- TODO: zoom slider up to 50x, Ctrl/Cmd+scroll; waveforms scroll together; scroll modes Page / Follow / Manual. -->

### Time axis and measuring

<!-- TODO: time ticks; Shared time axis; hold Shift for durations between markers; Shift+drag to measure a span across all recordings. -->

### Alignment lines

<!-- TODO: Visualise alignments, "to the next" vs "to the reference"; more lines at higher zoom. Relative position. -->

### Normalising levels

<!-- TODO -->

### Trimmed ends

<!-- TODO: hatched areas = no counterpart in the reference, not a misalignment. -->

### Tempo curve

{% include alert.html type="info" title="Needs a score" content="The tempo curve is only available when the alignment includes a score. See <a href='score-integration'>Score integration</a>." %}

<!-- TODO: QPM vs Deviation; Across groups / Within group / Only visible; Smooth. Short explanation of how it is computed (source: listenHere docs/tempo-curve-algorithm.md), maybe in a collapsible section or in the reference. -->

## Saving, undo and redo

<!-- TODO: Save data downloads the alignment file with everything added (markers, groups, annotations, corrections); orange dot = unsaved changes, tooltip says which; Ctrl/Cmd+Z undo, +Shift redo. The browser keeps a backup copy: see [Recovering unsaved work]({{ site.baseurl }}/docs/user-guide/loading-and-creating#recovering-unsaved-work). -->

## Settings

<!-- TODO: cog button on the right edge; themes (Light, Solarized, Sepia, Peach, Dark, Dracula, Forest, Nord); language setting (interface not translated yet). -->
