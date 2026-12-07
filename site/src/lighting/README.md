# Lighting: the night

`site/src/lighting/` supplies the sky, moonlight, fill, height fog, reflection probes, tone mapping, bloom, warm lights at `light_` empties, and snow.

```js
import { createLighting } from './lighting/index.js';

const lighting = createLighting({ scene, renderer, camera, lite });
lighting.placeLights(market.lightSpots, { focus, reserved });
// every frame
lighting.update(dt, t);
lighting.composer.render(dt);
// weather toggle & teardown
lighting.setSnow(true);
lighting.dispose();
```

## Module map

- `settings.js` — single source of truth for every tuned value (`NIGHT` and `PROFILES.full` / `PROFILES.lite`) with inline rationale. Shader/profile perf caps are enforced by `site/tests/unit.mjs`.
- `index.js` — orchestrates `EffectComposer` (`RenderPass` → half-res `ScaledBloomPass` → `GradePass` → bright-pixel-preserving `FXAAShader`), progressive 1-face-per-frame environment & local reflection probe capture, adaptive quality stepping, and `focusPlace(id)` light borrowing.
- `shading.js` — shader-chunk patches shared across lit materials: direct-light roughness floor ("light size"), local diffuse glows (`lightingGlow` uniform array), baked AO on glows/short lamps, unshadowed interior clip boxes, moon rim on dark cloth, figure highlight shoulder, and Vogel-disk point-shadow taps.
- `grade.js` — AgX tone mapping with Blender's Punchy look (`punch = 0.35`), sRGB encoding, vignette, and animated triangular grain/dither.
- `lights.js` — maps `light_` empties to point/spot lights within budget, ground pools, sign lamps, and emissive tuning (`bulb_warm`, `bulb_cold`, `window_warm`).
- `env.js` — synthetic startup night environment plus progressive cubemap → PMREM capture for global reflections and local stall probes.
- `sky.js`, `fog.js`, `snow.js` — procedural night sky dome, exponential height fog, and multi-layer GPU snowfall.

## Irreducible look decisions

1. **AgX + partial Punchy look (not ACES):** matches the Blender Cycles preview renders, desaturates intense warm bulbs toward a cream-white core instead of orange blobs, and preserves deep-blue shadow detail.
2. **FXAA over MSAA on half-float targets:** multisampled half-float ping-pong targets cost 10–15× frame time on Apple M-series GPUs. `FXAAShader` preserves lone bright pixels so distant fairy-bulb strings don't get smoothed away.
3. **Static interior shadows + progressive probes:** stall interiors use static cubemap shadows (never re-rendered per frame); global env and local reflection probes capture 1 cube face per frame so startup stays smooth.
4. **URL overrides for profiling:** `?lighting=key:value,...` overrides `PROFILES` fields at runtime (e.g. `?lighting=shadows:0,glows:12`); `?lighting-adaptive=0` freezes adaptive stepping.
