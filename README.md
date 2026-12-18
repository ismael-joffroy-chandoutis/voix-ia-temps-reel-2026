<picture><source media="(prefers-color-scheme: dark)" srcset="banner.svg"><img src="banner-light.svg" alt="Real-time AI voices" width="100%"></picture>

[English](README.md) · [Français](README.fr.md)

# Talking to an AI in real time: how it works

On the evening of 18 December 2026, a voice call with Claude. During the conversation, Claude searches the web, opens pages, writes files. When asked about "Skydive", the voice says it does not know it. Yet OpenAI had released a product by that name four days earlier. This guide starts from that evening to explain, without jargon, how the AI voices of ChatGPT, Gemini and Claude work, what they cost, and how to build one at home.

<img src="monde.jpg" alt="image-monde" width="100%">

Everything below was checked on 18 December 2026. In this field one week is enough to change everything: every figure carries its source at the bottom of the page.

## 1. Two ways to make a machine talk

<picture><source media="(prefers-color-scheme: dark)" srcset="schemas/two-architectures-dark.svg"><img src="schemas/two-architectures.svg" alt="The four-step chain on top, the single model below, and in both cases a second brain working in the background" width="100%"></picture>

**The chain** (engineers say "cascade"). Four steps hand over to each other, like a phone call through a switchboard:

1. a first program notices when you talk and when you stop;
2. a second one transcribes your voice into text;
3. a third one, the "brain", reads that text and writes an answer;
4. a fourth one reads that answer out loud.

This is what happens in a voice call with Claude: a voice assistant transcribes what you say, hands the text to Claude, who does the work, and reads the answer back. Hence the misheard words, and hence the ability to do real work while you talk.

**The single model** ("native", "full duplex"). One program takes in sound and gives back sound, with no text in between. It listens while it talks, like a person. You can say "mm-hm" without cutting it off, interrupt it mid-sentence, show it something on camera. This is **GPT-Live-1.2** at OpenAI (released 18 December 2026) and **Gemini Live Duplex 1** at Google (released 16 December 2026).

**An often overlooked point**: these single models also have a second brain behind them. Google writes it in its documentation: while Duplex talks to you, "a background Gemini reasoning model runs in parallel" to search the web or run tools, with no dead air. OpenAI bills the backend model and tool usage of GPT-Live separately. A small fast model holds the conversation, a heavier model does the work. So the difference from the chain lies in the part that talks to you: one model that hears and speaks on one side, four steps in a row on the other.

## 2. Who does what, on 18 December 2026

| | ChatGPT | Gemini | Claude |
|---|---|---|---|
| Voice | GPT-Live-1.2, single model | Gemini Live Duplex 1, single model | chain: transcription, voice assistant, Claude |
| Live camera and screen | yes | yes, one frame per second | not in the call |
| "Mm-hm", natural interruptions | yes | yes, its strong point | not verified |
| Languages | 41 voices, 11 languages | tuned for English; Gemini Live 1 for 70+ languages | voice in 50 languages |
| Real work during the call | Skydive: drives the Mac by voice (14/12, Pro subscribers, outside the EU, UK and Switzerland) | web search and tools in the background | Claude Code works on files, the web, tools |
| In the consumer app | yes | Gemini Live 1 yes, Duplex not yet | yes |

**Skydive**, released on 14 December 2026 in the ChatGPT app for Mac, lets ChatGPT see the screen and use the computer while you talk to it. OpenAI says it is 17 to 26 times faster than its earlier computer-use mode. It asks for confirmation before sending a message or permanently deleting a file. A Windows version is in the works.

**The open copies of Skydive.** Skydive is closed, and its price (a $100-a-month Pro subscription according to the press) and its absence in Europe set off open copies within days. They reproduce the idea (show the screen, talk, act before the sentence ends), not the code. **OpenSky** (saadkamal, created 14/12, 5,638 stars on 18/12) is an app for Mac, Windows and Linux, signed and notarized by Apple. It works with a ChatGPT account, an API key, your own server (Ollama for instance), or **entirely on the computer**: a 1.9 GB vision model downloaded once, and Whisper transcription included, with no account and no connection. **Freefall** was written in about thirty minutes with Skydive itself and passed 6,300 stars. An account on X accuses OpenAI of taking an idea published months earlier by Mercury Agent under the name Optimus; OpenAI has not answered, and nothing shows code was taken. According to a published measurement, Skydive reacts to a screen change in about 0.5 seconds, the open copies in more than one second.

## 3. Which one is best?

Artificial Analysis has people vote blind on conversations with voice agents. Ranking read on the evening of 18 December 2026:

| Rank | System | Type | Score |
|---|---|---|---|
| 1 | Gemini Live Duplex 1 | single model | 1106 |
| 2 | Cartesia Managed Agents | chain, GPT-5.5 brain | 1104 |
| 7 | Gemini 3.8 Live | single model | 1052 |
| 11 | Phonic 1.1 | single model | 1038 |
| 18 | GPT-Live-1.2 (Astra, high) | single model | 995 |

Two things to keep in mind. A well-built chain ties with the best single model. And GPT-Live-1.2, released that same day, is only 18th for now. Claude is not in this ranking. No public test compares the reaction speed of the three products on the same task.

## 4. Subscription or pay per minute?

A subscription (ChatGPT, Gemini, Claude, Grok) gives access to the app. To plug a voice into your own tools you usually go through an **API**, a pay-as-you-go access.

| Voice | API price | Note |
|---|---|---|
| GPT-Live-1.2 | $0.05/min (audio), $0.07/min with video, $0.02/min on standby | backend model and tools on top |
| Gemini Live Duplex 1 | **free** on the free tier; $0.09/min paid, $0.105 with video | on the free tier, Google may use the exchanges to improve its products |
| Gemini Live 1 | free on the free tier; about $0.02/min paid | 70+ languages |
| Grok Voice | $0.05/min at launch, $0.08/min according to more recent third-party sources | current price not confirmed on the official page |

**What you can do with your subscriptions, without a paid key:**

- **The brain** runs on a subscription: Claude Code with a Claude subscription, Codex with a ChatGPT subscription.
- **The GPT-Live voice**: open projects use it through `codex app-server`, the official Codex tool, with the ChatGPT account already signed in, no API key. GPT-VoiceCoding does this to drive Claude Code and Codex sessions, and so does opencode-gpt-live. These projects state they are not affiliated with OpenAI and that OpenAI may change this service at any time. Full-Duplex Code, on the other hand, writes that ChatGPT sign-in does not give access to the voice, and asks for an API key.
- **The Gemini voice**: free through the API free tier, with the caveat on data use. Avoid it for confidential matters.

## 5. Doing it in Claude Code

Anthropic currently offers **dictation** in Claude Code: hold the space bar, speak, release. It costs nothing extra and does not count toward usage limits. It goes one way: Claude answers in writing. The two-way voice call exists in the Claude desktop app, not in the terminal.

To get a two-voice conversation with Claude Code, developers have built bridges. They all follow the same plan: a fast voice in front, Claude Code behind.

| Project | Voice in front | What it needs | Note |
|---|---|---|---|
| Jev-Interaction | chain, voice of your choice (local included) | Claude Code plugin | 250 stars; handles "mm-hm" and silences; those decisions go through a paid online service (Jev, $0.042 per million tokens) |
| icode-dive | Gemini Live or Qwen-Omni | presents itself as an open alternative to Skydive | 561 stars, very active |
| OpenLive | all local (detection, transcription, voice) | Claude Code through the ACP protocol | 448 stars, MIT license announced |
| GPT-VoiceCoding | GPT-Live on a ChatGPT subscription | Codex signed in, macOS | 91 stars |
| Full-Duplex Code | GPT-Live | paid OpenAI API key | follows what the agent does and sums it up |
| paul-voice | local chain, French and English | Apple Silicon Mac | you can cut the voice off by talking, no headphones |
| duck_talk | Gemini Live | Gemini key | older (September 2026) |

Stars counted on 18 December 2026. Two were tried for this guide, on an M5 Pro Mac.

**paul-voice**, on 18 December 2026. With a question recorded in French, the transcription was exact, the spoken answer in French, and the first word came 1.8 seconds after the end of the question. One library had to be pinned (`tokenizers` below version 1.0), whose new version broke the voice. In real use, three flaws showed up: it read command lines aloud (fixable), it looped asking again for permission, and above all **it works in its own window, with its own hidden agents**, not in the Claude Code session you are looking at. That last point is by design: it suits chatting, not steering the session on screen.

**Jev-Interaction**, on the night of 18 to 19 December 2026. It installs as an extension of the visible Claude Code session: what you say arrives in that session, and everything stays on screen. It accepts local transcription and voice through its "OpenAI-compatible" option: here, Kyutai `stt-1b-en_fr` transcription (French and English) and Kyutai Pocket TTS voice in French, both on the Mac. First test: French was understood, answers came fast, and it slipped in "mm-hm" while you spoke. Three caveats. Its default character speaks English: it needs a French profile. A local voice does not switch language mid-sentence, so an English answer comes out in the French voice. And it hears everything in the room: another artificial voice running nearby scrambles the conversation, so use headphones and one voice at a time. The judge that decides when to speak is still a paid online service: the four-minute test called it 30 times; the real cost is not yet read.

The others were not tested. Note that a dictation app such as VoiceInk only does half the job: it turns voice into text, but does not answer aloud.

**A trap if you build it yourself**: Google asks that tools called during a Duplex conversation answer within 15 to 20 seconds. A long Claude Code task must therefore run in the background: the voice says "on it", then gives the result when it arrives.

## 6. Filming and asking questions out loud

This is what GPT-Live-1.2 and Gemini Live Duplex 1 do: you show an object or your screen to the camera, comment, ask questions, and the model answers while looking. Gemini looks at one frame per second. Through the API, video costs $0.02 more per minute at OpenAI and $0.015 at Google; it is free on the Gemini free tier.

Locally, open models can listen, watch and talk:

- **MiniCPM-o 4.5** (OpenBMB, Apache 2.0 license, February 2026), tagged "full duplex";
- **Qwen3-Omni 30B-A3B** (Alibaba, September 2025);
- **LFM3-Omni-2B** (Liquid AI, October 2026), very light, speaks French; Liquid AI's own license, to read before any commercial use.

For a Skydive equivalent (talking to the computer while it acts on screen), see the open copies in section 2: **OpenSky** is the only one found that runs entirely offline. **icode-dive** adds voice to Claude Code but needs an online realtime model (Qwen-Omni or Gemini Live); **open-skydive** sends voice and screen video to Gemini Live or OpenAI Realtime.

These open models think with their own brain: they cannot drive Claude Code or your files without a setup around them. None was measured for this guide.

## 7. At home: on the laptop or on another machine?

**A local chain works.** Built in August 2026 on a tower with an RTX 5090 graphics card (Pipecat for orchestration, Parakeet for transcription, Chatterbox for the voice, Claude as the brain), it answered in 2.0 to 2.6 seconds. The slowest part was the brain, called over the internet. Commercial services aim for under one second.

**Distance barely matters.** Measured on the evening of 18 December 2026, from a laptop to two towers in the same city, through Tailscale (a private network between your own machines): 6 and 7 milliseconds, over a direct link. That is about three hundred times less than the chain's response time. So you can install the models on a powerful tower and use them from your laptop like a free service. Tailscale only really slows down when it cannot find a direct path and goes through a relay: the command `tailscale ping <machine>` tells you which one it uses.

**What goes where.** Transcription and voice fit on a 24 to 32 GB graphics card. An Apple-chip Mac runs transcription (MLX). The brain remains the hard part: a local model smart enough to replace Claude needs much more memory, and it cannot do what Claude Code does.

## 8. In the cmux terminal

cmux (Manaflow) is a Mac terminal built for coding agents. Its **version 2.0.0 came out on 17 December 2026**: new interface, chat windows with every agent, built-in browser, iPhone app.

- **Voice**: the cmux iPhone app has dictation. The paid "Founders Edition" has advertised early access to a "Voice mode" since July. Buyers were still asking in late August and early September how to turn it on, and nothing about voice shows up in the changelog. A request for a voice mode in the Mac version has been open on GitHub since 3 November, with no answer. Meanwhile, Claude Code dictation works inside cmux, and so do the bridges in section 5.
- **Windows**: the cmux website already contains the text of a Windows download page (installer for Windows 10 and later), but the address returns "page not found" on 18 December. Prepared, not released yet.

## 9. What remains uncertain

- The inside of GPT-Live and Gemini Duplex is not published in detail: this guide relies on what their makers say.
- The exact number of models in the Claude voice call is not documented by Anthropic.
- The Artificial Analysis ranking measures human preference, not speed or accuracy.
- Using GPT-Live through a ChatGPT subscription relies on independent projects and may stop.

## Sources

- OpenAI, [GPT-Live-1.2 model page](https://developers.openai.com/api/docs/models/gpt-live-1.2) and [pricing](https://developers.openai.com/api/docs/pricing)
- [Neowin](https://www.neowin.net/news/openai-ups-chatgpts-voice-model-game-with-gptlive12/), [UG Diplomat](https://ugdiplomat.com/openai-rolls-out-gpt-live-new-ai-model-that-can-see-listen-and-speak-simultaneously/): GPT-Live-1.2, voices and languages
- [TechCrunch](https://techcrunch.com/2026/12/14/openais-skydive-offers-high-speed-voice-controlled-computer-use/), [MacRumors](https://www.macrumors.com/2026/12/14/openai-skydive-real-time-mac-control/), [The National](https://www.thenationalnews.com/future/technology/2026/12/15/openai-launches-skydive-as-fastest-way-for-ai-to-operate-a-computer/): Skydive
- Google, [Gemini Live Duplex 1](https://aistudio.google.com/docs/live-api/duplex), [pricing](https://aistudio.google.com/docs/pricing), [model card](https://deepmind.google/models/model-cards/gemini-live-duplex-1/)
- Artificial Analysis, [Speech Agent Arena](https://artificialanalysis.ai/speech-to-speech/arena)
- xAI, [Grok Voice Agent API](https://x.ai/news/grok-voice-agent-api); [eesel](https://www.eesel.ai/blog/grok-voice-3-pricing) for the more recent price
- Anthropic: [Claude Code dictation](https://code.claude.com/docs/en/voice-dictation); [TechCrunch, Claude voice, 17/12/2026](https://techcrunch.com/2026/12/17/claude-will-now-let-you-trigger-tasks-and-write-emails-by-voice/)
- Bridges: [Jev-Interaction](https://github.com/native-bond-lab/Jev-Interaction), [icode-dive](https://github.com/icodehq/icode-dive), [OpenLive](https://github.com/katipally/openlive), [GPT-VoiceCoding](https://github.com/Simon-AI-coding/GPT-VoiceCoding), [opencode-gpt-live](https://github.com/malhashemi/opencode-gpt-live), [Full-Duplex Code](https://github.com/wedgeCountry/full_duplex_code), [paul-voice](https://github.com/jplot/brain-vocal), [duck_talk](https://github.com/dhuynh95/duck_talk), [open-skydive](https://github.com/rikinshah787/open-skydive)
- [OpenSky](https://github.com/saadkamal/opensky) and [its local mode](https://github.com/saadkamal/opensky/blob/main/docs/local.md); [36Kr](https://eu.36kr.com/en/p/4114212328785665) and [Shovels & Signals](https://shovelssignals.beehiiv.com/p/openai-charges-100-month-for-skydive-and-won-t-sell-it-in-europe-of-course-github-cloned-it): open copies of Skydive; [GitHub Projects on X](https://x.com/GithubProjects/status/2132873642174447686): accusation about Mercury Agent; [TypeSafe](https://typesafe.ai/pricing): Jev service price
- Open models: [MiniCPM-o 4.5](https://huggingface.co/openbmb/MiniCPM-o-4_5), [Qwen3-Omni](https://huggingface.co/Qwen/Qwen3-Omni-30B-A3B-Instruct), [LFM3-Omni-2B](https://huggingface.co/LiquidAI/LFM3-Omni-2B)
- cmux: [GitHub](https://github.com/manaflow-ai/cmux), [voice mode request](https://github.com/manaflow-ai/cmux/issues/33704), [Windows request](https://github.com/manaflow-ai/cmux/issues/1012), v2.0.0 announcement on the Manaflow Discord (17/12/2026)

---

State verified on 18 December 2026.

Ismaël Joffroy Chandoutis, 2026. Texts under a [CC BY-SA 4.0](LICENSE) license.

By [Ismaël Joffroy Chandoutis](https://ismaeljoffroychandoutis.com).
