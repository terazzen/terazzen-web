# Terazzen: brand rules

For anyone (or any Claude) making something for Terazzen: Instagram and Facebook posts, the website, menus, signs.
Source: the 35 social graphics kept in `/sommarbilder/` (22 Dec 2026) and the live site `index.html`. Where the two differ, section 9 says which one wins.

## 1. Who we are
- Greek restaurant in Byxelkrok harbour on Öland, Sweden. Open in summer. Greek food, pizza, view over Kalmarsund.
- Feeling: a holiday in Greece without leaving Öland. Simple, honest food, olive oil, herbs and patience. Casual and cosy, never fancy.
- Slogan: **"Närmare Grekland kan du inte komma."**
- Language: Swedish. Warm, plain, short sentences. Greek words only as a smile ("Yamas", "Kalimera", "Kalispera", "Kalós órisate"), never as decoration.
- Always spell the name **Terazzen**. Plain text only: there is no logo. Never invent one.

## 1b. Logo (Ny Logo 2026)
Source: Drive folder "Ny Logo 2026" (owner terazzen@gmail.com), five JPGs: `Terazzen-Blå-Vitt text-` (white on deep blue), `Terazzen-VittBlå text-` (mid blue on white), `Terazzen-Vitt-Mörkblå text-` (dark navy on white), `Terazzen-Rund-` (round badge, navy ring on white), plus small `images` and `nedladdning` files.
- Mark: two seagulls above the word **TERAZZEN** in a classic serif, all caps, with the line **RESTAURANG · PIZZA · BAR** under it in a clean sans, all caps, wide letter-spacing. The round badge is the same inside a thin ring.
- Always use the supplied files. Never redraw, recolour, stretch or retype the logo. Keep clear space of at least the height of the "T" around it.
- On deep blue `#064267` use the white version. On white or sky use the navy or mid-blue version.
- In this repo: `logo-terazzen-light.png` (cream `#FBF3E7`, transparent, for blue backgrounds; used top left on the site) and `logo-terazzen-blue.png` (deep blue `#064267`, transparent, for light backgrounds). Both 640 px wide, made from the Drive JPG. For print or anything larger, ask the owner for an SVG.
- The logo's own serif could not be matched to an exact font. STIX Two Text SemiBold is the chosen stand-in (section 3). The logo itself always stays as drawn.

## 2. Colours (the look of the posts)
Light Greek blue and white, with one warm accent. The three "logo" colours below come from the Ny Logo 2026 files (measured from the JPGs, so approximate to one or two steps) and are the official brand colours.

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
| **Logo background, dark sections of the website** | Logo blue | `#064267` |
| Logo mid blue (small accents, lines) | Logo mid | `#4287AB` |
| Logo navy (text on white) | Logo navy | `#142644` |

Rules
- Blue and white do about 85 % of the work. Coral is the only warm accent, used on a few small things (a roof, a sail, one word).
- **No navy with yellow.** Alex: it looks like the Swedish flag. Avoid any yellow next to blue. The sunset post is the one exception.
- No black. Text is Deep `#0D4A8F` on light, white or Sky 2 on blue.
- No night or starry fantasy scenes. Real, daylight, summer.
- Add a very light paper grain over flat colour fills (about 40 % opacity noise). It makes the flat shapes feel printed.

## 3. Fonts
Decided 22 Dec 2026 (Alex), to match the logo. All free on Google Fonts.
- **Headlines and the name: STIX Two Text**, weight 600 (SemiBold). Closest free match to the logo lettering (the logo's own letters are not an identifiable font). Italic 600 for the one leaning phrase, see section 4.
- **Everything else: Montserrat**, weights 400, 600, 700. Near match for the logo's "RESTAURANG · PIZZA · BAR" line.
- Small labels: Montserrat 700, UPPERCASE, letter-spacing 0.12em.
- When the name is typed instead of using the logo file: "TERAZZEN" in capitals, STIX Two Text 600, letter-spacing 0.03em.
- Load: `https://fonts.googleapis.com/css2?family=STIX+Two+Text:ital,wght@0,500;0,600;1,500;1,600&family=Montserrat:wght@400;600;700&display=swap`
- The 35 summer posts in `/sommarbilder/` were made earlier in Fraunces + Nunito Sans. They stay as they are; new posts use the fonts above.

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
- Website scale (px): text 15 / 16 / 20 / 22 / 24 / 28, headings `clamp(32px, 4vw, 48px)`, main title `clamp(44px, 6.4vw, 84px)`. Corners 12 px (buttons) and 20 px (cards). Stay on these steps; do not invent in-between sizes.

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

## 9. Website
Decided 22 Dec 2026 (Alex): the logo's deep blue is the background colour for the web page. The site now uses `#064267` for the hero, pizza section and other dark blocks (it was navy `#1B2B45`), with `#043450` and `#032C43` as darker shades for the sea and silhouettes in the sunset drawing, and `#2A6283` for lighter blue lines.
Unchanged for now: cream page background `#F7EFE4`, cards `#FFFBF5`, text browns, link colour `#8F3A17`, and the yellow `#F6B55C` on buttons and small accents. Yellow next to blue can read as the Swedish flag (Alex's rule in section 2), so a coral or white button instead is the likely next step; ask before changing.
Fonts on the site: STIX Two Text + Montserrat (section 3). The header shows the real logo (`logo-terazzen-light.png`, 88 px high) top left, linking to the top of the page.

## 10. Where the files are
- Finished posts: `/sommarbilder/` in this repo (35 JPGs, Swedish captions, copy and download buttons). Not linked from the site, noindex.
- Post sources (HTML + SVG, 1080 x 1350, rendered with Playwright) are in the pleko project files under `terazzen/social/v2/src` and `v3/src`.
- Palette and style decisions are from Alex, 22 Dec 2026.
