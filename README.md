# Stargazer Lily Point Cloud

A bouquet of pink stargazer lilies drawn in the browser as roughly 557,000 glowing grains, with fringe hairs and fine threads, swaying on a black background. It is one self-contained file: no build step and no libraries.

## Open it

Download `index.html` and open it in any modern browser (it needs WebGL).

- Move or drag to turn the bouquet.
- Space pauses.

## Change it

Every piece has its own switch at the top of the script, so any part can be turned off or rolled back without touching the rest.

| Setting | What it does |
| --- | --- |
| `CONFIG.parts` | Turns pieces on or off: `blooms`, `stamens`, `freckles`, `fringe`, `threads`, `leaves`, `buds`, `stems`, `fadedBloom` |
| `CONFIG.layers` | Turns draw passes on or off: `grains`, `threads`, `fringe` |
| `CONFIG.motion` | Scales the breeze, the automatic turn and the pointer turn (0 switches one off) |
| `CONFIG.density` | Grain count multiplier |
| `CONFIG.seed` | Grows a different bouquet |
| `BOUQUET` | One line per flower, bud and leaf: delete a line to remove that piece |

To try a change live, open the browser console and run, for example:

```js
Lily.CONFIG.parts.threads = false;
Lily.regrow();
```

## Credit

Written with Claude. Inspired by the look of [Kenzamn/lily](https://github.com/Kenzamn/lily); the code here was written from scratch.
