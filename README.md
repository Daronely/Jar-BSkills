<h1 align="center">Jar-BSkills</h1>

<p align="center">40 reusable agent skills for software, design, video and writing.<br />Choose a task, inspect its instructions and copy just the folder you need.</p>

<p align="center"><a href="#skill-directory">Browse all skills</a> &nbsp; · &nbsp; <a href="https://github.com/Daronely/Jar-BSkills/archive/refs/heads/main.zip">Download ZIP</a> &nbsp; · &nbsp; <a href="#persian">راهنمای فارسی</a></p>

<p align="center"><a href="docs/images/skill-files.png"><img src="docs/images/skill-files.png" width="720" alt="The instructions, interface metadata and icon for the github-readme skill" /></a></p>

<p align="center"><sub>The actual contents of the <a href="skills/github-readme">github-readme</a> folder.</sub></p>

## Quick start

1. Download the ZIP and extract it, or clone the collection.

   ```sh
   git clone https://github.com/Daronely/Jar-BSkills.git
   ```

2. Choose a folder under `skills/`. Copy the whole folder into your agent’s skill directory. For a project using Codex, run this from the project root with the clone alongside it.

   ```sh
   mkdir -p .agents/skills
   cp -R ../Jar-BSkills/skills/code-review .agents/skills/
   ```

3. Start a new session and invoke the skill by name. If your assistant only accepts text, open the linked SKILL.md and include its instructions with your task.

   > $code-review Review the current diff for changes to retry behavior. Give one reproducible example for each finding.

## Three ways to use the collection

| Goal | Suggested sequence | What to provide |
| --- | --- | --- |
| Ship a feature | `grill-me` → `writing-plans` → `verification-before-completion` | A spec, project context and acceptance criteria |
| Turn a product into a Reel | `viral-hooks` → `video-scriptwriting` → `website-to-hyperframes` | Audience, footage or screenshots, duration and aspect ratio |
| Fix a flaky build | `investigation-mode` → `webapp-testing` → `gh-fix-ci` | A failing run, relevant code and a reproducible workflow |

These folders contain instructions and interface metadata. Rendering requires a compatible video toolchain. Browser testing needs a browser runtime, and CI work requires access to the target repository.

<a id="persian"></a>
## راهنمای فارسی

از فهرست پایین اسکیل دلخواهت رو باز کن. برای دانلود همه، لینک بالای صفحه رو بزن و پوشهٔ اسکیل موردنظرت رو از داخل `skills` بردار. برای نمونه، این درخواست رو امتحان کن.

> با اسکیل `viral-hooks` برای معرفی یک اپ مدیریت فایل آفلاین سه شروع متفاوت بنویس. برای هرکدوم جملهٔ اول، تصویر و متن روی صفحه رو پیشنهاد بده. ویدیو ۲۰ ثانیه‌ست.

## Skill directory

[Context and prompts](#context-and-prompts) · [Software engineering](#software-engineering) · [Interface design](#interface-design) · [Video and motion](#video-and-motion) · [Content and documentation](#content-and-documentation)

### Context and prompts

| Skill | Use it to |
| --- | --- |
| [token-optimization](skills/token-optimization/SKILL.md) | Reduce redundant context and output while preserving quality |
| [context-compression](skills/context-compression/SKILL.md) | Condense long sessions into reliable handoff notes |
| [context-optimization](skills/context-optimization/SKILL.md) | Select the evidence needed for the current decision |
| [context-window-management](skills/context-window-management/SKILL.md) | Plan long tasks around available context and checkpoints |
| [prompt-optimization](skills/prompt-optimization/SKILL.md) | Rewrite prompts for clearer, testable results |

### Software engineering

| Skill | Use it to |
| --- | --- |
| [brainstorming](skills/brainstorming/SKILL.md) | Compare practical ideas and design a small experiment |
| [grill-me](skills/grill-me/SKILL.md) | Challenge a plan one decision at a time |
| [domain-modeling](skills/domain-modeling/SKILL.md) | Model business rules, state transitions and consistency |
| [writing-plans](skills/writing-plans/SKILL.md) | Turn requirements into ordered, testable engineering tasks |
| [codebase-design](skills/codebase-design/SKILL.md) | Design module boundaries and incremental refactors |
| [investigation-mode](skills/investigation-mode/SKILL.md) | Reconstruct incidents and test competing explanations |
| [systematic-debugging](skills/systematic-debugging/SKILL.md) | Trace failures and verify targeted fixes |
| [code-review](skills/code-review/SKILL.md) | Review changes for actionable bugs and regressions |
| [verification-before-completion](skills/verification-before-completion/SKILL.md) | Verify deliverables before reporting completion |
| [research](skills/research/SKILL.md) | Investigate questions using traceable, relevant sources |
| [webapp-testing](skills/webapp-testing/SKILL.md) | Exercise browser workflows with reliable Playwright checks |
| [gh-fix-ci](skills/gh-fix-ci/SKILL.md) | Diagnose GitHub Actions failures and verify repairs |

### Interface design

| Skill | Use it to |
| --- | --- |
| [ui-ux-pro-max](skills/ui-ux-pro-max/SKILL.md) | Design product flows and reusable UI systems |
| [frontend-design](skills/frontend-design/SKILL.md) | Build distinctive, responsive web interfaces |
| [ui-taste](skills/ui-taste/SKILL.md) | Refine visual hierarchy, typography and composition |
| [web-design-guidelines](skills/web-design-guidelines/SKILL.md) | Audit web usability and accessibility against standards |
| [liquid-glass](skills/liquid-glass/SKILL.md) | Build legible glass navigation on Apple platforms and web |
| [design-mobile-apps](skills/design-mobile-apps/SKILL.md) | Design mobile flows for touch, keyboards and safe areas |
| [canvas-design](skills/canvas-design/SKILL.md) | Compose original posters and static visual artwork |
| [design-qa](skills/design-qa/SKILL.md) | Compare rendered UI with designs and reproduce defects |

### Video and motion

| Skill | Use it to |
| --- | --- |
| [hyperframes](skills/hyperframes/SKILL.md) | Build editable HTML video projects and verify exports |
| [hyperframes-animation](skills/hyperframes-animation/SKILL.md) | Choreograph seekable scene motion in HyperFrames |
| [website-to-hyperframes](skills/website-to-hyperframes/SKILL.md) | Turn website flows into editable product demo videos |
| [gsap](skills/gsap/SKILL.md) | Implement responsive GSAP motion with clean teardown |
| [remotion-create](skills/remotion-create/SKILL.md) | Build editable React videos from a brief and assets |
| [remotion-best-practices](skills/remotion-best-practices/SKILL.md) | Audit deterministic playback and React video performance |
| [remotion-captions](skills/remotion-captions/SKILL.md) | Sync multilingual subtitles and word highlights |
| [remotion-render](skills/remotion-render/SKILL.md) | Export and inspect video, audio and still frames |

### Content and documentation

| Skill | Use it to |
| --- | --- |
| [content-strategy](skills/content-strategy/SKILL.md) | Plan sustainable content around measurable goals |
| [storytelling](skills/storytelling/SKILL.md) | Shape real experiences into memorable narratives |
| [viral-hooks](skills/viral-hooks/SKILL.md) | Write and test honest hooks for short videos |
| [video-scriptwriting](skills/video-scriptwriting/SKILL.md) | Plan timed narration, shots and on-screen text |
| [social-content](skills/social-content/SKILL.md) | Adapt ideas into platform-native social posts |
| [copywriting](skills/copywriting/SKILL.md) | Write clear product and conversion copy from evidence |
| [github-readme](skills/github-readme/SKILL.md) | Create accurate, navigable GitHub project documentation |

---

Maintained by [Daronely](https://github.com/Daronely) · [Report an issue](https://github.com/Daronely/Jar-BSkills/issues)
