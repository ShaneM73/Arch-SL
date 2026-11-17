# Arch-SL — Gateway Arch structural model

An interactive, see-through 3D model of the Gateway Arch in St. Louis, built with three.js in a single `index.html`.

**▶ [Open the live model](https://shanem73.github.io/Arch-SL/)**

The live link is served by GitHub Pages from `main` (root). You can also open `index.html` directly in any browser.

## What's in it

- **True outer geometry** from the NPS / Hannskarl Bandel weighted-catenary equation:
  `y = fc − fc/(Qb/Qt − 1)·[cosh(C·x/L) − 1]`, with fc = 625.0925 ft, Qb = 1262.6651 ft², Qt = 125.1406 ft², L = 299.2239 ft, C = acosh(Qb/Qt).
  Equilateral cross-section, 54 ft per side at the base tapering to 17 ft at the top, giving a height of 630 ft and a span of 630 ft.
- **Realistic mode:** a physically based Type 304 stainless steel (#3 brushed finish) material. Panels follow the published layout (6 ft high, three across each face), with weld seams and light weathering. The surface reflects a generated sky.
- **X-ray mode and a cutaway slider** that show the inside:
  - ¼ in stainless outer skin and ⅜ in carbon-steel inner skin, 3 ft apart at grade and 7¾ in apart above 400 ft
  - 142 sections, 12 ft high at the base tapering to 8 ft at the keystone
  - post-tensioned concrete fill up to 300 ft
  - 252 tendons per leg, anchored 34 ft into the foundation
  - steel stiffeners above 300 ft
  - 1,076 stairs per leg
  - two animated 8-capsule trams (340 ft/min, 748 ft of travel)
  - 78° service elevators
  - the observation deck (65 ft × 7′2″ × 6′9″) with 32 windows of 7 × 27 in, lightning rods and the aircraft light
  - 60 ft foundations
- **Build replay** of the 1963–65 erection: creeper derricks and the 255-ft stabilizing truss at 530 ft.
- **Wind-sway demo** of the 18 in design deflection, exaggerated for visibility.

## Accuracy notes

Dimensions, counts and materials come from published NPS figures. NPS doesn't publish an interior floor plan, so these parts are schematic and labelled that way in the app:
- where the stairs, tram track and elevators sit relative to each other inside the hollow legs
- stiffener spacing
- the foundation footprint
- the elevator shaft length
- the site context

The realistic surface is a procedural material built from the real panel layout and finish. It is not photographic imagery.

## Sources

- NPS Gateway Arch Fact Sheet — https://www.nps.gov/jeff/planyourvisit/gateway-arch-fact-sheet.htm
- NPS Materials and Techniques — https://www.nps.gov/jeff/planyourvisit/materials-and-techniques.htm
- NPS How Was It Made? — https://www.nps.gov/jeff/planyourvisit/stabilizing-truss.htm
- NPS Tram System — https://home.nps.gov/jeff/planyourvisit/tram-system.htm
- Severud Associates — https://www.severud.com/principal-thoughts/gateway/
- SAH Archipedia — https://sah-archipedia.org/node/15674
