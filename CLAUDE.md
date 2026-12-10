# Long-form science videos (16:9, 10–15 min)

When the user asks for a long video (or a sample of one), use the **`longform-video` skill**
(`.claude/skills/longform-video/SKILL.md`): AI line-art + stock video + motion graphics, renderer `longform/make_long.py`,
stock search `longform/stock.py`, motion cards in `longform/motion/`, one folder per video (`longform/<slug>/`).
Keep `longform/variety-log.md` updated (anti-template rules). When the user corrects something, add a row to the
skill's feedback table.

Shared helpers copied from the reels project live in `reels/` (`make_reel.py`, `fonts.py`, `tts.py`, `polli.py`,
`audio/sfx/`, `audio/music/`). Never write API keys into files, commits or logs (`tts.py` reads `GEMINI_API_KEYS`
from the environment).
