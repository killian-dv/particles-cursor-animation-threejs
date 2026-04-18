# Particles Cursor Displacement — Three.js Journey

Quick recap of the **Particles Cursor Animation** lesson from [Three.js Journey](https://threejs-journey.com/) by Bruno Simon.

This project builds an interactive particle image in Three.js where the mouse paints a dynamic displacement map on a hidden 2D canvas. That canvas is uploaded as a GPU texture and used in a custom vertex shader to push particles away from the cursor with per-particle randomness.

## What this project covers

- Creating a particle grid from a subdivided plane with `THREE.Points` and `ShaderMaterial`.
- Removing triangle-oriented attributes (`index`, `normal`) to focus on point rendering only.
- Adding custom geometry attributes (`aIntersities`, `aAngle`) to control each particle's displacement strength and direction.
- Sampling an image texture in the vertex shader (`uPictureTexture`) to drive both particle size and brightness.
- Creating a live displacement texture with a small HTML canvas and `THREE.CanvasTexture`.
- Converting pointer movement to UV coordinates with a `Raycaster` and an invisible interaction plane.
- Drawing glow stamps in 2D (`globalCompositeOperation = "lighten"`) and using cursor speed to modulate brush alpha.
- Applying displacement in GLSL with a sampled map (`uDisplacementTexture`) and smoothing it via `smoothstep`.
- Rendering circular point sprites in the fragment shader using `gl_PointCoord` + `discard`.
- Keeping visual output consistent with Three.js post-fragment includes (`tonemapping_fragment`, `colorspace_fragment`).

## Tech stack

- **Three.js**
- **TypeScript**
- **Vite**
- **GLSL shaders** with:
  - `src/shaders/particles/vertex.glsl`
  - `src/shaders/particles/fragment.glsl`
- **OrbitControls**
- **Canvas 2D API** (for the dynamic displacement map)

## What I learned

### 1) GPU interaction becomes easier with a CPU-generated texture

A lightweight 2D canvas can act as an interaction buffer: draw on it in JavaScript, upload it each frame, and let shaders do the heavy animation work.

### 2) Raycasting is a clean bridge between mouse space and shader UV space

Using an invisible plane + `Raycaster` gives robust UV coordinates, which is much cleaner than guessing normalized cursor coordinates directly inside the shader.

### 3) Custom buffer attributes are powerful for per-particle variation

Passing random angle and intensity attributes makes every particle react differently while keeping one shared shader and one draw call.

### 4) `smoothstep` helps turn noisy input into controllable motion

Raw displacement texture values can feel harsh; remapping with `smoothstep` creates softer and more art-directable behavior.

### 5) Point sprite shaping in the fragment shader is simple and effective

Using `gl_PointCoord` with a radial distance check is enough to turn square points into clean circles without extra geometry.

### 6) Interaction feel comes from small details

Brush fade-out, additive-like blending (`lighten`), and speed-based alpha are small tricks that greatly improve responsiveness and visual quality.

## Run the project

```bash
npm install
npm run dev
```

## Credits

Part of the **Three.js Journey** course by Bruno Simon.
