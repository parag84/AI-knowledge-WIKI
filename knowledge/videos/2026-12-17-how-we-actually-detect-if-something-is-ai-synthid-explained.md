---
title: How we ACTUALLY detect if something is AI (SynthID explained)
channel: Google Cloud Tech
url: https://www.youtube.com/watch?v=JG828EQl9gg
video_id: JG828EQl9gg
published: '2026-12-17'
duration: '16:32'
topics:
- ai-security
- model-releases
- ux-for-ai
- coding-agents
- mcp-tools
relevance: 2
status: active
superseded_by: []
---

# How we ACTUALLY detect if something is AI (SynthID explained)

[![How we ACTUALLY detect if something is AI (SynthID explained)](../assets/thumbs/JG828EQl9gg.webp)](https://www.youtube.com/watch?v=JG828EQl9gg)

**Google Cloud Tech** · 2026-12-17 · 16:32 · relevance 2/5 · [Watch on YouTube](https://www.youtube.com/watch?v=JG828EQl9gg)

## Summary

A Google Cloud Tech explainer in which Smitha Kolan and Tilde Thurium walk through how Google DeepMind's SynthID embeds and detects invisible watermarks in images, audio, video and text. They explain pixel perturbations, psychoacoustic frequency-band audio marks, spatio-temporal video marks and probability-biasing text watermarks, then pair each with human tells for spotting AI content. The takeaway is that watermark detection is high-specificity and survives compression and edits for media, but text is fragile, code is not watermarked, and SynthID only sees content from models that embed it.

## Key insights

- SynthID image watermarks nudge the color values of existing pixels (perturbations) rather than adding visible marks or metadata, and they are designed to stay detectable after cropping, filters, contrast changes, resizing and lossy JPEG recompression.
  - _Relies on:_ SynthID by Google DeepMind; Watermark survives crop, filters, contrast, resolution change, JPEG recompression _(as of 2026-12-17)_
- Video watermarking combines per-frame spatial marks with temporal marks synchronized via motion vectors, plus a separate psychoacoustic audio watermark. A 2-second clip, a GIF conversion, or stripped or muted audio still carries a detectable mark, and the detector can flag the exact timestamp where synthetic frames are spliced into real footage.
  - _Relies on:_ Spatio-temporal network; Audio watermark placed in frequency bands masked by louder sounds; Detector highlights splice timestamps like an EKG _(as of 2026-12-17)_
- SynthID text watermarking works during generation. A pseudo-random function seeded by the preceding text plus a secret Google key produces 'G-values' that boost or lower probabilities of valid next tokens, and a detector later recomputes them to check alignment. The reference implementation is open source on GitHub.
  - _Relies on:_ Seed = preceding context + secret cryptographic key; G-values; Open-source reference implementation on GitHub _(as of 2026-12-17)_
- Text is the most fragile modality to downstream editing because it is low-entropy and discrete. A 200-word paragraph is only about 250 tokens. Coding models generally don't embed watermarks because doing so could reduce accuracy or performance.
  - _Relies on:_ ~250 tokens per 200-word paragraph; Code generally not watermarked _(as of 2026-12-17)_
- Watermark detection has high specificity (very unlikely false positives) but only works for models that embed SynthID at creation time. Open-source models without watermarking go undetected.
  - _Relies on:_ OpenAI image generation also uses SynthID watermarking per the video; Detection free at synthid.com at time of filming _(as of 2026-12-17)_
- Developers can integrate SynthID image detection through the Gemini Platform API, which is in early preview. Detection is also supported inside Gemini.
  - _Relies on:_ Gemini Platform API SynthID image detection — early preview _(as of 2026-12-17)_
- Human tells listed in the video: a yellowish or beige cast on images; voices with no breaths or with emotional mismatch; muddy reverb in music; mismatched corneal reflections and hands gliding through objects in video; clips exactly 10 seconds long; and in text, em dashes, groups of three, and 'it's not X, it's Y'.
  - _Relies on:_ Examples from Nano Banana and Veo 3.1 _(as of 2026-12-17)_

## Tools, models & APIs mentioned

- **SynthID** (product)
- **Nano Banana** (model)
- **Veo** 3.1 (model)
- **Gemini** (product)
- **Gemini Platform API (SynthID detection)** early preview (api)
- **OpenAI image generation** (model)

## How this applies to AX / design systems

The applicability is indirect. One option is a provenance or 'AI-generated' badge component in the AI component library that can show a SynthID detection result with honest wording about its limits (high specificity, misses unwatermarked models, weak on edited text). On a developer portal, the early-preview SynthID image detection API would need clear docs on these caveats so integrators don't over-claim.

_Relevance 2/5: This is mostly general AI-trust background; it touches provenance labeling in AI UIs but doesn't change Parag's AX or design-system work directly._

## Best moments

- [1:34](https://www.youtube.com/watch?v=JG828EQl9gg&t=94s): How pixel perturbations hide the image watermark
- [6:16](https://www.youtube.com/watch?v=JG828EQl9gg&t=376s): Why video watermarking needs spatio-temporal design
- [10:30](https://www.youtube.com/watch?v=JG828EQl9gg&t=630s): Text watermarking via token probability nudging
- [12:01](https://www.youtube.com/watch?v=JG828EQl9gg&t=721s): Seed, secret key and G-values explained
- [13:08](https://www.youtube.com/watch?v=JG828EQl9gg&t=788s): Why text and code watermarks are fragile
