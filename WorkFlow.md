# Development Workflow — Daniel Kiss Portfolio Clone

- **Live Deployment:** https://danielkiss.vercel.app/
- **Original Reference:** https://danielkiss.hu/
- **Repository:** [Add your GitHub repository URL]
- **Tech Stack:** Next.js (App Router), React, TypeScript, Tailwind CSS, Three.js / WebGL

---

## 1. Planning, Visual Deconstruction & Asset Extraction

To replicate the motion timing and visual craft of `https://danielkiss.hu/` faithfully instead of guessing proportions, the project followed a **visual-first deconstruction workflow** before and during coding.

### A. Frame-by-Frame Reference Capture
Sequential keyframes were captured using Windows Snip & Sketch and browser DevTools across every major scroll milestone:
- **Preloader Curtain (`000` → `100`):** Captured intermediate frames (such as `012` as the first tilted card lands and `072` as the full deck stacks at the top-right above the tick ruler) to match counter typography, red indicator styling, live needle travel, and card rotation angles.
- **Section Choreography & Sidebar Phases:** Captured Hero Stage 1, Hero Stage 2 (*"MAKE IT WORK, THEN MAKE IT WEIRD..."*), the Skills transition, the 3-stage Works experience, and the full-bleed Contact poster wall to benchmark exact font scales, spacing, and scroll handoff points.

### B. Authentic Media & Asset Extraction (`public/`)
All real media assets were inspected via DevTools, saved locally under `public/`, and wired into the app rather than relying on generic placeholders:
- **Theme Poster Cards (`public/cards/`):** Saved the authentic WPKoi theme cards and centralized them in `lib/cards.ts` as a single source of truth shared by both the Preloader deck and the Contact poster wall.
- **Background & Showcase Videos (`public/`):** Extracted the ambient traffic-light background video for the Hero scene, the secondary darkened background video for the Skills/scroll sections, and the 5 individual project showcase videos for the Works finale.
- **Profile & Sidebar Media:** Saved `public/daniel.jpg` (Hero and Phase 0 portrait) and `public/side-1.jpg` (Phase 1/2 WPKoi sidebar showcase).

### C. Typography System
To mirror the editorial-brutalist aesthetic of the original site, a three-tier font hierarchy was configured across the application:
- **Condensed Heavy Display (`font-display`):** Tight-leading, uppercase impact typography used for giant hero headers (`DANIEL KISS`, `MAKE IT WORK`), section headlines, and navigation items.
- **Hand-Drawn Brush/Marker (`font-marker`):** Expressive tilted annotations (`↙ I MAKE THE WEB MISBEHAVE`, `↓ KEEP DIGGING`, `DRAG ME ↗`, `SCROLL TO TOP`) that contrast against the rigid grid.
- **Technical Monospace (`font-mono`):** Precision readout styling for the outer blueprint rulers, live cursor coordinates (`X / Y / P% / S`), metadata labels, and email CTA.

---

## 2. Project Architecture

All sections and cross-component scroll states are orchestrated from `app/page.tsx`:

```text
├── app/
│   ├── page.tsx                  # Root orchestrator: active section tracking, 3-phase sidebar state, shared sidebarDismissRef
│   └── layout.tsx                # Font configuration and global metadata
├── components/
│   ├── Loader.tsx                # 2.2s preloader curtain with scrambling brand name, tick ruler, and eager real card deck
│   ├── HeroScene.tsx             # Persistent Three.js/WebGL canvas with darkened videos & mouse-tracked spotlight reveal
│   ├── HeroSection.tsx           # Blueprint rulers, Stage 1→2 kinetic scroll morph, persistent 3-phase docked sidebar
│   ├── Reveal.tsx                # Reusable IntersectionObserver scroll-reveal wrapper (up, tilt, clip variants)
│   ├── SkillsSection.tsx         # Skills showcase with active nav sync and background video shift
│   ├── WorksSection.tsx          # Master controller for the 3-part Works experience and sidebar Phase 1→2 triggers
│   ├── WorksCarousel.tsx         # Part 1: Horizontal inward-curved 3D perspective carousel with hover glitch distortion
│   ├── WorksWPKoi.tsx            # Part 2: In-place sticky-stage cross-morph into the WPKoi highlight
│   ├── WorksShowcase.tsx         # Part 3: Scroll-scrubbed 5-project video showcase (01/05 → 05/05)
│   └── ContactSection.tsx        # Contact intro, sidebar upward dismissal driver, and draggable 15-card poster wall
├── lib/
│   └── cards.ts                  # Shared manifest of real card image paths and alt text
└── public/
    ├── daniel.jpg                # Hero & Sidebar Phase 0 portrait
    ├── side-1.jpg                # Sidebar Phase 1 & 2 WPKoi showcase image
    ├── cards/                    # Saved real WPKoi theme card images
    └── [videos]                  # Ambient traffic-light Hero video, section background video, & 5 showcase videos
```

---

## 3. Step-by-Step Implementation Workflow

### Step 1: Preloader Curtain & Opening Reveal (`Loader.tsx`)
- Renders a full-screen curtain counting from `000` to `100` over 2.2 seconds while locking body scroll.
- Stacks real theme cards from `lib/cards.ts` with `loading="eager"` and `decoding="sync"` to eliminate blank frame flicker.
- Upon reaching `100`, fades the inner HUD and executes an **upward curtain wipe (`translate3d(0, -100%, 0)`)** to reveal the Hero section underneath.

### Step 2: Interactive WebGL Video Backdrop & Kinetic Hero (`HeroScene.tsx` & `HeroSection.tsx`)
- **Mouse-Tracked WebGL Spotlight Reveal (`HeroScene.tsx`):** Loads the darkened traffic-light video texture inside a persistent Three.js/WebGL plane. Rather than displaying the full video continuously, a custom halftone/spotlight shader masks the background in darkness and reveals the moving video dynamically around the user's mouse position.
- **Sequential Character-Scramble Glitch & Rotating Tagline (`HeroSection.tsx`):** Navigation links highlight in crimson (`#FF2E17`) on hover and active section state. A timed step-by-step **character-scramble glitch effect** cycles sequentially from word to word across the nav and prompts, while the top-left tagline rotates through `WEBGL`, `WEIRD`, `CHAOS`, and `UNUSUAL` on a ~1.1-second interval during its glitch cycle.

### Step 3: 60fps Deterministic Hero-to-Sidebar Morph (`HeroSection.tsx`)
- On mount and resize, `measureAll()` computes exact bounding-box deltas (`x`, `y`, `scale`) between Stage 1 Hero elements (`DANIEL KISS`, tagline, navigation bar, and portrait) and their docked slots inside the right sidebar.
- A single `requestAnimationFrame` loop interpolates scroll progress (`smoothP`) and applies GPU-composited `transform` and `opacity` updates directly via DOM refs—avoiding React re-render lag during scrolling.
- The docked sidebar remains pinned across **Introduce**, **Skills**, **Works**, and **Awards**, updating its active red navigation indicator dynamically as each section enters the viewport.

### Step 4: Skills Transition & Dynamic Background Video Swap
- Scrolling out of Hero Stage 2 into **02 SKILLS** updates the active red navbar highlight from `01 INTRODUCE` to `02 SKILLS` and transitions the persistent WebGL canvas to the secondary darkened background video stored in `public/`.

### Step 5: Decomposing the 3-Part Works Section (`WorksSection.tsx`)
Because the **03 WORKS** section combines three distinct motion mechanics, it was modularized into three focused components coordinated by `WorksSection.tsx`:

1. **Part 1 — Horizontal Inward-Curved 3D Perspective Carousel (`WorksCarousel.tsx`):**
   - Cards travel horizontally along an inward-curved 3D arc as the user scrolls, giving depth and cylindrical perspective.
   - Hovering over individual cards triggers a **kinetic glitch distortion effect** matching the tactile feel of the original.
2. **Part 2 — Shared Sticky-Viewport Cross-Morph (`WorksWPKoi.tsx`) + Sidebar Phase 1:**
   - Rather than scrolling vertically onto a new page, Part 1 and Part 2 share a **single pinned sticky stage (`sticky top-0 h-screen`)** where the 3D carousel executes an **in-place cross-morph transition** directly into the WPKoi showcase (`AND SOMEHOW, 1M+ DOWNLOADS`).
   - Simultaneously, `WorksSection.tsx` advances the sidebar to **Phase 1**, triggering a **vertical upward wipe transition** that slides `daniel.jpg` out and brings `side-1.jpg` up from below while swapping the vertical edge badge from `14+ YEARS / WEB` to `USED WORLDWIDE`.
3. **Part 3 — Scroll-Scrubbed 5-Project Video Showcase (`WorksShowcase.tsx`) + Sidebar Phase 2:**
   - Transitions below the shared sticky stage into a **scroll-driven 5-item showcase progression (`01/05` → `05/05`)** playing the 5 extracted local project videos stored in `public/`.
   - As the showcase progresses (`02/05` onward), `app/page.tsx` advances the sidebar to **Phase 2**, cross-fading the circular social icons and bio into **uppercase text links (`LINKEDIN ↗`, `WORDPRESS ↗`, `BEHANCE ↗`, `DRIBBBLE ↗`, `PINTEREST ↗`)** and featured brand links (**`WPKOI ↗`** and **`WWWOWS ↗`**).

### Step 6: Shared-Ref Sidebar Dismissal & Draggable Contact Finale (`ContactSection.tsx` & `app/page.tsx`)
- **Zero-Re-Render Cross-Component Dismissal:** `app/page.tsx` passes a shared `MutableRefObject<number>` (`sidebarDismissRef`) to both `ContactSection.tsx` and `HeroSection.tsx`. Once the 5 showcase videos conclude and the Contact intro headline (*"SO... WOULD YOU MAKE SOMETHING WEIRD TOGETHER?"*) scrolls past mid-screen, `ContactSection` drives `sidebarDismissRef.current` smoothly from `0` to `1`. `HeroSection` reads that ref every frame to peel the four sidebar blocks upward in a staggered sequence until the sidebar vanishes completely.
- **Full-Bleed Draggable Poster Wall & Contact CTA:** All 15 saved cards from `lib/cards.ts` fly in from scattered off-screen coordinates and snap into a centered `5x3` poster wall behind the click-to-copy email button (`info@danielkiss.hu`). Each card tracks independent pointer drag offsets (`x`, `y`, `rot`, `z`) so users can grab and toss any poster.
- **Scroll-to-Top Action:** The bottom-right `SCROLL TO TOP` marker trigger highlights crimson (`#FF2E17`) on hover/click and smoothly scrolls back to the Hero section (`window.scrollTo({ top: 0, behavior: 'smooth' })`).
### Step 7: Ambient Film-Grain & Disturbance Noise Overlay (`FilNoiseOverlay.tsx`)
- During side-by-side visual inspection against `https://danielkiss.hu/`, a subtle analog disturbance/film-grain texture was identified across the dark background that gave the original site its tactile, gritty depth.
- Extracted and implemented this effect inside a dedicated **`FilNoiseOverlay.tsx`** component mounted as a persistent, non-interactive fullscreen layer (`fixed inset-0 pointer-events-none`) with controlled low opacity and blend mode over the WebGL canvas.
- This layer adds continuous, subtle surface noise across all sections without interfering with pointer events, text legibility, or 60fps scroll performance.

---

## 4. Debugging & Visual QA Log


| Issue / Challenge | Root Cause | Technical Resolution |
| --- | --- | --- |
| **Basic `1 → 100` loader abruptly cut into the Hero section (`Loader.tsx`)** | The initial preloader only incremented a plain counter and unmounted immediately at `100`, lacking scroll locking, the scrambling title, the live tick ruler, the tilted real card deck, and the upward curtain reveal from `danielkiss.hu` | Rebuilt `Loader.tsx` around a 3-phase state machine (`loading` → `clearing` → `lifting`) driven by a `2200ms` eased `requestAnimationFrame` loop (`000`–`100`) while locking `document.body` scroll at `y = 0`. Added a progressive character-scramble decoder (`DANIEL KISS`), a 73-tick horizontal ruler with a live red needle, and a tilted stacking deck of real cards from `lib/cards.ts` (`loading="eager"`, `decoding="sync"`). At `100`, held briefly (`260ms`), faded the inner HUD (`clearing`), and slid the curtain upward (`translate3d(0, -100%, 0)` over `740ms` with `cubic-bezier(0.77, 0, 0.175, 1)`) before restoring scroll and calling `onComplete()` |
| **Hero/sidebar animation reset & stale section updates on scroll (`HeroSection.tsx`)** | Including reactive section/navigation state (`currentSection` or `activeNav`) in the 60fps `requestAnimationFrame` `useEffect` caused the loop to tear down, re-measure mid-scroll, and reset `smoothP` whenever the user crossed into a new section (or hovered a nav link); omitting it without a ref left the right-edge telemetry (`S:SECTION`) stuck on the initial section | Decoupled state updates from the animation loop by mirroring `currentSection` and nav hover state into `activeNavRef.current`, restricting the main `useEffect` dependency array strictly to `[sidebarDismissRef]`, and initializing `smoothP` from `window.scrollY` so active nav highlights and edge telemetry update smoothly across sections without restarting the morph |
| **Works Part 1 & Part 2 scrolled vertically instead of morphing in place** | Building `WorksCarousel.tsx` (Part 1) and `WorksWPKoi.tsx` (Part 2) as stacked sections caused Part 2 to enter from the bottom after Part 1 scrolled away, breaking fidelity with the original site's single-stage feel | Coordinated both components inside `WorksSection.tsx` using a tall scroll track and a **shared pinned sticky viewport (`sticky top-0 h-screen`)**, locking both layers onto the exact same screen so the 3D carousel cross-morphs seamlessly in place into the WPKoi showcase before handing off to Part 3 |
| **Heavy, jittery scroll transitions across stacked animations** | Running high-frequency scroll calculations across multiple simultaneous transitions (hero morph, 3D carousel arc, cross-morphs, and sidebar phases) caused layout thrashing, React re-render overhead, and abrupt frame jumps on fast scrolls | Replaced scroll-event React state updates with a `requestAnimationFrame` loop using linear interpolation (`lerp` smoothing), clamped progress segments, and direct GPU-composited DOM ref mutations (`translate3d`, `scale`, `opacity`, `will-change-transform`) for consistent 60fps transitions |
| **Delayed video playback on scroll in `WorksShowcase.tsx`** | Initial placeholder/unoptimized videos suffered from buffering delays, leaving blank or stalled frames as the user scrolled through `01/05` → `05/05` | Extracted and stored the 5 real showcase videos locally in `public/` to eliminate third-party network latency, configured `<video>` tags with `preload="auto"`, `muted`, `playsInline`, and `loop`, and managed active playback triggers on scroll so each video begins playing smoothly the moment it enters view |
| **Multi-stage Works layout complexity** | Combining a 3D curved carousel, an in-place WPKoi reveal, and 5 sequential showcase videos in one monolithic file caused conflicting scroll math | Modularized into `WorksCarousel.tsx`, `WorksWPKoi.tsx`, and `WorksShowcase.tsx` under `WorksSection.tsx`, isolating the shared sticky-viewport cross-morph (Parts 1–2) from the vertical 5-video showcase (Part 3) |
| **Background video overwhelmed Hero readability** | Full-opacity video playback washed out foreground display typography | Darkened the video pass inside `HeroScene.tsx` and masked visibility behind a mouse-tracked WebGL halftone spotlight |
| **Sidebar stayed visible over the Contact poster wall** | `sidebarDismissRef` was not wired into `ContactSection.tsx`'s scroll loop, leaving dismissal stuck at `0` | Passed `sidebarDismissRef` from `app/page.tsx` into `ContactSection.tsx` and drove `0 → 1` dismissal on intro scroll so all 4 sidebar blocks peel upward cleanly |
| **Loader & Contact used synthetic placeholder cards** | Initial scaffold relied on styled CSS blocks and stock photography | Saved the real WPKoi theme cards in `public/cards/`, created `lib/cards.ts`, and wired eager-loaded images (`loading="eager"`, `decoding="sync"`) into both `Loader.tsx` and `ContactSection.tsx` |
| **`04 AWARDS`, `05 CONTACT`, and `HU` hidden behind `/side-1.jpg`** | Rigid `aspect-[4/4.2]` image container inside `justify-end` overflowed upward on standard laptop screens at 100% zoom | Locked the top header/nav with `shrink-0`, switched the bottom visual slot to `flex-1 min-h-0` with `justify-start`, and anchored the image tightly below the nav |
| **Localhost vs. Vercel layout discrepancy** | Browser cached 90% zoom on `localhost:3000` while `danielkiss.vercel.app` loaded at 100% zoom, hiding the vertical overflow locally | Standardized QA at 100% zoom (`Ctrl + 0`) across both environments and tuned sidebar spacing so it fits cleanly at any zoom level |
| **Excess gap between `KISS` and Hero portrait** | `justify-between` stretched the portrait to the far right edge | Wrapped the Stage 1 bottom hero block in `lg:w-fit` with `justify-start` and tight gaps (`lg:gap-6`) |
| **Right-edge telemetry collided with `14+ YEARS / WEB`** | Rotated telemetry string sat inside the blueprint border | Moved telemetry outside the border using `[writing-mode:vertical-rl]` at `-right-3.5` |
| **Broken carousel card image (`Ekamrika left` alt text)** | Mismatched filename/asset path on the `NEW BRAND` carousel card | Audited DevTools Network tab for `404` responses and verified exact case-sensitive asset paths in `public/` |
| **Lightweight section entrance animations (`Reveal.tsx`)** | Running GSAP ScrollTrigger alongside custom `requestAnimationFrame` scroll choreography risked timing conflicts and extra overhead | Built a custom `Reveal.tsx` wrapper using the native `IntersectionObserver` API (`up`, `tilt`, `clip` variants) for lightweight viewport-triggered entrances |
---

## 5. Build, Version Control & Deployment Workflow

1. **Local Development & Side-by-Side QA:** Ran `npm run dev` on `http://localhost:3000` beside `https://danielkiss.hu/` to inspect animation curves, hover glitches, and sidebar phase transitions.
2. **Production Build Verification:** Executed `npm run build` locally to catch strict TypeScript or Next.js bundling issues before pushing.
3. **Git & Automated Vercel CI/CD:** Committed modular feature updates and visual fixes to `main` on GitHub, triggering automatic production deployments to `https://danielkiss.vercel.app/`.
4. **Live Verification:** Hard-refreshed (`Ctrl + Shift + R`) at 100% zoom (`Ctrl + 0`) on Vercel and confirmed zero `404` errors across `/cards/*`, `/daniel.jpg`, `/side-1.jpg`, and all background/showcase videos.