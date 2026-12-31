# 3D Rose Bouquet

A single-file, zero-dependency HTML5 Canvas 2D animation that renders a slowly spinning 3D bouquet of **12 glowing red roses** crafted entirely from the letters of a customizable name (`REN` by default).

**[Live Demo →](https://elango74.github.io/Dig-flower/)**

## Features

- **Single HTML file, no libraries** — works completely offline in any desktop or mobile browser.
- **12-rose 3D dome** — arranged with a front-facing focal bloom, crown rose, upper-mid ring, and outer ring with clear separation between flowers.
- **Golden-angle petal geometry** — each rose uses **24 curved petals** rotated by **137.5°**, progressing from small, upright, inward-cupped inner bud petals to larger, wider, reflexed outer petals with bright rim edges and deep velvet crevices.
- **Full bouquet details** — pointed dark-emerald diamond leaves with chevron veins, a vertically pleated golden paper wrap converging into a silky crimson waist ribbon and compact bow, a smoky fading bronze bell skirt, and gently tumbling falling petals.
- **Depth-buffered occlusion & shading** — a fine screen-space Z-buffer hides back letters cleanly while shading points by both surface lighting and camera depth.
- **Phone-friendly performance** — zero `shadowBlur` calls inside the animation loop; all glowing glyphs are pre-rendered once into an offscreen sprite atlas, with lighter geometry sampling automatically selected on compact screens (`< 680px`) and DPR capped at `2`.
- **Interactive controls** — slow turntable auto-spin, drag to orbit, scroll/pinch to zoom, plus bottom `Pause / Spin` and `Reset` controls.

## Customization

Open [`index.html`](index.html) and edit the two constants near the top of the `<script>` tag:

```js
const NAME = "REN";
const HUE  = 350;
```

- **`NAME`** — any word or name (only its letters are rendered across the roses, leaves, wrap, ribbon, and falling petals).
- **`HUE`** — base HSL hue (`0–360`) for the roses and matching ribbon (`350` = crimson rose, `210` = blue, `290` = violet, `30` = peach/amber).

## Run Locally

Just double-click `index.html` to open it in any browser, or serve the folder locally:

```bash
# Python
python -m http.server 8000
```

Then visit `http://localhost:8000`.

## Live Deployment

Hosted via **GitHub Pages** from the `main` branch (`/` root):

**https://elango74.github.io/Dig-flower/**

To deploy your own fork:
1. Go to **Settings → Pages** in your forked repository.
2. Under **Build and deployment**, select **Deploy from a branch**, pick `main` and `/ (root)`, then click **Save**.
3. Your live bouquet URL will be published at `https://<username>.github.io/<repo-name>/`.
