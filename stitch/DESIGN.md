---
name: SignalSwitch Cyber-Tactical
colors:
  surface: '#111318'
  surface-dim: '#111318'
  surface-bright: '#37393e'
  surface-container-lowest: '#0c0e12'
  surface-container-low: '#1a1c20'
  surface-container: '#1e2024'
  surface-container-high: '#282a2e'
  surface-container-highest: '#333539'
  on-surface: '#e2e2e8'
  on-surface-variant: '#b9cacb'
  inverse-surface: '#e2e2e8'
  inverse-on-surface: '#2f3035'
  outline: '#849495'
  outline-variant: '#3b494b'
  surface-tint: '#00dbe9'
  primary: '#dbfcff'
  on-primary: '#00363a'
  primary-container: '#00f0ff'
  on-primary-container: '#006970'
  inverse-primary: '#006970'
  secondary: '#b3c5ff'
  on-secondary: '#002b75'
  secondary-container: '#0266ff'
  on-secondary-container: '#f9f7ff'
  tertiary: '#fff4e8'
  on-tertiary: '#412d00'
  tertiary-container: '#ffd386'
  on-tertiary-container: '#7d5800'
  error: '#ffb4ab'
  on-error: '#690005'
  error-container: '#93000a'
  on-error-container: '#ffdad6'
  primary-fixed: '#7df4ff'
  primary-fixed-dim: '#00dbe9'
  on-primary-fixed: '#002022'
  on-primary-fixed-variant: '#004f54'
  secondary-fixed: '#dae1ff'
  secondary-fixed-dim: '#b3c5ff'
  on-secondary-fixed: '#001849'
  on-secondary-fixed-variant: '#003fa4'
  tertiary-fixed: '#ffdea8'
  tertiary-fixed-dim: '#ffba20'
  on-tertiary-fixed: '#271900'
  on-tertiary-fixed-variant: '#5e4200'
  background: '#111318'
  on-background: '#e2e2e8'
  surface-variant: '#333539'
typography:
  display-game:
    fontFamily: Sora
    fontSize: 48px
    fontWeight: '800'
    lineHeight: '1.1'
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Sora
    fontSize: 32px
    fontWeight: '700'
    lineHeight: '1.2'
  headline-sm:
    fontFamily: Sora
    fontSize: 20px
    fontWeight: '600'
    lineHeight: '1.3'
  body-md:
    fontFamily: Hanken Grotesk
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.5'
  data-mono:
    fontFamily: JetBrains Mono
    fontSize: 14px
    fontWeight: '500'
    lineHeight: '1.4'
    letterSpacing: 0.05em
  label-caps:
    fontFamily: JetBrains Mono
    fontSize: 12px
    fontWeight: '700'
    lineHeight: '1.0'
    letterSpacing: 0.1em
rounded:
  sm: 0.125rem
  DEFAULT: 0.25rem
  md: 0.375rem
  lg: 0.5rem
  xl: 0.75rem
  full: 9999px
spacing:
  lane-width: 80px
  packet-size: 32px
  junction-gap: 1rem
  grid-unit: 4px
  container-padding: 24px
  gutter: 16px
---

## Brand & Style
The design system is engineered for high-velocity tactical gameplay. The brand personality is technical, urgent, and high-energy, evoking a "cyber-grid" environment where data flows are critical. The target audience consists of players who value precision and reactive speed. 

The aesthetic combines **Glassmorphism** with **High-Contrast / Bold** elements. UI surfaces utilize frosted, semi-transparent overlays to maintain visual depth, while interactive elements use vibrant neon outlines and "glowing junctions" to command immediate attention. The overall atmosphere should feel like a high-end network diagnostic tool turned into a lethal sport.

## Colors
This design system operates exclusively in **dark mode**. 

- **Primary (Electric Cyan):** Used for active data packets, successful junctions, and primary action calls.
- **Secondary (Deep Blue):** Used for "lane" infrastructure and passive UI elements.
- **Tertiary (Warning Amber):** Reserved for system alerts, high-threat packets, and critical cooldown states.
- **Neutral/Surface:** A foundation of Deep Navy and Charcoal creates a high-contrast backdrop that allows neon accents to "pop" without causing eye fatigue during long sessions.

## Typography
The typographic hierarchy prioritizes legibility and a futuristic technical feel. 

- **Sora** is used for game states, scores, and major headings to provide a geometric, forward-looking aesthetic.
- **Hanken Grotesk** handles all standard UI text, offering high readability and a contemporary sharp finish.
- **JetBrains Mono** is utilized for "data-heavy" strings, packet IDs, and tactical labels, reinforcing the developer/hacker aesthetic. 

Large display type should use tight letter spacing to feel dense and "loaded," while mono labels should have increased tracking for immediate recognition at small sizes.

## Layout & Spacing
The layout follows a **Fluid Grid** model with a rigid 4px base unit to ensure alignment with the "cyber" theme. 

- **Lanes:** The primary gameplay area is divided into lanes (standard 80px width) defined by subtle vertical gradients.
- **Packets:** Interaction centers are built around 32px or 48px square nodes.
- **Gradients & Margins:** Use a 24px safe area for all HUD elements. 
- **Adaptation:** On mobile, lanes compress to 60px and the HUD shifts to a vertical stack at the top/bottom of the viewport. Tablet and Desktop layouts utilize side-car panels for "Data Logs" and "Queue" information.

## Elevation & Depth
Depth is created through **Glassmorphism** and **Light-Emitting Borders** rather than traditional shadows.

1.  **Floor:** The base background is `#050608` with a subtle scanline pattern.
2.  **Infrastructure (Lanes/Grids):** Low-opacity secondary blue strokes (`1px`) sit directly on the floor.
3.  **Active Surfaces (Panels):** Glass panels use a backdrop-filter blur (12px) and 10% white opacity fill, rimmed with a 1px primary cyan border.
4.  **Floating Elements (Packets/Junctions):** These are the "light sources." They use an outer glow (box-shadow) with 0px blur and 4px-8px spread to simulate radiant energy.

## Shapes
The shape language is **Soft** but leans towards tactical precision. 
- Standard UI containers use a 0.25rem (4px) corner radius to feel "machined."
- Packets and interactive "Junctions" use 0px (Sharp) or 45-degree chamfered corners to distinguish game objects from UI containers.
- Circular shapes are reserved strictly for "Circular Buffers" or progress indicators to prevent visual confusion with the primary square-tiled grid.

## Components
- **Buttons:** Solid Electric Cyan background with black `data-mono` text. On hover, the button should gain a 4px glow and a thin white inner stroke.
- **Panels (Glass):** Use semi-transparent `#12141C` with a `backdrop-filter: blur(10px)`. Add a "Top-Left" accent notch or a 2px top-border in primary color.
- **Packets:** Small square tiles with high-contrast icons. Use `glow_blue` for standard data and `glow_warning` for "high-priority" items.
- **Glowing Junctions:** Circular or Diamond nodes where lanes intersect. When active, these pulses with a 2px-thick primary border.
- **Input Fields:** Minimalist outlines with a `JetBrains Mono` blinking cursor. No fill color; only a bottom border that expands to a full border on focus.
- **Chips/Status Tags:** All-caps labels with a dark-fill and primary-color stroke. Use for "SYST READY" or "SIGNAL LOST" status updates.