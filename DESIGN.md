---
name: Zahwan316 — Cursed Seal Ledger
description: A Jujutsu Kaisen-inspired sealed ledger for a fullstack developer's GitHub profile.
colors:
  ink: "#0B0B0D"
  bone-paper: "#EDE6D6"
  paper-fiber: "#D9CFB9"
  ink-text: "#14110E"
  cursed-crimson: "#C8102E"
  blood: "#7A0C16"
  deep-seal: "#2A0A0E"
  ash: "#8C8375"
  six-eyes-cyan: "#6FD3DA"
  plate: "#100E11"
  plate-border: "#2A2320"
  cell-empty: "#17131A"
typography:
  display:
    fontFamily: "Dela Gothic One, sans-serif"
    fontSize: "64px"
    fontWeight: 400
    lineHeight: 1
    letterSpacing: "-0.5px"
  brush:
    fontFamily: "Yuji Syuku, serif"
    fontSize: "27px"
    fontWeight: 400
    lineHeight: 1.1
    letterSpacing: "0.6px"
  body:
    fontFamily: "-apple-system, BlinkMacSystemFont, 'Segoe UI', Helvetica, Arial, sans-serif"
    fontSize: "15px"
    fontWeight: 400
    lineHeight: 1.5
  label:
    fontFamily: "ui-monospace, SFMono-Regular, Menlo, Consolas, monospace"
    fontSize: "10px"
    fontWeight: 400
    lineHeight: 1.2
    letterSpacing: "0.2em"
rounded:
  seal: "2px"
  plate: "6px"
spacing:
  paper-pad: "48px"
  row-gap: "28px"
  plate-pad: "32px"
components:
  hero-banner:
    backgroundColor: "{colors.ink}"
    textColor: "{colors.bone-paper}"
    rounded: "{rounded.plate}"
    width: "1200px"
    height: "460px"
  ofuda-panel:
    backgroundColor: "{colors.bone-paper}"
    textColor: "{colors.ink-text}"
    rounded: "{rounded.seal}"
    padding: "{spacing.paper-pad}"
  ledger-row:
    backgroundColor: "{colors.bone-paper}"
    textColor: "{colors.ink-text}"
    typography: "{typography.body}"
  seal-stamp:
    backgroundColor: "{colors.cursed-crimson}"
    textColor: "{colors.bone-paper}"
    rounded: "{rounded.seal}"
    width: "74px"
    height: "74px"
  plate-panel:
    backgroundColor: "{colors.plate}"
    textColor: "{colors.bone-paper}"
    rounded: "{rounded.plate}"
    padding: "{spacing.plate-pad}"
  link-seal-primary:
    backgroundColor: "{colors.cursed-crimson}"
    textColor: "{colors.bone-paper}"
    rounded: "{rounded.seal}"
    padding: "12px 18px"
  link-seal:
    backgroundColor: "{colors.ink}"
    textColor: "{colors.bone-paper}"
    rounded: "{rounded.seal}"
    padding: "12px 18px"
---

# Design System: Zahwan316 — Cursed Seal Ledger

## Overview

**Creative North Star: "The Sealed Ledger"**

This is a developer's profile read as a bound mission record, not a character poster. The Jujutsu Kaisen world supplies material grammar rather than likeness: bone ofuda paper, a crimson hanko, an ink instrument plate, heavy Japanese display lettering, brush accents, and terse ledger data. The hero is the one full-bleed plate; the rest of GitHub's page is carried by ruled dividers, restrained link seals, and the same ink-and-crimson palette.

The system is two materials in tension. Bone paper is the human record; ink is the field it hangs against. Crimson behaves like a seal or an active edge, never like a paragraph color. Cyan appears once, as a status signal, because a world of curses still needs one calm instrument light.

**Key Characteristics:**
- Two grounds only: ink-black field and bone ofuda paper.
- Crimson is a seal, a mark, and a primary action; it is not body text on ink.
- Display and brush lettering ship as vector outlines inside the SVG, so the hero renders without webfonts.
- Ledger rows use authored diamond seals instead of numbered bullets.
- The contribution-like matrix is explicitly labeled a synthetic motif.
- Every README section opens with the same 1200x26 seal rule, except Missions · Projects, which opens with the 1200x240 Domain Shrine Band.

**Explicit rejections:** character portraits or cosplay, stock anime screenshots, translucent glass panels, neon cyberpunk, gradient text, and invented metrics.

## Colors

A two-material palette of bone paper and ink, cut by one seal crimson, with a single cyan status signal.

### Primary
- **Cursed Crimson** (#C8102E): the hanko, seal diamonds, the primary Portfolio link seal, and the highest matrix intensity. It is the world's only attention color.

### Secondary
- **Six Eyes Cyan** (#6FD3DA): the single active status dot in the plate. Never decoration, never a second accent system.

### Neutral
- **Ink Ground** (#0B0B0D): the hero field and the base for dark link seals.
- **Bone Paper** (#EDE6D6): the ofuda ground and the primary text color on ink.
- **Ink Text** (#14110E): the display name and ledger values on paper.
- **Blood** (#7A0C16): small ledger labels, outlined seal marks, and the micro caption under the hanko.
- **Ash** (#8C8375): secondary labels on ink and plate surfaces.
- **Plate** (#100E11): the instrument panel ground.
- **Plate Border** (#2A2320): the plate edge and internal rules.
- **Paper Fiber** (#D9CFB9): hairline paper texture at low opacity.
- **Cell Empty** (#17131A): the empty step of the matrix ramp.

### Named Rules
**The Two-Material Rule.** Every ground is ink or bone paper. No third field color enters the page.

**The Seal Red Rule.** Crimson marks seals, the active edge, and the primary action. It never sets body copy on ink, where it would fall below legible contrast.

**The Rare Cyan Rule.** Cyan appears only as the status signal. A second cyan element means the palette has drifted.

## Typography

**Display Font:** Dela Gothic One (fallback: sans-serif), converted to vector outlines in the hero.
**Body Font:** system UI stack for ledger values and GitHub body text.
**Label/Mono Font:** ui-monospace, SFMono-Regular, Menlo, Consolas, monospace.
**Brush Font:** Yuji Syuku (fallback: serif), converted to vector outlines for the role and seal glyph.

**Character:** a heavy Japanese title-card voice pressed against a brushed talisman line and terse ledger mono. The contrast is the point: loud name, handwritten role, quiet data.

### Hierarchy
- **Display** (400, 64px, 1.0, -0.5px): the name on the ofuda; one use per surface.
- **Brush** (400, 27px, 1.1): the role line and the vertical 呪術帳 mark.
- **Body** (400, 15px, 1.5): ledger values and README body copy.
- **Label** (400, 9.5–11px, 1.2, 0.2em, uppercase): plate headers, ledger labels, and micro captions.

### Named Rules
**The Outline Rule.** All hero display and brush lettering ships as paths, never live font text, so the SVG renders identically without network fonts.

**The One Display Rule.** The display face appears once, on the name. Section headings keep GitHub's platform face; the world does not pretend to control what GitHub sanitizes.

## Layout

The hero is a 1200x460 plate: a 672px bone-paper ofuda on the left and a 412px ink instrument plate on the right, separated by a 28px gutter. Paper padding is 48px. Three ledger rows step down at 28px intervals; the hanko sits at the paper's lower right. The plate holds a 15x7 matrix of 18px cells with 4px gaps, a rule, two instrument readouts, and a half-dial.

The README below the hero is a single vertical stack. Every section is announced by a 1200x26 seal rule and set in GitHub's own 100% content grid; Missions · Projects instead opens with the 1200x240 Domain Shrine Band. Responsive behavior belongs to two layers: the hero scales as one image (about 390x150 at phone width) while its 64/27/15px type scales proportionally, the shrine band scales as one image (about 390x78 at phone width) while its linework thins proportionally, and the section tables reflow with GitHub's renderer.

## Elevation & Depth

No drop shadows. Depth comes from material contrast: bone paper against ink ground, the plate's lighter border, a low-opacity crimson glow behind the hero, and the hanko's -7-degree rotation that reads as a physical stamp. The system is flat by default.

## Motion

Motion is confined to the Domain Shrine Band. It is declarative CSS inside `shrine.svg`, so the band keeps working as a GitHub-readme image with no scripts.

- **Focal moment:** the domain expands once on load. The seal ring draws, the torii corridor steps in from the outer gate to the inner gate, the shrine tiers rise, and the crimson core lights.
- **Ambient:** after the entrance, the core breathes on a 4.4s cycle, embers drift upward, and a single cleave glint crosses the shrine every 9s. Every loop stays inside the band and is slow enough to read as atmosphere, not notification.
- **Feedback and continuity:** none needed; the surface is static and carries no interactive controls.
- **Budget:** one bounded Gaussian blur for the background glow, transforms and opacity only, no layout-driving properties, no external assets.
- **Reduced motion:** the README wraps the band in `<picture>` and serves `shrine-static.svg` when `prefers-reduced-motion: reduce` matches. The static variant is the composed final frame: ring drawn, corridor and shrine assembled, ember flecks held still, no cleave glint. Chromium does not forward the preference into an SVG loaded as an image, so the HTML-level switch is the reliable path; the in-file media query stays as a best-effort for engines that do.

## Shapes

Square seals with a 2px corner, a 6px instrument plate, a torn serrated bottom edge on the ofuda, and authored diamond marks inside the ledger seals. No pills, no side stripes, no glass cards; the only rounded chips are the external shields.io badges.

## Components

### Hero Banner
The committed 1200x460 SVG. Ink ground, paper ofuda, instrument plate, vector display and brush lettering, and the seal matrix. It is the surface's one full-bleed composition.

### Ofuda Panel
Bone paper with a fiber texture, a 1px paper fiber border, and a torn bottom edge. It holds the name, role, ledger rows, vertical kanji, and hanko.

### Ledger Row
A 20px seal square with an authored diamond, an uppercase blood label, and an ink value. Rows sit 28px apart under a hairline rule.

### Hanko Stamp
A 74x74 crimson square with an inner bone rule, rotated -7 degrees, carrying the brush 呪 and a mono caption.

### Seal Matrix
A 15x7 grid on a five-step crimson ramp, with an intensity legend and a "SYNTHETIC MOTIF" label. It echoes contribution activity without claiming to be data.

### Instrument Readout
A mono label above a bone value; the active state adds a cyan dot with a low-opacity halo. The half-dial is an instrument gesture, not a progress meter.

### Domain Shrine Band
A self-contained 1200x240 animated SVG, `assets/shrine.svg`, that opens Missions · Projects. Receding bone-hairline torii gates frame a tiered ink shrine with crimson roof ridges, a solid crimson domain ring with a dashed blood inner ring, hanging ofuda strips, and a crimson core. All motion is declarative CSS inside the file; there are no fonts, images, or scripts. The entrance assembles the corridor and shrine, then settles into a slow core pulse, drifting embers, and an occasional cleave glint. A sibling `assets/shrine-static.svg` holds the composed final frame, and the README serves it through `<picture>` for reduced-motion visitors.

### Rule Divider
A transparent 1200x26 SVG with a crimson seal and a hairline that fades across the width. It opens every README section except Missions · Projects.

### Link Seals
shields.io badges: the Portfolio seal is crimson with bone logo; all others are ink with crimson logo. Badge text stays platform white.

## Do's and Don'ts

### Do:
- **Do** keep the hero self-contained: no external fonts, images, or scripts.
- **Do** label synthetic patterns, as the matrix does.
- **Do** preserve every fact, number, and link destination.
- **Do** use crimson as a seal and primary-action color.
- **Do** keep the ofuda's paper and the plate's ink as the only two grounds.

### Don't:
- **Don't** add character art, portraits, or franchise logos.
- **Don't** introduce a third ground color or a second accent system.
- **Don't** use gradient text, glass, or hard offset shadows.
- **Don't** add kickers or eyebrows above headings.
- **Don't** invent metrics, projects, or testimonials; the matrix is not data.
