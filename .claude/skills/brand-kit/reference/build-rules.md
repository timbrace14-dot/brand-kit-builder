# Building the file

Input: `brand-answers.md` + `reference/template.html` + `reference/layout-variants.html`.
Output: `brand-kit.html` in the project root.

## Order of operations

1. Layout variants — swap the hero and any section variants for their direction
2. Layout tokens — set the six personality values in `:root`
3. Colours and fonts
4. Content tokens
5. Repeating and optional blocks
6. Images
7. Check it in a browser

Doing 1 and 2 **before** the content tokens matters. If you fill the copy first
you will anchor on the example's layout and forget to change it.

---

## 1. Layout variants

`reference/layout-variants.html` holds five hero variants, four palette displays
and three graphic-card treatments, with a mapping from design direction at the
top of the file.

Copy the block for their direction into `template.html`, replacing the marked
region, and delete the variant markers. Hero variants B through E carry their own
`<style>` block — move it into the main stylesheet rather than leaving it inline.

**The hero is the single biggest signal that two documents came from the same
template.** If nothing else varies, vary this.

Section order is also fair game. A brand that is 90% short-form should open on
the editing SOP, not colour. Reorder, then renumber the section labels and nav
links to match, with no gaps.

## 2. Layout tokens

Six values in `:root`, taken from their direction:

```
--radius        0 brutalist · 4px technical · 10px editorial · 24px soft
--section-pad   5rem dense · 8rem standard · 10rem airy
--border-op     0.04 barely there · 0.08 standard · 0.12 structural · 1 brutalist
--card-justify  flex-end bottom · center middle · flex-start top
--card-align    left · center
--hero-d-ink    only used by hero variant D
```

These four lines do more visual differentiation than any amount of copy editing.
A kit at `0 / 5rem / 1 / flex-start` and a kit at `24px / 10rem / 0.04 / center`
do not look related even with the same palette.

## 3. Colours

`:root` is the only place colours are defined.

- `--bg` is the primary background; `--fg` is the secondary background **and** the
  text colour on the primary. They must have real contrast.
- `--accent-dk` is the accent adjusted to stay legible on `--fg`. If the accent is
  already dark, it can be the same value. **Check this** — a light accent on a
  light background is the most common way this template ends up unreadable.
- The `-rgb` tokens are bare `R, G, B` triplets, e.g. `--fg-rgb: 237, 224, 204;`.
  No `rgb()` wrapper, no hash. Get this wrong and every border and dim label
  disappears.

**If the brand is light-dominant,** `--bg` becomes the light colour and `--fg` the
dark one. Everything follows. Then two fixes in section 02: confirm both "in use"
cards are legible, and **relabel them** — they say "dark mode" and "light mode",
which reads backwards once the palette is inverted. Use whatever the brand
actually calls them ("bone" and "umber", "primary" and "reversed").

**Low-contrast tonal palettes need care.** They look beautiful in the swatch
section and fail in captions. If their direction is tonal, set a higher-contrast
minimum specifically for on-video text and say so in the kit.

## 4. Fonts

Build the Google Fonts URL for the families actually used, with only the weights
used. If a font is not on Google Fonts, name the real font in the specs, set the
CSS stack to a close free substitute with the real name as a comment, and note it
in the kit — an editor with the licensed font installed will get the real thing.

**If their direction uses a single typeface,** point `--font-secondary` at the
same family and remove the italic-serif treatments from the hero and the pairing
cards rather than leaving two slots where one font belongs. The template having a
slot is not a reason to fill it.

## 5. Tokens, repeats and optionals

Replace every `{{TOKEN}}`. `<!-- REPEAT:X -->…<!-- /REPEAT:X -->` marks one
instance — duplicate it per item, then delete the markers. **Repeats nest**
(`VT_SPEC` sits inside `VIDEO_TEMPLATE`); expand the outer one first, then the
inner ones in each copy.

`<!-- OPTIONAL:X -->…<!-- /OPTIONAL:X -->` gets deleted entirely when there is no
content for it. Never ship a placeholder image or a caption saying "add yours
here". Delete it — the kit should look complete at whatever size it lands.

Counts noted in the template are intended counts. A "do" list with 4 items looks
unfinished; 20 stops being memorable.

**Pass condition: grep for `{{`, `REPEAT` and `OPTIONAL` and get zero results.**
A kit shipped with a visible `{{THE_PROMISE}}` is worse than no kit.

## 6. Images

Copy their files in and reference them with relative paths. Do not rename them.

Placing screenshots is judgement, not a loop. Look at each one, decide which
format or section it demonstrates, and write a caption that says **what to
notice** — not "example 1". Good: "key word in caps, context lowercase above and
below, white text on footage". That caption teaches.

Three kinds of image, handled differently:

- **Their current content** → examples in the relevant section
- **Their old content in a previous look** → keep, label as legacy, and say what
  changes in the new system. Editors need to see both.
- **Files named `reference-`** → someone else's work they aspire to. Put these in
  a clearly-labelled direction block, never presented as the brand's own output.
  Say what to take from it and what not to copy.

If they have no images at all, delete every `OPTIONAL` image block and lean the
kit harder on written specs. It should not look like something is missing.

## 7. Check it

Open `brand-kit.html` and look at it before saying it is done.

- Empty sections, stray `{{`, stray comment markers
- Broken images
- Mobile width — nothing should overflow sideways
- **Does it look like the example kit?** If yes, go back to step 1.

### Run the automated audit, do not eyeball it

Eyeballing contrast does not work, and neither does a naive script. Run this in
the browser console and fix until it returns zero failures:

```js
(function(){
function parse(c){const m=c.match(/[\d.]+/g).map(Number);return {r:m[0],g:m[1],b:m[2],a:m.length>3?m[3]:1}}
function over(f,b){const a=f.a;return {r:f.r*a+b.r*(1-a),g:f.g*a+b.g*(1-a),b:f.b*a+b.b*(1-a),a:1}}
function lum(c){const f=v=>{v/=255;return v<=0.03928?v/12.92:Math.pow((v+0.055)/1.055,2.4)};return 0.2126*f(c.r)+0.7152*f(c.g)+0.0722*f(c.b)}
function ratio(x,y){const l1=lum(x),l2=lum(y);return (Math.max(l1,l2)+0.05)/(Math.min(l1,l2)+0.05)}
function eff(el){const st=[];let n=el;
 while(n&&n!==document.documentElement){const c=parse(getComputedStyle(n).backgroundColor);if(c.a>0)st.push(c);if(c.a===1)break;n=n.parentElement}
 let b=st.length&&st[st.length-1].a===1?st.pop():{r:255,g:255,b:255,a:1};
 for(let i=st.length-1;i>=0;i--)b=over(st[i],b);return b}
let fails=[],worst=99,n=0;
document.querySelectorAll('p,li,div,span,a,h1').forEach(el=>{
 if(![...el.childNodes].some(x=>x.nodeType===3&&x.textContent.trim()))return; n++;
 const cs=getComputedStyle(el),size=parseFloat(cs.fontSize),w=parseInt(cs.fontWeight)||400;
 let op=1,q=el;while(q&&q!==document.body){op*=parseFloat(getComputedStyle(q).opacity);q=q.parentElement}
 const bg=eff(el);let fc=parse(cs.color);fc.a*=op;
 const r=ratio(over(fc,bg),bg),min=(size>=24||(size>=18.66&&w>=700))?3:4.5;
 if(r<worst)worst=r;
 if(r<min)fails.push({t:el.textContent.trim().slice(0,35),ratio:r.toFixed(2)});
});
return JSON.stringify({checked:n,contrastFailures:fails.length,worstRatio:worst.toFixed(2),fails:fails.slice(0,10),
 capsElements:[...document.querySelectorAll('*')].filter(e=>getComputedStyle(e).textTransform==='uppercase').length,
 maxFontWeight:Math.max(...[...document.querySelectorAll('*')].map(e=>parseInt(getComputedStyle(e).fontWeight)||400)),
 horizontalOverflow:document.body.scrollWidth>window.innerWidth+1},null,1)})()
```

**It must composite alpha.** A version that reads `getComputedStyle().color` and
ignores its alpha channel produces confident, wrong answers in both directions —
it reports false failures on tinted backgrounds (reading a 7% tint as a solid
colour) while hiding real failures on faint text. Both happened in testing.

**Then check the last three fields against the brand's own rules.** If the kit
says "no capitals" and `capsElements` is above zero, or says "nothing above
weight 500" and `maxFontWeight` is 700, the document contradicts itself. Unstyled
`<strong>` defaults to 700 — add `strong, b { font-weight: 500 }` for any brand
with a weight ceiling.

### Alpha floors

Low-contrast directions look right in the swatch section and fail in the small
print. Solve for the floor rather than guessing — binary-search the minimum alpha
that clears 4.5:1 for the body colour over the page background, then apply it
everywhere. On a typical light tonal palette this lands near `0.72`.

Two things this catches that a single pass will not:

- **Inline `style=` attributes in the body** are missed if you only fix the
  `<style>` block. Run the floor over both.
- **A mid-tone accent used as a background cannot carry small text at all.** No
  alpha of the body colour will clear 4.5:1 on it. Give that one band a darker
  ink, or set the text above 24px so the large-text 3:1 threshold applies.

Then show them a screenshot of the top of the page.

---

## Single shareable file

Only when asked. Base64 each referenced image and inline it as a `data:` URI.
Inline the fonts if you can, otherwise leave the Google Fonts link — it degrades
to a system font offline, which is acceptable.

Save as `brand-kit-shareable.html` and keep the linked version, which stays easy
to edit. Warn them it will be several megabytes: fine for email and Slack, too
big for some upload forms.

## Updating later

Edit `brand-answers.md` first, then rebuild the affected sections only. Do not
regenerate the whole file from the template — they may have hand-tweaked it.
Bump the version in the hero eyebrow and the footer.
