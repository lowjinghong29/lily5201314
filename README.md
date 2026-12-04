# Stargazer Lily Point Cloud

*A flower to your love one.*

**See it live:** https://lowjinghong29.github.io/lily5201314/

A bouquet of pink stargazer lilies drawn in the browser as roughly 557,000 glowing grains. The petals carry white fringe hairs and maroon freckles, fine threads hang behind the blooms, and the whole bouquet sways slowly and turns with your pointer.

![Three open stargazer lilies, two buds and a faded bloom drawn as a cloud of grains on a black background](preview.jpg)

It is one self-contained file, `index.html`. There is no build step, no library and no network request.

## Quick start

Open the [live page](https://lowjinghong29.github.io/lily5201314/) in any modern browser with WebGL turned on.

To run it yourself, download `index.html` (or clone this repository) and open the file in a browser.

| Action | Result |
| --- | --- |
| Move the pointer, or drag on a touch screen | Turns the bouquet |
| Space | Pauses and resumes the motion |

## What grows in it

- Three open blooms, each with six tepals, six stamens and a three-lobed pistil
- Two buds, one still green and one close to opening
- One faded bloom, nine leaves, and the stalk with a short stem to each flower
- About 557,000 grains, 17,000 fringe hairs and 5,200 threads in total

## How it works

- **Grown from a seed.** Every shape is generated in the browser from one fixed seed, so the same bouquet grows on every load. Change the seed and a different bouquet grows.
- **Two reusable shapes.** Petals and leaves are ribbons: a curved spine with a width profile, a cupped cross-section, ruffled margins and a twist. Stems, filaments and buds are tubes.
- **Grains.** Points are scattered evenly over each surface and drawn as WebGL points. Each grain carries a front colour and a back colour, and the shader lights whichever side faces the viewer.
- **Lines.** The fringe and the threads are translucent lines drawn after the grains.
- **Motion.** The breeze, the hair movement and the turn all run in the vertex shader, so nothing is rebuilt between frames.

## Customise

Every piece has its own switch at the top of the script, so any part can be turned off or rolled back without touching the rest.

| Setting | What it does |
| --- | --- |
| `CONFIG.parts` | Turns pieces on or off: `blooms`, `stamens`, `freckles`, `fringe`, `threads`, `leaves`, `buds`, `stems`, `fadedBloom` |
| `CONFIG.layers` | Turns draw passes on or off: `grains`, `threads`, `fringe` |
| `CONFIG.motion` | Scales the breeze, the automatic turn and the pointer turn (0 switches one off) |
| `CONFIG.density` | Grain count multiplier. Lower it if an older device runs slowly |
| `CONFIG.seed` | Grows a different bouquet |
| `CONFIG.palette` | Every colour used, by name |
| `BOUQUET` | One line per flower, bud and leaf. Delete a line to remove that piece |

To try a change without editing the file, open the browser console and run, for example:

```js
Lily.CONFIG.parts.threads = false;
Lily.regrow();
```

## Credit

Written with Claude. Inspired by the look of [Kenzamn/lily](https://github.com/Kenzamn/lily). The code here was written from scratch.

## License

[MIT](LICENSE)
