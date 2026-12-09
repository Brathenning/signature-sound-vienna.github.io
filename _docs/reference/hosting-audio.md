---
title: Hosting audio
description: Serving audio from a web server or your own computer, and the URL parameters for loading it.
permalink: /docs/reference/hosting-audio
---

# Hosting audio

## URL parameters

| Parameter | Effect |
| --- | --- |
| `align=<url>` | Load this alignment file |
| `useFiles` | Pick the audio from your computer |
| `useLocal=<url>` | Load audio by filename from a local server |
| `mode=align` | Open the alignment wizard |

<!-- TODO: complete and check against the app. -->

## CORS requirements

<!-- TODO: why the browser needs CORS; Access-Control-Allow-Origin: *; HTTP Basic Auth. Source: README "CORS requirements for remote audio". -->

## Serving audio from your own computer

<!-- TODO: when this is useful (linked data about recordings that can't be online); serve_local.py usage, port; useLocal takes only the filename. Source: README "Serving audio from your local machine". -->
