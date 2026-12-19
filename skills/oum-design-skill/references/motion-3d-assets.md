# Motion, 3D, Apple look, assets and gradients

Read this when something must move, render in 3D, look like Apple, or needs art and textures.

## Motion guide: pick one tool per effect

| The effect is… | Use |
|---|---|
| UI motion in React: hover, fade-up on enter, tab and page transitions | **Framer Motion** (`motion.div`, `whileInView`, `layoutId`, `AnimatePresence`) |
| Scroll-driven scenes in React (pinned stage, values tied to scroll) | **Framer Motion**: sticky stage → scroll progress → `useSpring` → `useTransform` → `style` |
| Long cinematic timelines, non-React sites, SVG morphs, text splitting | **GSAP + ScrollTrigger** (in React via `@gsap/react` `useGSAP` with refs) |
| Thousands of particles, 3D, shaders, physics | **Three.js / React Three Fiber** (see the 3D guide) |
| Simple hovers and one-shot reveals | **Plain CSS** transitions + `IntersectionObserver` |

Rules: don't add GSAP to a Framer Motion project (or the reverse) without a
reason. Any scroll animation follows **sticky stage → progress 0–1 → map to
values → apply as styles**. Pause animation and video when off screen.

## 3D guide: Three.js, React Three Fiber, shaders

Use it only when the effect needs the GPU. For a ready-made shader background,
try a gradient tool first.

**How rendering works.** JavaScript describes the scene; Three.js turns it
into GPU commands and shader code; the browser compiles the shaders once and
reuses them every frame. `WebGLRenderer` is the default and works everywhere;
`WebGPURenderer` is newer and falls back to WebGL.

**Shader types:** *vertex* places each corner, the GPU fills in the pixels
inside each triangle, *fragment* colours each pixel, *compute* crunches data
(real on WebGPU, emulated on WebGL by rendering into textures).

**Where shader code comes from, cheapest first:**
1. Built-in materials (`MeshStandardMaterial`, `PointsMaterial`…): no shader code.
2. `onBeforeCompile`: patch a built-in material.
3. `ShaderMaterial` / `RawShaderMaterial`: your own GLSL in `.glsl` files (`?raw` imports).
4. **TSL**: shaders written in JavaScript, compiled to WGSL or GLSL.

```js
import * as THREE from "three/webgpu";
import { Fn, uv, time, sin, mix, color } from "three/tsl";

const material = new THREE.MeshBasicNodeMaterial();
material.colorNode = Fn(() => {
  const t = sin(time.add(uv().x.mul(3))).mul(0.5).add(0.5); // 0..1 wave over time
  return mix(color("#1d1e22"), color("#a4a6ab"), t);        // graphite → silver
})();
const renderer = new THREE.WebGPURenderer(); // falls back to WebGL
```

TSL and WebGPU APIs change often: check current docs before writing them.

**Particles at scale:** store each particle's position and velocity in float
textures and update them with shaders every frame (ping-pong), or use TSL
compute on WebGPU. Plain JavaScript on a 2D canvas tops out near 20,000
particles at 60 fps; the GPU handles about a million.

**Always:** pause the render loop off screen and when the tab is hidden; cap
pixel ratio (`dpr={[1, 2]}`); use fewer particles on phones; dispose GPU
resources on unmount; show a still image for reduced motion or no WebGL;
match uniform and attribute names exactly between JS and GLSL (a typo
silently gives 0).

## Apple guide: Apple look and Liquid Glass

Apple's habits: one idea per screen, big confident type, generous space, real
product imagery, motion that explains rather than decorates.

| Liquid Glass level | How | Use for |
|---|---|---|
| Frosted glass (default) | Translucent fill, `backdrop-filter: blur(20–30px) saturate(150%)`, 1px light edge, brighter top highlight, soft shadow | Navbars, cards, menus |
| True refraction | SVG `feDisplacementMap` (Chromium only) or a GLSL refraction shader | One hero moment, never every surface |

Keep text on glass readable and give a solid fallback where `backdrop-filter`
or WebGL is missing.

## Asset guide: free art, 3D and textures

Use the project's own media first. Check each asset's licence before
shipping and credit it where required. Never present a stock asset as the
client's own product.

| Need | Source | Plugs in with |
|---|---|---|
| 3D scene | Spline | `@splinetool/react-spline` or iframe |
| WebGL effect (distortion, glow, liquid) | Unicorn Studio | Its embed script, lazy-loaded |
| Animated illustration, icon, loader | LottieFiles | `@lottiefiles/dotlottie-react` |
| Textures, PBR materials, HDRIs, 3D models | Poly Haven, ambientCG (CC0) | Three.js / React Three Fiber textures |
| Shader ideas | Shadertoy | Study only; most code there is non-commercial |

## Gradient guide

| You want | Use | Needs |
|---|---|---|
| A gradient **video** (pick colours, noise, speed; export MP4 or 4K stills) | Gradient maker at gradients.juangarcia.ch | none; no licence stated, confirm use rights |
| A **live, coded** flowing gradient | ShaderGradient (`@shadergradient/react`) or Paper Shaders (`@paper-design/shaders-react`) | none (npm) |
| A ready WebGL gradient for a hero | AnimatedWebs Gradient Studio | **sign-in** |
| A slow colour drift | Plain CSS (`@property` + animated radial or conic gradients) | none |

A video gives exactly what was designed with no runtime code; live code stays
sharp at any size and can react to the mouse or scroll.
