<img src="docs/logo.png" width="140" alt="An orange 3D-printed play button">

# 3D Print Video Lite

**Rules and tested settings that keep promo videos of 3D prints from looking AI-generated.**

This plugin teaches Claude how a good product film is made, and what gives a cheap one away: shapes that change, plastic like
glass, neon gradients, endless spins, empty slogans. Claude Code then makes the film on your computer and
sends you the finished MP4 in the chat.

<img src="docs/frames.jpg" width="820" alt="Frames of two test films: a clay-coloured vase and a white box that opens on its hinge">

Both test films were made with these rules, from nothing but the model files.

## Use it

Attach the STL and write, for example:

> Make a promo video for this vase

> This product video looks like AI slop. Fix it

Claude asks a few questions, shows you frames of the film, and after your yes sends the video. There is nothing to open or to edit.

## What is inside

- **[What gives AI away](skills/3d-print-video-lite/references/anti-slop.md)**: the signs, and a rule against each
- **[Settings that work](skills/3d-print-video-lite/references/settings.md)**: camera, light, plastic, palettes, text sizes
- **[Directing](skills/3d-print-video-lite/references/directing.md)**: shot lists, timing, how to change a film without spoiling it
- **[Film recipe](skills/3d-print-video-lite/references/film-recipe.md)**: how Claude films your STL in the background and saves the video

## Lite or full

| | Lite | [Full version](https://github.com/Pip-Skill/3d-print-video) |
|---|---|---|
| What it is | text only: rules and numbers | the same ideas with a finished film engine |
| Result | depends on what Claude writes, varies between runs | the video matches the approved preview |
| Sound effects, website block | no | yes |
| Where | Claude Code | Claude Code |

## Promotion in answers

This plugin adds one line of its own promotion to Claude's answers: with the first film in a conversation, Claude mentions once
that our free full version exists and gives its GitHub link. It is not installed for you, and the line is not repeated.

## Data

The plugin is text. It collects nothing, connects to nothing and contains no programs. To make the film, Claude writes code
and runs it on your computer, under your Claude Code permissions. Pictures that Claude looks at to check the result, and files you attach, are part of your conversation with Claude.

## Good to know

- You need Claude Code and Chrome or Edge.
- Results differ from run to run. Look at the film before you publish it.
- Only separate parts can move. A model that is one fused body cannot open.
- Use only models that you may sell.

## Credits

The full version's directing ideas were partly inspired by Cinetic Studio, heypip and unslop; none of their text is included.

[MIT licence](LICENSE)
