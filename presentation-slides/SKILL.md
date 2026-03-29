---
name: presentation-slides
description: Create interactive full-screen HTML presentations with scroll-snap, keyboard nav, animated reveals, and multiple style presets. Uses /frontend-design process and UI component catalogues. For talks, workshops, pitches, or any screen presentation.
---

# Presentation Slides Skill

Create interactive full-screen HTML presentations as a single self-contained file. Zero dependencies. Keyboard/touch navigation. Scroll-snap. Animated reveals. Multiple style presets powered by the UI component catalogues.

**This is NOT for social carousels** (use `/linkedin-carousel`, `/ig-carousel`, `/tiktok-slides` for those). This is for **screen presentations** — talks, workshops, pitches, demos, lectures.

**IMPORTANT:** Always invoke `/frontend-design` before building. Use it for design thinking, layout decisions, and illustration choices. Never produce generic slides.

## How to Use

The user provides a topic, outline, or content via `$ARGUMENTS`. Generate a complete HTML file.

Save output to: `content/presentation-{topic-slug}.html`

After generating, tell the user: **Open in browser. Navigate with arrow keys, Space, or swipe. Press F for fullscreen.**

---

## Architecture — Non-Negotiable

Every presentation is a single HTML file with all CSS and JS inline. Zero external dependencies except Google Fonts / Fontshare.

```
presentation.html    # Self-contained
assets/              # Images only, if any
```

### Viewport-Locked Slides

Every slide = one full viewport. No scrolling within a slide.

```css
html {
  scroll-snap-type: y mandatory;
  overflow-y: scroll;
  scroll-behavior: smooth;
}

.slide {
  width: 100vw;
  height: 100vh;
  height: 100dvh; /* Mobile dynamic viewport */
  overflow: hidden;
  scroll-snap-align: start;
  position: relative;
}
```

### Fluid Responsive Scaling

ALL typography and spacing use `clamp()`. No media queries for sizing.

```css
:root {
  /* Typography — MUST use clamp() */
  --title-size: clamp(2rem, 6vw, 5rem);
  --subtitle-size: clamp(1rem, 2.5vw, 1.5rem);
  --body-size: clamp(0.875rem, 1.5vw, 1.25rem);
  --label-size: clamp(0.625rem, 1vw, 0.875rem);

  /* Spacing — MUST use clamp() */
  --slide-padding: clamp(1.5rem, 5vw, 5rem);
  --content-gap: clamp(1rem, 2.5vw, 2.5rem);

  /* Animation */
  --ease-out-expo: cubic-bezier(0.16, 1, 0.3, 1);
  --ease-spring: cubic-bezier(0.34, 1.56, 0.64, 1);
  --duration-normal: 0.6s;
  --duration-slow: 1s;
}
```

Only use media queries for hiding non-essential elements on very short viewports:

```css
@media (max-height: 600px) { .slide-footer, .nav-dots { display: none; } }
@media (max-height: 500px) { .slide-subtitle { display: none; } }
```

---

## Required JavaScript Controller

Every presentation MUST include this controller class. Adapt the interaction patterns from the UI component catalogues (see "Motion & Interaction Patterns" section).

```javascript
class SlidePresentation {
  constructor() {
    this.slides = document.querySelectorAll('.slide');
    this.currentSlide = 0;
    this.isTransitioning = false;

    this.setupIntersectionObserver();
    this.setupKeyboardNav();
    this.setupTouchNav();
    this.setupWheelNav();
    this.setupProgressBar();
    this.setupNavDots();
    this.setupFullscreen();
  }

  // Intersection Observer — triggers .visible class for CSS animations
  setupIntersectionObserver() {
    const observer = new IntersectionObserver((entries) => {
      entries.forEach(entry => {
        if (entry.isIntersecting) {
          entry.target.classList.add('visible');
          this.currentSlide = [...this.slides].indexOf(entry.target);
          this.updateProgressBar();
          this.updateNavDots();
        }
      });
    }, { threshold: 0.5 });
    this.slides.forEach(slide => observer.observe(slide));
  }

  // Keyboard: arrows, space, page up/down
  setupKeyboardNav() {
    document.addEventListener('keydown', (e) => {
      if (e.key === 'ArrowDown' || e.key === 'ArrowRight' || e.key === ' ' || e.key === 'PageDown') {
        e.preventDefault();
        this.goToSlide(this.currentSlide + 1);
      } else if (e.key === 'ArrowUp' || e.key === 'ArrowLeft' || e.key === 'PageUp') {
        e.preventDefault();
        this.goToSlide(this.currentSlide - 1);
      } else if (e.key === 'Home') {
        e.preventDefault();
        this.goToSlide(0);
      } else if (e.key === 'End') {
        e.preventDefault();
        this.goToSlide(this.slides.length - 1);
      } else if (e.key === 'f' || e.key === 'F') {
        this.toggleFullscreen();
      }
    });
  }

  // Touch/swipe support
  setupTouchNav() {
    let startY = 0;
    document.addEventListener('touchstart', (e) => { startY = e.touches[0].clientY; });
    document.addEventListener('touchend', (e) => {
      const diff = startY - e.changedTouches[0].clientY;
      if (Math.abs(diff) > 50) {
        this.goToSlide(this.currentSlide + (diff > 0 ? 1 : -1));
      }
    });
  }

  // Mouse wheel with debounce
  setupWheelNav() {
    let lastWheel = 0;
    document.addEventListener('wheel', (e) => {
      const now = Date.now();
      if (now - lastWheel < 800) return;
      lastWheel = now;
      if (e.deltaY > 0) this.goToSlide(this.currentSlide + 1);
      else if (e.deltaY < 0) this.goToSlide(this.currentSlide - 1);
    }, { passive: true });
  }

  // Progress bar
  setupProgressBar() {
    const bar = document.querySelector('.progress-bar');
    if (bar) this.progressBar = bar;
  }

  updateProgressBar() {
    if (this.progressBar) {
      const pct = ((this.currentSlide + 1) / this.slides.length) * 100;
      this.progressBar.style.width = pct + '%';
    }
  }

  // Navigation dots
  setupNavDots() {
    const nav = document.querySelector('.nav-dots');
    if (!nav) return;
    this.slides.forEach((_, i) => {
      const dot = document.createElement('button');
      dot.className = 'nav-dot' + (i === 0 ? ' active' : '');
      dot.setAttribute('aria-label', `Go to slide ${i + 1}`);
      dot.addEventListener('click', () => this.goToSlide(i));
      nav.appendChild(dot);
    });
    this.navDots = nav.querySelectorAll('.nav-dot');
  }

  updateNavDots() {
    if (!this.navDots) return;
    this.navDots.forEach((dot, i) => {
      dot.classList.toggle('active', i === this.currentSlide);
    });
  }

  // Fullscreen toggle (F key)
  setupFullscreen() { /* bound in keydown */ }
  toggleFullscreen() {
    if (!document.fullscreenElement) document.documentElement.requestFullscreen();
    else document.exitFullscreen();
  }

  goToSlide(index) {
    if (index < 0 || index >= this.slides.length) return;
    this.slides[index].scrollIntoView({ behavior: 'smooth' });
  }
}

document.addEventListener('DOMContentLoaded', () => new SlidePresentation());
```

---

## Entrance Animations

Elements with `.reveal` start hidden and animate in when their slide gets `.visible`.

```css
/* === Base reveal — fade + slide up === */
.reveal {
  opacity: 0;
  transform: translateY(30px);
  transition: opacity var(--duration-normal) var(--ease-out-expo),
              transform var(--duration-normal) var(--ease-out-expo);
}
.slide.visible .reveal {
  opacity: 1;
  transform: translateY(0);
}

/* Stagger children */
.reveal:nth-child(1) { transition-delay: 0.1s; }
.reveal:nth-child(2) { transition-delay: 0.2s; }
.reveal:nth-child(3) { transition-delay: 0.3s; }
.reveal:nth-child(4) { transition-delay: 0.4s; }
.reveal:nth-child(5) { transition-delay: 0.5s; }
.reveal:nth-child(6) { transition-delay: 0.6s; }

/* === Scale In (from TripleD scroll-reveal) === */
.reveal-scale {
  opacity: 0;
  transform: scale(0.9);
  transition: opacity var(--duration-normal), transform var(--duration-normal) var(--ease-spring);
}
.slide.visible .reveal-scale { opacity: 1; transform: scale(1); }

/* === Slide from Left (from UseLayouts feature-carousel) === */
.reveal-left {
  opacity: 0;
  transform: translateX(-50px);
  transition: opacity var(--duration-normal), transform var(--duration-normal) var(--ease-out-expo);
}
.slide.visible .reveal-left { opacity: 1; transform: translateX(0); }

/* === Slide from Right === */
.reveal-right {
  opacity: 0;
  transform: translateX(50px);
  transition: opacity var(--duration-normal), transform var(--duration-normal) var(--ease-out-expo);
}
.slide.visible .reveal-right { opacity: 1; transform: translateX(0); }

/* === Blur In (cinematic, from TripleD staggered-hero) === */
.reveal-blur {
  opacity: 0;
  filter: blur(10px);
  transition: opacity var(--duration-slow), filter var(--duration-slow) var(--ease-out-expo);
}
.slide.visible .reveal-blur { opacity: 1; filter: blur(0); }

/* === Per-word stagger (from TripleD auto-revealing-heading) === */
.reveal-word span {
  display: inline-block;
  opacity: 0;
  transform: translateY(20px);
  transition: opacity 0.4s var(--ease-out-expo), transform 0.4s var(--ease-out-expo);
}
.slide.visible .reveal-word span { opacity: 1; transform: translateY(0); }
/* JS splits headline into <span> per word, sets transition-delay: i * 60ms */
```

---

## Motion & Interaction Patterns from UI Libraries

These are the specific patterns to draw from. **Adapt to vanilla HTML/CSS/JS** (presentations are zero-dependency).

### From UseLayouts (27 micro-interactions)

| Pattern | Source Component | Use In Presentations |
|---|---|---|
| **Spring pill indicator** | `discrete-tabs`, `bento-card` | Tab/section indicators that slide between items with spring easing |
| **Staggered list entry** | `stacked-list` | Bullet points / feature lists entering one-by-one |
| **3D tilt on hover** | `3d-book` | Interactive cards that respond to cursor. `perspective: 1000px` + `rotateY/X` mapped to mouse position |
| **Auto-play progress** | `vertical-tabs` | Auto-advancing slides with visible countdown bar |
| **Morphing input/search** | `morphing-input` | Per-character `rotateX` flip for text swaps (stat reveals, word cycling) |
| **Status button states** | `status-button` | Loading → success micro-animations for demo slides |
| **Expandable gallery** | `expandable-gallery` | Collapsed image stack → expanded grid on click. FLIP animation technique |
| **Magnetic effect** | TripleD `magnetic` | Cursor-following magnetic pull on key elements (CTAs, featured items) |
| **Feature carousel stack** | `feature-carousel` | Image card stack with active/prev/next offset + rotation |
| **Direction-aware transitions** | `vertical-tabs` | Content slides up/down based on navigation direction |

### From TripleD (137 page blocks)

| Pattern | Source Component | Use In Presentations |
|---|---|---|
| **Staggered hero** | `staggered-hero`, `hero-section` | Title slide with per-word cascade reveal |
| **Counter animation** | `stats-section`, `counter-up` | Animated numbers for data/stats slides |
| **Dynamic spotlight** | `dynamic-spotlight-cta` | Cursor-following radial gradient that reveals text. `background-clip: text` |
| **Floating gradient blobs** | `floating-gradient` | Atmospheric animated background. Multiple `radial-gradient` layers with `@keyframes` |
| **Typewriter effect** | `typewriter` | Code demos, quote reveals. JS `setInterval` adding characters + CSS blinking cursor |
| **Flip text** | `flip-text` | 3D word rotation for cycling through concepts. `rotateX(90deg)` + `blur` |
| **Interactive timeline** | `interactive-timeline` | Scroll-triggered milestone reveals for roadmap slides |
| **Glassmorphism cards** | `feature-cards-block` | `backdrop-filter: blur(12px)` cards over gradient backgrounds |
| **Glowing waves** | `glowy-waves-hero` | Hero slide atmospheric effect |
| **Holographic wall** | `holographic-wall` | SVG pattern + radial gradient mask following cursor for specialty slides |

### From Neobrutal (21 components)

| Pattern | Source Component | Use In Presentations |
|---|---|---|
| **Hard shadow cards** | `Card` | `border: 2px solid black; box-shadow: 4px 4px 0 0 black` for bold layouts |
| **Press-in hover** | `Button` | `translate(1px,1px)` + shadow disappears on interaction |
| **Progress bar** | `Progress` | Bold bordered progress indicator |
| **Accordion** | `Accordion` | Expandable content sections within a slide |
| **Bold badges** | `Badge` | Section labels, tags. Black border + flat accent colour |
| **Toast notifications** | `Toast` | Slide-in callouts or annotations |

---

## Style Presets

Choose ONE preset per presentation. Each maps to a primary UI library and defines the complete visual system.

### Preset 1: Editorial Gravity

**Vibe:** Confident, warm, editorial. Like a premium magazine presentation.
**Primary library:** TripleD (page blocks) + UseLayouts (micro-interactions)
**Best for:** Keynotes, thought leadership, workshop intros

```css
:root {
  --bg-primary: #faf8f5;
  --bg-accent: #1a1612;
  --text-primary: #1a1612;
  --text-secondary: #6b5e52;
  --accent: #c4450a;
  --accent-soft: rgba(196, 69, 10, 0.08);
  --surface: #ffffff;
  --rule: #e2ddd6;
  --font-display: 'Fraunces', serif;
  --font-body: 'Work Sans', sans-serif;
}
```

**Signature elements:**
- Oversized serif headlines with per-word stagger reveal (from `staggered-hero`)
- Thin horizontal rules as section dividers
- Accent colour used sparingly (one element per slide)
- Floating gradient blob as atmosphere on title/closing slides (from `floating-gradient`)
- Counter animations for stat slides (from `counter-up`)

**Title slide:** Dark `--bg-accent` background, oversized `Fraunces` headline fading in word-by-word, subtle floating gradient blob in accent colour
**Content slides:** Light `--bg-primary`, left-aligned content, generous whitespace, one accent detail per slide
**Closing slide:** Matches title slide. CTA with magnetic hover effect (from `magnetic`)

---

### Preset 2: Neon Studio

**Vibe:** Technical, high-energy, future-forward. For dev talks and product demos.
**Primary library:** TripleD (glassmorphism blocks) + UseLayouts (carousels, tabs)
**Best for:** Tech talks, product demos, developer audiences

```css
:root {
  --bg-primary: #0a0f1c;
  --bg-secondary: #111827;
  --text-primary: #f0f0f0;
  --text-secondary: #9ca3af;
  --accent: #00ffcc;
  --accent-glow: rgba(0, 255, 204, 0.2);
  --accent-secondary: #ff6b9d;
  --surface: rgba(255, 255, 255, 0.05);
  --rule: rgba(255, 255, 255, 0.08);
  --font-display: 'Clash Display', sans-serif;
  --font-body: 'Satoshi', sans-serif;
}
```

**Font source:** Fontshare (free) — `https://api.fontshare.com/v2/css?f[]=clash-display@700&f[]=satoshi@400;500;700&display=swap`

**Signature elements:**
- Dynamic spotlight following cursor on title slide (from `dynamic-spotlight-cta`)
- Glassmorphism cards with `backdrop-filter: blur(12px)` (from `feature-cards-block`)
- Neon glow on accent elements: `box-shadow: 0 0 20px var(--accent-glow)`
- Grid pattern background: thin white lines at 3% opacity
- Code blocks with typewriter reveal (from `typewriter`)
- Flip text for cycling feature names (from `flip-text`)

**Title slide:** Deep dark with subtle grid, headline with dynamic spotlight cursor effect, neon accent glow
**Content slides:** Dark with glassmorphism cards, code in monospace with typewriter entry
**Closing slide:** Full neon glow CTA with magnetic hover

---

### Preset 3: Warm Signal

**Vibe:** Clean, confident, approachable. Professional without being corporate.
**Primary library:** UseLayouts (spring physics) + TripleD (page sections)
**Best for:** Client pitches, team presentations, workshops

```css
:root {
  --bg-primary: #ffffff;
  --bg-warm: #faf6f1;
  --text-primary: #1a1a1a;
  --text-secondary: #555555;
  --accent: #e8642c;
  --accent-soft: rgba(232, 100, 44, 0.08);
  --surface: #f5f5f5;
  --rule: #e5e5e5;
  --font-display: 'DM Serif Display', serif;
  --font-body: 'Inter', sans-serif;
}
```

**Signature elements:**
- Clean split layouts (text left, visual right) with direction-aware transitions (from `vertical-tabs`)
- Spring pill indicator for section navigation (from `discrete-tabs`)
- Feature carousel card stack for multi-item slides (from `feature-carousel`)
- Staggered list entry for bullet points (from `stacked-list`)
- Numbered section markers with counter animation

**Title slide:** White background, large serif headline, warm accent rule below, fade-in with subtle scale
**Content slides:** Alternating white/warm-white, split layouts, spring-animated tabs
**Closing slide:** Warm background with accent CTA, expandable contact details

---

### Preset 4: Brutalist Bold

**Vibe:** Loud, playful, unapologetic. Stands out in a sea of boring decks.
**Primary library:** Neobrutal (complete design system)
**Best for:** Workshop content, creative talks, developer audiences, internal presentations

```css
:root {
  --bg-primary: #f0eefc;
  --bg-white: #ffffff;
  --text-primary: #000000;
  --accent: #B6ACE4;
  --accent-alt: #97ee88;
  --black: #000000;
  --shadow-brutal: 4px 4px 0px 0px var(--black);
  --shadow-brutal-lg: 8px 8px 0px 0px var(--black);
  --font-display: 'Space Grotesk', sans-serif;
  --font-body: 'Space Grotesk', sans-serif;
}
```

**Signature elements:**
- Hard shadow cards: `border: 2px solid black; box-shadow: 8px 8px 0 0 black` (from Neobrutal `Card`)
- Press-in hover on interactive elements (from Neobrutal `Button`)
- Bold bordered badges for slide labels (from Neobrutal `Badge`)
- Flat, saturated accent colours. Zero gradients.
- Visible structure: borders, shadows, no subtlety
- Progress bar with neobrutal styling (from Neobrutal `Progress`)
- Accent colour rotation between slides (lavender, mint, peach, sky, lemon)

**Title slide:** White card with `--shadow-brutal-lg` centered on accent background, headline in heavy weight
**Content slides:** Hard shadow cards on coloured backgrounds, rotating accent per section
**Closing slide:** Bold black background, white text, accent CTA with press-in effect

**Theme variants** (swap per section for energy):
- Lavender: `#B6ACE4` / `#f0eefc`
- Mint: `#97ee88` / `#eefbec`
- Peach: `#f5a8a8` / `#fef0f0`
- Sky: `#88c8ee` / `#ecf5fb`
- Lemon: `#f5e888` / `#fefaec`

---

### Preset 5: Dark Botanical

**Vibe:** Elegant, sophisticated, premium. High-end keynote energy.
**Primary library:** TripleD (glassmorphism, atmospheric effects)
**Best for:** Keynotes, premium product reveals, executive presentations

```css
:root {
  --bg-primary: #0f0f0f;
  --bg-deep: #080808;
  --text-primary: #e8e4df;
  --text-secondary: #9a9590;
  --accent-warm: #d4a574;
  --accent-pink: #e8b4b8;
  --accent-gold: #c9b896;
  --surface: rgba(255, 255, 255, 0.04);
  --rule: rgba(255, 255, 255, 0.06);
  --font-display: 'Cormorant', serif;
  --font-body: 'IBM Plex Sans', sans-serif;
}
```

**Signature elements:**
- Abstract soft gradient circles (blurred CSS radial-gradients, 2-3 overlapping)
- Thin vertical accent lines (1px gold or pink, partial height)
- Slow cinematic reveals: `duration: 1s`, scale from `0.95` with blur fade (from `staggered-hero` slowed down)
- Counter-up for stat reveals with gold numerals (from `counter-up`)
- Italic signature typography for pull quotes
- Glowing waves on title slide (from `glowy-waves-hero`)
- **No illustrations. Only abstract CSS shapes.**

---

### Preset 6: Swiss Grid

**Vibe:** Minimal, precise, Bauhaus-inspired. Maximum clarity.
**Primary library:** UseLayouts (precise micro-interactions)
**Best for:** Data presentations, design talks, structured content

```css
:root {
  --bg-primary: #ffffff;
  --bg-secondary: #f5f5f5;
  --text-primary: #000000;
  --text-secondary: #666666;
  --accent: #ff3300;
  --surface: #f0f0f0;
  --rule: #000000;
  --font-display: 'Archivo', sans-serif;
  --font-body: 'Nunito', sans-serif;
}
```

**Signature elements:**
- Visible grid: thin black lines at 5% opacity creating structure
- Asymmetric layouts: content deliberately off-centre
- Red accent used only for ONE element per slide
- Strong typographic hierarchy: massive display vs. small body
- Geometric shapes: circles, lines, rectangles as structural decoration
- Direction-aware slide transitions (from `vertical-tabs`)
- Minimal motion: fast, precise, no spring physics. `ease-out` only, 300ms max.

---

## Content Density Rules

Hard limits per slide type. Do not exceed.

| Slide Type | Max Content |
|---|---|
| **Title** | 1 headline + 1 subtitle (+ optional tagline) |
| **Section divider** | 1 section number + 1 section name |
| **Content** | 1 headline + 4-6 bullet points OR 1 headline + 2 short paragraphs |
| **Feature grid** | 1 headline + max 6 cards (3x2) |
| **Stats** | 1 headline + max 4 stat numbers |
| **Quote** | 1 quote (max 3 lines) + attribution |
| **Image** | 1 headline + 1 image (max 60vh height) |
| **Code** | 1 headline + max 15 lines of code |
| **Comparison** | 1 headline + 2 columns |
| **Closing/CTA** | 1 headline + 1 action line + contact details |

**If content doesn't fit, add a slide. Never shrink text to fit.**

---

## Slide Type Templates

### Title Slide

```html
<section class="slide title-slide">
  <div class="slide-bg"><!-- Preset-specific atmosphere: gradient blobs, grid, shapes --></div>
  <div class="slide-content">
    <p class="reveal label">PRESENTATION LABEL</p>
    <h1 class="reveal reveal-word">The Main Headline Here</h1>
    <p class="reveal subtitle">Supporting line — one sentence max</p>
    <div class="reveal author">
      <span class="author-name">Speaker Name</span>
      <span class="author-detail">Role / Date</span>
    </div>
  </div>
</section>
```

### Content Slide

```html
<section class="slide">
  <div class="slide-content">
    <p class="reveal label">SECTION NAME</p>
    <h2 class="reveal">Slide Headline</h2>
    <div class="reveal body-content">
      <p>Content here. One idea per slide.</p>
    </div>
  </div>
  <div class="slide-footer">
    <span class="slide-number">03 / 12</span>
  </div>
</section>
```

### Stats Slide

```html
<section class="slide stats-slide">
  <div class="slide-content">
    <h2 class="reveal">The Numbers</h2>
    <div class="stats-grid reveal">
      <div class="stat">
        <span class="stat-number" data-target="85">0</span>
        <span class="stat-unit">%</span>
        <span class="stat-label">Conversion rate</span>
      </div>
      <!-- Use counter-up animation from TripleD counter-up component -->
    </div>
  </div>
</section>
```

### Code Slide

```html
<section class="slide code-slide">
  <div class="slide-content">
    <h2 class="reveal">Code Example</h2>
    <pre class="reveal code-block"><code><!-- Use typewriter reveal from TripleD typewriter --></code></pre>
  </div>
</section>
```

### Quote Slide

```html
<section class="slide quote-slide">
  <div class="slide-content">
    <blockquote class="reveal-blur">
      <p>"The quote text here, max three lines."</p>
      <cite>Attribution</cite>
    </blockquote>
  </div>
</section>
```

---

## Progress Bar & Navigation Dots

```css
/* Progress bar — fixed top */
.progress-bar-track {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 3px;
  background: var(--rule);
  z-index: 1000;
}
.progress-bar {
  height: 100%;
  background: var(--accent);
  width: 0%;
  transition: width 0.3s ease;
}

/* Navigation dots — fixed right */
.nav-dots {
  position: fixed;
  right: clamp(0.75rem, 2vw, 2rem);
  top: 50%;
  transform: translateY(-50%);
  display: flex;
  flex-direction: column;
  gap: 8px;
  z-index: 1000;
}
.nav-dot {
  width: 8px;
  height: 8px;
  border-radius: 50%;
  border: none;
  background: var(--text-secondary);
  opacity: 0.3;
  cursor: pointer;
  transition: opacity 0.3s, transform 0.3s;
  padding: 0;
}
.nav-dot.active {
  opacity: 1;
  transform: scale(1.4);
  background: var(--accent);
}
```

---

## Background Effects

Use preset-appropriate atmospheric effects. Never mix styles.

```css
/* Gradient mesh (Editorial Gravity, Dark Botanical) */
.bg-gradient-mesh {
  background:
    radial-gradient(ellipse at 20% 80%, rgba(var(--accent-rgb), 0.15) 0%, transparent 50%),
    radial-gradient(ellipse at 80% 20%, rgba(var(--accent-rgb), 0.08) 0%, transparent 50%),
    var(--bg-primary);
}

/* Grid pattern (Neon Studio, Swiss Grid) */
.bg-grid {
  background-image:
    linear-gradient(rgba(var(--grid-rgb), 0.05) 1px, transparent 1px),
    linear-gradient(90deg, rgba(var(--grid-rgb), 0.05) 1px, transparent 1px);
  background-size: 60px 60px;
}

/* Floating gradient blobs — animated (Dark Botanical, Editorial Gravity) */
.bg-blob {
  position: absolute;
  border-radius: 50%;
  filter: blur(80px);
  animation: float 8s ease-in-out infinite alternate;
}
@keyframes float {
  0% { transform: translate(0, 0) scale(1); }
  100% { transform: translate(30px, -20px) scale(1.1); }
}
```

---

## Counter Animation (for Stats Slides)

Adapted from TripleD `counter-up` component:

```javascript
function animateCounters() {
  document.querySelectorAll('.stat-number[data-target]').forEach(el => {
    const observer = new IntersectionObserver(entries => {
      if (entries[0].isIntersecting) {
        const target = parseInt(el.dataset.target);
        const duration = 1500;
        const start = performance.now();
        function tick(now) {
          const elapsed = now - start;
          const progress = Math.min(elapsed / duration, 1);
          const eased = 1 - Math.pow(1 - progress, 3); // ease-out cubic
          el.textContent = Math.round(target * eased);
          if (progress < 1) requestAnimationFrame(tick);
        }
        requestAnimationFrame(tick);
        observer.disconnect();
      }
    }, { threshold: 0.5 });
    observer.observe(el);
  });
}
```

---

## Word Split Animation (for Headlines)

Adapted from TripleD `auto-revealing-heading`:

```javascript
function splitWords() {
  document.querySelectorAll('.reveal-word').forEach(el => {
    const words = el.textContent.trim().split(/\s+/);
    el.innerHTML = words.map((word, i) =>
      `<span style="transition-delay: ${i * 60}ms">${word}</span>`
    ).join(' ');
  });
}
```

---

## DO NOT USE (Anti-AI-Slop)

**Emojis:** NEVER use emojis as icons in slides. They scream "AI generated." Use typographic markers instead: bold letters (R, W, X, F), numbers (01, 02, 03), symbols (>, //, +, *), or styled CSS squares/circles with text inside. Neobrutal squares with single letters > emojis every time.

**Fonts:** Inter, Roboto, Arial as display/headline fonts. (Inter is fine as body.)
**Colours:** `#6366f1` (generic indigo), purple-on-white, purple gradients.
**Layouts:** Everything centred on every slide, identical card grids, generic SaaS hero patterns.
**Decorations:** Realistic illustrations, gratuitous glassmorphism without purpose, unnecessary gradients.
**Motion:** Bounce animations, excessive parallax, ornamental-only effects.

---

## Choosing a Preset

If the user doesn't specify, choose based on context:

| Context | Recommended Preset |
|---|---|
| Workshop, teaching | **Brutalist Bold** or **Warm Signal** |
| Keynote, thought leadership | **Editorial Gravity** or **Dark Botanical** |
| Tech talk, dev audience | **Neon Studio** or **Brutalist Bold** |
| Client pitch, professional | **Warm Signal** or **Editorial Gravity** |
| Data presentation | **Swiss Grid** |
| Product launch, premium | **Dark Botanical** |
| Creative / design talk | **Brutalist Bold** or **Swiss Grid** |

---

## Quality Checks Before Shipping

1. **Navigate with arrows, space, swipe, and wheel.** All must work.
2. **F key toggles fullscreen.** Must work.
3. **Every slide has at least one animated reveal.** No static slides.
4. **Content density within limits.** No slide violates the density table.
5. **Text readable at any viewport.** Resize browser — `clamp()` must handle it.
6. **Brand test:** If you swap out the fonts and colours, would the animations and layout still feel distinctive? If everything depends on the colour palette, the design is too weak.
7. **One idea per slide.** If a slide has two ideas, split it.
8. **Motion serves hierarchy.** Every animation makes something clearer. Remove ornamental-only motion.
9. **No AI-slop patterns.** Check against the DO NOT USE list.
10. **Progress bar and nav dots work.** Both update correctly on navigation.

---

## Accessibility

- Semantic HTML: `<section>`, `<nav>`, `<h1>`-`<h3>`, `<blockquote>`
- All navigation keyboard-accessible
- `aria-label` on nav dots
- `prefers-reduced-motion` support:

```css
@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after {
    animation-duration: 0.01ms !important;
    transition-duration: 0.01ms !important;
    scroll-behavior: auto !important;
  }
}
```

---

## Print Export (Optional)

For PDF handouts, add a print stylesheet:

```css
@media print {
  html { scroll-snap-type: none; }
  .slide {
    height: auto;
    min-height: 100vh;
    page-break-after: always;
    page-break-inside: avoid;
    -webkit-print-color-adjust: exact;
    print-color-adjust: exact;
  }
  .progress-bar-track, .nav-dots { display: none; }
  .reveal, .reveal-scale, .reveal-left, .reveal-right, .reveal-blur {
    opacity: 1 !important;
    transform: none !important;
    filter: none !important;
  }
  .reveal-word span { opacity: 1 !important; transform: none !important; }
}
```
