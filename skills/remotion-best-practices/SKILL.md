---
name: remotion-best-practices
description: Review or refactor React video compositions for timing, determinism, media readiness, performance and export parity. Use for بهینه‌سازی ویدیوی ریموشن.
---

Inspect the entry point, package versions, composition metadata, props and actual render path. Match installed Remotion packages and consult https://www.remotion.dev/docs/sequence for version-sensitive behavior.

Trace one frame through the tree. useCurrentFrame() is relative to the nearest Sequence. Convert absolute boundaries once, then subtract to derive lengths. For a parent starting at 30 and child at 12, global frame 42 is child frame 0. Check negative offsets, overlaps and the last visible frame.

Drive motion from frame and fps using interpolate with intentional extrapolation or spring. Seed randomness by stable item IDs. Remove dependence on wall time, render order, uncontrolled CSS animations and mutable module state. Test seeking backward and rendering the same frame twice.

Keep data preparation outside per-frame work. Resolve fonts, images and media before capture. Pair every delayRender handle with continueRender on success and cancelRender on failure. Inspect decode cost, oversized assets and unnecessary layers before tuning concurrency.

Report issues by impact with file, frame, cause, correction and verification. For requested fixes compare identical props and frames in preview and export. State untested paths.
