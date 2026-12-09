---
title: Alignment file format
description: The structure of the alignment JSON file, for using alignments and annotations in other tools.
permalink: /docs/reference/json-format
---

# Alignment file format

<!-- TODO: who this is for (people who want to use alignments elsewhere); fields not described here are Listen Here!'s own bookkeeping. Source: README "Alignment JSON format". -->

## Overview

<!-- TODO: example JSON. -->

## The alignment grid

<!-- TODO: body.audio, header.ref, times arrays, 20 ms grid, alignedFrom / alignedTo, duration, peaks. -->

## The score alignment

<!-- TODO: body.score: score_onset/offset (quarter notes), ref_onset/offset (seconds), synth_onset/offset. -->

## Markers

<!-- TODO: header.markers are grid indices. -->

## Annotations

<!-- TODO: annotations array: id, label, color, description, regions, targets (file, description, regionTimes), pinnedGrouping, schemaVersion. -->

## Annotations on Solid

<!-- TODO: Music Annotation Ontology (mao:MusicalMaterial → mao:Extract → mao:Selection), media-fragment intervals, Web Annotations for texts. -->

## Provenance

<!-- TODO: header.alignmentParams, header.scoreAligner, header.corrections.refill. -->

## Creating alignment files outside Listen Here!

<!-- TODO: SSV alignment workflow (https://github.com/signature-sound-vienna/alignment), converted when loaded. -->
