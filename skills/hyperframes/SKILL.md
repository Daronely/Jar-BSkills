---
name: hyperframes
description: Create, edit, preview and export HTML video projects with HeyGen HyperFrames. Use for ساخت ویدیو با HTML or HyperFrames project setup.
---

Inspect the workspace, CLI version, Node, FFmpeg and assets. Prefer project scripts. Check current requirements at https://hyperframes.heygen.com/ and installed CLI help. For a new project use npx hyperframes init my-video in a free location. Work inside the generated project and retain its runtime wiring.

Define format, duration, frame rate, sound and deliverables. Measure narration and plan a beat sheet with start, duration, focal point, copy, media and transition per scene. Use original, supplied or licensed assets. Bundle dependencies and fonts where practical.

Use the scaffold's composition root with data-composition-id, data-width, data-height and data-duration. Time clips in seconds via data-start, data-duration and data-track-index. Place overlapping media on distinct tracks. Keep IDs unique. Register seekable timelines as required by the installed runtime. Check parent duration against the latest child end.

Run npx hyperframes lint and preview with npx hyperframes preview when supported. Inspect missing media, font loading, clipping, blank frames, transition boundaries and final hold. Resolve errors before npx hyperframes render --output final.mp4 when requested. Verify dimensions, duration, audio streams and decoded samples. Deliver requested source and playable output, identifying actual render coverage.
