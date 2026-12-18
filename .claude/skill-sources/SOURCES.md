# Third-party skills: provenance

Copied verbatim (byte-identical, no edits) from **Moh4696/open-3d-skills** at commit **abb53d2** (2026-11-30), MIT license (kept next to this file).

- `.claude/skills/<name>/` ← `skills/<name>/` for: alpha-cutout, cursor-rig, exploded-view, frame-capture, motion-assets, render-reel, scroll-film, site-check, threejs-scene
- `scenes/starter/` ← `skills/threejs-scene/assets/starter/`

Also copied verbatim from **coreyhaines31/marketingskills** at commit **90606af** (2026-12-17), MIT license (`marketingskills.LICENSE`):

- `.claude/skills/<name>/` ← `skills/<name>/` for: ai-seo, seo-audit, schema

## Audit at these commits (2026-12-18)

- No hooks, no plugin manifest installed, no hidden or bidi Unicode in any text file.
- Nothing in the SKILL.md files tells Claude to conceal actions or override the user.
- Network: pages load three.js r169 (pinned) from cdn.jsdelivr.net; `scroll-film.js` and `cursor-rig/rig.js` fetch their own local clips and data. No other outbound calls.
- Local servers (`site-check`/`frame-capture` `serve.py`) bind 127.0.0.1 by default.
- Scripts run ffmpeg/ffprobe and Playwright locally via `subprocess`; nothing installs itself. The SKILL.md files list `pip install` steps for you to run.
- Not used: the upstream `install.sh` (its `curl | bash` path tracks the unpinned main branch).

### marketingskills (ai-seo, seo-audit, schema)

- No hooks, no hidden or bidi Unicode. Each skill tells Claude to treat fetched pages as untrusted data.
- The only script, `ai-seo/scripts/check-ai-crawlers.mjs`, fetches the target site's robots.txt and, with `--probe`, one sample URL using AI crawler user agents. Nothing else is contacted.
- `seo-audit` lists third-party tools, including the maintainer's own (Magister), which the skill says to disclose. Expect paid-tool suggestions.
- References to skills not copied (link-building, programmatic-seo, site-architecture, cro, analytics) are advisory only.

## Updating

Clone upstream at a new commit, diff against these folders, re-run the audit, then update this file.
