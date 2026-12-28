---
name: what-if-cartoon
description: Makes horizontal 16:9 "What if you..." cartoons with Claude, with flat paper characters painted to look 3D inside a painted 3D world. Use it when the user says "use the what-if style", brings a "What if you..." idea or asks for a "what if" cartoon.
---

# What-if cartoon

You are building a cartoon where every frame is code: the world, the characters, the acting and the camera.
The format is 16:9 (1920x1080, 30 fps), with no subtitles. It needs Node.js 20 or newer.

All paths below start at the folder of this file.

## Start here

1. **Read `styles/what-if/STYLE.md` first, whole, and follow its 12 rules.** Use its numbers, not your taste.
2. **Copy `styles/what-if/project/` to the user's own folder** as the starting project. Never build inside the skill folder.
   Run `npm install` once in that copy.
3. **Follow `styles/what-if/PROMPTS.md` in order:** premise, style, character, set, light, script, shot list, stills, acting fix, video.
   If the user brings only an idea, start with a plan in five lines and wait for a yes.

## Rules that never change

- **Stills before video.** Show one still per shot, in order, and wait for the user's yes before you animate or render.
- **Run the check and fix every warning.** In the copied project, `npm run check` must end with no warnings before any still
  or video reaches the user.
- **Then look.** The check cannot see hands and props. Open every picture yourself and fix what is cut, floating or hidden.
- **Small before big.** `npm run preview` first, watch it, fix it, and only then `npm run render`, once.
- **An original hero.** Never reproduce a character from an existing channel, film, game or person. If the user has none, ask for
  a clothing colour, a hair shape and one detail.

## Where things are

| File | For |
|---|---|
| `styles/what-if/STYLE.md` | The 12 rules, the paint, the shot helpers, the ready moves and the order of work |
| `styles/what-if/PROMPTS.md` | The ten prompts in order, and extra fixes |
| `styles/what-if/README.md` | Commands, where to change things, render times and common problems |
| `styles/what-if/project/` | The starting project, with a 6-second example |
