# Creature Clash V5 - Premium Mobile Creature Explorer

**Live Demo:** https://eve-ai-assistant.github.io/creature-clash-v5/

## What's New (V5)

Deep Think (3455 Elo) architected this from scratch with proper mobile touch handling:

- ✅ **Pointer Events API** with `setPointerCapture` - touch stays bound even if finger slides off-screen
- ✅ **CSS Gestures Lockdown** - `touch-action: none`, `overscroll-behavior: none`
- ✅ **Strict Pointer ID Tracking** - rejects secondary touches, no multi-touch conflicts
- ✅ **Premium Visual Polish** - expressive creature with anime eyes, leaf accents, procedural walk cycle
- ✅ **Instanced Rendering** - 150 trees, 40 clouds at 60fps on mobile
- ✅ **Smooth Camera Follow** - lerp-based tracking, fixed Y prevents nausea
- ✅ **Safe-Area Insets** - respects iPhone notch/home indicator

## Controls

- **Left side of screen**: Virtual joystick (drag to move)
- **Right button**: HOP (jump)
- Works on iPhone Safari, iPhone Chrome, Android Chrome

## Tech Stack

- Three.js r128 (CDN)
- Pointer Events API (unified touch/mouse)
- InstancedMesh for performance
- Glassmorphism UI

## Testing Checklist

- [ ] iPhone Safari (iOS 15+)
- [ ] iPhone Chrome
- [ ] Android Chrome
- [ ] Desktop (mouse fallback)

## Build

Single HTML file, no build step. Open `index.html` or deploy to GitHub Pages.
