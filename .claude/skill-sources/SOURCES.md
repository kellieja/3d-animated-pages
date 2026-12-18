# Third-party skills: provenance

Copied verbatim (byte-identical, no edits) from **Moh4696/open-3d-skills** at commit **abb53d2** (2026-11-30), MIT license (kept next to this file).

- `.claude/skills/<name>/` ← `skills/<name>/` for: alpha-cutout, cursor-rig, exploded-view, frame-capture, motion-assets, render-reel, scroll-film, site-check, threejs-scene
- `scenes/starter/` ← `skills/threejs-scene/assets/starter/`

Also copied verbatim from **coreyhaines31/marketingskills** at commit **90606af** (2026-12-17), MIT license (`marketingskills.LICENSE`):

- `.claude/skills/<name>/` ← `skills/<name>/` for: ai-seo, seo-audit, schema, copywriting, copy-editing, social, cro, site-architecture, analytics, conversion-tracking, ab-testing, launch, emails, ad-creative, programmatic-seo

Also copied verbatim from **vargHQ/skills** at commit **75f4575** (2026-12-17), MIT license (`varg-skills.LICENSE`):

- `.claude/skills/<name>/` ← `<name>/` for: varg-ai, ai-ugc-ad-video, varg-consistent-characters, character-passport, varg-character-design, varg-video-editing, short-form-ffmpeg-cookbook, product-video-hooks, varg-ad-variants, ad-creative-testing, ai-ad-compliance-check

And from **black-forest-labs/skills** at commit **8907d51** (2026-08-26), MIT license (`bfl-skills.LICENSE`):

- `.claude/skills/<name>/` ← `skills/<name>/` for: bfl-api, flux-3-archival-formats, flux-3-audio-dialogue, flux-3-cinematic-inserts, flux-3-generate, flux-3-keyframes-continuation, flux-3-product-ads, flux-3-prompt-doctor, flux-3-video, flux-image-best-practices

And from **gitroomhq/postiz-agent** at commit **1a6b7c2** (2026-12-18), AGPL-3.0 license (`postiz-agent.LICENSE`):

- `.claude/skills/postiz/` ← `skills/postiz/` (identical to the repo's root `SKILL.md`)

And from **anthropics/skills** at commit **c82f95b** (2026-12-04), Apache-2.0 (each skill keeps its own `LICENSE.txt`):

- `.claude/skills/<name>/` ← `skills/<name>/` for: frontend-design, webapp-testing, skill-creator

## Audit at these commits (2026-12-18) (2026-12-18)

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

### vargHQ/skills (UGC, consistent characters, video editing)

- No hooks, no hidden or bidi Unicode. No instructions to conceal actions or override the user.
- Generation is **paid** (varg.ai credits). The skills tell Claude to quote the cost in dollars and wait for a yes before spending.
- Network: `api.varg.ai` / `mcp.varg.ai` only, using `VARG_API_KEY` from the environment or `~/.varg/credentials`. `varg-ai/scripts/setup.sh` and `setup.ts` check the key and balance and print setup steps; they install nothing.
- Sign-in uses `npx -y @vargai/mcp login`, which runs varg's npm package. Use an API key in `.env` if you'd rather not.
- Local scripts: `varg-ad-variants/scripts/hook-swap.mjs` and `character-passport/scripts/*.py` run ffmpeg/ffprobe or Pillow/OpenCV on your files. The optional `character-passport/code/*_space.py` sends an image to public Hugging Face Spaces (Hunyuan3D-2, TRELLIS.2) to make a 3D model.
- `character-passport/scripts/face_check.py` uses InsightFace's buffalo_l model, which is licensed for non-commercial research only. The script says to swap in AuraFace (Apache 2.0) for commercial work.
- `ai-ugc-ad-video` refuses AI first-person testimonials and before/after claims (FTC rule) and TikTok Shop presenters.
- References to skills not copied (tiktok-shop-video, video-script, varg-previz, media-download and others) are advisory only.

### black-forest-labs/skills (FLUX)

- Official skills from the model maker. No hooks, no hidden Unicode.
- Network: `api.bfl.ai` (and its regional hosts) with your own key in an `x-key` header. The `references/code-examples` files are examples to copy, not run automatically. Generation is paid.
- Not copied: the repo's `packages/build` tooling.

### gitroomhq/postiz-agent (social posting)

- One SKILL.md, no scripts, no hooks, no hidden Unicode. No instructions to conceal actions or override the user.
- It drives the `postiz` CLI (`npm install -g postiz`), which talks to `api.postiz.com` or to your own server via `POSTIZ_API_URL`, using `POSTIZ_API_KEY` or an OAuth login saved in `~/.postiz/credentials.json`.
- The skill itself doesn't require approval before publishing. `CLAUDE.md` adds that rule: draft first, publish or schedule only after an explicit yes.

### marketingskills (second batch, same commit 90606af)

- No hooks, no hidden Unicode, no instructions to conceal actions.
- Scripts (`cro/scripts/screen-counts.mjs`, `conversion-tracking/scripts/*.py`) make no network calls. The `conversion-tracking/assets/snippets/*.js` files are tracking snippets for you to paste into a site; nothing runs them.
- `social` drafts posts and leaves publishing to you. Publishing goes through `postiz` under the approval rule in `CLAUDE.md`.
- `ad-creative` lists paid generation and voice services as options. Using any of them needs your own account.

### anthropics/skills (frontend-design, webapp-testing, skill-creator)

- Official Anthropic skills. No hooks, no hidden Unicode.
- `webapp-testing/scripts/with_server.py` starts the command you give it (your local server) and waits for its port on localhost. The examples drive Playwright locally.
- `skill-creator` scripts run evaluations locally through the `claude` CLI; its review page loads fonts and SheetJS from public CDNs.

## Updating

Clone upstream at a new commit, diff against these folders, re-run the audit, then update this file.
