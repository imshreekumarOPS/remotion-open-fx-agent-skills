---
name: remotion-effects
description: Cinematic video effects and filters.
---

# Remotion Video Effects Skill

Visual effects that can be applied to videos or image sequences.

## Available Effects

### `VHSRetro`
Old-school analog look with noise, jitter, and scanlines.
- Props: `intensity`, `scanlineOpacity`, `colorBleed`, `animateGrain`.

### `NeonGlow`
Vibrant glowing edges with a pulsating effect.
- Props: `color`, `intensity`, `pulseSpeed`, `spread`.

### `CinematicBars`
Animated letterboxing (black bars).
- Props: `ratio` (e.g., '2.35:1'), `animate` (boolean).

### `ShakeVibrate`
Camera shake or rhythmic vibration.
- Props: `intensity`, `frequency`, `mode` ('random'|'rhythmic').

### `LightLeak`
Simulated lens light leaks using animated gradients.
- Props: `intensity`, `speed`, `color`.

### `Mirror`
Reflects the scene along an axis (horizontal, vertical, or quad).
- Props: `mode` ('horizontal'|'vertical'|'quad').

### `SpeedRamp`
Control playback speed dynamically using segments.
- Props: `segments` (array of `{ speed, duration }`).

### `DreamBokeh`
Soft, ethereal bokeh overlay.
- Props: `intensity`, `color`.

### `RGBSplit`
Chromatic aberration/color separation effect.
- Props: `intensity`, `angle`.

### `OutlineDuotone`
Converts image to two colors with an optional edge outline.
- Props: `color1`, `color2`, `outlineColor`.

## Usage Example
```tsx
<VHSRetro intensity={0.5}>
  <AbsoluteFill>
    <Video src={...} />
  </AbsoluteFill>
</VHSRetro>
```
