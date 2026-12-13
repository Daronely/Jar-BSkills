---
name: gsap
description: Create or troubleshoot interactive GSAP timelines, ScrollTrigger, responsive motion and React lifecycle cleanup. Use for انیمیشن وب با GSAP.
---

Identify runtime, installed GSAP version, interaction trigger and intended final state. Register required available plugins once in a browser-safe context. Keep content accessible before initialization and when reduced motion is enabled.

Use named labels for sequencing. Choose explicit starting values for reversible motion. Prefer transforms and opacity. Separate measurement from writes, assign one owner per animated property and handle rapid repeated input by reversing or replacing the existing tween.

Scope selectors to the component. In React use the installed useGSAP integration or gsap.context with cleanup via ctx.revert(). Include late event-created tweens in the context. Remove listeners and observers on teardown. Use gsap.matchMedia for responsive branches and revert on unmount. See https://gsap.com/docs/v3/GSAP/gsap.context()/.

For ScrollTrigger measure after fonts and images settle, refresh after layout changes and inspect nested scrolling and pin spacing. For frame-driven video hand playback to its host clock. Test interrupted transitions, reverse, resize, remount, keyboard access and reduced motion. Confirm no duplicate triggers or lingering inline styles.
