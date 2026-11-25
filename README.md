# ayazkhan-pathan.github.io

[![licence: MIT](https://img.shields.io/badge/licence-MIT-blue.svg)](LICENSE)

A personal site. The design centres on a mountain-and-clouds scene: a snow-capped mountain under
drifting lilac clouds. In dark mode the same scene appears at night, with stars, a moon and moonlit
snow. The site is one HTML page and one stylesheet, with no JavaScript.

**Live:** [ayazkhan-pathan.github.io](https://ayazkhan-pathan.github.io/)

<p align="center"><img src="docs/images/hero.png" alt="The page header in daylight: a pale blue sky fading to warm lilac at the horizon, the title I'm Ayaz in orange script with Applied machine learning beneath it, soft lilac clouds, and a snow-capped mountain with blue-grey shadows, brown rock and green meadows in front of two faint distant ranges." width="100%"></p>
<p align="center"><sub><i>The header in Chrome at 1,280 px wide.</i></sub></p>

## Summary

| Part | Details |
|---|---|
| Content | Header, intro, gaming and public speaking, contact section, and footer links to GitHub, LinkedIn, Instagram and Facebook |
| Scene | Two distant ranges with haze, the mountain with brown rock and green meadows, and five lilac clouds that drift slowly to and fro, each pass taking 70 to 120 s |
| Night | About fifty stars, a third of them twinkling, and a darker palette for the whole page below the header |
| Pictures | A monogram avatar (the letter A drawn as a peak) and two illustrations, a game controller and a microphone, drawn in the same style as the scene |
| Type | Sacramento for the signature, Montserrat for headings, Merriweather for text |
| Accessibility | Semantic landmarks and headings; WCAG contrast of 5.05:1 or more for body-size text, 4.77:1 or more for headings and at least 3.5:1 for the large script title on the sky; visible focus rings; motion off when reduced motion is requested |
| Widths checked | 360, 390, 600, 768, 1,280 and 1,920 px, in light and dark mode |

<p align="center"><img src="docs/images/dark.png" alt="The same page in dark mode: a navy night sky with small white stars, a glowing moon at the upper right and dim purple clouds; the orange script title and the pale subtitle Applied machine learning; the mountain with pale blue moonlit snow, dark rock and dark green meadows. Below, on a near-black page, the round monogram avatar at night, the orange heading What I work on, and the intro text in light grey." width="100%"></p>
<p align="center"><sub><i>Dark mode, which follows the system setting, at 1,280 px.</i></sub></p>

<p align="center"><img src="docs/images/mobile.png" alt="Two phone screens side by side. Left: the header, with the title and the subtitle Applied machine learning among lilac clouds above the central peaks of the mountain, and the monogram avatar below. Right: further down, the Other interests heading, the round game-controller illustration, the Gaming heading and its paragraph, and most of the microphone illustration." width="100%"></p>
<p align="center"><sub><i>On a 390 px phone. The two interests stack, each picture above its text.</i></sub></p>

## How it works

- The header stacks its layers in order: a CSS gradient sky; the stars and moon (dark mode only);
  the distant ranges and their haze; four clouds; the main mountain; one cloud that passes in front
  of it; the text.
- The day palette is a set of CSS custom properties, and the SVG shapes take their fill from
  classes that read them. For night, one `prefers-color-scheme: dark` block overrides the palette
  and a few more rules show the stars and moon.
- The scene is drawn 1,600 units wide and displayed between 760 px and 1,600 px wide, centred and
  pinned to the bottom of the header. Phones see the central peaks; wide screens see the ranges and
  meadows continue past the edges of the drawing. The header is always tall enough for the title to
  clear the summit.
- In browsers that support scroll-driven animation, the distant ranges sink and the title lifts and
  fades a little as you scroll. Other browsers show the page without it.

## Run it locally

| Step | Command |
|---|---|
| Get the code | `git clone https://github.com/ayazkhan-pathan/ayazkhan-pathan.github.io.git && cd ayazkhan-pathan.github.io` |
| Serve it | `python3 -m http.server 8000` |
| View | Open http://localhost:8000 |

## Layout

```
index.html               the page, with the scene and illustrations as inline SVG
css/styles.css           day and night palettes, layout and motion
images/avatar.svg        monogram avatar, with its own night colours
images/social-card.png   link-preview card
favicon.svg              monogram favicon
docs/images/             the screenshots above
```

## Licence

The code is under the MIT licence; see [LICENSE](LICENSE).
