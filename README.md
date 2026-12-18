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

### Design, copy and testing

| Skill | Use it for |
|---|---|
| `frontend-design` | Distinctive, intentional design for the HTML around each scene |
| `webapp-testing` | Playwright tests that click through a page and check for errors |
| `copywriting`, `copy-editing` | Writing and tightening page text (the text layer crawlers read) |
| `cro` | Getting a page to convert |
| `site-architecture` | Planning pages, navigation and internal links as the site grows |
| `programmatic-seo` | Many pages from one template and a data set |

### Launch, measurement and growth

| Skill | Use it for |
|---|---|
| `launch` | Planning a launch and checking readiness |
| `analytics`, `conversion-tracking` | Setting up and auditing analytics and ad conversion tracking |
| `ab-testing` | Planning A/B tests and reading the results |
| `emails` | Automated email sequences |
| `ad-creative` | Ad hooks, headlines and angles; which to run and which to cut |
| `social` | Writing organic posts for each platform (publish them with `postiz`) |
| `skill-creator` | Making and testing your own skills |
| `pricing`, `offers`, `lead-magnets` | Pricing pages, offers, and free resources that collect emails |
| `signup`, `popups` | Sign-up flows and popups that convert without annoying people |
| `competitors`, `customer-research`, `product-marketing`, `marketing-psychology` | Knowing the market, the customer and the message |
| `link-building` | Earning links to the site (the SEO audit refers to it) |

### Animation, brand and art

| Skill | Use it for |
|---|---|
| `gsap-web`, `page-transition-animation`, `micro-interaction` | GSAP timelines and scroll effects, page transitions, small UI motion |
| `svg-animation`, `lottie-animation`, `ascii-animation`, `glassmorphism` | SVG, Lottie, ASCII and glass effects |
| `60fps-animation`, `accessible-animation` | Smooth frame rates, and motion that respects reduced-motion settings |
| `brand-identity` | Logo, typography and color as one system, with a brand kit |
| `algorithmic-art`, `canvas-design` | Generative art and poster-style graphics in code |

### Video with code (Remotion)

`remotion-create`, `remotion-render`, `remotion-best-practices`, `remotion-captions`, `remotion-studio` and nine more. These make videos from React code and render them on your machine, with no per-video credits. Remotion is free for individuals and organizations of up to 3 people; larger companies need a license. Installed with `npx skills add` (see `skills-lock.json`).

### Engineering

`test-driven-development`, `systematic-debugging`, `verification-before-completion`, `security-and-hardening`: write the test first, find root causes, prove it works before calling it done, and harden anything that takes input.

### Characters, UGC and generated video (paid services)

These call paid generation APIs: varg.ai for the varg skills, bfl.ai for FLUX. Claude quotes the cost and waits for your yes before spending.

| Skill | Use it for |
|---|---|
| `varg-character-design` | Designing a character: look, outfit, reference sheet |
| `character-passport` | Locking a character's identity (face, voice, proportions) so every shot matches; face and voice checks |
| `varg-consistent-characters` | Keeping the same character across many shots and scenes |
| `ai-ugc-ad-video` | AI UGC ads: an AI creator holding and talking about your real product |
| `product-video-hooks` | Opening hooks for product videos |
| `varg-ad-variants` | Many variants of one ad (swapped hooks, text) |
| `ad-creative-testing` | Planning which variants to test |
| `ai-ad-compliance-check` | Checking an ad against platform and FTC rules before it runs |
| `varg-video-editing`, `short-form-ffmpeg-cookbook` | Cutting, captioning and finishing short-form video |
| `varg-ai` | The varg connection the skills above use: setup, rendering, models, pricing |
| `flux-3-generate`, `flux-image-best-practices`, `flux-3-prompt-doctor` | FLUX images and better prompts |
| `flux-3-video`, `flux-3-keyframes-continuation`, `flux-3-cinematic-inserts` | FLUX video, continuing a shot from keyframes, inserts |
| `flux-3-product-ads`, `flux-3-audio-dialogue`, `flux-3-archival-formats` | Product ads, dialogue audio, archival looks |
| `bfl-api` | The FLUX API itself |

### Social posting

| Skill | Use it for |
|---|---|
| `postiz` | Scheduling and publishing posts (X, LinkedIn, Instagram, Facebook, TikTok, YouTube, Threads, Bluesky, Pinterest, Reddit and more) through Postiz |

Postiz is open source: run it yourself for free or use postiz.com (paid). Install the CLI with `npm install -g postiz` and set `POSTIZ_API_KEY` (plus `POSTIZ_API_URL` if you host it yourself). Write the posts with your usual writing skills; Postiz publishes them. Nothing goes out without your yes.

To use the generation skills, put your keys in `.env` (it's in `.gitignore`): `VARG_API_KEY` from varg.ai/dashboard/api, and your BFL key from dashboard.bfl.ai.

### Search visibility

Search engines and AI crawlers can't read what's drawn in the canvas. Every page needs real HTML text alongside the scene. See `docs/seo-audit-starter.md` for the audit of the starter and the checklist.

### Tools some skills need

Only `threejs-scene` works with nothing extra installed. For the others:

```bash
pip install -r requirements-skills.txt
python3 -m playwright install chromium webkit
# and ffmpeg: brew install ffmpeg  /  sudo apt install ffmpeg
```
