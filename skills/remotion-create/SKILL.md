---
name: remotion-create
description: Create or extend Remotion projects, scenes, compositions and reusable video templates. Use for ساخت ویدیو با React or code-driven motion graphics.
---

Inspect project scripts and lockfile. Reuse the existing entry and renderer. For a new project use the official create-video scaffold in a fresh path, or a minimal compatible React setup. Check https://www.remotion.dev/docs/register-root and installed types.

Translate the brief into audience, output dimensions, fps, duration, assets and a timed shot list. If narration is supplied, measure it first. Choose one coherent visual language. Plan purposeful scene changes and readable holds. State inferred format choices.

Register one root with registerRoot. Declare each Composition with stable id, component, width, height, fps and durationInFrames. Expose editable copy, colors and assets via typed props with usable defaults. Use calculateMetadata for data-dependent lengths. Keep local public assets accessible via staticFile.

Use half-open frame intervals. Example at 30 fps for 8 seconds, place intro [0,60), demo [60,195), close [195,240). Derive total from the last end after accounting for overlaps. Animate on local frames. Keep audio continuous when needed. Verify Persian shaping, line breaks, contrast and margins.

Run project checks, list compositions and inspect representative stills including cuts and final frame. When video is requested render and inspect the file. Deliver requested source, playback instructions and actual output paths.
