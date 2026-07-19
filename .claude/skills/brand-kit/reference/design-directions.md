# Design directions

Six starting points. They exist so that two people who run this skill end up with
**visibly different documents**, not the same document in different colours.

Pick one with the user in phase 0. Everything downstream — palette, type, layout,
graphic rules, motion — inherits from it. Never show the user this file's labels
as jargon; describe the feel and show them the consequences.

**You are not limited to these six.** If the user's existing content clearly sits
somewhere else, build that direction instead and write it down in phase 0. These
are a floor, not a ceiling.

---

## How to use this file

1. In phase 0, describe three or four directions that could plausibly fit what
   you've seen in their screenshots and heard about their business. Do not list
   all six, that is a menu, not a decision.
2. Get them to pick one, or to say "somewhere between these two", which is a
   legitimate answer — blend them and note what you took from each.
3. Then run phases 2 to 8 **using that direction's parameters as the defaults**,
   not the ones in any other direction.

Each direction below gives you: who it fits, palette construction, type options,
layout tokens, graphic rules, video text rules, motion.

---

## 1. Editorial contrast

**Fits:** authority-led personal brands, coaching, consulting, finance, anyone
selling expertise where the person is the product.

**Palette:** one near-black, one warm off-white, one saturated accent, one muted
support. Dark dominant. Accent restricted to digital surfaces only.

**Type:** heavy grotesk for structure plus an italic serif for contrast lines.
Options: Inter + Playfair Display · Archivo + Newsreader italic ·
Space Grotesk + Instrument Serif italic.

**Layout tokens:** `--radius: 10px` · section padding `8rem` ·
card text `bottom-left` · borders visible at 8% opacity.

**Graphic rules:** 60% minimum negative space, text bottom-left, no decoration.

**Video text:** white only on footage. Key word caps, context lowercase.

**Motion:** hard cut-in or 95→100% scale. No bounce, no fade.

> Note: this is the direction the SCALO kit itself uses. If the user picks it,
> deliberately push their palette and type pairing away from
> `#0E0E0E / #EDE0CC / #A8E020` and away from Inter + Playfair. Same architecture,
> different skin. Say so out loud: "this is the same structural direction as the
> kit you downloaded, so let's make sure the palette and type are properly yours."

---

## 2. Warm studio minimal

**Fits:** designers, photographers, interiors, wellness practitioners, food,
anyone whose work is visual and should not be shouted over.

**Palette:** off-white or bone dominant, **no pure black anywhere** — use a warm
dark brown or charcoal at around #2A2622. Accent is a muted earth tone, not a
bright. Very low contrast between support colours.

**Type:** serif headline plus a quiet sans for everything else. The serif does
the personality work. Options: Fraunces + Inter · Instrument Serif + Satoshi ·
EB Garamond + Söhne/Inter.

**Layout tokens:** `--radius: 0` · section padding `10rem`, very airy ·
card text `bottom-left` with wide margins · borders barely visible, 4% opacity.

**Graphic rules:** 75% minimum negative space. Sentence case throughout.
Never all caps. Text small relative to the frame — restraint is the signal.

**Video text:** sentence case, light weight, small. Text never competes with the
image. Often no text at all.

**Motion:** slow fades are allowed here, unlike most directions. 400 to 600ms.
Nothing snappy.

---

## 3. Hard brutalist

**Fits:** agencies, developers, streetwear, music, anyone whose audience rewards
confidence and finds polish suspicious.

**Palette:** pure black `#000000` and pure white `#FFFFFF`, plus exactly one loud
colour used at full saturation and large scale. No support colour, no tints,
no opacity tricks.

**Type:** **one typeface only.** A heavy grotesk at extreme weights. No serif,
no contrast font — the second font is a crutch this direction rejects.
Options: Archivo Black · Helvetica Now Display Black / Inter 900 ·
Neue Haas Grotesk Display 95.

**Layout tokens:** `--radius: 0` · section padding `5rem`, dense ·
card text `top-left` · borders `1px solid` at full opacity, visible everywhere.

**Graphic rules:** type fills the frame, 20% negative space or less — the inverse
of most directions. ALL CAPS throughout. Text may be cropped by the frame edge.

**Video text:** the accent colour **is** allowed directly on footage here, at
large scale. Caps only.

**Motion:** hard cuts only. No easing of any kind. Text appears on frame or not
at all.

---

## 4. Soft premium

**Fits:** high-ticket services, luxury, health, therapy, financial advice —
audiences that need to feel calm and safe rather than energised.

**Palette:** tonal. Four colours within a narrow range — sand, stone, clay,
deep taupe. Contrast comes from weight and scale, not colour. Accent is barely
an accent, one or two steps off the dominant.

**Type:** light-weight serif headline plus a humanist sans. Nothing above weight
500 anywhere in the system. Options: Cormorant + Inter · Lora + Karla ·
Libre Baskerville + Work Sans.

**Layout tokens:** `--radius: 24px` · section padding `10rem` ·
card text `centred` · borders 5% opacity, generous internal padding.

**Graphic rules:** 70% negative space. Sentence case only, **caps used nowhere in
the entire system.** One idea per card.

**Video text:** sentence case, light weight, centred, generous margins.

**Motion:** gentle. 300 to 500ms ease-out. Slow push-ins are encouraged.

---

## 5. Bold creator

**Fits:** high-energy creators, fitness, e-commerce, entertainment, younger
audiences, anything where the algorithm rewards stopping the scroll.

**Palette:** two or three saturated colours used as full-bleed backgrounds, not
as accents. Colour blocking is the system. White and black are utilities here,
not the palette.

**Type:** heavy rounded or geometric sans, high weight, tight tracking.
Optionally a second display face for contrast. Options: Poppins ExtraBold +
Inter · Gilroy/Outfit Black · Clash Display + Satoshi.

**Layout tokens:** `--radius: 24px` · section padding `6rem` ·
card text `centred` · no borders, colour blocks separate content instead.

**Graphic rules:** 40% negative space, colour does the work instead of space.
Caps for impact, mixed freely. Text can be large and stacked.

**Video text:** **coloured text on footage is allowed and encouraged** here —
this is the one direction where that rule inverts. Stroke or shadow for
legibility is fine.

**Motion:** energetic. Scale pops, quick springs allowed. This is the only
direction where bounce is on-brand rather than cheap.

---

## 6. Technical precision

**Fits:** B2B, SaaS, data, engineering, analysts, operators — audiences that
trust density and distrust decoration.

**Palette:** near-monochrome. A single functional accent used only to mark state
or draw the eye to a number. Grey scale does the structural work.

**Type:** grotesk plus a monospace. The mono is used for numbers, labels, specs
and metadata — it is functional, not decorative. Options: Inter + JetBrains Mono ·
IBM Plex Sans + IBM Plex Mono · Söhne + Söhne Mono.

**Layout tokens:** `--radius: 4px` · section padding `5rem`, dense ·
card text `top-left` · borders and grid lines visible at 12%, structure is shown
rather than hidden.

**Graphic rules:** 40% negative space. Information density is a feature. Labels,
units and figures always present. Small type is fine.

**Video text:** monospace labels and figures, white or the functional accent.
Data on screen wherever possible.

**Motion:** fast, linear, mechanical. 120 to 200ms. No easing curves with
personality.

---

## Directions that need a legibility floor

Directions 2 and 4 — and any tonal or low-contrast palette — look correct in the
swatch section and then fail in the small print. Two specific traps, both hit in
testing:

- **Secondary text dimmed with opacity.** Nav links, captions, metadata, footers.
  Anything under roughly `0.7` alpha on a light background fails WCAG AA. Solve
  for the floor and apply it, rather than picking a value that looks right.
- **A mid-tone accent used as a background panel.** Small text cannot clear
  4.5:1 on it at any alpha. Give it a darker ink or set the type above 24px.

**When the audience is over 45, say this out loud in the interview.** A brand for
people who read with glasses cannot be built out of the most delicate serif
available, or out of 12px text at 40% opacity. Legibility beats elegance, and
naming the trade-off is more useful than silently resolving it.

## The rules that survive every direction

These are craft, not style. They apply no matter which direction is picked, and
they are the only things you may state as universal:

- Text must be legible against its background. Contrast is not a stylistic choice.
- Captions sit clear of platform UI — never in the bottom 15% of a vertical frame.
- 1 to 3 words per caption frame. Reading load is a physical constraint, not taste.
- Whatever the system is, it must be repeatable by someone who is not the founder.
- Every section of the kit ends with at least one "never". A guideline with no
  prohibition in it does not change anyone's behaviour.
