# 3d-animated-pages

- New pages go in `scenes/<name>/`, copied from `scenes/starter/`. Keep `env.js`, `kit.js` and `main.js`; replace `scene.js`.
- Use the skills in `.claude/skills/`: `threejs-scene` for 3D scenes, `scroll-film`/`exploded-view`/`cursor-rig` for scroll and cursor effects, `site-check` before calling a page done.
- Serve pages with `.claude/skills/site-check/scripts/serve.py`, not `python3 -m http.server`, whenever they contain video.
- Don't edit files under `.claude/skills/`: they are vendored copies. To update them, follow `.claude/skill-sources/SOURCES.md`.
