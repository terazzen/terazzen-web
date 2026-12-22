# Terazzen: brand rules

For anyone (or any Claude) making something for Terazzen: Instagram and Facebook posts, the website, menus, signs.
Source: the 35 social graphics kept in `/sommarbilder/` (22 Dec 2026) and the live site `index.html`. Where the two differ, section 9 says which one wins.

## 1. Who we are
- Greek restaurant in Byxelkrok harbour on Öland, Sweden. Open in summer. Greek food, pizza, view over Kalmarsund.
- Feeling: a holiday in Greece without leaving Öland. Simple, honest food, olive oil, herbs and patience. Casual and cosy, never fancy.
- Slogan: **"Närmare Grekland kan du inte komma."**
- Language: Swedish. Warm, plain, short sentences. Greek words only as a smile ("Yamas", "Kalimera", "Kalispera", "Kalós órisate"), never as decoration.
- Always spell the name **Terazzen**. Plain text only: there is no logo. Never invent one.

## 2. Colours (the look of the posts)
Light Greek blue and white, with one warm accent.

| Role | Name | Hex |
|---|---|---|
| Sky / background light | Sky | `#E6F3FB` |
| Sky / background mid | Sky 2 | `#BFE0F5` |
| Water light | Wave | `#6DB3E6` |
| Water | Wave 2 | `#3B93D4` |
| Main blue (backgrounds, headlines) | Aegean | `#1E6FB8` |
| Deep blue (text on light, deep water) | Deep | `#0D4A8F` |
| Deepest (rare shadows) | Night | `#0D2A55` |
| Text on blue, paper | White | `#FFFFFF` |
| Accent (houses, sails, small details) | Coral | `#E87B4E` |
| Accent strong (tomato, sauce) | Tomato | `#D8432F` |
| Olive leaf | Olive | `#B9D78A` / `#DCEBC0` |
| Sand / jetty | Sand | `#EADFC8` |

Rules
- Blue and white do about 85 % of the work. Coral is the only warm accent, used on a few small things (a roof, a sail, one word).
- **No navy with yellow.** Alex: it looks like the Swedish flag. Avoid any yellow next to blue. The sunset post is the one exception.
- No black. Text is Deep `#0D4A8F` on light, white or Sky 2 on blue.
- No night or starry fantasy scenes. Real, daylight, summer.
- Add a very light paper grain over flat colour fills (about 40 % opacity noise). It makes the flat shapes feel printed.

## 3. Fonts
- **Headlines: Fraunces**, weight 600 (500 on the website), Google Fonts. Italic is allowed in exactly one place: see section 4.
- **Everything else: Nunito Sans**, weights 400, 700, 800.
- Small labels: Nunito Sans 800, UPPERCASE, letter-spacing 0.16em (posts) or 0.12em (website).
- Optional handwriting (Caveat 600) only for tiny notes inside a drawing. Not for headlines.
- Load: `https://fonts.googleapis.com/css2?family=Fraunces:ital,opsz,wght@0,9..144,500;0,9..144,600;1,9..144,600&family=Nunito+Sans:wght@400;700;800&display=swap`

## 4. Headlines: one italic phrase
- Every headline has exactly **one** italic phrase, the human bit. Never two, never a fully italic headline.
  - "Närmare *Grekland* kan du inte komma."
  - "Lägg till i Byxelkrok. *Vi dukar.*"
- The italic phrase may be one tone lighter (Sky 2 on blue, Aegean on light). Same words, only the lean changes.
- Headline line height about 1.02 to 1.1, centred on posts, tight letter-spacing (-0.02em).

## 5. Sizes
Posts are 1080 x 1350 px (4:5).
- Headline: 96 to 128 px (60 px for long lines). Max 3 lines, centred, side margins 70 px.
- Label above or below: 26 px, uppercase.
- Body text on posts: 34 to 44 px. Keep it to one short line.
- Website scale (px): text 15 / 17 / 20 / 22 / 24 / 28, headings `clamp(32px, 4vw, 48px)`, main title `clamp(44px, 6.4vw, 84px)`. Corners 12 px (buttons) and 20 px (cards). Stay on these steps; do not invent in-between sizes.

## 6. Illustration style (posts)
- Flat vector scenes, drawn in code (SVG). No photos on posts, no AI-photo look, no gradients except the sky and the water layers.
- Rich in detail but clean: wood grain lines, window panes, rope, ripples. "More detail, less minimal."
- Scenes and stories beat single plates of food: sea, harbour, boats, fishing huts, lighthouse, terrace, Öland landmarks (Blå Jungfrun on the horizon, the harbour at Byxelkrok).
- Water: three or four wavy layers, light to deep. **Boats sit on the waves**, not above them.
- Greek key (meander) border in white along the top and bottom edge is the signature on slogan posts. Olive branch is the second signature.
- One coral accent per picture is enough.
- Drawn with a pleasant imperfection. Simple clouds and a few gulls.

## 7. Food drawings
- Generous: full plate, toppings everywhere, no empty rim, cheese melted into the sauce ring, a bit of imperfection.
- Salad and pizza from above (top view), not from the side.
- Margherita: red sauce showing with melted cheese. No mozzarella balls.
- No swimmers (they looked like turtles). Show people only as simple, varied figures: different hair, clothes, height (dancers).
- Bouzouki player: moustache only, brown hair, motion lines at the hands.
- Never draw a text on food packaging except plain "Terazzen" on the pizza-box lid.

## 8. Do not
- Do not use navy plus yellow, or any flag-like blue and yellow pairing.
- Do not show unconfirmed facts as final (prices, opening hours, music nights). Mark them as placeholders until the owner confirms.
- Do not write the old site's warning about neighbours depending on the pizza. Never.
- Do not use sentences in the form "not X, but Y" more than once per page. Say it directly.
- Do not use AI-ish marketing words (unlock, elevate, seamless, supercharge). Write like the owner talks.
- Do not use em dashes in running text. Use a full stop or a comma.
- Do not stack more than one moving thing on a page. Everything that moves stops for people who prefer reduced motion.

## 9. Website today vs. posts (decision needed)
The live site (`index.html`, direction "Kvällssol") was built before the posts and uses a different, warmer palette:

| Role | Site hex |
|---|---|
| Hero background navy | `#1B2B45` |
| Sunset yellow / buttons | `#F6B55C` |
| Page background cream | `#F7EFE4` |
| Cards | `#FFFBF5` |
| Body text | `#2A2320`, `#4A403A`, `#5E534B` |
| Link and label brown-orange | `#8F3A17` |
| Dashed lines | `#D9C7AE` |

Same fonts (Fraunces + Nunito Sans) and same one-italic-phrase rule. The navy and yellow part is exactly what Alex said looks like the Swedish flag.
**Until the owner decides: new posts, menus and print follow sections 2 to 7. The website keeps its current colours and is not recoloured without a go.** When the website is updated to the Greek palette: hero `#1E6FB8` with sky and waves, buttons white on blue or coral, cream sections become `#E6F3FB`, link colour `#0D4A8F`.

## 10. Where the files are
- Finished posts: `/sommarbilder/` in this repo (35 JPGs, Swedish captions, copy and download buttons). Not linked from the site, noindex.
- Post sources (HTML + SVG, 1080 x 1350, rendered with Playwright) are in the pleko project files under `terazzen/social/v2/src` and `v3/src`.
- Palette and style decisions are from Alex, 22 Dec 2026.
