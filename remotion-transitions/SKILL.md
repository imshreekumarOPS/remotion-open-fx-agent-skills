---
name: remotion-fx
description: Seamless transitions between scenes.
---

# Remotion Transitions Skill

Smoother way to switch from one shot to another.

## Wipe Transitions (`src/transitions/wipe.ts`)
- `wipeLeft`, `wipeRight`, `wipeUp`, `wipeDown`.
- `wipeDiagonal`.
- `barnDoors`: Opens from center.
- `irisTransition`: Circular iris in/out.

## Zoom & Camera (`src/transitions/zoom.ts`)
- `crossDissolve`: Standard cross-fade.
- `zoomIn`, `zoomOut`: Direct zoom move.
- `pushLeft`, `pushRight`: Sliding one scene over another.
- `dollyZoom`: Vertigo effect transition.
- `flashCut`: Quick white flash.

## Blur Transitions (`src/transitions/blur.ts`)
- `crossBlur`: Fades while blurring.
- `focusPull`: Shifts focus depth.
- `motionBlurWipe`: Directional blur wipe.

## Creative Transitions (`src/transitions/creative.tsx`)
- `rgbSplitTransition`: Chromatic split during cut.
- `pixelate`: Mosaic-style reveal block.
- `GlitchOverlay`: Heavy digital interference.
- `vhsRewind`: Fast reverse effect.
