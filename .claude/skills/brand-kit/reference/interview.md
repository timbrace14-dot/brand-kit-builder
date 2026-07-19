# The interview

Nine phases. Ask 2 to 4 questions at a time. Every phase has a **must end with**
line — do not move on until you have it.

## The one rule that matters most

**This skill ships with an example kit built for a coaching brand. That brand's
answers are not the answers.** Never propose its palette (near-black, parchment,
electric green), its type pairing (Inter + Playfair Display), or its stylistic
choices (bottom-left text, caps-keyword overlays, parchment transition cards) as
a default to anyone.

Everything downstream is driven by the **design direction** chosen in phase 0.
Read `design-directions.md` before you start. When you need a default, take it
from *their* direction, not from the example.

When you offer options, offer **genuinely different ones** — three choices that
all lead to the same look is a fake choice. If they pick between two type
pairings, those pairings should produce documents that do not resemble each other.

Questions marked **[image-first]** should be answered by you from their uploads
and put to them for confirmation, not asked cold.

---

## Phase 0, design direction

This phase did not exist in the first version of this skill and it is the reason
every kit came out looking the same. Do not skip it.

**First, read what they gave you.** Look at every file in `brand-assets/`. Then
tell them what you actually see, specifically: "your existing stuff is warm,
low-contrast, quite soft, serif type, lots of space, no hard edges anywhere."
People rarely have language for their own aesthetic. Giving it to them is the
most valuable thing you do in this whole interview.

**Then ask the fork:**
- Is this the direction you want to sharpen, or do you want to move somewhere else?

**Then present three or four directions** from `design-directions.md` that could
fit them — never all six, that is a menu rather than a decision. Describe each by
its feel and its consequences, not its label:

> "Two directions I'd consider for you. One, lean into the warmth — off-white,
> no pure black anywhere, a serif that does the talking, lots of empty space.
> Reads calm and expensive, works because your work is already visual. Two, go
> the other way, hard black and white, one loud colour, one heavy typeface, type
> that fills the frame. Reads confident and a bit aggressive. Which of those
> sounds more like the business you want in two years?"

Blending two is a valid answer. Building something not in the file is a valid
answer. Note what you took from where.

**Also settle here, because it changes everything downstream:**
- Where does this brand mostly live? Short-form video, static and carousels,
  long-form, print, packaging, web. Order the sections of the kit around the
  answer, and cut the sections they will never use.
- Is the brand the person or the company?

**Must end with:** a named direction with its parameters written into
`brand-answers.md` — palette logic, type approach, layout tokens
(`--radius`, `--section-pad`, `--border-op`, card alignment), and which sections
of the kit they need.

---

## Phase 1, identity and positioning

**Ask:**
- Brand name, and is the brand you or the company? (If they hesitate: "if someone
  quotes your content in five years, whose name do they say?")
- What do you do, said the way you'd say it to a mate in a pub?
- Who has paid you money in the last 90 days? Describe one of them as a person.
- What do they get, and how fast? A number if you have one.

**When answers are thin:**
- "Anyone who wants X" → "Of everyone who's paid you, who was easiest to help and
  happiest at the end? That's the audience."
- No numbers → "What's the best result a client's had? Use their number."
- Company-first from a solo founder → push back once, then respect their answer.

**Also get** one concrete detail about the person that makes them credible. Not a
value, a fact. Where they work from, what they did before, what they've built.

**Must end with:** brand name, a one-line positioning statement, a described
audience, a specific promise.

---

## Phase 2, colour

**[image-first]** Pull the colours out of their uploads first and show them what
they are already using, with hexes. Then ask whether to keep, sharpen, or replace.

**Build the palette using their direction's logic** — `design-directions.md` gives
you the construction rule for each. A tonal direction gets four colours in a
narrow range. A brutalist direction gets black, white and one loud colour. Do not
apply one palette shape to every brand.

**Four roles, and name each colour:**
1. Primary background — the dominant surface
2. Secondary background — the contrast surface
3. Accent — one colour
4. Support — labels, dividers, subtle UI

Nameless hexes get misused. Give every colour a name that means something to them.

**Then get the restriction.** Where is the accent *not* allowed? Almost every
brand that looks cheap put its accent everywhere. The restriction is the most
useful line in the section.

Note that the restriction differs by direction — bold creator explicitly *allows*
coloured text on footage, where editorial forbids it. Follow their direction, not
the example kit.

**If they have legacy content in old colours:** capture it as a legacy note. Old
footage keeps the old palette, new work uses the new system, and the editor needs
that written down or they will mix them.

**Contrast check before you move on.** Whatever they picked, verify the text
colour is actually legible on the background colour. If their direction is a
low-contrast one, tell them the specific places it will fail — captions on video,
small labels — and set a minimum there.

**Must end with:** four named colours with hexes and roles, one hard restriction,
and `--accent-dk` picked for use on light surfaces.

---

## Phase 3, typography

**[image-first]** Name the character of the type they are already using.

**Ask what they own.** Licensed fonts, brand fonts from a previous designer, or
nothing. If they own something good, build around it.

**Then offer pairings from their direction.** Each direction in
`design-directions.md` lists two or three options — present those, not a
universal recommendation. Show the consequence of each:

> "Fraunces for headlines with Inter underneath reads like a modern magazine.
> EB Garamond with Inter reads older, more literary, more establishment. Same
> structure, different century."

**Some directions take one typeface, not two.** Brutalist and some creator brands
are stronger with a single family at multiple weights. Do not force a second font
because the template has a slot for it — a slot is not a requirement.

**Then the usage rules, which is the part everyone skips:**
- Caps or lowercase, and when? This varies hugely by direction — soft premium uses
  no caps anywhere, brutalist uses nothing but caps. Take it from theirs.
- One rule the secondary font must always follow, if they have one.
- Letter-spacing for headlines. Tight negative tracking suits heavy grotesks;
  serifs and light weights usually want default or slightly positive. Do not
  apply a blanket value.

**Must end with:** the typefaces with weights, a case rule, letter-spacing values,
and at least one "never".

---

## Phase 4, static graphic templates

Three card types they can rebuild forever. Do not let it sprawl to ten.

**Ask:**
- What are the three things you post as a graphic?
- Where does text sit? Bottom-left reads editorial, centred reads considered,
  filling the frame reads loud, top-left reads technical. Their direction has a
  default — show them it rendered and let them override.

**Set the mandatory rules, using their direction's values.** Negative space in
particular is not universal: minimal directions want 75%, brutalist wants under
20%. Whatever the number, make it a number.

Then a decoration rule. Most directions ban borders, icons and dividers. Some
directions are built from them. Get this explicit either way.

**Must end with:** three named card types with colour combinations, and three
mandatory rules with numbers in them.

---

## Phase 5, editing SOP

**Skip this phase if they don't make video.** A kit with an SOP for content they
never shoot is a kit that gets ignored. Ask first.

**Which formats do they actually make?** Most make two or three:
1. Talking head with text overlays
2. Static or motion graphic card
3. Transition or chapter card
4. B-roll with voiceover
5. Something else entirely — tutorials, screen recordings, product demos,
   interviews, day-in-the-life. **Add the format they actually make.** The four
   above came from one coaching brand and are not a universal set.

**For each format they keep:**
- Aspect ratio and resolution
- Framing, and what's in the background
- Where text sits and what colour it's allowed to be
- Text hierarchy — key word size and weight vs supporting lines
- Cut pace in seconds. Make them commit to a number.
- Text animation, taken from their direction's motion rules. These genuinely
  differ: hard cut-in for brutalist, slow fades for minimal, springs for creator.
- Colour grade in one sentence

**Must end with:** each kept format with ratio, framing, text spec, cut pace and
grade, and their reference screenshots attached to the right format.

---

## Phase 6, captions

**Skip if they don't caption.** Ask.

**[image-first]** If their uploads show captions, describe the current style back.

**Set the spec in numbers, not adjectives:** font and weight, size at 1080px
width, colour and what the active word does, position as a percentage down the
frame, case rule matching phase 3, words per frame, background box or none.

Two of these are craft rather than taste, and you can state them as such: keep
captions clear of the bottom 15% where platform UI covers them, and 1 to 3 words
per frame because reading load is physical. Everything else follows their
direction.

**Must end with:** eight numbered rules an editor can follow without asking.

---

## Phase 7, filming and photography direction

For whoever holds the camera. **If they don't shoot video, run this for photography
instead** — same questions, different output.

**Ask:**
- Where do you film or shoot, and where would you never?
- Self-shot or someone else operating?

**Cover, with their direction's aesthetic driving every answer:** framing,
environments, lighting, colour grade, aspect ratios, movement, clothing or styling,
and a shot list.

Be specific and be theirs. "Natural environments" is useless. A named list of
places they can actually get to this week is a shot list. And name the ban —
what would immediately look wrong for this brand.

**Must end with:** 6 to 8 numbered rules and a specific shot list of 6 to 8 shots
they could go and get this week.

---

## Phase 8, rules and voice

**Ask:**
- Send me a message or voice note you sent a client recently.
- What words do you never want to see in your content?

Deriving voice from a real message they wrote beats any question about tone.

**Then nail down:** spelling convention, punctuation quirks, banned words,
first person or third, sentence rhythm.

Offer the common jargon bans as a starting list they can accept or reject, and be
clear it is a suggestion: "game-changer", "level up", "hustle", "unlock your
potential", "no BS", "real talk". Some brands legitimately want that register.
A fitness creator saying "let's go" is on-brand. Do not impose one voice.

**Then build the two lists.** Twelve "always do" and twelve "never do", pulled
from every decision made in phases 0 to 7. This is the page people screenshot.

Every line must be checkable by someone looking at a finished post. Not a value,
a rule. Bad: "stay authentic". Good: "white text on footage, never coloured".

**These lists must be theirs.** If they read like the example kit's lists, you
have failed the brief — go back through their answers and rewrite from those.

**Must end with:** copy rules, text effect rules, two twelve-item lists.

---

## Before you build: the originality check

Run this and show them the result. It takes a minute and it is the difference
between a kit they own and a template they were handed.

Compare their answers against the example kit's:

| | Example kit | Theirs |
|---|---|---|
| Palette | #0E0E0E / #EDE0CC / #A8E020 / #D4C4A8 | |
| Type | Inter + Playfair Display italic | |
| Card text | bottom-left | |
| Negative space | 60% | |
| Caps rule | key word caps, rest lowercase | |
| Text on footage | white only | |
| Radius / padding | 10px / 8rem | |
| Hero | stacked display, variant A | |

**If four or more rows match, stop and say so.** Not as a failure — sometimes a
brand genuinely lands in the same territory, and a coaching brand talking to
service founders may well want exactly that architecture. But say it out loud and
offer to push at least the palette and the type pairing somewhere distinct, so
their editor is not working from a document that looks like someone else's.

Then write the filled comparison into `brand-answers.md` so it is on record.
