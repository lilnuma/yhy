# NAHOM INDUSTRIES — 3D SCROLL JOURNEY
## Complete Technical Specification v1.0
### Build-Ready Blueprint | Three.js + GSAP + Web Audio API

---

## 1. ARCHITECTURE & STACK

| Layer | Technology | Version | Purpose |
|-------|-----------|---------|---------|
| Renderer | Three.js | r160+ | WebGL 3D engine |
| Animation | GSAP | 3.12+ | ScrollTrigger, timelines, tweens |
| State | Zustand | 4.5+ | Global scene state (lightweight) |
| Bundler | Vite | 5.0+ | Dev server, tree-shaking, asset handling |
| Styling | TailwindCSS | 3.4+ | UI overlays, responsive utilities |
| Audio | Web Audio API | Native | Spatial audio, synthesis, SFX |
| Post-Processing | Three/postprocessing | 6.29+ | EffectsPass, ShaderPass |
| Fonts | Google Fonts | — | Inter (UI), Space Grotesk (Headings) |

### 1.1 File Structure

```
/src
  /assets
    /models
      satellite_exterior.glb        (≤12,000 tris)
      satellite_interior.glb        (≤3,000 tris)
      ground_sensor.glb             (≤2,500 tris)
      hay_bale.glb                  (≤4,000 tris)
      terrain_hills.glb             (≤8,000 tris, LOD0)
      terrain_hills_lod1.glb        (≤3,000 tris)
      terrain_flat.glb              (≤2,000 tris)
      crop_stalk.glb                (≤24 tris, instanced)
    /textures
      earth_diffuse_4k.webp          (4096×2048, WebP, ≤800KB)
      earth_normal_2k.webp           (2048×1024, WebP, ≤400KB)
      earth_specular_2k.webp         (2048×1024, WebP, ≤200KB)
      earth_clouds_2k.webp           (2048×1024, WebP, ≤300KB)
      terrain_hills_diffuse.webp     (2048×2048, WebP, ≤600KB)
      terrain_hills_normal.webp      (2048×2048, WebP, ≤600KB)
      terrain_flat_diffuse.webp      (2048×2048, WebP, ≤500KB)
      hay_bale_diffuse.webp          (1024×1024, WebP, ≤200KB)
      hay_bale_normal.webp           (1024×1024, WebP, ≤200KB)
      sensor_diffuse.webp            (1024×1024, WebP, ≤150KB)
      sensor_emissive.webp           (1024×1024, WebP, ≤100KB)
      crop_atlas.webp                (512×512, WebP, ≤80KB)
      starfield_hdri.hdr             (2048×1024, RGBE, ≤2MB)
      cloud_sprite.png               (512×512, PNG, ≤100KB)
    /audio
      ambient_space.mp3              (320kbps, loop, ≤3MB)
      ambient_farm.mp3               (320kbps, loop, ≤3MB)
      ambient_interior_tech.mp3      (320kbps, loop, ≤1MB)
      ambient_interior_earth.mp3     (320kbps, loop, ≤1MB)
      sfx_warp_in.mp3                (48kHz, ≤200KB)
      sfx_warp_out.mp3               (48kHz, ≤200KB)
      sfx_hover.mp3                  (48kHz, ≤50KB)
      sfx_rustle.mp3                 (48kHz, ≤100KB)
      sfx_click.mp3                  (48kHz, ≤20KB)
      sfx_typewriter.mp3             (48kHz, ≤50KB)
  /shaders
    /vertex
      windCrops.vert                 (crop displacement)
      atmosphere.vert                (sky/earth shell)
    /fragment
      starfield.frag                 (parallax stars)
      earthAtmosphere.frag           (Fresnel glow)
      warpTransition.frag            (radial blur + chromatic aberration)
      cropLogo.frag                  (logo projection on crops)
      hologram.frag                  (satellite UI decal)
    /includes
      noise.glsl                     (Simplex 3D noise)
      math.glsl                      (common utilities)
  /js
    /core
      App.js                         (entry, init sequence)
      SceneManager.js                (renderer, camera, composer, resize)
      ScrollController.js            (GSAP ScrollTrigger master controller)
      StateManager.js                (Zustand store, scene states)
      AudioManager.js                (Web Audio API master)
      InteractionManager.js          (raycaster, pointer events, touch)
      LoadingManager.js              (asset preload, progress)
    /scenes
      SpaceScene.js                  (Scene 1 + 2: Space + Satellite)
      DescentScene.js                (Scene 3: Atmospheric entry)
      FarmlandScene.js               (Scene 4 + 5: Sensor + Hay Bale)
      ContactFieldScene.js           (Scene 6: Crop logos + finale)
    /objects
      Earth.js
      Satellite.js
      GroundSensor.js
      HayBale.js
      TerrainHills.js
      TerrainFlat.js
      CropField.js
      Starfield.js
      CloudLayer.js
    /ui
      OverlayManager.js              (HTML overlay lifecycle)
      TextReveal.js                  (Typewriter/reactive text)
      CloseButton.js                 (X button component)
      ContactInfo.js                 (Logo-specific contact text)
      LoadingScreen.js               (Preloader UI)
      SkipButton.js                  (Accessibility bypass)
    /utils
      MathUtils.js
      DeviceDetector.js
      PerformanceMonitor.js
  /styles
    main.css                         (Tailwind directives + custom)
  index.html
  vite.config.js
```

---

## 2. GLOBAL CONSTANTS & CONFIGURATION

### 2.1 Scene Dimensions & Units
- **World Scale:** 1 unit = 1 meter
- **Camera Base FOV:** 60° (vertical)
- **Near Plane:** 0.1m
- **Far Plane:** 100,000m (space scenes) / 5,000m (ground scenes)
- **Aspect Ratio Handling:** Camera FOV adjusts dynamically:
  - Ultrawide (>21:9): FOV = 55°
  - Desktop (16:9): FOV = 60°
  - Tablet (4:3): FOV = 65°
  - Mobile (9:19): FOV = 75°

### 2.2 Scroll Configuration
- **Total Scroll Track:** 12,000px virtual height (mapped to 0–1 normalized progress)
- **Pin Durations:**
  - Satellite Stop: 1,200px pinned
  - Sensor Stop: 1,200px pinned
  - Hay Bale Stop: 1,200px pinned
  - Contact Field: 2,400px pinned (allows logo cycling)
- **Scrub Smoothing:** 1.5s lag (GSAP scrub: 1.5)
- **Snap Behavior:** Disabled globally. Only snap within Contact Field to nearest logo center (tolerance 0.15).

### 2.3 Performance Budgets
| Metric | Target | Max | Fallback Action |
|--------|--------|-----|-----------------|
| Draw Calls | ≤80 | 120 | Disable post-processing |
| Triangles | ≤150,000 | 250,000 | Force LOD1 on terrain |
| Texture Memory | ≤64MB | 96MB | Downscale textures 50% |
| JS Heap | ≤128MB | 200MB | Dispose interior scenes when closed |
| Frame Time | ≤16.6ms | 22ms | Reduce crop instance count |
| Load Time | ≤3s | 6s | Show low-res placeholder scene |

### 2.4 Color Palette (Exact Hex)
| Token | Hex | RGB | Usage |
|-------|-----|-----|-------|
| `--space-dark` | #05070A | 5,7,10 | Deep space background |
| `--space-nebula` | #1A0B2E | 26,11,46 | Nebula tint |
| `--earth-blue` | #1E3A5F | 30,58,95 | Earth ocean base |
| `--earth-atmo` | #87CEEB | 135,206,235 | Atmosphere Fresnel |
| `--satellite-white` | #E8EDF2 | 232,237,242 | Satellite body |
| `--satellite-panel` | #0A1628 | 10,22,40 | Solar panel |
| `--led-green` | #00FF88 | 0,255,136 | Sensor LED |
| `--led-amber` | #FFB800 | 255,184,0 | Satellite nav light |
| `--farm-gold` | #D4A843 | 212,168,67 | Hay bale / golden hour |
| `--farm-green` | #4A7C31 | 74,124,49 | Crop base color |
| `--farm-dark` | #2D5016 | 45,80,22 | Crop shadow |
| `--ui-white` | #F5F5F5 | 245,245,245 | Primary text |
| `--ui-glass` | rgba(255,255,255,0.08) | — | Overlay backgrounds |

### 2.5 Typography Scale
| Element | Font | Weight | Size (Desktop) | Size (Mobile) | Line Height | Letter Spacing |
|---------|------|--------|----------------|---------------|-------------|----------------|
| Company Name | Space Grotesk | 700 | 24px | 18px | 1.2 | 0.15em |
| H1 (Overlay Title) | Space Grotesk | 600 | 48px | 28px | 1.1 | -0.02em |
| Body (Overlay Text) | Inter | 400 | 18px | 15px | 1.6 | 0em |
| Contact Info | Inter | 500 | 16px | 14px | 1.4 | 0.05em |
| Close Button | Inter | 400 | 14px | 12px | 1 | 0.1em |

---

## 3. STATE MACHINE

The entire experience is governed by a finite state machine. No two states can be active simultaneously.

```
STATES:
  0: LOADING
  1: IDLE_SPACE          (user can scroll)
  2: TRANSITION_SATELLITE (scroll-locked, camera moving to satellite)
  3: STOP_SATELLITE       (pinned, interactive)
  4: INTERIOR_SATELLITE   (overlay active, scroll-locked)
  5: TRANSITION_DESCENT   (scroll-locked, atmospheric entry)
  6: IDLE_FARMLAND        (user can scroll)
  7: STOP_SENSOR          (pinned, interactive)
  8: INTERIOR_SENSOR      (overlay active, scroll-locked)
  9: TRANSITION_HAY       (scroll-locked, moving to hay bale)
 10: STOP_HAY             (pinned, interactive)
 11: INTERIOR_HAY         (overlay active, scroll-locked)
 12: TRANSITION_FIELD     (scroll-locked, moving to flat field)
 13: CONTACT_FIELD        (pinned, auto-cycling logos)
 14: TRANSITION_RESET     (scroll-locked, fade to black)
 15: RESET_COMPLETE       (instant, jump to state 1)

TRANSITION RULES:
  - Any INTERIOR_* state → Close Button → warp out → corresponding STOP_* state
  - Any TRANSITION_* state → Scroll input ignored (except forced progression on TRANSITION_RESET)
  - From CONTACT_FIELD → scroll past 95% → trigger TRANSITION_RESET
  - RESET_COMPLETE → camera.position.copy(spaceStartPosition) within 1 frame
```

### 3.1 State Manager API (Zustand)
```javascript
interface AppState {
  currentState: number;           // 0-15
  previousState: number;
  scrollProgress: number;         // 0.0 - 1.0
  isTransitioning: boolean;
  isInterior: boolean;
  activeLogoIndex: number;        // 0-3 for contact field
  audioContextReady: boolean;
  performanceMode: 'high' | 'medium' | 'low';

  setState: (state: number) => void;
  setScrollProgress: (p: number) => void;
  setActiveLogo: (idx: number) => void;
  setPerformanceMode: (mode: string) => void;
}
```

---

## 4. CAMERA RIG SPECIFICATION

The camera is a `THREE.PerspectiveCamera` mounted on an invisible `THREE.Group` (the "Rig"). The Rig handles position; the Camera handles local rotation offsets for subtle "handheld" feel.

### 4.1 Camera Path Definitions (CatmullRomCurve3)
All camera movements between major states follow predefined curves. The scroll progress drives a `progress` parameter 0–1 along these curves.

#### Path A: Space Opening → Satellite Approach
```javascript
const pathSpaceToSatellite = new THREE.CatmullRomCurve3([
  new THREE.Vector3(0, 200, 15000),      // Start: deep space
  new THREE.Vector3(50, 180, 12000),     // Earth grows
  new THREE.Vector3(80, 120, 8000),      // Satellite visible
  new THREE.Vector3(100, 80, 5000),      // LEO approach
  new THREE.Vector3(120, 50, 2500),      // Satellite dominant
  new THREE.Vector3(130, 30, 800),       // Near satellite
  new THREE.Vector3(135, 25, 350)       // Stop 1 position
], false, 'catmullrom', 0.5);
```
- **LookAt Target:** Lerp between `earth.position` (start) and `satelliteMesh.position` (end)
- **Duration:** Scroll 0% → 18%
- **FOV Animation:** 60° → 45° (dolly zoom effect)

#### Path B: Satellite → Descent → Sensor
```javascript
const pathSatelliteToSensor = new THREE.CatmullRomCurve3([
  new THREE.Vector3(135, 25, 350),      // Satellite stop
  new THREE.Vector3(130, 20, 200),       // Break away
  new THREE.Vector3(100, 10, 50),        // Atmosphere edge
  new THREE.Vector3(80, -50, -100),      // Cloud entry
  new THREE.Vector3(60, -200, -300),     // Through clouds
  new THREE.Vector3(40, -400, -500),     // Farmland visible
  new THREE.Vector3(20, -450, -550),     // Approach hill
  new THREE.Vector3(10, -455, -560),    // Ground sensor stop
  new THREE.Vector3(5, -456, -562)      // Final framing
], false, 'catmullrom', 0.5);
```
- **LookAt Target:** Lerp from `satelliteMesh.position` to `groundSensor.position`
- **Duration:** Scroll 22% → 42%
- **FOV Animation:** 45° → 55°

#### Path C: Sensor → Hay Bale
```javascript
const pathSensorToHay = new THREE.CatmullRomCurve3([
  new THREE.Vector3(5, -456, -562),     // Sensor stop
  new THREE.Vector3(15, -455, -570),    // Rise slightly
  new THREE.Vector3(35, -450, -590),     // Over hill crest
  new THREE.Vector3(55, -445, -610),    // Down slope
  new THREE.Vector3(75, -440, -630),    // Hay bale visible
  new THREE.Vector3(85, -438, -640),    // Approach
  new THREE.Vector3(90, -437.5, -645)   // Hay bale stop
], false, 'catmullrom', 0.5);
```
- **Duration:** Scroll 46% → 62%

#### Path D: Hay Bale → Contact Field
```javascript
const pathHayToField = new THREE.CatmullRomCurve3([
  new THREE.Vector3(90, -437.5, -645),   // Hay bale stop
  new THREE.Vector3(100, -437, -660),    // Through farm
  new THREE.Vector3(120, -436, -700),    // Over next hill
  new THREE.Vector3(150, -435, -750),   // Crest hill
  new THREE.Vector3(180, -430, -800),    // Flat field visible
  new THREE.Vector3(200, -425, -850),    // Descend to field
  new THREE.Vector3(220, -420, -900),    // Field center
  new THREE.Vector3(240, -420, -950)     // Final position
], false, 'catmullrom', 0.5);
```
- **Duration:** Scroll 66% → 82%
- **LookAt:** Smoothly transitions to look straight down at field center, then tilts up 15° for dramatic reveal.

#### Path E: Contact Field → Fade → Reset
```javascript
const pathFieldToReset = new THREE.CatmullRomCurve3([
  new THREE.Vector3(240, -420, -950),    // Field center
  new THREE.Vector3(260, -400, -1000),   // Pull back
  new THREE.Vector3(300, -200, -1200),   // Rise
  new THREE.Vector3(400, 0, -1500),      // Through atmosphere
  new THREE.Vector3(500, 100, -2000),    // Space again
  new THREE.Vector3(0, 200, 15000)       // Exact start position
], false, 'catmullrom', 0.5);
```
- **Duration:** Scroll 95% → 100%
- **Special:** During 95%–98%, global canvas opacity fades 1→0. At 98%, camera teleports to start. At 98.1%, opacity fades 0→1.

### 4.2 Camera "Handheld" Micro-Motion
Even when pinned, the camera has imperceptible micro-motion to feel alive:
```javascript
// Applied as local offset to camera inside Rig
const time = performance.now() * 0.001;
camera.position.x += Math.sin(time * 0.7) * 0.02;
camera.position.y += Math.cos(time * 0.5) * 0.015;
camera.rotation.z += Math.sin(time * 0.3) * 0.001;
```

### 4.3 Interior Camera Positions
When entering an interior, the camera does NOT follow a path. It uses a hard-set position with tweened arrival:
- **Satellite Interior:** `new THREE.Vector3(0, 1.6, 4)` inside interior model, looking at `new THREE.Vector3(0, 1.6, 0)`
- **Sensor Interior:** `new THREE.Vector3(0, 0.5, 2)` looking at `new THREE.Vector3(0, 0.5, 0)`
- **Hay Interior:** `new THREE.Vector3(0, 1.2, 3)` looking at `new THREE.Vector3(0, 1.2, 0)`
- **Transition Duration:** 0.8s, easing: `power4.inOut`

---

## 5. SCENE-BY-SCENE TECHNICAL BREAKDOWN

### SCENE 1: OUTER SPACE (Scroll 0% – 10%)

#### 5.1.1 Earth Object
```javascript
const earthGroup = new THREE.Group();

// Sphere 1: Earth surface
const earthGeo = new THREE.SphereGeometry(6371, 128, 128); // Realistic scale ratio
const earthMat = new THREE.MeshStandardMaterial({
  map: earthDiffuse,
  normalMap: earthNormal,
  roughnessMap: earthSpecular,
  roughness: 0.6,
  metalness: 0.1
});
const earthMesh = new THREE.Mesh(earthGeo, earthMat);
earthGroup.add(earthMesh);

// Sphere 2: Cloud layer (slightly larger, transparent)
const cloudGeo = new THREE.SphereGeometry(6381, 64, 64);
const cloudMat = new THREE.MeshStandardMaterial({
  map: earthClouds,
  transparent: true,
  opacity: 0.8,
  blending: THREE.NormalBlending,
  depthWrite: false
});
const cloudMesh = new THREE.Mesh(cloudGeo, cloudMat);
earthGroup.add(cloudMesh);

// Sphere 3: Atmosphere glow (Fresnel shader)
const atmoGeo = new THREE.SphereGeometry(6500, 64, 64);
const atmoMat = new THREE.ShaderMaterial({
  vertexShader: atmosphereVert,
  fragmentShader: earthAtmosphereFrag,
  transparent: true,
  side: THREE.BackSide,
  blending: THREE.AdditiveBlending,
  depthWrite: false,
  uniforms: {
    uSunPosition: { value: new THREE.Vector3(10000, 0, 0) },
    uColor: { value: new THREE.Color('#87CEEB') },
    uIntensity: { value: 1.2 }
  }
});
earthGroup.add(atmoMesh);

// Animation: Earth rotates on Y axis at 0.002 rad/frame
// Clouds rotate at 0.003 rad/frame (slightly faster)
```

#### 5.1.2 Starfield
- **Implementation:** `THREE.Points` with 15,000 particles.
- **Distribution:** Spherical shell at radius 80,000 – 100,000.
- **Parallax:** 3 depth layers:
  - Layer 1 (5,000 stars): moves at 0.1x camera motion
  - Layer 2 (7,000 stars): moves at 0.3x camera motion
  - Layer 3 (3,000 stars, brighter/larger): moves at 0.6x camera motion
- **Shader:** Custom `starfield.frag` with twinkle based on `sin(time * frequency + randomOffset)`.

#### 5.1.3 Nebula Dust
- **Implementation:** 3 large billboard planes (5000×5000) with additive blending.
- **Shader:** Procedural noise with slow UV drift (`uTime * 0.0001`).
- **Colors:** #1A0B2E, #0D1B2A, #1B0A3B
- **Opacity:** 0.15 each, layered for depth.

#### 5.1.4 Company Logo Overlay (HTML)
```html
<div id="company-header" class="fixed top-8 left-8 z-50 mix-blend-overlay">
  <div class="flex items-center gap-3">
    <div id="logo-icon" class="w-10 h-10 border-2 border-white/80 rounded-sm"></div>
    <h1 class="font-space-grotesk font-bold text-white tracking-[0.15em] text-2xl">
      NAHOM INDUSTRIES
    </h1>
  </div>
</div>
```
- **Animation:** CSS `@keyframes pulse` opacity 0.8→1.0, duration 4s, infinite.
- **Fade Out:** Triggered at scroll 8%. GSAP opacity to 0, duration 0.5s.

---

### SCENE 2: SATELLITE STOP (Scroll 18% – 22% pinned)

#### 5.2.1 Satellite Exterior Model Specs
| Property | Value |
|----------|-------|
| File | `satellite_exterior.glb` |
| Poly Count | ≤12,000 triangles |
| Dimensions | 4.2m × 2.1m × 1.8m |
| Materials | 3: Body (white ceramic), Solar (dark blue cells), Metal (gold foil) |
| UV Layout | 0-1 space, single texture atlas preferred |
| Rig | Root bone for idle tumble, panel bones for micro-movements |
| LOD1 | ≤4,000 tris, swap at distance >500m |

#### 5.2.2 Idle Animation
```javascript
// Tumble: gentle rotation on local X and Z
satellite.rotation.x = Math.sin(time * 0.2) * 0.05;
satellite.rotation.z = Math.cos(time * 0.15) * 0.03;

// Solar panel micro-flex
leftPanel.rotation.y = Math.sin(time * 0.5) * 0.02;
rightPanel.rotation.y = Math.sin(time * 0.5 + Math.PI) * 0.02;
```

#### 5.2.3 Reactive Hover States
- **Raycast Detection:** Every frame, cast from mouse position through camera. If `intersects[0].object.userData.isSatellite === true`:
  - **LED Brightness:** Emissive intensity 0.5 → 2.0 over 0.3s
  - **Scan Beam:** Instantiate `THREE.SpotLight`, color #00FFFF, intensity 3, angle 0.3, penumbra 0.5. Animate rotation sweep: -30° → +30° over 1.2s, then dispose.
  - **Hologram Decal:** Fade in a plane with `hologram.frag` shader (scanline + glitch effect). Positioned on side panel at local coordinates (0.8, 0.5, 0.9).
  - **Cursor:** Change to `cursor: pointer` via CSS.
  - **SFX:** Trigger `sfx_hover.mp3` at 0.3 volume, spatialized at satellite position.

#### 5.2.4 Interior Scene
- **Trigger:** Click/tap while hovering.
- **Warp Effect:** Activate `warpTransition.frag` for 0.8s.
  - Uniforms: `uProgress` 0→1 over 0.4s, hold at 1 for 0.2s, 1→0 over 0.2s.
  - `uStrength`: 0.8 (radial blur strength)
  - `uChromaticAberration`: 0.03 (RGB split)
- **Model Swap:** Hide exterior, show interior model.
- **Interior Lighting:**
  - Ambient: #E8EDF2, intensity 0.3
  - Point 1: #FFFFFF, intensity 1.0, position (2, 3, 2)
  - Point 2: #00FFFF, intensity 0.5, position (-2, 1, -1) — accent
  - Emissive core: Mesh with emissive #00FFFF, intensity 2.0, pulsing.

#### 5.2.5 Text Overlay (Reactive Typewriter)
```html
<div id="satellite-overlay" class="fixed inset-0 z-40 pointer-events-none flex items-center justify-center">
  <div class="max-w-2xl text-center">
    <h2 id="sat-title" class="font-space-grotesk text-5xl text-white mb-6 opacity-0"></h2>
    <p id="sat-body" class="font-inter text-lg text-white/90 leading-relaxed opacity-0"></p>
  </div>
  <button id="close-sat" class="fixed top-8 right-8 z-50 text-white/70 hover:text-white transition-colors pointer-events-auto">
    <svg width="32" height="32" viewBox="0 0 32 32"><line x1="8" y1="8" x2="24" y2="24" stroke="currentColor" stroke-width="2"/><line x1="24" y1="8" x2="8" y2="24" stroke="currentColor" stroke-width="2"/></svg>
  </button>
</div>
```
- **Typewriter Logic:**
  - Title: "NAHOM INDUSTRIES" — 30ms/char, ease none.
  - Body: "Bridging the gap between orbital intelligence and terrestrial innovation. We build the eyes in the sky and the brain on the ground." — 20ms/char.
  - Audio: `sfx_typewriter.mp3` plays per character at 0.1 volume, pitch-shifted randomly ±5%.
- **Close Button:** 
  - Hover: scale 1.0→1.2, color white/70→white, duration 0.2s.
  - Click: Triggers reverse warp, text fade out (opacity 1→0, 0.3s), return to STOP_SATELLITE state.

---

### SCENE 3: ATMOSPHERIC DESCENT (Scroll 22% – 38%)

#### 5.3.1 Cloud Layer
- **Implementation:** 20 `THREE.Sprite` cloud billboards distributed along descent path.
- **Distribution:** Y range -50 to -400, X/Z scattered ±100.
- **Shader:** `cloud_sprite.png` with soft-edged alpha. UV drift for slow morphing.
- **Transparency Sorting:** Custom depth sort every frame (`renderer.sortObjects = true` during this phase).

#### 5.3.2 Atmospheric Entry Effects
- **Fire Glow:** Screen-space quad with `fireGlow.frag` shader.
  - Active from scroll 24%–32%.
  - Uniform `uIntensity` peaks at scroll 28% (value 0.6), fades in/out with smoothstep.
  - Color: #FF6B35 (orange) blending to #FFB800 (amber) at peak.
- **Speed Lines:** 100 thin `THREE.Line` objects radiating from screen center.
  - Opacity 0→0.3→0 across descent.
  - Length 10m→50m.

#### 5.3.3 Terrain Reveal
- **Hills Terrain:** `terrain_hills.glb`
  - Dimensions: 1000m × 1000m
  - Height variation: -460m to -430m
  - Material: `MeshStandardMaterial`, roughness 0.9, normal map for micro-detail.
  - LOD: Swap to `terrain_hills_lod1.glb` when camera Y > -400.

---

### SCENE 4: GROUND SENSOR STOP (Scroll 42% – 46% pinned)

#### 5.4.1 Ground Sensor Model Specs
| Property | Value |
|----------|-------|
| File | `ground_sensor.glb` |
| Poly Count | ≤2,500 triangles |
| Dimensions | 0.3m × 0.3m × 1.2m |
| Materials | 2: Metal casing (roughness 0.3), LED emissive |
| Rig | None (static mesh) |

#### 5.4.2 Reactive States
- **Idle:** LED ring pulses. Emissive intensity: `0.5 + Math.sin(time * 2) * 0.3`.
- **Hover:** LED brightens to 2.0. A faint `THREE.PointLight` #00FF88, intensity 0.8, radius 3m, turns on at sensor top.
- **Touch:** Warp in → Interior.

#### 5.4.3 Background Hay Bale
- **Position:** Relative to sensor: `new THREE.Vector3(35, -5, -30)` from sensor.
- **Scale:** 1.5× realistic (emphasized for visibility).
- **Material:** `MeshStandardMaterial`, roughness 1.0, normal map for straw detail.
- **Depth of Field:** Post-processing bokeh targets this object when at sensor stop. `focusDistance` = distance to sensor, `aperture` = 0.005, `maxBlur` = 0.8.

#### 5.4.4 Surrounding Crops (First Appearance)
- **Implementation:** `THREE.InstancedMesh` with `crop_stalk.glb` geometry.
- **Count:** Desktop: 8,000 instances. Mobile: 3,000 instances.
- **Distribution:** Circular area radius 20m around sensor, random X/Z, Y conforms to terrain height.
- **Wind Shader:** See Section 7.1.
- **Touch Reaction:** Raycast hits instance ID → shader receives `uTouchPosition` and `uTouchTime` → ripple displacement in 2m radius, decay over 1.5s.
- **Audio:** `sfx_rustle.mp3` spatialized at touch point, volume 0.4, playbackRate randomized 0.9–1.1.

#### 5.4.5 Interior Scene
- **Visual:** Abstract cross-section. Sensor "splits" open (geometry morph or clip-plane reveal).
- **Lighting:** Warm underground tone #8B6914, plus cool tech accents #00FF88.
- **Text:**
  > **"Terrestrial Intelligence"**
  > *"Our ground sensors form a neural network across the soil. They listen to moisture, temperature, and growth patterns — turning raw earth into actionable data."*
- **Close:** Returns to sensor exterior.

---

### SCENE 5: HAY BALE STOP (Scroll 62% – 66% pinned)

#### 5.5.1 Hay Bale Model Specs
| Property | Value |
|----------|-------|
| File | `hay_bale.glb` |
| Poly Count | ≤4,000 triangles |
| Dimensions | 1.8m diameter × 1.5m height |
| Materials | 1: Straw (diffuse + normal + roughness map) |
| UV | Tiled 2× vertically for banding detail |

#### 5.5.2 Reactive States
- **Idle:** Subtle particle system: 20 `THREE.Points` dust motes, golden color #D4A843, drifting upward.
- **Hover:** Straw shader `uHover` uniform → local UVs near cursor glow brighter. Individual straw geometry does NOT move (too expensive). Instead, normal map intensity increases 1.0→1.5 and emissive tint #FFB800 fades in at 0.1 intensity.
- **Touch:** Warp in → Interior.

#### 5.5.3 Interior Scene
- **Visual:** Golden, warm, abstract. Large cylindrical room with data streams as glowing particles flowing upward.
- **Lighting:** Warm directional #FFD700, intensity 1.2. Ambient #8B4513, intensity 0.4.
- **Text:**
  > **"Sustainable Processing"**
  > *"From field to insight. We process organic cycles with the same precision as silicon. Nature and algorithm, intertwined."*

---

### SCENE 6: CONTACT CROP FIELD (Scroll 82% – 95% pinned)

#### 5.6.1 Flat Terrain
- **File:** `terrain_flat.glb`
- **Dimensions:** 500m × 500m
- **Material:** `MeshStandardMaterial` #4A7C31, roughness 0.95.

#### 5.6.2 Crop Field Implementation
- **InstancedMesh:** 15,000 instances (desktop) / 6,000 (mobile).
- **Arrangement:** Grid 150×100, spacing 2.5m, slight random jitter ±0.3m for natural look.
- **Height:** Each instance Y = terrain height + half stalk height.
- **Wind Shader:** See Section 7.1.
- **Touch Ripple:** Same as sensor crops, but ripple color shifts to gold #FFD700 momentarily.

#### 5.6.3 Logo Projection System
The logos are NOT separate meshes. They are projected onto the crop field via the crop shader using world-space UV mapping or texture bombing.

**Logo Data:**
| Index | Logo | Contact Text | Color |
|-------|------|-------------|-------|
| 0 | Gmail | contact@nahomindustries.com | #EA4335 |
| 1 | Twitter/X | @NahomIndustries | #000000 |
| 2 | WhatsApp | +251 91 234 5678 | #25D366 |
| 3 | LinkedIn | linkedin.com/company/nahom | #0A66C2 |

**Auto-Cycle Logic:**
```javascript
// Every 4 seconds, transition to next logo
// Transition uses "wave wipe" across field
// uLogoTransitionProgress 0→1 over 0.8s
// During transition, wind speed increases 50% for dramatic effect
```

**Shader Approach:**
- Pass `uLogoIndex` (0-3) and `uTransitionProgress` (0-1) to crop shader.
- In fragment shader, sample from `logoAtlasTexture` (512×512, 4 icons in a grid).
- Calculate world-space XZ position to determine if this crop falls within the "logo shape".
- If inside logo shape: tint crop color toward logo color. If outside: remain green.
- The "shape" is defined by signed-distance-field (SDF) masks for each logo stored in a separate 256×256 texture or calculated procedurally.

#### 5.6.4 Contact Info Overlay
```html
<div id="contact-overlay" class="fixed bottom-24 left-1/2 -translate-x-1/2 z-40 text-center">
  <p id="contact-text" class="font-inter text-white/90 text-lg tracking-wider"></p>
</div>
```
- **Behavior:** Fades in 0.3s after logo transition completes. Text color matches logo color.
- **Animation:** `scale: 0.9→1.0`, `opacity: 0→1`, `y: 20→0`.

#### 5.6.5 Finale Transition
- **Scroll 95%:** Begin fade to black.
  - Global overlay `<div id="fade-overlay">` background #000, opacity 0→1 over 1.5s.
  - Audio: `ambient_farm.mp3` volume 1.0→0.0 over 1.5s.
- **Scroll 98%:** Camera position instant-reset to Space opening coordinates.
  - `renderer.domElement` visibility hidden during 1 frame to prevent flash.
  - Earth rotation angle preserved modulo 2π (seamless).
- **Scroll 98.1%:** Fade overlay opacity 1→0 over 1.0s.
  - Audio: `ambient_space.mp3` volume 0→1.0 over 2.0s.
- **Scroll 100%:** State resets to IDLE_SPACE. Scroll position programmatically reset to 0 (smooth scroll to top, duration 0ms, instant jump).

---

## 6. POST-PROCESSING PIPELINE

### 6.1 Effect Stack (in order)
1. **Render Pass** — Base scene
2. **Bloom Pass** — Threshold 0.85, strength 0.6, radius 0.5
   - Only active in: Space, Satellite interior, Sensor interior, Hay interior
   - Disabled in: Farmland exterior (performance + realism)
3. **Bokeh Pass** — Active only at Sensor Stop (focus on sensor, blur hay bale)
   - `focus`: 1.0 (camera distance to sensor in NDC)
   - `aperture`: 0.005
   - `maxblur`: 0.8
4. **Shader Pass (Warp)** — Active only during transitions
   - Material: `warpTransition.frag`
   - RenderToScreen: false (composited via blend)
5. **Output Pass** — Tone mapping (ACESFilmic), exposure 1.0

### 6.2 Warp Transition Shader (`warpTransition.frag`)
```glsl
uniform float uProgress;        // 0.0 - 1.0
uniform float uStrength;        // 0.8
uniform float uChromaticAberration; // 0.03
uniform vec2 uCenter;         // 0.5, 0.5
uniform sampler2D tDiffuse;
varying vec2 vUv;

void main() {
  vec2 dir = vUv - uCenter;
  float dist = length(dir);

  // Radial blur
  vec4 color = vec4(0.0);
  float samples = 16.0;
  for(float i = 0.0; i < samples; i++) {
    float scale = 1.0 + uProgress * uStrength * (i / samples);
    color += texture2D(tDiffuse, uCenter + dir * scale);
  }
  color /= samples;

  // Chromatic aberration
  float ca = uProgress * uChromaticAberration * dist;
  color.r = texture2D(tDiffuse, uCenter + dir * (1.0 + uProgress * uStrength + ca)).r;
  color.b = texture2D(tDiffuse, uCenter + dir * (1.0 + uProgress * uStrength - ca)).b;

  gl_FragColor = color;
}
```

---

## 7. SHADER SPECIFICATIONS

### 7.1 Wind Crops Shader (`windCrops.vert` / `windCrops.frag`)

**Vertex Uniforms:**
```glsl
uniform float uTime;
uniform vec3 uWindDirection;    // normalized, typically (1, 0, 0.3)
uniform float uWindSpeed;       // 1.0 - 3.0
uniform float uWindTurbulence;  // 0.5
uniform vec3 uTouchPosition;   // world space
uniform float uTouchTime;      // -1.0 if no touch
```

**Vertex Logic:**
```glsl
// Base wind displacement
vec3 worldPos = (modelMatrix * vec4(position, 1.0)).xyz;
float heightFactor = uv.y; // assumes UV.y = 0 at bottom, 1 at top

// Simplex noise for wind gusts
float noise = snoise(vec3(worldPos.x * 0.1, worldPos.z * 0.1, uTime * uWindSpeed));
float gust = sin(uTime * uWindSpeed + worldPos.x * 0.5) * 0.5 + 0.5;

vec3 windOffset = uWindDirection * noise * gust * uWindTurbulence * heightFactor;

// Touch ripple
if(uTouchTime > 0.0) {
  float touchAge = uTime - uTouchTime;
  float touchDist = distance(worldPos.xz, uTouchPosition.xz);
  float rippleRadius = touchAge * 3.0; // expands at 3m/s
  float rippleWidth = 1.0;

  if(touchDist < rippleRadius + rippleWidth && touchDist > rippleRadius - rippleWidth) {
    float rippleStrength = (1.0 - touchAge / 1.5) * 0.3; // decays over 1.5s
    windOffset += normalize(worldPos - uTouchPosition) * rippleStrength * heightFactor;
  }
}

vec3 newPosition = position + windOffset;
gl_Position = projectionMatrix * modelViewMatrix * vec4(newPosition, 1.0);
```

**Fragment Logic:**
```glsl
uniform sampler2D uCropAtlas;
uniform int uLogoIndex;
uniform float uLogoTransition;
uniform sampler2D uLogoSDF;      // distance field for current logo
uniform vec3 uLogoColor;

varying vec2 vUv;
varying vec3 vWorldPos;

void main() {
  // Base crop color from atlas
  vec4 baseColor = texture2D(uCropAtlas, vUv);

  // Logo projection (world-space XZ mapped to 0-1)
  vec2 logoUv = (vWorldPos.xz - uLogoCenter.xz) / uLogoSize + 0.5;
  float sdf = texture2D(uLogoSDF, logoUv).r;

  // Smooth edge
  float logoMask = smoothstep(0.5, 0.48, sdf);

  // Transition wipe
  float wipe = smoothstep(vWorldPos.x, vWorldPos.x + 2.0, uLogoTransition * 100.0);
  logoMask *= wipe;

  // Blend
  vec3 finalColor = mix(baseColor.rgb, uLogoColor, logoMask * 0.7);

  gl_FragColor = vec4(finalColor, baseColor.a);
}
```

### 7.2 Atmosphere Shader (`earthAtmosphere.frag`)
```glsl
uniform vec3 uSunPosition;
uniform vec3 uColor;
uniform float uIntensity;

varying vec3 vNormal;
varying vec3 vPosition;

void main() {
  vec3 viewDirection = normalize(cameraPosition - vPosition);
  vec3 sunDirection = normalize(uSunPosition - vPosition);

  // Fresnel
  float fresnel = pow(1.0 - dot(viewDirection, vNormal), 3.0);

  // Sun glow
  float sunGlow = pow(max(dot(sunDirection, vNormal), 0.0), 8.0);

  float alpha = fresnel * uIntensity + sunGlow * 0.3;
  gl_FragColor = vec4(uColor, alpha);
}
```

---

## 8. AUDIO SYSTEM ARCHITECTURE

### 8.1 Web Audio API Graph
```
[AudioBufferSourceNode] → [GainNode: master] → [Destination]
                    ↓
            [GainNode: ambient] 
                    ↓
            [StereoPannerNode] ← driven by camera X position
                    ↓
            [BiquadFilterNode: lowpass] ← driven by altitude (Y)
                    ↓
            [ConvolverNode: reverb] (space = large hall, farm = open field)
```

### 8.2 Ambient Tracks
| Track | File | Loop | Base Volume | Crossfade |
|-------|------|------|-------------|-----------|
| Space | ambient_space.mp3 | Yes | 0.6 | Fade in 2s at start |
| Farm | ambient_farm.mp3 | Yes | 0.5 | Fade in 2s at descent |
| Tech Interior | ambient_interior_tech.mp3 | Yes | 0.4 | Fade in 0.5s on satellite enter |
| Earth Interior | ambient_interior_earth.mp3 | Yes | 0.4 | Fade in 0.5s on sensor/hay enter |

### 8.3 Spatial Audio for SFX
All SFX are played through `THREE.PositionalAudio` (Web Audio PannerNode):
- `refDistance`: 10
- `rolloffFactor`: 1.5
- `maxDistance`: 500
- `distanceModel`: 'inverse'

### 8.4 Audio State Transitions
```javascript
function transitionAudio(fromScene, toScene) {
  const crossfadeDuration = 2.0;

  // Fade out current ambient
  gsap.to(currentAmbientGain, { volume: 0, duration: crossfadeDuration });

  // Fade in new ambient
  const newTrack = audioManager.getTrack(toScene);
  newTrack.volume = 0;
  newTrack.play();
  gsap.to(newTrack.gainNode.gain, { value: newTrack.baseVolume, duration: crossfadeDuration });
}
```

---

## 9. INTERACTION MANAGEMENT

### 9.1 Raycasting Configuration
```javascript
const raycaster = new THREE.Raycaster();
const pointer = new THREE.Vector2();
const interactiveObjects = [];

// Populated per scene:
// SpaceScene: [satelliteMesh]
// FarmlandScene: [sensorMesh, hayBaleMesh, cropInstancedMesh]
// ContactFieldScene: [cropInstancedMesh]

function onPointerMove(event) {
  pointer.x = (event.clientX / window.innerWidth) * 2 - 1;
  pointer.y = -(event.clientY / window.innerHeight) * 2 + 1;

  raycaster.setFromCamera(pointer, camera);
  const intersects = raycaster.intersectObjects(interactiveObjects, false);

  if (intersects.length > 0) {
    document.body.style.cursor = 'pointer';
    const obj = intersects[0].object;
    obj.userData.onHover?.(intersects[0]);
  } else {
    document.body.style.cursor = 'default';
    // Clear previous hover states
  }
}

function onPointerDown(event) {
  // Ignore if transitioning
  if (state.isTransitioning) return;

  raycaster.setFromCamera(pointer, camera);
  const intersects = raycaster.intersectObjects(interactiveObjects, false);

  if (intersects.length > 0) {
    const obj = intersects[0].object;
    obj.userData.onClick?.(intersects[0]);
    audioManager.playSFX('sfx_click', { volume: 0.5 });
  }
}
```

### 9.2 Touch vs Mouse Handling
- **Mobile Tap:** `pointerdown` + `pointerup` within 300ms and <10px movement = click.
- **Mobile Scroll:** Direct touch on canvas must NOT block page scroll. Use `touch-action: pan-y` on canvas.
- **Long Press:** Ignore. No context menus.

### 9.3 State Locking During Transitions
```javascript
// When warp starts:
state.setIsTransitioning(true);
ScrollTrigger.getAll().forEach(t => t.disable());

// When warp ends:
state.setIsTransitioning(false);
ScrollTrigger.getAll().forEach(t => t.enable());
```

---

## 10. RESPONSIVE DESIGN MATRIX

### 10.1 Breakpoints & Adjustments
| Property | Desktop (>1024px) | Tablet (768–1024px) | Mobile (<768px) |
|----------|-------------------|---------------------|-----------------|
| Crop Instances | 15,000 | 8,000 | 3,000 |
| Star Count | 15,000 | 8,000 | 4,000 |
| Cloud Sprites | 20 | 12 | 6 |
| Post-Processing | Full stack | Bloom + Output only | Output only |
| Terrain LOD | LOD0 | LOD1 | LOD1 |
| Camera FOV | 60° | 65° | 75° |
| Text Size | 100% | 85% | 75% |
| Touch Target | N/A | 48px min | 56px min |
| Draw Call Budget | 80 | 60 | 40 |

### 10.2 Performance Auto-Detection
```javascript
function detectPerformanceMode() {
  const gl = renderer.getContext();
  const debugInfo = gl.getExtension('WEBGL_debug_renderer_info');
  const rendererName = gl.getParameter(debugInfo.UNMASKED_RENDERER_WEBGL);

  if (rendererName.includes('Apple') || rendererName.includes('M1') || rendererName.includes('M2')) return 'high';
  if (rendererName.includes('NVIDIA') || rendererName.includes('AMD')) return 'high';
  if (rendererName.includes('Intel')) return 'medium';
  return 'low';
}
```

---

## 11. LOADING SEQUENCE

### 11.1 Preload Manifest
Load in strict order:
1. **Critical Path (Block render):**
   - `starfield_hdri.hdr`
   - `earth_diffuse_4k.webp`
   - `terrain_hills.glb`
   - `terrain_flat.glb`
   - `satellite_exterior.glb`

2. **High Priority (Load during opening space scene):**
   - `earth_normal_2k.webp`
   - `earth_specular_2k.webp`
   - `earth_clouds_2k.webp`
   - `terrain_hills_normal.webp`
   - `terrain_hills_diffuse.webp`
   - `cloud_sprite.png`

3. **Medium Priority (Load during satellite approach):**
   - `satellite_interior.glb`
   - `ground_sensor.glb`
   - `sensor_diffuse.webp`
   - `sensor_emissive.webp`
   - `crop_stalk.glb`
   - `crop_atlas.webp`

4. **Low Priority (Load during descent):**
   - `hay_bale.glb`
   - `hay_bale_diffuse.webp`
   - `hay_bale_normal.webp`
   - All audio files (streamed)

### 11.2 Loading Screen UI
```html
<div id="loading-screen" class="fixed inset-0 z-[100] bg-[#05070A] flex flex-col items-center justify-center">
  <div id="logo-loading" class="w-16 h-16 border-2 border-white/30 mb-8"></div>
  <div class="w-64 h-1 bg-white/10 rounded overflow-hidden">
    <div id="progress-bar" class="h-full bg-white/80 w-0 transition-all duration-300"></div>
  </div>
  <p id="progress-text" class="font-inter text-white/60 text-sm mt-4 tracking-wider">INITIALIZING...</p>
</div>
```
- **Progress Update:** `LoadingManager.onProgress` updates bar width and text.
- **Text States:**
  - 0-30%: "ESTABLISHING UPLINK..."
  - 30-60%: "CALIBRATING SENSORS..."
  - 60-90%: "RENDERING TERRAIN..."
  - 90-100%: "SEQUENCE READY"
- **Completion:** Bar fills, text fades, screen opacity 1→0 over 0.8s, then `display: none`.
- **Timeout:** If loading exceeds 10s, show "SIMPLIFYING EXPERIENCE..." and force `performanceMode = 'low'`.

---

## 12. ACCESSIBILITY IMPLEMENTATION

### 12.1 Skip to Content
```html
<a href="#contact-page" id="skip-link" class="sr-only focus:not-sr-only fixed top-4 left-4 z-[100] bg-white text-black px-4 py-2 font-inter text-sm">
  Skip 3D Experience — View Standard Page
</a>
```
- **Target:** Hidden `<div id="contact-page">` with standard HTML contact info, styled simply.
- **Behavior:** Pressing this hides the canvas, stops all audio, shows the standard page.

### 12.2 Reduced Motion
```css
@media (prefers-reduced-motion: reduce) {
  canvas { display: none; }
  #fallback-page { display: block; }
}
```
- **Fallback Page:** Static HTML with all text content, contact info, and a single hero image.

### 12.3 Keyboard Navigation
- **Tab:** Cycles through interactive elements (Skip link, then interactive 3D objects via invisible focus rings positioned at screen-space coordinates of objects).
- **Enter:** Activates focused object (same as click).
- **Escape:** Closes any open interior overlay.

### 12.4 Screen Reader Support
- All HTML overlays use `aria-live="polite"` for typewriter text.
- `aria-label` on 3D canvas: "Interactive 3D experience. Use scroll to navigate. Click objects to interact."
- `role="application"` on canvas container.

---

## 13. ERROR HANDLING & FALLBACKS

### 13.1 WebGL Unsupported
```javascript
if (!window.WebGLRenderingContext) {
  document.body.innerHTML = '<div class="fallback">Your browser does not support WebGL. <a href="/contact">View standard site</a></div>';
}
```

### 13.2 Model Load Failure
```javascript
loader.load(url, onLoad, onProgress, (error) => {
  console.warn(`Failed to load ${url}:`, error);
  // Use primitive geometry fallback
  const fallbackGeo = new THREE.BoxGeometry(1, 1, 1);
  const fallbackMat = new THREE.MeshBasicMaterial({ color: 0xff0000, wireframe: true });
  const fallback = new THREE.Mesh(fallbackGeo, fallbackMat);
  scene.add(fallback);
});
```

### 13.3 Audio Context Blocked
```javascript
// Chrome autoplay policy
audioContext.resume().catch(() => {
  // Show "Click to Enable Audio" overlay
  document.getElementById('audio-prompt').style.display = 'flex';
});
```

### 13.4 Memory Pressure
```javascript
// Monitor every 5 seconds
if (performance.memory && performance.memory.usedJSHeapSize > 200 * 1024 * 1024) {
  // Dispose interior scenes
  // Reduce texture resolution
  // Force LOD1 on all terrain
  state.setPerformanceMode('low');
}
```

---

## 14. EXACT TIMING & EASING REFERENCE

### 14.1 Transition Durations
| Transition | Duration | Ease | Delay |
|------------|----------|------|-------|
| Logo fade out (space) | 0.5s | power2.out | 0s |
| Warp In (to interior) | 0.8s | power4.inOut | 0s |
| Text Typewriter (title) | 30ms/char | none | 0.2s after warp |
| Text Typewriter (body) | 20ms/char | none | 0.1s after title |
| Close Button Hover | 0.2s | power2.out | 0s |
| Warp Out (from interior) | 0.8s | power4.inOut | 0s |
| Atmospheric Fire Glow | 2.0s (fade in/out) | sine.inOut | scroll-driven |
| Logo Auto-Cycle | 4.0s hold + 0.8s transition | power2.inOut | auto |
| Contact Text Reveal | 0.3s | back.out(1.7) | 0.2s after logo |
| Finale Fade to Black | 1.5s | power2.inOut | scroll-driven |
| Reset Fade In | 1.0s | power2.out | 0s |

### 14.2 GSAP ScrollTrigger Config
```javascript
ScrollTrigger.create({
  trigger: "#canvas-container",
  start: "top top",
  end: "+=12000",
  pin: true,
  scrub: 1.5,
  snap: {
    snapTo: false, // disabled globally
    duration: { min: 0.1, max: 0.4 },
    delay: 0,
    ease: "power1.inOut"
  },
  onUpdate: (self) => {
    state.setScrollProgress(self.progress);
    updateCameraPosition(self.progress);
  }
});
```

---

## 15. BUILD & DEPLOYMENT

### 15.1 Dependencies (`package.json`)
```json
{
  "dependencies": {
    "three": "^0.160.0",
    "gsap": "^3.12.5",
    "zustand": "^4.5.0"
  },
  "devDependencies": {
    "vite": "^5.0.0",
    "tailwindcss": "^3.4.0",
    "autoprefixer": "^10.4.0",
    "postcss": "^8.4.0",
    "@vitejs/plugin-glsl": "^1.2.0"
  }
}
```

### 15.2 Vite Config
```javascript
import { defineConfig } from 'vite';
import glsl from 'vite-plugin-glsl';

export default defineConfig({
  plugins: [glsl()],
  assetsInclude: ['**/*.glb', '**/*.gltf', '**/*.hdr', '**/*.mp3'],
  build: {
    target: 'es2022',
    chunkSizeWarningLimit: 1000,
    rollupOptions: {
      output: {
        manualChunks: {
          three: ['three'],
          gsap: ['gsap'],
          vendor: ['zustand']
        }
      }
    }
  }
});
```

### 15.3 Deployment Checklist
- [ ] All textures compressed to WebP
- [ ] All audio compressed to MP3 320kbps
- [ ] GLB files Draco-compressed (≤50% size reduction)
- [ ] CDN served via HTTP/2
- [ ] Preconnect to Google Fonts
- [ ] `crossorigin="anonymous"` on all external assets
- [ ] Favicon and OG meta tags present
- [ ] Mobile viewport: `<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">`

---

## 16. QA TESTING CRITERIA

### 16.1 Functional Tests
- [ ] Scroll from 0%→100% completes cycle in <30s at normal scroll speed
- [ ] All 3 interactive objects (satellite, sensor, hay bale) open/close correctly
- [ ] Contact field auto-cycles all 4 logos without overlap
- [ ] Close button works from every interior state
- [ ] Escape key closes all overlays
- [ ] Skip link bypasses 3D entirely

### 16.2 Performance Tests
- [ ] Desktop (RTX 3060): 60fps locked
- [ ] MacBook Air M1: 60fps locked
- [ ] iPhone 13: 30fps minimum
- [ ] Android Mid-range: 30fps minimum
- [ ] No memory leaks after 5 complete cycles

### 16.3 Compatibility Tests
- [ ] Chrome 120+ (Windows, macOS, Android)
- [ ] Safari 17+ (macOS, iOS)
- [ ] Firefox 121+ (Windows, macOS)
- [ ] Edge 120+ (Windows)

---

**END OF SPECIFICATION**
