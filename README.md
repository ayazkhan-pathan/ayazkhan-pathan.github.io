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
| Scene | Two distant ranges with haze, the mountain with brown rock and green meadows, and five lilac clouds that drift gently to and fro, each pass taking 48 to 70 s |
| Night | 48 stars, 13 of them twinkling, kept clear of the title and the moon (narrow screens swap ten of them for six placed around the title), and a darker palette for the whole page below the header |
| Pictures | A monogram avatar (the letter A drawn as a peak) and two illustrations, a game controller and a microphone, drawn in the same style as the scene |
| Type | Sacramento for the signature, Montserrat for headings, Merriweather for text |
| Accessibility | Semantic landmarks and headings; WCAG contrast of 5.05:1 or more for body-size text, 4.77:1 or more for headings and at least 3.5:1 for the large script title on the sky; visible focus rings; motion off when reduced motion is requested |
| Widths checked | 360, 390, 600, 768, 1,280 and 1,920 px in light and dark mode, and the night sky at 1,292 window sizes from 280 to 2,560 px, pixel-checked at 56 common ones |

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
  clear the summit, and on the narrowest phones the title and subtitle shrink to stay on one line.
- Each star's position is a percentage of the star layer, which covers the top three quarters of
  the header, so the stars keep their places in the sky at any width. On screens 704 px wide or
  less, ten that would crowd the moon, a cloud or each other are hidden, and six others fill gaps
  in the sky around the title (three on the narrowest phones, where the title takes the width).
- A mask hides the stars over a rectangle around the title and subtitle, sized from the same custom
  properties that set the title's position and size, so no star shows behind the text. Its edge is
  soft over 6 px. At 56 common screen and window sizes every star shows whole or not at all, clear
  of the mask's edge and the clouds' outlines; at other sizes a star on the edge is dimmed, not cut.
- Each twinkling star runs on one of seven periods, from 6.4 to 12.4 s, with its own starting
  point. For most of the period it shines steadily; for about the last sixth it shimmers: it dims,
  flares to 1.35 times its size, dims again and settles. The largest stars stay steady.
- Every cloud's drift is a multiple of one length that grows with the window width, within limits.
  Each cloud starts early in its pass, so the sky is already moving when the page opens and no
  cloud turns back in the first 38 s.
- In browsers that support scroll-driven animation, the distant ranges sink as you scroll, and the
  title and subtitle lift and fade, with the star-free rectangle rising alongside them. Other
  browsers show the page without these effects. When the system asks for reduced motion, the clouds
  and stars hold still and the scroll effects are off.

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
