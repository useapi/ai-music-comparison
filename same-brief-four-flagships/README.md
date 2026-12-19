# Same brief, five flagships

Full walkthrough: [Five AI Music APIs on the Same Six Briefs: ACE Music v1, TemPolor v4.8, MiniMax Music-3.0, Lyria 3.5 and Mureka V9.5](https://useapi.net/docs/articles/ai-music-flagships-compared?utm_source=github.com&utm_medium=referral&utm_campaign=ai-music-comparison)
Skimmable 15-minute cut of all 30 tracks on [YouTube](https://youtu.be/MSUGckk4JqU)

ACE Music v1 joined on November 14, 2026, on the same six briefs. It has no public API of its own (as of November 2026), so this script reaches it through the [ACE Music API](https://useapi.net/docs/api-acemusic-v1?utm_source=github.com&utm_medium=referral&utm_campaign=ai-music-comparison) on useapi.net, and the [ACE Music API tutorial](https://useapi.net/docs/articles/ace-music-api-tutorial?utm_source=github.com&utm_medium=referral&utm_campaign=ai-music-comparison) walks through a first song. The folder keeps its `four-flagships` name so existing links still work.

The earlier three-model round on YouTube: [AI Music APIs One Generation Later: MiniMax Music-3.0 vs Lyria 3.5 vs Mureka V9.5](https://www.youtube.com/watch?v=9AM5p-A9oFM)

`compare.mjs` sends one brief from `prompts.json` to the five current AI music flagships in parallel — ACE Music `acemusic-v1` (via the [ACE Music API](https://useapi.net/docs/api-acemusic-v1?utm_source=github.com&utm_medium=referral&utm_campaign=ai-music-comparison)), TemPolor `v4.9` / `i4` (via the [TemPolor API](https://useapi.net/docs/api-tempolor-v1?utm_source=github.com&utm_medium=referral&utm_campaign=ai-music-comparison)), MiniMax `music-3.0` (via the [native MiniMax music endpoint](https://useapi.net/docs/api-minimax-v1/post-minimax-music-create?utm_source=github.com&utm_medium=referral&utm_campaign=ai-music-comparison)), Google `lyria-3.5` (via the [Flow Music API](https://useapi.net/docs/api-flowmusic-v1?utm_source=github.com&utm_medium=referral&utm_campaign=ai-music-comparison)), and Mureka `V9.5` (via the [Mureka API](https://useapi.net/docs/api-mureka-v1?utm_source=github.com&utm_medium=referral&utm_campaign=ai-music-comparison)) — polls every job until it is final, and downloads every result. ACE Music and Mureka return two songs each, Flow Music an A/B pair with a lossless WAV, MiniMax and TemPolor a single track each. The article plays the first of ACE Music's two songs.

```bash
node ./compare.mjs <API_TOKEN> deep-house
```

The briefs are the same six the article uses, so your output is directly comparable to the tracks published there — and to the [previous generation](../same-brief-five-models), which ran these same words through Mureka O2/V9, MiniMax music-2.6, ElevenLabs music-v1 and Lyria 3 Pro.

Brief types map to the right endpoint per service automatically:

| `type` | TemPolor | Mureka | MiniMax (native) | Flow Music (Lyria) | ACE Music |
|---|---|---|---|---|---|
| `instrumental` | [music/instrumental](https://useapi.net/docs/api-tempolor-v1/post-tempolor-music-instrumental?utm_source=github.com&utm_medium=referral&utm_campaign=ai-music-comparison) (`i4`) | [music/create-instrumental](https://useapi.net/docs/api-mureka-v1/post-mureka-music-create-instrumental?utm_source=github.com&utm_medium=referral&utm_campaign=ai-music-comparison) | `instrumental: true` | `instrumental: true` | `style` + `instrumental: true` |
| `prompt` | [music/song](https://useapi.net/docs/api-tempolor-v1/post-tempolor-music-song?utm_source=github.com&utm_medium=referral&utm_campaign=ai-music-comparison) (`v4.9`) | [music/create](https://useapi.net/docs/api-mureka-v1/post-mureka-music-create?utm_source=github.com&utm_medium=referral&utm_campaign=ai-music-comparison) | `prompt` | `prompt` | `prompt` (ACE writes style, lyrics and title) |
| `lyrics` | [music/song](https://useapi.net/docs/api-tempolor-v1/post-tempolor-music-song?utm_source=github.com&utm_medium=referral&utm_campaign=ai-music-comparison) + `lyrics` | [music/create-advanced](https://useapi.net/docs/api-mureka-v1/post-mureka-music-create-advanced?utm_source=github.com&utm_medium=referral&utm_campaign=ai-music-comparison) (`lyrics` + `desc` + `vocal_gender`) | `prompt` + `lyrics` | `prompt` + `lyrics` | `style` + `lyrics` |

All ACE Music requests go to [POST music](https://useapi.net/docs/api-acemusic-v1/post-acemusic-music?utm_source=github.com&utm_medium=referral&utm_campaign=ai-music-comparison) with `model: 'acemusic-v1'`.

With a single account per service nothing else is needed. If you have several, pin them with `TEMPOLOR_ACCOUNT`, `MUREKA_ACCOUNT`, `MINIMAX_ACCOUNT`, `FLOWMUSIC_EMAIL` and `ACEMUSIC_EMAIL` environment variables.

## Six things that will bite you

### ACE Music takes a prompt or your own style, never both

Send `prompt` and ACE Music writes the style, lyrics and title itself. Send `style` with `lyrics` or `instrumental: true` and it sings your words in your style. A request with `prompt` and any of `style`, `lyrics` or `instrumental` answers `400`, so an instrumental brief goes in as `style`, and `acemusicBody` picks the field by brief type. Its `jobid` contains `:` and `@` and is URL-encoded in the [GET jobs](https://useapi.net/docs/api-acemusic-v1/get-acemusic-jobs-jobid?utm_source=github.com&utm_medium=referral&utm_campaign=ai-music-comparison) path.

### TemPolor reports a song COMPLETED before you can download it

`status_final` flips to `true` and `status_name` reads `COMPLETED`, but [`GET music/download/job_id`](https://useapi.net/docs/api-tempolor-v1/get-tempolor-music-download-job_id?utm_source=github.com&utm_medium=referral&utm_campaign=ai-music-comparison) answers `404` for a few more seconds. Three of our four vocal rounds hit it on the first attempt. Treat that `404` as "not ready" and keep polling — `pollTempolor` does.

### TemPolor picks the model by endpoint, not by a flag

Vocals are `v4.9` on `music/song`, instrumentals are `i4` on `music/instrumental`. The TemPolor songs in the article were made with `v4.8`, which TemPolor replaced with `v4.9` on December 17, 2026. Older model names are still accepted and routed to these two, so you cannot get stuck on an old model — but you also will not be told which one ran unless you pass `model_song` / `model_instrumental` yourself.

### `lyria-3-pro` is still the Flow Music default

Omit `model` and you get the previous generation, silently — the render succeeds and nothing tells you it was the old model. The script always passes `model: 'lyria-3.5'` explicitly.

### MiniMax runs one music generation per account at a time

It returns `429` otherwise, and it counts songs you start on [minimax.io](https://www.minimax.io/audio/music) as well as through the API. The script waits and retries rather than failing. Music also bills against a separate [MiniMax Audio](https://www.minimax.io/audio/subscribe) balance from video and images: a call with no audio credit returns `412 Insufficient credits` however much video credit the account holds.

### `instrumental: true` is required for a wordless track

On both MiniMax and Flow Music, leaving `lyrics` empty is not enough — the model writes its own words and sings them. TemPolor sidesteps the question by putting instrumentals on their own endpoint.

## Two more things worth knowing

None of the original four exposes a duration parameter, and asking in the prompt is unreliable — the amount of `lyrics` you supply is the only real lever on song length there. ACE Music has one, `duration` (30 to 600 seconds on `acemusic-v1`), which the script leaves out so every model reads the same words; on the two prompt briefs it still came closest to the requested 60 seconds (41 s and 82 s, where the other four ran 111 to 212 s). And if you supply your own lyrics with role labels, check what each model does with them: TemPolor's own lyric generator writes inline `[Male]` / `[Female]` tags that its singer then performs as words, while MiniMax's `(Male)` / `(Female)` are dropped. ACE Music wrote its pop duet with `(Male)`, `(Female)` and `(Both)` in round brackets, as MiniMax did. Labels inside `lyrics` are not a portable API feature.
