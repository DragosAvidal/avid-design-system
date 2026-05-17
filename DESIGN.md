# AVID DIGITAL — Design System

> Hub de alfabetizare digitală pentru profesori și antreprenori mici din România.
> Brand voice: antreprenor-inovator. Practic, energic, onest, accesibil, orientat spre acțiune.
> Principiu central: **"Simplu bate complex."** Fiecare ieșire trebuie să ducă la o acțiune concretă.

This file describes the AVID DIGITAL visual language so an AI agent can generate
on-brand UI, slides, documents and marketing pages. Tokens, rules and rationale
are kept together on purpose.

---

## 1. Brand essence

- **Personality:** the founder-innovator who tests everything personally and shares
  both wins and failures. Expertise without arrogance, energy without hype.
- **Feel:** editorial, technical, premium-dark. Confident but warm. Never corporate,
  never "stock", never AI-slop.
- **Signature move:** monospace kicker labels with wide letter-spacing + a thin tick
  line, huge bold headlines where ONE key word is orange, cards with a 3px orange
  left border.
- **The orange `#F46049` is the brand's visual signature** and stays IDENTICAL in
  light and dark mode. Use it sparingly but with impact (~5% of surface).

---

## 2. Color system

Dual system: **Dark Mode** is the primary, hero experience (website, slides,
YouTube, app UI). **Light Mode** is for email, PDF, Substack, light social.

### 2.1 Dark Mode (PRIMARY — default to this unless asked otherwise)

| Role | Name | Hex | Usage |
|------|------|-----|-------|
| Background | Deep Black | `#0A0A0F` | Page background, hero |
| Surface | Slate | `#151520` | Cards, containers |
| Surface elevated | Dark Plum | `#1E1A28` | Hover states, active cards |
| Accent primary | AVID Orange | `#F46049` | CTA, links, key highlight word, timers |
| Accent secondary | Bright Blue | `#4D9BFF` | Informational elements |
| Accent tertiary | Soft Magenta | `#C77DFF` | Premium labels / badges |
| Text primary | Off-White | `#F0ECE6` | Body, headings |
| Text secondary | Cool Gray | `#9B96A0` | Captions, metadata, muted kicker |
| Border | Dark Border | `#2A2535` | Dividers, card borders |

### 2.2 Light Mode

| Role | Name | Hex | Usage |
|------|------|-----|-------|
| Background | Warm White | `#FFFAF5` | Page background, email body |
| Surface | Cream | `#FFF3E8` | Cards, callout boxes |
| Accent primary | AVID Orange | `#F46049` | CTA, links, highlights |
| Accent secondary | AVID Blue | `#2B7DE9` | Informational, icons |
| Accent tertiary | AVID Purple | `#814AC8` | Premium labels, badges |
| Text primary | Deep Charcoal | `#1A1A1A` | Body, headings |
| Text secondary | Warm Gray | `#5C574F` | Captions, metadata |
| Border | Sand | `#E8E0D4` | Separators, card borders |

### 2.3 Gradients

| Name | From → To | Usage |
|------|-----------|-------|
| Brain Gradient | `#2B7DE9` → `#814AC8` | Logo background, section dividers |
| Warm Fade | `#F46049` → `#E6930D` | CTA hover, energetic elements |
| Dark Hero | `#0A0A0F` → `#1E1A28` | Dark-mode section backgrounds |

### 2.4 Color proportions (always)

`60%` background · `25%` text/content · `10%` secondary accent · `5%` orange.
The orange is small but impactful — never let it dominate.

### 2.5 Accessibility rule

Orange `#F46049` is NEVER body text on light backgrounds. Use it only for
headings 18px+, buttons, icons, borders, highlights. On dark it passes AA for
large text.

---

## 3. Typography

### 3.1 Web / app / social (screens)

| Role | Font | Weights |
|------|------|---------|
| Headings | Plus Jakarta Sans | 600, 700, 800 |
| Body | Inter | 400, 500 |
| Mono / labels / data | JetBrains Mono | 400, 500 |

### 3.2 Print (PDF, documents, slides export)

| Role | Font | Weights |
|------|------|---------|
| Headings | Source Sans 3 | 600, 700 |
| Body | Source Serif 4 | 300, 400, 700 |
| Quotes / accent | Source Serif 4 Italic | 300, 400 |
| Mono / data | JetBrains Mono | 400, 500 |

All fonts are open-source and on Google Fonts — no proprietary substitution needed.

### 3.3 Type scale

| Element | Web | Print | Weight | Tracking |
|---------|-----|-------|--------|----------|
| H1 (Hero) | 56px | 48pt | 800 | -0.02em |
| H2 (Section) | 36px | 30pt | 700 | -0.015em |
| H3 (Sub) | 24px | 18pt | 600 | -0.01em |
| Body | 16px | 11pt | 400 | 0 |
| Small / caption | 14px | 9pt | 400 | +0.01em |
| Kicker / eyebrow | 13px | — | 500 (mono) | +0.18em, UPPERCASE |

---

## 4. Signature components & motifs

### 4.1 Kicker / eyebrow (the brand's #1 motif)

`JetBrains Mono`, UPPERCASE, letter-spacing ~0.18em. Structure:
`[orange label] —— [thin tick line] —— [white/muted continuation]`
Example: `NIVELUL 02 ——— CUM CONSTRUIEȘTI`. Often a small orange dot `•`
prefixes a right-aligned status label (e.g. `• LIVE · ACUM`).

### 4.2 Hero headline

Huge `Plus Jakarta Sans` 800, off-white, tight tracking. Exactly ONE key word
(or the closing `?`) is colored AVID Orange. Never more than one orange word
per headline. Followed by a thin full-width divider line.

### 4.3 Card

Background Slate `#151520`, **border-left 3px AVID Orange `#F46049`**, rest
borderless or Dark Border. Hover → Dark Plum `#1E1A28`. Generous internal
padding. This left-border card is a core repeated element.

### 4.4 Pill / badge

Small rounded-rect, transparent fill, 1px AVID Orange border, mono UPPERCASE
text in orange. Used for meta tags: `~ 5 MIN`, `.MD × 6`, `~ 20 MIN SETUP`.

### 4.5 Numbered list

Either: mono number inside a small circle with orange outline (left columns),
OR a large bold mono number beside the item (step cards). Numbers always mono.

### 4.6 Solid accent block

Full AVID Orange `#F46049` rectangle, dark `#1A1A1A` text, mono — reserved for
high-emphasis callouts, timers, or single key stats. Subtle outer glow allowed
here only.

### 4.7 Buttons

| Type | Background | Text | Border | Hover |
|------|-----------|------|--------|-------|
| Primary | `#F46049` | `#FFFFFF` | none | `#E6930D` |
| Secondary | transparent | `#F46049` | 1px `#F46049` | `#1E1A28` bg |
| Ghost | transparent | `#F0ECE6` | none | `#151520` bg |

Border-radius 24px (rounded-full), padding 14px 32px, min-height 44px.

### 4.8 Inline code / keyboard

Light highlighted background, mono text — used to render literal UI strings
or prompts inside body copy.

---

## 5. Iconography & imagery

- **Icons:** Lucide Icons (lucide.dev), 2px stroke, rounded caps. Text-primary
  or AVID Orange. Min 20px web.
- **Photography:** real people using technology, never stock-corporate. Warm
  light, natural settings, Romanian context. Always warm-shift (never cold/blue).
  Subtle grain overlay for organic texture.
- **Illustration:** minimal hand-drawn with orange accent, organic rounded forms.
- **Never:** stock clip-art, 3D renders, visibly-AI-generated artwork.

---

## 6. Layout & spacing

- Dark backgrounds for title + section + conclusion; can commit fully dark for
  premium feel. Light surfaces for dense reading (docs/email).
- Generous whitespace — don't fill every inch. Editorial breathing room.
- Thin 1px dividers in Dark Border `#2A2535` to separate sections.
- Document/PDF cover pages: solid AVID Orange `#F46049` background with the
  title in Deep Charcoal `#1A1A1A`.
- Slide types: Title `#F46049` bg / Content-light `#FFFAF5` / Content-dark
  `#0A0A0F` / Section divider = Brain Gradient.

---

## 7. Voice & tone (for any generated copy)

- First person singular ("Am testat", not "Noi am testat"). Dragoș is the brand.
- Active voice. Romanian with tech terms kept in English (workflow, template,
  prompt, framework, plug&play, newsletter, landing page, funnel, CTA, SEO).
- Max 2 sentences per paragraph on social. Every piece ends with a clear next step.
- No superlatives without proof. **Banned words:** guru, hack, revoluționar,
  disruptiv, gamechanger, secret, truc, formula magică.
- Preferred starters: "Iată cum...", "Am testat...", "Pasul 1:", "Ce am învățat:".

---

## 8. Anti-patterns (do NOT do)

- ❌ More than one orange word in a headline.
- ❌ Orange as body text on light backgrounds.
- ❌ Cream/beige default backgrounds for screen UI (use Deep Black or Warm White).
- ❌ Decorative full-width colored bars or AI-style accent lines under titles.
- ❌ Hype punctuation ("!!!", "MUST SEE"), stock-corporate imagery.
- ❌ Recoloring/distorting the logo or detaching the brain icon from the wordmark.
- ❌ Equal visual weight across colors — one must dominate (the dark background).

---

## 9. Quick brand check (before shipping anything)

1. Approved palette, one mode (light OR dark) — not mixed.
2. Fonts from the approved system.
3. Tone matches the channel.
4. A clear CTA / next step at the end.
5. Active voice, first person, no unproven superlatives.
6. Logo correct (min size, clear space = 1× the "A" height).
7. Imagery warm-shifted and real.
8. Scannable (max 2 sentences/paragraph on social).
9. Orange used sparingly (~5%) but with impact.
10. Core message present: "simplu și gata de folosit".
