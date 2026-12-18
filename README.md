# 3d-animated-pages

3D and animated web pages built with three.js and Claude Code.

## What's here

| Path | What it is |
|---|---|
| `scenes/starter/` | A working three.js scene (a round pavilion on a lawn) with sky, soft shadows, ambient occlusion, bloom, light presets and camera vantages. Copy it to start a new page. |
| `scenes/pavilion/` | The first finished page built from the starter: the same pavilion with a crawlable text layer (h1, definition, measured facts), subject title and description, Open Graph image, `WebPage` JSON-LD, and a layout that keeps the text readable on desktop and phones. |
| `.claude/skills/` | Twelve Claude Code skills: nine for 3D and animated sites, three for search visibility (see below). Claude picks them up automatically in this repo. |
| `docs/` | Notes and audits, including the SEO audit of the starter. |
| `.claude/skill-sources/` | Where the skills came from, the audit notes and their license. |

## Run the starter

```bash
python3 .claude/skills/site-check/scripts/serve.py scenes/starter --port 8000
# open http://127.0.0.1:8000/
```

Any static server works for the scene itself (ES modules need `http://`, not `file://`). Use `serve.py` once a page has video: it answers Range requests, which `python3 -m http.server` doesn't.

Try the URL options: `?view=front|corner|low|aerial`, `?light=morning|golden|night`, `?quality=high|balanced|fast`.

three.js r169 loads from cdn.jsdelivr.net through the import map in `index.html`.

## Start a new page

```bash
cp -r scenes/starter scenes/my-page
```

Then ask Claude for what you want, for example:

- "Build a 3D hero of a lighthouse at golden hour in scenes/my-page"
- "Make a scroll-scrubbed product film for this clip"
- "Turn this product into an exploded view as you scroll"
- "Check scenes/my-page on a phone and report frame time"

## The skills

| Skill | Use it for |
|---|---|
| `threejs-scene` | Real-time 3D sites from code: buildings, products, landscapes, lighting, 60 fps |
| `scroll-film` | Apple-style pages where video plays as you scroll |
| `exploded-view` | A product that comes apart into its parts on scroll |
| `cursor-rig` | A subject that follows the cursor |
| `alpha-cutout` | Transparent video subjects |
| `motion-assets` | Preparing generated clips for these effects |
| `site-check` | Frame time, draw calls and screenshots across devices |
| `frame-capture` | Frame-exact recording of a page |
| `render-reel` | Render-pass product reels |
| `seo-audit` | Technical, on-page and content SEO audits |
| `ai-seo` | Getting pages found and quoted by AI search (AEO/GEO), AI crawler access |
| `schema` | JSON-LD structured data that matches the page |

### Search visibility

Search engines and AI crawlers can't read what's drawn in the canvas. Every page needs real HTML text alongside the scene. See `docs/seo-audit-starter.md` for the audit of the starter and the checklist.

### Tools some skills need

Only `threejs-scene` works with nothing extra installed. For the others:

```bash
pip install -r requirements-skills.txt
python3 -m playwright install chromium webkit
# and ffmpeg: brew install ffmpeg  /  sudo apt install ffmpeg
```
