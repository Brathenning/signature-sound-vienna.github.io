---
title: Loading and creating alignments
description: Open an existing alignment file, recover unsaved work, or create a new alignment in the browser.
permalink: /docs/user-guide/loading-and-creating
---

# Loading and creating alignments

<!-- TODO: short explanation of the alignment file: one file that holds how the recordings line up, plus everything you add (markers, groups, annotations, corrections). Deeper: [How alignment works]({{ site.baseurl }}/docs/reference/how-alignment-works), [JSON format]({{ site.baseurl }}/docs/reference/json-format). -->

{% include placeholder.html text="Start page with its three options" %}

## Opening an existing alignment

### With audio from your computer

<!-- TODO: "Local files" button / ?align=...&useFiles. Overlay: choose folder, choose files, drag and drop, name the session. Source: README "Loading audio directly from your computer". -->

### With audio from the web

<!-- TODO: paste the alignment URL / ?align=... ; authenticated servers (HTTP Basic Auth); servers must allow CORS, link to [Hosting audio]({{ site.baseurl }}/docs/reference/hosting-audio). -->

### With audio from a local server

<!-- TODO: one paragraph + link; the details (serve_local.py, useLocal) live in [Hosting audio]({{ site.baseurl }}/docs/reference/hosting-audio). -->

## Recovering unsaved work

<!-- TODO: browser keeps a copy of markers, groupings, annotations; Restore / Discard / Not now; file picker lists earlier unsaved sessions; not included: corrections, added recordings; 30 days / newest 20; only in this browser. Source: README "Unsaved work and recovery". -->

## Creating a new alignment

<!-- TODO: "Align in browser" / ?mode=align. Runs in the browser, nothing uploaded. You can click completed steps to go back. -->

{% include placeholder.html kind="GIF" text="Going through the wizard steps" %}

### Step 1: Files

<!-- TODO: at least two recordings. -->

#### Reference recording

<!-- TODO: what the reference is and why it matters; chosen automatically (the one the others agree with best), or choose it in the Ref column. Further reading: [How alignment works]({{ site.baseurl }}/docs/reference/how-alignment-works). -->

#### Trimming the ends

<!-- TODO: applause, announcements, tuning without counterpart in the reference are left out instead of stretched; per-recording setting in the Trim ends column. Shown hatched in the main view. -->

### Step 2: Quality

<!-- TODO: Fast / Balanced (recommended) / High quality; when to choose which; Advanced parameters → link to the [parameters table]({{ site.baseurl }}/docs/reference/how-alignment-works#alignment-parameters); settings are remembered. -->

### Step 3: Score and linked-data URIs (optional)

<!-- TODO: MEI URI → link to [Score integration]({{ site.baseurl }}/docs/user-guide/score-integration). Audio URI prefix → link to [Solid: linked-data URIs]({{ site.baseurl }}/docs/user-guide/solid#linked-data-uris). Fine to skip; both can be added later. -->

### Step 4: Align

<!-- TODO: summary, pre-calculated waveform peaks (pros/cons), Start Alignment, progress display. -->

### When the alignment is done

<!-- TODO: summary (reference, what was trimmed), name the session, Save data, Listen! without reload. -->
