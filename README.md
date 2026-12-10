# content-creation-yt-long-science

Pipeline for 16:9 long-form "What if" science videos (10–15 min): script chapters → Gemini voice → AI line-art,
stock video and HyperFrames/Remotion motion cards → `longform/make_long.py` render.

- Skill / full workflow: `.claude/skills/longform-video/SKILL.md`
- Renderer: `longform/make_long.py` · stock search: `longform/stock.py` · motion cards: `longform/motion/`
- Past projects (scripts, build files, thumbnails, metadata): `longform/<slug>/`
- Shared helpers from the reels project: `reels/`

Generated media (images, voice takes, renders) is not committed; rebuild it with each project's `build.py`.
