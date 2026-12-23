# Coast

One evening on one coast, from golden hour to sunrise, drawn live in your browser.

**[Open it](https://vaibhavmannq.github.io/coast/)** · [the same coast in 256 colours](https://vaibhavmannq.github.io/coast-256/)

![A sea arch at blue hour, mirrored in still water](og.jpg)

## What you'll see

An opening on the beach at golden hour, then four scenes:

- **The cove** at sunset: light on water, and grass in the wind.
- **The arch** at blue hour: one shape against the last light.
- **The falls** at night: a waterfall, an aurora and paper lanterns.
- **The inlet** at sunrise: the same coast after a whole night.

You fly from one to the next. Each flight ends at rest, and you choose when to go on, go back or pause.
At every rest you can also turn the hour and watch the light change.

## What it needs

- A browser with **WebGPU** is best. Without it, Coast falls back to **WebGL2**.
- About **9 MB** is downloaded before the first scene. A strong graphics card also gets about 37 MB of detailed rock and ground surfaces.
- The first visit takes a while, because your graphics card has to build the shaders. On my laptop that was about 14 to 18 seconds when nothing else was running, and longer when it was busy.

## This repo is the built site

**There is no source code to read here.** These are the finished files that GitHub Pages serves.
The source is on the `world` branch of my main repository: **[vaibhavmannq.github.io/tree/world](https://github.com/vaibhavmannq/vaibhavmannq.github.io/tree/world)**

## The hard part

Making it run on the laptop it was built on, which has Intel UHD graphics.
The first flight crosses a meadow and is the slowest of the four. It went from about **32 to 42 frames a second** once only the plants in view were drawn.

That was measured on 7 December 2026, two rides each on the old and the new build, with input active.

## How it is made

| Part | Made with |
| --- | --- |
| The land and its baked light | Blender and Python |
| Sky, sea, grass and light, drawn each frame | shaders written in three.js's TSL |
| The page | TypeScript and Vite |

Coast was built with an AI assistant. The choices of look and feel were mine, made by trying running builds on my own laptop and phone.

The longer story, with the numbers and what did not work: [how it was made](https://github.com/vaibhavmannq/vaibhavmannq.github.io/blob/world/docs/case-study.md).

## Credits

- [three.js](https://threejs.org/) draws the world.
- Skies, models and surfaces from [Poly Haven](https://polyhaven.com/), and sounds from [Freesound](https://freesound.org/), all CC0.
- Fonts: Fraunces, Space Mono and Satoshi.

Every name and notice is in [THIRD_PARTY.txt](THIRD_PARTY.txt).

## Licence

The code is MIT. The world's art and data (terrain, textures, baked files, stills and images) are all rights reserved.
The fonts and the CC0 sources keep their own licences. The full text is in the source's [LICENSE](https://github.com/vaibhavmannq/vaibhavmannq.github.io/blob/world/LICENSE).

Made by [Vaibhav Mann](https://vaibhavmannq.github.io/).
