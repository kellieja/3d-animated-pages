# Third-party skills: provenance

Copied verbatim (byte-identical, no edits) from **Moh4696/open-3d-skills** at commit **abb53d2** (2026-11-30), MIT license (kept next to this file).

- `.claude/skills/<name>/` ← `skills/<name>/` for: alpha-cutout, cursor-rig, exploded-view, frame-capture, motion-assets, render-reel, scroll-film, site-check, threejs-scene
- `scenes/starter/` ← `skills/threejs-scene/assets/starter/`

## Audit at this commit (2026-12-18)

- No hooks, no plugin manifest installed, no hidden or bidi Unicode in any text file.
- Nothing in the SKILL.md files tells Claude to conceal actions or override the user.
- Network: pages load three.js r169 (pinned) from cdn.jsdelivr.net; `scroll-film.js` and `cursor-rig/rig.js` fetch their own local clips and data. No other outbound calls.
- Local servers (`site-check`/`frame-capture` `serve.py`) bind 127.0.0.1 by default.
- Scripts run ffmpeg/ffprobe and Playwright locally via `subprocess`; nothing installs itself. The SKILL.md files list `pip install` steps for you to run.
- Not used: the upstream `install.sh` (its `curl | bash` path tracks the unpinned main branch).

## Updating

Clone upstream at a new commit, diff against these folders, re-run the audit, then update this file.
