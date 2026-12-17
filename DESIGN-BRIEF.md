# Flowritee final draft — design brief

Concept: **The notebook, perfected.** A coaching academy's page set like a beautifully
printed study notebook: warm paper, ink, ruled hairlines, marginalia labels, precise
diagrams. Richness from craft — type, diagrams, material, motion — never from imagery.
No AI paintings, no stock photos, no effect soup; also not bare: every section carries
a drawn diagram, a data row, or a typographic moment.

## Colour (discipline: ink, paper, one accent, one support)
- Paper `#f4f1ea`, sheet `#fbf9f4`, mist `#ece7db`
- Ink `#171512`, soft ink `#55504a`, faint `#8a8478`
- Accent ultramarine `#2140c8` (links, electrons, active states)
- Support ochre `#b97e14` (markers, figure numbers — sparingly)
- Night section `#141310` with paper text (FAQ), one dark rhythm beat

## Type
- Display: Georgia/New York serif, tight tracking, italic accent words
- Text/UI: system grotesque (SF/Helvetica), optical sizes, -0.01em tracking
- Labels/data: ui-monospace, uppercase, letterspaced — notebook marginalia
- Scale: hero clamp(3.2rem→6.5rem); section heads clamp(2.2→3.6rem); body 17px/1.6

## Material (paper-portfolio)
Warm stock never pure white, ink never pure black, SVG fibre grain overlay at low
opacity, faint ruled grid in hero only, registration/crop marks on figure plates,
hairline rules instead of card borders/shadows. Nothing overshoots; paper doesn't bounce.

## Motion (apple-design + animated-website + game-feel)
Content visible by default, final values in markup; motion enhances only, never gates.
Press feedback on pointer-down (scale .97, 100ms). Quiet staggered reveals
(translateY 14px, spring-ish cubic-bezier), low-amplitude parallax (single-digit px,
one rAF loop, parks when idle), accordion/tab transitions interruptible, hover lift 2px
+ underline draw (design-taste rule 5). No marquee, flip words, shimmer, magnetic
buttons, intro splash, circular gallery — the rejected maximalism stays rejected.

## 3D (threejs-scene-setup + materials-lighting + shader-programming)
One moment only: hero "Fig. 01" orbital sculpture — glass core with custom fresnel
rim shader, three tilted orbit rings, electron spheres, key+fill lighting, mouse-reactive
tilt, scroll-scrubbed rotation. Import map, DPR capped at 2, pauses offscreen,
lazy-init after first paint, line-drawn SVG atom fallback behind canvas if WebGL/CDN fails.

## Performance (performance-optimization)
Single file <400KB, zero raster images, no layout shift (reserved canvas box),
one rAF loop total, no per-frame allocations in hot paths, passive listeners.

## Section rhythm (one idea per screen, equal edges — design-taste)
Nav → Hero (type + 3D plate + fact row) → subject index strip → Services (4 diagram
rows) → About/Mission/Commitment + pathway diagram → Courses (sticky head, expandable
tracks) → Why choose us (6 + test-cycle diagram) → Gallery/Events/News honest index →
FAQ (dark) → Admission form → Contact/offices → Footer at cover scale. Login dialog.

## Skills applied
apple-design (press/spring/translucency/type), hallmark (anti-slop gates, sloplint),
design-taste-frontend (one section/screen, equal edges, hover layer, plain copy),
animated_website_building (content first, final values, verify), paper-portfolio
(material, grain, marginalia, no bounce), threejs ×2 + shader (hero object),
game-feel/game-visuals (tasteful juice: press, spring accordion, satisfying tabs),
performance-optimization (budget, DPR cap, pause offscreen).
Skipped as irrelevant: roblox, ai-shorts, board-teaching, browser-extension,
bulk-sorting, avatar, game-design.
