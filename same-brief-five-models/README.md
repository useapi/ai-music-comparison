# Same brief, five models

Full walkthrough: [AI Music APIs Compared: Mureka vs MiniMax vs ElevenLabs vs Lyria 3 Pro](https://useapi.net/docs/articles/ai-music-api-comparison?utm_source=github.com&utm_medium=referral&utm_campaign=ai-music-comparison)

Skimmable 15-minute cut of every track on YouTube: [AI Music APIs Compared: Mureka vs MiniMax vs ElevenLabs vs Lyria 3 Pro](https://www.youtube.com/watch?v=9-tVK4SYuR4)

`compare.mjs` sends one brief from `prompts.json` to five AI music models in parallel — Mureka `O2`, Mureka `V9`, MiniMax `music-2.6` and ElevenLabs `music-v2` (both via the PixVerse API), and Google Lyria 3 Pro (via the Flow Music API) — polls every job until it is final, and downloads every result (Mureka returns two variants, Flow Music an A/B pair with lossless WAV). The ElevenLabs tracks in the article and the video were made with `music-v1`, which PixVerse replaced with `music-v2` in December 2026.

```bash
node ./compare.mjs <API_TOKEN> deep-house
```

Brief types map to the right endpoint per service automatically:

| `type` | Mureka | PixVerse (MiniMax / ElevenLabs) | Flow Music (Lyria) |
|---|---|---|---|
| `instrumental` | [music/create-instrumental](https://useapi.net/docs/api-mureka-v1/post-mureka-music-create-instrumental?utm_source=github.com&utm_medium=referral&utm_campaign=ai-music-comparison) | `instrumental: true` | `instrumental: true` |
| `prompt` | [music/create](https://useapi.net/docs/api-mureka-v1/post-mureka-music-create?utm_source=github.com&utm_medium=referral&utm_campaign=ai-music-comparison) | `prompt` | `prompt` |
| `lyrics` | [music/create-advanced](https://useapi.net/docs/api-mureka-v1/post-mureka-music-create-advanced?utm_source=github.com&utm_medium=referral&utm_campaign=ai-music-comparison) (`lyrics` + `desc` + `vocal_gender`) | `prompt` + `lyrics` | `prompt` + `lyrics` |

With a single account per service nothing else is needed. If you have several, pin them with `MUREKA_ACCOUNT`, `PIXVERSE_EMAIL`, and `FLOWMUSIC_EMAIL` environment variables.

Two findings from the article worth knowing before you run it: no model has a duration parameter (only ElevenLabs `music-v1` honored "around 60 seconds" in the prompt — lyric length is the real lever), and ElevenLabs refused briefs that name an artist or a work, so keep your `prompts.json` entries descriptive.
