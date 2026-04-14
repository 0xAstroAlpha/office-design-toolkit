# Design Skills Reference

## Theme Factory — 10 Pre-set Themes

Show `theme-showcase.pdf` to the user, ask for their choice, then read the chosen theme file from the `themes/` directory and apply colors + fonts consistently. Custom themes can also be created on the fly.

| # | Theme | Primary | Secondary | Accent | Header Font |
|---|-------|---------|-----------|--------|-------------|
| 1 | Ocean Depths | `#1a2332` | `#2d8b8b` | `#a8dadc` | DejaVu Sans Bold |
| 2 | Sunset Boulevard | `#e76f51` | `#f4a261` | `#e9c46a` | DejaVu Serif Bold |
| 3 | Forest Canopy | `#2d4a2b` | `#7d8471` | `#a4ac86` | FreeSerif Bold |
| 4 | Modern Minimalist | `#36454f` | `#708090` | `#d3d3d3` | DejaVu Sans Bold |
| 5 | Golden Hour | `#f4a900` | `#c1666b` | `#d4b896` | FreeSans Bold |
| 6 | Arctic Frost | `#d4e4f7` | `#4a6fa5` | `#c0c0c0` | DejaVu Sans Bold |
| 7 | Desert Rose | `#d4a5a5` | `#b87d6d` | `#e8d5c4` | FreeSans Bold |
| 8 | Tech Innovation | `#0066ff` | `#00ffff` | `#1e1e1e` | DejaVu Sans Bold |
| 9 | Botanical Garden | `#4a7c59` | `#f9a620` | `#b7472a` | DejaVu Serif Bold |
| 10 | Midnight Galaxy | `#2b1e3e` | `#4a4e8f` | `#a490c2` | FreeSans Bold |

All themes use DejaVu Sans or FreeSans for body text.

## Canvas Design — Available Fonts

Fonts available in the `canvas-fonts/` directory:

ArsenalSC, BigShoulders, Boldonse, BricolageGrotesque, CrimsonPro, DMMono, EricaOne, GeistMono, Gloock, IBMPlexMono, IBMPlexSerif, InstrumentSans, InstrumentSerif, Italiana, JetBrainsMono, Jura, LibreBaskerville, Lora, NationalPark, NothingYouCouldDo, Outfit, PixelifySans, PoiretOne, RedHatMono, Silkscreen, SmoochSans, Tektur, WorkSans, YoungSerif

## Canvas Design Philosophy Archetypes

Name the movement (1-2 words), then articulate the philosophy in 4-6 paragraphs covering space, color, scale, rhythm, and hierarchy.

| Archetype | Core Idea |
|-----------|-----------|
| Concrete Poetry | Monumental form, bold geometry, sculptural typography |
| Chromatic Language | Color as primary information system, geometric precision |
| Analog Meditation | Texture, breathing room, Japanese photobook aesthetic |
| Organic Systems | Rounded forms, natural clustering, modular growth |
| Geometric Silence | Grid-based precision, Swiss formalism meets Brutalist |

### Canvas Essential Principles
- **Visual philosophy** — lead with an aesthetic worldview
- **Minimal text** — sparse, essential-only
- **Spatial expression** — ideas through form, not paragraphs
- **Expert craftsmanship** — museum/magazine quality output

## Frontend Design Aesthetics

### Typography
- Choose beautiful, unique fonts — AVOID Arial, Inter, Roboto
- Pair a distinctive display font with a refined body font

### Color & Theme
- Use cohesive CSS variables with dominant colors and sharp accents
- NEVER use generic purple gradients on white

### Motion
- CSS-only animations for plain HTML; use Motion library for React
- Prefer staggered reveals over scattered micro-interactions

### Spatial Composition
- Use unexpected layouts: asymmetry, overlap, diagonal flow
- Include grid-breaking elements and generous negative space (or controlled density)

### Backgrounds & Visual Details
- Gradient meshes, noise textures, geometric patterns
- Layered transparencies, dramatic shadows
- Custom cursors, grain overlays
