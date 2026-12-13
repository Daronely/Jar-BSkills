---
name: hyperframes-animation
description: Animate existing HyperFrames scenes, synchronize transitions and repair seek or timing problems. Use for انیمیشن و زمان‌بندی هایپرفریم.
---

Read root dimensions, clip timings, nested composition IDs and runtime conventions. Consult https://github.com/heygen-com/hyperframes/blob/main/packages/core/docs/core.md when adapters vary. Map narration beats to local seconds. Set initial, entry, reading hold and exit states. Align transitions around a shared visual anchor.

For the GSAP adapter create a paused timeline per composition after targets exist. Example inside a composition with ID demo and duration above 0.5 seconds:

    const tl = gsap.timeline({paused:true})
    tl.fromTo('#demo-title', {opacity:0,y:20}, {opacity:1,y:0,duration:0.5,ease:'power2.out'}, 0)
    window.__timelines = window.__timelines || {}
    window.__timelines['demo'] = tl

Match registry key to data-composition-id. Let the runtime apply parent offsets. Scope targets uniquely. Keep loops finite and computed from duration. Avoid independent clocks, unseeded randomness, autoplay and callbacks that accumulate DOM changes. Assign each transform to one owner.

Seek from end to middle to start and compare the same timestamps after linear playback. Inspect one frame either side of cuts and confirm text remains legible. Check rendered frames for parity. Diagnose timing drift using parent start plus local offset.
