![Animation Studio](images/cover.jpg)

# Animation Studio

A tool that turns a written script and a voice recording into an animated video. I have made 27 videos with it.

> The code is private. This page explains how it works and what I learned building it.

![Six seconds from one scene](images/demo.webp)

*Six seconds from one scene. Every object is drawn and moved in code.*

## The problem

A long animated video has a lot of repeated work: building scenes, timing them to the voice, and checking that nothing overlaps and every number on screen is right. This tool starts from a script and a voice recording, and does that part in code.

## How it works

```
script (text) ──► scene plan ──► checks ──► timeline ──► render (60 fps) ──► final check
                      ▲             │           ▲                                │
                      │             │           │                                └─► video, subtitles, chapter times
          past mistakes become      │     voice recording,
          rules for the next plan   │     timed word by word
                                    └─► errors go back to the plan
```

1. **Plan.** The tool builds a detailed prompt from the script and the drawing library. An AI model answers with a scene plan in JSON. Nothing from that answer is used until it passes the checks.
2. **Voice.** Whisper runs locally and finds when each word is spoken. Every scene and effect is tied to a word, not to a guessed second.
3. **Draw.** Characters, places and objects are drawn in code as React components. No image generator is used, so a character looks the same in every scene.
4. **Render.** Remotion renders 1920×1080 video at 60 fps. After a change, only the scenes that changed are rendered again.

## Checks

| Check | What it catches |
|---|---|
| Plan format | Missing fields, or a scene that uses a drawing the library doesn't have |
| Script coverage | Sentences in the script that no scene shows |
| Numbers | Amounts on screen. The plan must say how each one is calculated, and the code calculates it again |
| Layout | Text that covers a face, an object or other text, or leaves the safe area |
| Contrast | Text that is hard to read on its background |
| Repetition and rhythm | Scenes that look too similar, or parts where nothing moves |
| Finished file | Dropped or frozen frames, wrong frame rate, missing sound |

If the plan or the layout has an error, the final render doesn't start.

## Results from the first full video

- 9 minutes 47 seconds, 35,249 frames at 60 fps
- Largest gap between the planned and the actual moment of an effect: 8 ms
- No dropped or frozen frames
- About 90 minutes to render

## What went wrong, and what I changed

- **The same mistakes came back in new videos.** I started a log of every problem the checks or I found. It has 561 entries now, and they are added to the prompt for the next plan as rules.
- **An amount counter started from zero instead of the previous total.** Counters now start and end on calculated values, not on numbers typed into the plan.
- **A small fix meant rendering the whole video again.** I added partial rendering, so only the changed scenes are drawn.
- **Rendering used up the memory.** With 5 parallel processes the computer had almost no free memory left. I limited long videos to 3.

## Known limits

- A long render can't continue from where it stopped. If it is interrupted, it starts again.
- Every new topic needs new drawings, which have to be added to the library first.
- The checks find layout and number mistakes. They can't tell if a scene is boring, so a person still approves a preview before the final render.

## Built with

TypeScript, React, Remotion, Zod, Whisper (local), FFmpeg, Vitest (178 test cases)
