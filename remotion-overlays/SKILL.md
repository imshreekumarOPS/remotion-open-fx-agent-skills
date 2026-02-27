---
name: remotion-overlays
description: Color grading, particles, shapes, and lower thirds.
---

# Remotion Overlays Skill

Static and dynamic overlays to enhance visuals.

## Color Grading (`src/overlays/colorGrade.tsx`)
Apply cinematic color profiles.
- `CinematicGrade`, `WarmGrade`, `CoolGrade`, `VintageGrade`, `BlackAndWhiteGrade`.
- Utilities: `Vignette`, `Letterbox` (black bars).

## Particles (`src/overlays/particles.tsx`)
- `Confetti`: Burst of colorful shapes.
- `DustParticles`: Subtle floating dust.
- `Bokeh`: Out-of-focus light spots.

## Noise & Texture (`src/overlays/noise.tsx`)
- `FilmGrain`: Texture for a filmic look.
- `Scanlines`: Retro CRT scanlines.
- `ChromaticAberration`: Color fringing.
- `ExposureVignette`: Brightness-based vignette.

## Shapes (`src/overlays/shapes.tsx`)
- `AnimatedCircle`: Rotating/scaling geometric circle.
- `AnimatedLine`: Moving lines.
- `KineticGradient`: animated background colors.
- `AnimatedProgressBar`: Shape-based progress.

## Lower Thirds (`src/overlays/lowerThirds.tsx`)
- `LowerThird`: Standard name/title banner.
- `KineticLowerThird`: Modern, aggressive animated banner.
