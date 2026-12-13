---
name: remotion-render
description: Export Remotion compositions to video, frames or stills, diagnose failed renders and check output. Use for رندر و خروجی ریموشن.
---

Identify installed CLI, entry, composition ID, input props, expected dimensions, fps, duration, audio, alpha and output format. Use project scripts or the local CLI. Check https://www.remotion.dev/docs/cli/render and local --help for supported flags. Avoid overwriting unrelated files.

Adapt these examples to actual paths. Omit --props when defaults suffice.

    npx remotion compositions src/index.ts --props=props.json
    npx remotion still src/index.ts Main preview.png --frame=45 --props=props.json
    npx remotion render src/index.ts Main out.mp4 --props=props.json

Choose a valid frame. Keep preview and final props identical. For transparent output choose a supported alpha codec, pixel format and container. Check disk capacity. For memory pressure lower concurrency. Isolate failures by frame range and inspect the first browser, asset or encoder error.

Render to a temporary unique filename with the intended extension. On success inspect streams using ffprobe -v error -show_streams -show_format -of json FILE. Compare expected duration to frames/fps allowing for encoder padding. Inspect decoded start, transitions and end, plus audio sync and transparency when applicable. Move verified output to the requested path and confirm it exists. Report settings and remaining gaps.
