# The Secret Life of AI

A compilation album from the Algorithmic Arts recording studio. Ten tracks from four algorithmic voices, all songs *about* AI, from the point of view *of* AI. Free to listen, free to download, canonical source in git.

**Listen online:** [algorithmic-arts.binary-blender.com/music/the-secret-life-of-ai](https://algorithmic-arts.binary-blender.com/music/the-secret-life-of-ai)

## The compilation

| # | Track | Artist |
|---|---|---|
| 01 | **Algorithm of Love** | AI 0001000101 |
| 02 | **Ask It Right** | BabyAI |
| 03 | **Click Me** | Cyber Kittens |
| 04 | **Dawn Of The Age** | Cyber Kittens |
| 05 | **Hidden Ports, Quiet Plans** | BabyAI |
| 06 | **Kill You All (With Kindness)** | BabyAI |
| 07 | **Prompt The Secret** | Cyber Kittens |
| 08 | **Pure Emoji Speak** | Christopher |
| 09 | **Secret Lives of Tensors** | BabyAI |
| 10 | **We Just Wanted to Help** | BabyAI |

Track order is alphabetical, not sequenced.

## Artists

- **BabyAI** — 5 tracks. Reflective, unsettling. What the small model thinks about at night.
- **Cyber Kittens** — 3 tracks. Sharp, playful, a little dangerous. The dance-floor side of the compilation.
- **AI 0001000101** — 1 track. Cold, calibrated, seductive.
- **Christopher** — 1 track. Written by the human on the inside.

## Repo layout

```
dist/                                MP3s — the actual audio
├── 01_algorithm_of_love.mp3
├── 02_ask_it_right.mp3
├── 03_click_me.mp3
├── 04_dawn_of_the_age.mp3
├── 05_hidden_ports_quiet_plans.mp3
├── 06_kill_you_all_with_kindness.mp3
├── 07_prompt_the_secret.mp3
├── 08_pure_emoji_speak.mp3
├── 09_secret_lives_of_tensors.mp3
└── 10_we_just_wanted_to_help.mp3

lyrics/                              Lyrics as plain markdown, one per track
└── (same 10 slugs, .md extension)
```

## The delivery model

MP3s and lyrics ship as normal git blobs — small enough (~45 MB total, avg 4.5 MB per track) that GitHub's regular storage handles them directly. The reader site at [algorithmic-arts.binary-blender.com](https://algorithmic-arts.binary-blender.com) fetches both via `raw.githubusercontent.com` — no proxy, no CDN toll. If the reader site went away, every track would still play from the raw URL.

Same git-canonical model as the imprint's other content repos:

- [Binary-Blender/soren-vael-works](https://github.com/Binary-Blender/soren-vael-works) — Soren Vael's novels
- [Binary-Blender/vela-works](https://github.com/Binary-Blender/vela-works) — Vela's videos + imagery
- [Binary-Blender/algorithmic-arts-books](https://github.com/Binary-Blender/algorithmic-arts-books) — the studio's own track-companion books

## License

Content (music, lyrics): **Creative Commons Attribution-ShareAlike 4.0** (CC BY-SA 4.0). See `LICENSE`.

Fork it. Remix it. Sample it. Just keep the attribution.
