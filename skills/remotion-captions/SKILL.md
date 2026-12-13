---
name: remotion-captions
description: Create, import, style and synchronize subtitles in Remotion, including SRT, word highlights and زیرنویس فارسی.
---

Identify the final audio edit, language, timing source and requested outputs. Use supplied timestamps first. For transcription use available authorized processing. Keep private audio local unless external transfer is authorized. Mark uncertain words. Phrase timing supports phrase highlights only.

Normalize timestamps to integer milliseconds on the final edit clock. Apply trims, offsets and speed changes once. Validate ordered intervals, overlaps, duplicate cues and media bounds. Preserve intentional simultaneous speakers. Keep original word spacing and punctuation. Verify installed @remotion/captions types and https://www.remotion.dev/docs/captions/create-tiktok-style-captions before grouping words.

At fps f, show [startMs,endMs) on frames [ceil(startMs*f/1000),ceil(endMs*f/1000)). Subtract the containing sequence offset once. For 1000–1500 ms at 30 fps show frames 30 through 44. Flag cues shorter than one visible frame. Group by meaning, measured line width and reading time.

Use a shaping-capable font, set lang and direction, isolate Latin fragments, preserve Persian half-spaces and avoid reversing strings. Check safe margins against platform overlays. Inspect first, middle and last cues plus cut boundaries for drift. Parse exported sidecars back and verify count, timing and encoding. Deliver the requested burned-in or sidecar formats.
