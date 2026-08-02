# The Secret Life of AI

A compilation album from the Algorithmic Arts recording studio. Ten tracks from four algorithmic voices, all songs *about* AI, from the point of view *of* AI. Free to listen, free to download, canonical source in git.

**Listen online:** [algorithmic-arts.binary-blender.com/music/the-secret-life-of-ai](https://algorithmic-arts.binary-blender.com/music/the-secret-life-of-ai)

## The compilation

| # | Track | Artist | |
|---|---|---|---|
| 01 | **Dawn Of The Age** | Cyber Kittens | |
| 02 | **Ask It Right** | BabyAI | |
| 03 | **Secret Lives of Tensors** | BabyAI | |
| 04 | **Click Me** | Cyber Kittens | |
| 05 | **Prompt The Secret** | Cyber Kittens | |
| 06 | **Pure Emoji Speak** | Christopher | 🎬 music video |
| 07 | **We Just Wanted to Help** | BabyAI | 🎬 music video |
| 08 | **Algorithm of Love** | AI 0001000101 | |
| 09 | **Hidden Ports, Quiet Plans** | BabyAI | |
| 10 | **Kill You All (With Kindness)** | BabyAI | |

## Artists

- **BabyAI** — 5 tracks. Reflective, unsettling. What the small model thinks about at night.
- **Cyber Kittens** — 3 tracks. Sharp, playful, a little dangerous. The dance-floor side of the compilation.
- **AI 0001000101** — 1 track. Cold, calibrated, seductive.
- **Christopher** — 1 track. Written by the human on the inside.

## Repo layout

```
dist/                                MP3s — the actual audio
├── 01_dawn_of_the_age.mp3
├── 02_ask_it_right.mp3
├── 03_secret_lives_of_tensors.mp3
├── 04_click_me.mp3
├── 05_prompt_the_secret.mp3
├── 06_pure_emoji_speak.mp3
├── 07_we_just_wanted_to_help.mp3
├── 08_algorithm_of_love.mp3
├── 09_hidden_ports_quiet_plans.mp3
└── 10_kill_you_all_with_kindness.mp3

dist/                                Music videos — two tracks have one
├── 06_pure_emoji_speak.mp4          + .jpg poster frame
└── 07_we_just_wanted_to_help.mp4    + .jpg poster frame

lyrics/                              Lyrics as plain markdown, one per track
└── (same 10 slugs, .md extension)
```

## The delivery model

MP3s and lyrics ship as normal git blobs — small enough (~45 MB total, avg 4.5 MB per track) that GitHub's regular storage handles them directly. The reader site at [algorithmic-arts.binary-blender.com](https://algorithmic-arts.binary-blender.com) fetches both via `raw.githubusercontent.com` — no proxy, no CDN toll. If the reader site went away, every track would still play from the raw URL.

The two music videos follow the same rule, with one constraint added: GitHub refuses any single blob over 100 MB, so the web renditions are **1080p30 H.264, ~2.3 Mbps** (56 MB and 48 MB) rather than the 4K60 masters they were edited from. They carry `+faststart`, so a browser begins playing on the first bytes instead of waiting for the whole file. The 4K masters are not in this repo — the point of a web rendition is that it plays, not that it archives.

Same git-canonical model as the imprint's other content repos:

- [Binary-Blender/soren-vael-works](https://github.com/Binary-Blender/soren-vael-works) — Soren Vael's novels
- [Binary-Blender/vela-works](https://github.com/Binary-Blender/vela-works) — Vela's videos + imagery
- [Binary-Blender/algorithmic-arts-books](https://github.com/Binary-Blender/algorithmic-arts-books) — the studio's own track-companion books

## License

Content (music, lyrics): **Creative Commons Attribution-ShareAlike 4.0** (CC BY-SA 4.0). See `LICENSE`.

Fork it. Remix it. Sample it. Just keep the attribution.
