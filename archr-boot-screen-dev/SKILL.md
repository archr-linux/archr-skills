---
name: archr-boot-screen-dev
description: Use when someone wants to make, convert, fix or publish a boot screen for ArcherOS (formerly Arch R), the animation an R36S, RG43V PRO or similar handheld shows from power-on until its menu opens - also called boot animation, splash, loading screen, load screen, tela de boot, tela de carregamento, loadscreen, "tela ao ligar" - from an idea, an SVG, a GIF, a video or pictures; when archr-boot-screen-tools / build.py refuses a screen ("would take N% of a core", "MB (limit"), when its loop jumps or something pops up, or when a repository with the topic archr-boot-screen does not show in the console's store.
---

# ArcherOS boot screens

A boot screen is an **intro**, played once, and a **loop**, repeated until the
console is ready. It plays while a slow ARM processor is busy starting, so what
counts is how much of the picture changes in each frame. Starting takes about
15 seconds: most of what people see is the loop.

## Choose the art

Recommend an **animated SVG**, and make one when the person brings only an
idea: it is sharp in all eight sizes, weighs little and can be edited later.
Use what the person already has when they bring it:

| They have | Put in `art/` | Note |
|---|---|---|
| An idea, a logo, a drawing | `screen.svg`, animated with CSS or `<animate>` | recommended |
| A video or GIF, whole | `screen.mp4` `.webm` `.mov` `.gif` `.webp` `.apng` | played from 0: intro, then loop |
| Two clips | `intro.*` and `loop.*` | |
| Numbered pictures | `intro/` and `loop/` (PNG, JPEG, WebP) | spread over the seconds in the toml |

A film usually changes the whole screen. When the subject is simple (a logo, a
title, a character on a plain ground), offer to redraw it as SVG, sharper and
with every frame, and let the person choose. See "From a video" below.

## Steps

1. Start from the template and get the converter:
   ```sh
   git clone https://github.com/archr-linux/archr-boot-screen-template my-screen
   git clone https://github.com/archr-linux/archr-boot-screen-tools
   pip install -r archr-boot-screen-tools/requirements.txt && playwright install chromium   # also needs ffmpeg
   ```
   The template brings a sample SVG, the `boot-screen.toml` and the workflow
   that converts and publishes on GitHub. `CHROMIUM=/path/to/chrome` uses a
   browser already installed. The top of
   `build.py` lists every key of `boot-screen.toml`.
2. Write the art and `boot-screen.toml`. `name` and `description` take one
   text or one per language (`{ en = "Lantern", pt_BR = "Lanterna" }`). With no
   license given, use `CC BY 4.0` and tell the person.
3. `python archr-boot-screen-tools/build.py my-screen --quick`, then **open
   `my-screen/out/sheet.png`** (twelve moments of 4:3, then a row of 16:9)
   **and `preview.png`** (the art at full size). Check each of these and fix
   what fails, as many rounds as it takes:
   - the first moment already looks like a beginning, never half drawn;
   - everything arrives when it should; nothing pops up or vanishes;
   - the last moment of the intro and the first of the loop are the same scene;
   - `preview.png` is clean at its edges, overlaps and colours: a shape used
     to hide another matches its ground;
   - 16:9 is not empty or cut at the sides;
   - the loop is alive: moments of it side by side are visibly different, and
     what the person asked for is easy to see in each;
   - nothing important is in the bottom 12% (under y = 422): the system covers
     it with a flat strip to write its steps, in the colour the scene has at
     the left edge right above it: a plain floor there hides the strip.
   Treat every `note:` the converter prints as a defect until you can say what
   it is.
4. Run it without `--quick` for the eight sizes. It takes a few minutes: run
   it in the background if your commands have a time limit.
5. Give the person the `.zip` to try: `bootscreens/` folder of the games card,
   then Settings › Appearance › Boot screen › Installed; Y plays it full
   screen. Say which moments you looked at and the numbers printed.

## SVG that plays right

Seconds count from power-on. With `intro = 2.0` and `loop = 3.0`:

```svg
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 480">
<style>
  @keyframes rise { from { transform: translateY(300px) } to { transform: none } }
  .rise { animation: rise 1.6s cubic-bezier(.2, .8, .2, 1) both }        /* intro: ends before 2.0 */
  @keyframes bob { 0%, 100% { transform: none } 50% { transform: translateY(-8px) } }
  .bob { animation: bob 3s ease-in-out 2s infinite }                     /* loop: starts at 2.0 */
</style>
<rect x="-110" width="860" height="480" fill="#1f2a52"/>                 <!-- one flat ground -->
<g class="rise"><g class="bob"><circle cx="320" cy="220" r="60" fill="#ffd166"/></g></g>
</svg>
```

- **One animation per element.** A second `animation` on the same element
  replaces the first (an element with `lit` and `flicker` stays hidden and then
  pops up). Nest a `<g>` for each.
- **Intro:** `both`, done by the end of the intro.
- **Loop:** delay equal to the intro; 0% and 100% identical and equal to where
  the intro left it; each period is the loop, or the loop divided by a whole
  number. For things out of step, give each its own keyframes, all with the
  same delay: `a { 0%, 100% { opacity: 1 } 30% { opacity: .2 } }` and
  `b { 0%, 100% { opacity: 1 } 70% { opacity: .2 } }`. A negative or longer
  delay breaks the seam.
- **Sides:** draw from x = -110 to 750; 16:9 screens show it. Or give
  `4x3.svg` and `16x9.svg`.
- **Ground:** flat colours at the edges, as one ground or as level bands (sky,
  floor). On a screen of another shape each row goes on with the colour it
  ends in, and the top and bottom rows with the one at their left; a gradient
  or a shape cut by the edge shows a seam there. The subject and its glow can have gradients: while still, they
  cost nothing.
- **Text:** as paths, or a font subset inside the SVG as a `data:` URI. Scripts
  and anything from the network are ignored.

## From a video

- The intro and the loop hold up to 6 seconds each, and a file up to 4 MB:
  two or three seconds of loop is a good size for a film. Of a longer clip,
  take the best part.
- A clip rarely ends where it began, and the jump shows every few seconds.
  Cut it in two and fade the end of the loop into the second that comes
  before its start. Here the intro is 0 to 3 s and the loop 3 to 6 s:
  ```sh
  ffmpeg -i clip.mp4 -t 3 -an art/intro.mp4
  ffmpeg -i clip.mp4 -an -filter_complex "[0]fps=30,split[x][y];[x]trim=3:6,setpts=PTS-STARTPTS[a];[y]trim=2:3,setpts=PTS-STARTPTS[b];[a][b]xfade=duration=1:offset=2" art/loop.mp4
  ```
  What swings or bobs shows double during the fade unless the loop lasts a
  whole number of its swings (`loop = 2.13` is fine).
- The converter removes grain and lowers the frame rate of a film by itself
  until it fits, size by size, and prints the rate it used. Under 15 a second,
  take a shorter or calmer part. The rules below are for drawings.

## Make it light

The limit is 15% of one core, for the heavier of the intro and the loop. Use
the room: between 6 and 12% a screen moves softly and still leaves margin.
Under 6%, add movement: a second thing that drifts, a slower and softer light.
The converter prints its two parts, both in % of the core:

- **rows**: each frame redraws every row from the highest change to the lowest,
  as wide as the screen. At 25 frames a second, one dot moving at the top and
  one at the bottom cost 12% alone.
- **pixels**: how many change. Large glows that fade and big shapes that sway
  or drop in cost here, and in megabytes.

Keep 25 frames a second and change the drawing, in this order:

1. Rows high: put what moves all the time in one band, up to half the height:
   there it can drift and fade smoothly. What is far from the band (stars, a
   light) changes with `steps()`, a few times per loop: frames in which it
   holds cost nothing.
2. Pixels high: in the loop, keep the big shape and its glow still and animate
   a part of it (the flame, a highlight that crosses it). In the intro, bring
   the big shape in with a short move, and a large glow in over a second in
   `steps(6)`.
3. File over 4 MB: fewer gradients in what moves, then a shorter loop.

## Publish

Only with the person's yes, because it is public, and only with art they made
or may share; put its license in `boot-screen.toml`. In a public repository
made from the template: add the topic `archr-boot-screen`, then create a
release with a new tag (`1.0`). The workflow converts the art and adds the
files to the release in about two minutes, and the store lists it some ten
minutes later. Not there? Look for the topic, for `boot-screen.toml` and the
`.anim` files in the **latest** release, and for a failed run in Actions.

Full guide and file format:
https://github.com/archr-linux/archr-launcher/blob/main/docs/telas-de-boot.md
