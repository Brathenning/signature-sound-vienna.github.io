---
title: How alignment works
description: A non-technical introduction to how Listen Here! lines up recordings and scores.
permalink: /docs/reference/how-alignment-works
---

# How alignment works

<!-- TODO: written for musicologists, no maths needed. Links to papers for those who want more. -->

## The idea

<!-- TODO: what "aligning" means: for every moment in one recording, find the same moment in the others. Analogy (e.g. following along in a score). -->

## Chroma: what the computer listens to

<!-- TODO: chroma features in plain words (how much of each of the 12 pitch classes sounds at each moment); why this works across different orchestras, instruments, recording quality. -->

## Dynamic time warping

<!-- TODO: finding the best path through the similarity of two recordings; a figure would help here. Coarse pass then fine pass. -->

{% include placeholder.html text="Figure: two recordings and the path that lines them up" %}

## The reference recording

<!-- TODO: every recording is aligned to the reference; how it is chosen automatically; trimming the ends. -->

## How the score is aligned

<!-- TODO: MEI → MIDI with Verovio → synthesised → aligned to the reference. Coarse pass (5 fps), fine pass (25 fps, ±2 s) with onset features (DLNCO, Ewert, Müller & Grosche 2009); lead-in. Accuracy measured on Fledermaus and (n)ASAP. Source: README "How the score is aligned". -->

## Where alignment goes wrong

<!-- TODO: typical failure cases; link to [Correcting an alignment]({{ site.baseurl }}/docs/user-guide/corrections). -->

## Alignment parameters

<!-- TODO: table from README "Alignment parameters" (Coarse resolution, Search flexibility, Feature rate, Score resolution, Score fine pass, Score lead-in) with plain-language explanations; saved in header.alignmentParams. -->

## Further reading

<!-- TODO:
- Weigl et al. (DLfM '23): https://doi.org/10.1145/3625135.3625144
- Weigl, VanderHart & Goebl (TISMIR 2026): https://doi.org/10.5334/tismir.315
- Sync Toolbox (Müller et al., JOSS 2021): https://github.com/meinhardmueller/synctoolbox
- Ewert, Müller & Grosche, ICASSP 2009
- Müller, Fundamentals of Music Processing (for those who want the full background)
-->
