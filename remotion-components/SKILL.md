---
name: remotion-components
description: Reusable UI components for Remotion videos.
---

# Remotion Components Skill

High-level components that simplify common video UI tasks.

## `AnimatedText`
Unified component for text animations. Pick a mode and it handles the rest.

### Props
- `mode`: 'chars' | 'words' | 'typewriter' | 'reveal'
- `startFrame`, `durationFrames`, `delay`
- `animation`: 'fadeUp' | 'fadeIn' | 'pop' | 'glitch' (for 'chars' mode)
- `revealDirection`: 'up' | 'down' | 'left' | 'right' (for 'reveal' mode)

### Example
```tsx
<AnimatedText mode="words" startFrame={10}>
  Stunning text animations.
</AnimatedText>
```

## `KineticTitle`
Full-screen kinetic title card with headline, subheadline, and background.

### Props
- `headline`: string
- `subheadline`: (Optional) string
- `backgroundColor`, `accentColor`, `textColor`
- `background`: (Optional) ReactNode (gradient, video, etc.)

## `ProgressBar`
Animated progress bar that fills from 0% to a target value.

### Props
- `targetProgress`: 0–1
- `label`: Label text
- `showPercent`: boolean

## `VideoCallout`
Arrow + text callout for tutorials.

### Props
- `text`, `subtext`
- `arrowDirection`: 'up' | 'down' | 'left' | 'right'

## `SceneWrapper`
Global scene controls: fade in/out, letterbox, and safe zones. Wrap your entire scene in this.

### Props
- `letterbox`: '2.35:1' | '1.78:1' | false
- `fadeInDuration`, `fadeOutDuration`
