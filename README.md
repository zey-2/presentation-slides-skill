# Presentation Slides Skill for Claude Code

Create interactive full-screen HTML presentations. Zero dependencies. Keyboard/touch/scroll navigation. Animated reveals. Progress bar. 6 style presets.

Describe your talk, and Claude builds a complete, self-contained HTML file you can present from any browser.

**[See the live demo](https://keithteo.ai/skills/presentation-slides-demo/)** — an interactive 10-slide showcase of what this skill produces.

## Features

- Viewport-locked slides (100dvh) with scroll-snap
- Keyboard (arrows, space, F for fullscreen), touch, and scroll navigation
- Entrance animations: fade, scale, blur, slide, per-word stagger
- Progress bar and navigation dots
- Fluid responsive scaling with `clamp()` (works on any screen)
- Counter animations for stats slides
- `prefers-reduced-motion` support
- Print stylesheet for PDF export

## 6 Style Presets

| Preset | Vibe | Best for |
|---|---|---|
| **Editorial Gravity** | Warm, confident, editorial | Keynotes, thought leadership |
| **Neon Studio** | Technical, high-energy | Tech talks, product demos |
| **Warm Signal** | Clean, professional | Client pitches, team presentations |
| **Brutalist Bold** | Loud, playful, unapologetic | Workshops, creative talks |
| **Dark Botanical** | Elegant, sophisticated | Premium keynotes, executive presentations |
| **Swiss Grid** | Minimal, precise, Bauhaus | Data presentations, design talks |

## Install

```bash
git clone https://github.com/Keith-cclarity/presentation-slides-skill.git ~/.claude/skills/presentation-slides
```

## Usage

In Claude Code, type:

```
/presentation-slides A 15-minute talk on why non-technical founders should learn Claude Code
```

Claude will ask about your audience and tone, pick a preset, and generate a complete HTML file. Open it in Chrome, press F for fullscreen, and present.

## How It Works

The skill uses the `/frontend-design` process for design thinking, then pulls motion patterns from three UI component libraries:

- **UseLayouts** - Spring physics, staggered reveals, 3D tilt
- **TripleD** - Glassmorphism, counter animations, typewriter effects
- **Neobrutal** - Hard shadows, press-in hover, bold badges

Each preset maps to a primary library, so presentations feel cohesive rather than a random mix of effects.

## Example Output

The presentation file is a single self-contained HTML file. No build step, no dependencies, no framework. Just open in a browser.

## Author

Built by [Keith Teo](https://keithteo.ai). I run Claude Code workshops in Singapore.

## License

MIT
