# What-if cartoon

A free skill that makes "What if you..." cartoons with Claude. Flat paper characters, painted to look 3D, live inside a painted
3D world, in horizontal 16:9. Everything is code, so Claude can change all of it.

## Install

1. Open the Claude app and go to the **Code** tab.
2. Click the plus (**+**), then **Add plugins**.
3. Paste this address: `https://github.com/WinkLore/what-if-cartoon-skill`
4. Open an empty folder and type:

> Use the what-if style. My idea is: What if you ...?

## What you need

- A computer. A normal graphics card is enough; without one, work at half size.
- A paid Claude plan.
- [Node.js](https://nodejs.org) 20 or newer (free).
- About half an hour for the ten prompts. The final render takes some extra minutes.

## What is inside

Everything is in [`plugins/what-if-cartoon/skills/what-if-cartoon/styles/what-if`](plugins/what-if-cartoon/skills/what-if-cartoon/styles/what-if):

| | |
|---|---|
| [`STYLE.md`](plugins/what-if-cartoon/skills/what-if-cartoon/styles/what-if/STYLE.md) | The 12 rules, with the numbers. Claude follows this file. |
| [`PROMPTS.md`](plugins/what-if-cartoon/skills/what-if-cartoon/styles/what-if/PROMPTS.md) | The ten prompts, ready to paste, plus five extra fixes. |
| [`project/`](plugins/what-if-cartoon/skills/what-if-cartoon/styles/what-if/project) | A working project: characters, school yard, cameras, checks and a 6-second example. |
| [`README.md`](plugins/what-if-cartoon/skills/what-if-cartoon/styles/what-if/README.md) | Commands, where to change things, render times and common problems. |

## The ten prompts

1. Premise
2. Style
3. Character
4. Set
5. Light
6. Script
7. Shot list
8. Stills first
9. Acting fix
10. Make the video

Paste them one at a time and look at the result before the next one.

## Good to know

- The example is silent. Add your own voice and sound.
- The hero in the project is a placeholder. Bring your own character.

## Licence and credits

MIT, see [`LICENSE`](LICENSE). The font and the tools have their own licences, see [`CREDITS.md`](CREDITS.md).
