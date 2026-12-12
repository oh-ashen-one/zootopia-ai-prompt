# zootopia ai prompt

the exact prompt we gave 4 ai coding models to build zootopia, the city of animals from the disney film (savanna central with city hall and the zpd, sahara square and the palm hotel, tundratown, the rainforest district, and little rodentia, all split by giant climate walls) as a stylized voxel scene that builds itself.

![one frame from the four-model zootopia compare](assets/preview.jpg)

this is not ai video. each strip is real `game.html` that model wrote with three.js, recorded frame by frame.

## quick start

1. make an empty folder and put `PROMPT.md` and `shot.py` in it.
2. paste the contents of `PROMPT.md` into claude code, openai codex, gemini cli, devin, or agy. don't add extra instructions. let it write `game.html`.
3. open `game.html` in a browser, or run the checker the prompt tells the model to use:

```bash
pip install playwright
playwright install chrome
python shot.py 0 6 10 15 20 25 29.9
```

that drops stills into `shots/` at those seconds.

to record your own 30s strip the same way we did (needs ffmpeg):

```bash
python tools/record_strip.py . strip.mp4 900
```

## how the compare was made

every model got the same `PROMPT.md`, byte for byte, in its own empty folder. nobody edited the scene's code after.

each model had to expose `window.setTime(t)` so the same time always gives the same picture. we recorded each unedited `game.html` in headless chrome (swiftshader) at 1080×360, 30 fps, 30 seconds (900 frames), by calling `setTime(i/30)` for every frame.

the vertical cut stacks four strips in a 1080×1920 frame with 240px black bars top and bottom. price is that run's real tokens times the lab's published api list rates (including cache reads and, for claude, cache writes). time is wall clock from start to finish of the run. if a run has no token log, we leave the price off. we never invent a number.

layout and the idea of publishing the prompt + `shot.py` come from [tinkerwise's city builds guide](https://tinkerwiseai.com/guide-city-builds). this is our run of that format, not their builds.

## this cut

four models, run on dec 12, 2026 (all started 7:53 am america/new_york). top to bottom:

| strip | model | lab | cli | time | price |
|---|---|---|---|---|---|
| 1 | claude-haiku-5-5 (high) | anthropic | claude code | 16m 40s | $0.77 |
| 2 | gpt-5.6-luna (high) | openai | codex | 9m 56s | $0.09 |
| 3 | gemini-4-carbon-high | google | agy | 29m 34s | $5.73 |
| 4 | swe-2-high | cognition | devin | 16m 40s | $2.85 |

prices are api-equivalent from each run's token log × each lab's published list rates, per 1M tokens:

- claude haiku 5.5: $0.10 in / $0.01 cache read / $0.50 out, 1h cache writes $0.20, for prompts up to 100k tokens, and $0.50 / $0.05 / $2.50 (writes $1.00) for prompts over 100k. 26 of its 29 requests were over 100k, so the price is the claude cli's own per-request total at those list rates.
- gpt-5.6 luna: $0.20 / $0.02 cached / $1.20 out.
- gemini 4 carbon: $4 / $0.20 cached / $20 out, thinking included in output.
- swe-2: $3 / $0.30 / $15 (devin list price; swe-2 is free in the devin cli on pro).

they are not a share of a monthly plan. most of every price is cache reads from the model re-reading its own file between screenshot checks.

honest notes: devin's paid models were out of weekly quota at the smoke test, so only four labs were reachable today (anthropic, openai, google, cognition) and we drew one model per lab at random. the first draw repeated three models from dec 10, so we re-drew under a stricter variety rule. haiku and swe-2 both finishing in 16m 40s is a coincidence, straight from their timers. every strip you see is a real, unedited recording, and every run worked on the first try.

## what's in this repo

- `PROMPT.md`: the prompt, unchanged
- `shot.py`: the checker the prompt tells the model to run
- `tools/record_strip.py`: the frame-by-frame recorder we used for each strip
- `assets/preview.jpg`: one frame from the compare

## about me

i'm ashen. i make ai model compare shorts and other ai videos.

- x: [@ashen_one](https://x.com/ashen_one)
- instagram: [@ASHENONEBOT](https://www.instagram.com/ASHENONEBOT)
- twitch: [ashenonebott](https://www.twitch.tv/ashenonebott)
- tiktok: [@ashenbot](https://www.tiktok.com/@ashenbot)
- clip farm: [clipfarm.com](https://clipfarm.com)

## license

mit. take the prompt, run it, post your scene.
