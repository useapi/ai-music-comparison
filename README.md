# AI music comparison examples (useapi.net)

Runnable Node.js examples that put AI music models head to head by sending the same brief to all of them through one [useapi.net](https://useapi.net/?utm_source=github.com&utm_medium=referral&utm_campaign=ai-music-comparison) API token. Instrumentals, prompt-only vocals, and your own custom lyrics. Both examples share the same six briefs, so their output is directly comparable — including across model generations.

[![The listening test on screen: Mureka V9.5 plays a flamenco-pop song next to MiniMax Music-3.0 and Google Lyria 3.5](https://useapi.net/assets/images/articles/ai-music-flagships-compared.jpg)](https://youtu.be/MSUGckk4JqU)

| Example | Models | Article |
|---|---|---|
| [`same-brief-four-flagships/`](./same-brief-four-flagships) | ACE Music `acemusic-v1` · TemPolor `v4.9`/`i4` · MiniMax `music-3.0` (native) · Google `lyria-3.5` · Mureka `V9.5` | [Five AI Music APIs on the Same Six Briefs](https://useapi.net/docs/articles/ai-music-flagships-compared?utm_source=github.com&utm_medium=referral&utm_campaign=ai-music-comparison) · [15-min video](https://youtu.be/MSUGckk4JqU) |
| [`same-brief-five-models/`](./same-brief-five-models) | Mureka `O2`/`V9` · MiniMax `music-2.6` · ElevenLabs `music-v2` · Lyria 3 Pro | [AI Music APIs Compared](https://useapi.net/docs/articles/ai-music-api-comparison?utm_source=github.com&utm_medium=referral&utm_campaign=ai-music-comparison) · [15-min video](https://youtu.be/9-tVK4SYuR4) |

The two examples are one generation apart on identical briefs — run both and you can hear what a version bump actually changed. ACE Music v1 joined the current lineup on November 14, 2026; the folder keeps its `four-flagships` name so existing links still work.

Google's [Lyria 4](https://useapi.net/docs/articles/lyria-4-api?utm_source=github.com&utm_medium=referral&utm_campaign=ai-music-comparison) came out after this test and is now the default of our Flow Music API. To hear it on the same briefs, send `model: "lyria-4"` instead of `lyria-3.5`.

Related: [Suno API Alternative: ACE Music, Mureka, Lyria 3.5, TemPolor and MiniMax](https://useapi.net/docs/articles/suno-api-alternative?utm_source=github.com&utm_medium=referral&utm_campaign=ai-music-comparison), the [ACE Music API tutorial](https://useapi.net/docs/articles/ace-music-api-tutorial?utm_source=github.com&utm_medium=referral&utm_campaign=ai-music-comparison), and the API overviews for [ACE Music](https://useapi.net/docs/api-acemusic-v1?utm_source=github.com&utm_medium=referral&utm_campaign=ai-music-comparison), [TemPolor](https://useapi.net/docs/api-tempolor-v1?utm_source=github.com&utm_medium=referral&utm_campaign=ai-music-comparison), [Mureka](https://useapi.net/docs/api-mureka-v1?utm_source=github.com&utm_medium=referral&utm_campaign=ai-music-comparison), [MiniMax](https://useapi.net/docs/api-minimax-v1?utm_source=github.com&utm_medium=referral&utm_campaign=ai-music-comparison), [PixVerse](https://useapi.net/docs/api-pixverse-v2?utm_source=github.com&utm_medium=referral&utm_campaign=ai-music-comparison) and [Flow Music](https://useapi.net/docs/api-flowmusic-v1?utm_source=github.com&utm_medium=referral&utm_campaign=ai-music-comparison).

## Quick start

You need [Node.js](https://nodejs.org) v21 or newer (no dependencies to install), a useapi.net [API token](https://useapi.net/docs/start-here/setup-useapi?utm_source=github.com&utm_medium=referral&utm_campaign=ai-music-comparison), and connected [ACE Music](https://useapi.net/docs/start-here/setup-acemusic?utm_source=github.com&utm_medium=referral&utm_campaign=ai-music-comparison), [TemPolor](https://useapi.net/docs/start-here/setup-tempolor?utm_source=github.com&utm_medium=referral&utm_campaign=ai-music-comparison), [Mureka](https://useapi.net/docs/start-here/setup-mureka?utm_source=github.com&utm_medium=referral&utm_campaign=ai-music-comparison), [MiniMax](https://useapi.net/docs/start-here/setup-minimax?utm_source=github.com&utm_medium=referral&utm_campaign=ai-music-comparison), [PixVerse](https://useapi.net/docs/start-here/setup-pixverse?utm_source=github.com&utm_medium=referral&utm_campaign=ai-music-comparison), and [Flow Music](https://useapi.net/docs/start-here/setup-flowmusic?utm_source=github.com&utm_medium=referral&utm_campaign=ai-music-comparison) accounts (one [$15/month subscription](https://useapi.net/docs/subscription?utm_source=github.com&utm_medium=referral&utm_campaign=ai-music-comparison) covers every useapi.net API):

```bash
git clone https://github.com/useapi/ai-music-comparison.git
cd ai-music-comparison/same-brief-four-flagships
node ./compare.mjs <API_TOKEN> bigband-noir
```

The second argument picks a brief from `prompts.json` — the six briefs from the article are included (`bigband-noir`, `liquid-dnb`, `pop-duet`, `spanish-flamenco`, `deep-house`, `jazzy-house-duet`), and adding your own is one JSON entry. Tracks land in `./output/<round>/` with a `summary.json` of timings.

## Common questions

### What does a song cost through useapi.net?

Through useapi.net, about one to two cents: a Music-3.0 song costs about 1¢ on MiniMax Audio Pro, a Lyria 3.5 song 1.1¢ on Flow Music Member, a Mureka V9.5 song 2.25¢ on Mureka Premier and an ACE Music v1 song 2¢ on ACE Music Creator. The official APIs charge 15¢ on [MiniMax](https://platform.minimax.io/docs/pricing/overview#about-music-models) (closed to new users since August 20, 2026), 8¢ on Google's [Gemini API](https://ai.google.dev/gemini-api/docs/pricing) and 15¢ on [Mureka](https://platform.mureka.ai/pricing), prepaid from $1,000 (as of November 2026; Mureka, December 2026). See [the lineup](https://useapi.net/docs/articles/ai-music-flagships-compared?utm_source=github.com&utm_medium=referral&utm_campaign=ai-music-comparison#the-lineup-and-what-it-costs).

### Which one is cheapest at high volume?

Through useapi.net, TemPolor. TemPolor Ultra is a flat $29.99 a month with no per-song charge, so each song gets cheaper the more you make: about 3¢ at 1,000 songs a month and 1.5¢ at 2,000. After heavy use TemPolor can limit an account to about 300 songs a day (until 00:00 UTC), and the useapi.net API then sends new songs to your other accounts. TemPolor's own API charges [$0.04 a call](https://platform.tempolor.com/docs/6665893m0) from a [$100 prepaid package](https://platform.tempolor.com/pricing), so 1,000 songs cost $40 there at any volume (as of November 2026).

### Can I run all five from one token?

Through useapi.net, yes. One API token reaches [TemPolor](https://useapi.net/docs/api-tempolor-v1?utm_source=github.com&utm_medium=referral&utm_campaign=ai-music-comparison), [Mureka](https://useapi.net/docs/api-mureka-v1?utm_source=github.com&utm_medium=referral&utm_campaign=ai-music-comparison), [MiniMax](https://useapi.net/docs/api-minimax-v1?utm_source=github.com&utm_medium=referral&utm_campaign=ai-music-comparison), [Flow Music](https://useapi.net/docs/api-flowmusic-v1?utm_source=github.com&utm_medium=referral&utm_campaign=ai-music-comparison) and [ACE Music](https://useapi.net/docs/api-acemusic-v1?utm_source=github.com&utm_medium=referral&utm_campaign=ai-music-comparison), and every other service we support. You connect your website subscription with each service once. The request bodies carry over too, since TemPolor takes the same `prompt` and `lyrics` fields as MiniMax, and ACE Music the same texts as `style` and `lyrics`.

### Can I get more than one track per call?

Through useapi.net, yes on four of the five. MiniMax takes `quantity` up to 3, billed as three songs. Mureka returns two songs per generation and Flow Music an A/B pair, both for the price of one generation, and ACE Music two songs per request, 4 credits for the pair. TemPolor returned one track per call throughout this test, and runs up to ten generations at once on one account.

## About useapi.net

[useapi.net](https://useapi.net/?utm_source=github.com&utm_medium=referral&utm_campaign=ai-music-comparison) is a third-party REST API for AI websites. These APIs run on your [ACE Music](https://acemusic.ai/pricing/), [TemPolor](https://www.tempolor.com/pricing), [Mureka](https://www.mureka.ai/subscribe), [MiniMax Audio](https://www.minimax.io/audio/subscribe), [PixVerse](https://pixverse.ai) and [Flow Music](https://www.flowmusic.app/pricing) website subscriptions, so you spend their credits at website-plan rates instead of metered developer-API pricing. The [article's cost table](https://useapi.net/docs/articles/ai-music-flagships-compared?utm_source=github.com&utm_medium=referral&utm_campaign=ai-music-comparison#the-lineup-and-what-it-costs) has the numbers (as of November 2026, Mureka as of December 2026): about 1 cent a song for MiniMax Music-3.0 on MiniMax Audio Pro, 1.1 cents for Lyria 3.5 on Flow Music Member and 2.25 cents for Mureka V9.5 on Mureka Premier, against 15, 8 and 15 cents on those makers' official APIs, no per-song charge for TemPolor v4.9 on TemPolor Ultra ($29.99/month, unlimited tracks), against 4 cents a call, and 2 cents for ACE Music v1 on ACE Music Creator ($9.90/month, 500 songs), a model with no public API of its own. See also the [model matrix](https://useapi.net/model-matrix?utm_source=github.com&utm_medium=referral&utm_campaign=ai-music-comparison).

Visit our [Discord Server](https://discord.gg/w28uK3cnmF) or [Telegram Channel](https://t.me/use_api) for any support questions and concerns.

We regularly post guides and tutorials on the [YouTube Channel](https://www.youtube.com/@useapi-net).

## License

The example code in this repository is released under the [MIT License](./LICENSE). It covers the example scripts only, not the useapi.net service or API.
