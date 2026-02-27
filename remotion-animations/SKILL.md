---
name: remotion-animations
description: Entrance, Exit, Attention, Text, and 3D animations for Remotion.
---

# Remotion Animations Skill

This skill provides a set of high-performance, reusable animations for Remotion projects.

## Entrance Animations (`src/animations/entrance.ts`)

Entrance animations take an `EntranceOptions` object and return a `CSSProperties` object.

### Options
- `frame`: Current frame (from `useCurrentFrame()`).
- `startFrame`: (Optional) Frame where the animation starts. Default: `0`.
- `durationFrames`: (Optional) Duration of the animation. Default: `30`.
- `easing`: (Optional) Easing function (e.g., `easeOutCubic`).

### Available Animations
- `fadeIn`: Simple opacity fade.
- `slideInLeft`, `slideInRight`, `slideInUp`, `slideInDown`: Slide with fade. Props: `distance` (px).
- `scaleIn`: Scale from `fromScale` to 1. Props: `fromScale`.
- `popIn`: Elastic scale-in. Props: `fromScale`.
- `flipInY`, `flipInX`: 3D card-style flip.
- `revealFromLeft`, `revealFromBottom`: Clip-path reveal.
- `irisIn`: Circular expansion reveal.
- `flyIn`: Bottom slide + scale.
- `glideIn`: Subtle professional slide. Props: `direction` ('up'|'down'|'left'|'right').

### Usage Example
```tsx
import { fadeIn, slideInUp } from 'remotion-fx';

const MyComponent = () => {
    const frame = useCurrentFrame();
    return (
        <div style={{
            ...fadeIn({ frame, startFrame: 10 }),
            ...slideInUp({ frame, startFrame: 10, distance: 40 })
        }}>
            Hello World
        </div>
    );
};
```

## Exit Animations (`src/animations/exit.ts`)

Similar to entrance animations but for animating elements out.

### Available Animations
- `fadeOut`, `slideOutLeft`, `slideOutRight`, `slideOutUp`, `slideOutDown`, `scaleOut`, `irisOut`, `burstOut`.

## Attention Animations (`src/animations/attention.ts`)

Looping animations to draw focus.

### Available Animations
- `pulse`: Rhythmic scaling.
- `shake`: horizontal oscillation.
- `bounce`: Vertical bounce loop.
- `wiggle`: Random jitter.
- `flash`: Rapid opacity toggle.
- `swing`: Pendulum rotation.
- `heartbeat`: Double-pulse effect.
- `glimmer`: Moving gradient shimmer.

## Text Animations (`src/animations/text.tsx`)

Specialized components for text reveal.

### Components
- `CharReveal`: Animates each character individually. Props: `animation` ('fadeUp', 'fadeIn', 'pop', 'glitch').
- `WordReveal`: Animates word by word.
- `Typewriter`: Classic typewriter effect.
- `LineReveal`: Masked reveal (text sliding from behind an invisible bar).
- `AnimatedText`: Unified component that wraps all modes below.

## Advanced Text Animations (`src/animations/advancedText.tsx`)

More complex, high-end text effects.

### Available Animations
- `ScrambleText`: Characters scramble before revealing. Props: `scrambleChars`.
- `NeonText`: Glowing neon effect. Props: `color`, `flicker`.
- `ThreeDText`: Simulated 3D depth layers. Props: `depth`, `color`.
- `TextMorph`: Morphs from one string to another. Props: `from`, `to`.
- `HandwrittenText`: SVG-based draw-on effect. Props: `color`, `strokeWidth`.
- `OutlineText`: Animated outline reveal. Props: `outlineColor`, `fillColor`.
- `GradientText`: Animated moving gradient text. Props: `colors`.

## 3D Animations (`src/animations/threed.ts`)

- `tiltIn`: Rotate from below.
- `cardFlip`: Returns `{ front, back }` styles for double-sided elements.
- `pushFromDepth`: Element flies toward camera.
- `parallax`: Sublte depth move based on scroll/frame.
