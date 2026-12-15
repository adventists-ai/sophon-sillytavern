# Sophon Voice Call for SillyTavern

[中文](README_CN.md)

Talk to your character on a real-time, full-duplex voice call. Cut in whenever you like and they stop to listen; they can laugh and sigh; what they say goes into your chat.

Powered by the open-source [Sophon-Realtime](https://github.com/adventists-ai/sophon-realtime) (Apache-2.0): run it on your own GPU, or use the Adventists API.

<p align="center"><img src="assets/demo.gif" width="360" alt="Interrupting a character mid-story"></p>

▶ **Videos:** [2-min tutorial: install, connect, clone a voice, call](assets/demo_tutorial.mp4) · [45-s short](assets/demo_short.mp4) · [on X](https://x.com/BKJinAI/status/2123275865257807933)

<sub>Measured in the tutorial (32B Flash, browser in the same datacenter as the server): end of your speech → her voice ≈ 0.7 s; you talk over her → she stops in 0.16 s. Demo character: the free-material character "Tsukuyomi-chan" (© Rei Yumesaki, https://tyc.rei-yumesaki.net/); voice cloned zero-shot from the Tsukuyomi-chan Corpus (CV. 夢前黎). Unofficial demo, not an official Tsukuyomi-chan collaboration.</sub>

![A call with a character](assets/call.png)

## Features

- **Full duplex**: the model hears your voice directly (no speech-to-text in between), decides by itself when you have finished, and starts answering in well under a second. Talk over it at any time and it stops.
- **Stays in character**: the card (description, personality, scenario), your persona and the latest chat messages go into the call, so the character picks up where the text chat left off.
- **A voice per character**: 5 built-in voices, or a voice you cloned.
- **Back into the chat**: each line the character says is added to the conversation. If you cut in or hang up, only what you actually heard is kept.
- Your own GPU or the API; English / Chinese UI; `/sophon-call` slash command.

## Install

SillyTavern → **Extensions** → **Install extension** → paste:

```
https://github.com/adventists-ai/sophon-sillytavern
```

> **0.3.0:** cloned voices on v2. Paste a `voice_…` id from the console with the v2 API model, or put `clone_<name>.wav` in your v2 server's `voices/` folder (details below).
>
> **0.2.1:** *Hold to talk* mode, a warning when your microphone is too quiet, a switch for the browser's noise suppression, and "can't hear you" replies kept out of the history.
>
> **New: Sophon-Realtime v2 works too (0.2.0).** v2 thinks while it talks: it starts answering about half a second after you stop while a second stream keeps reasoning, and it scores 97.1 on Big Bench Audio. Pick **v2** under *Your server runs* or as the API model. Your character card and the latest text messages carry over into the call. v2 has one built-in voice (chelsie) and, since 0.3.0, takes cloned voices.

## Option 1: your own GPU (free, nothing leaves your machine)

Run any Sophon-Realtime server (Tag, Flash or E2E; 32B or 4B). For role-play on one 24 GB card (RTX 4090 / 3090 class) we suggest the 4-bit 4B Tag build, which keeps laughs, sighs and stress:

```bash
git clone https://github.com/adventists-ai/sophon-realtime && cd sophon-realtime/tag
SIZE=4B-W4 bash install.sh
GPU=0 PORT=8000 bash start.sh     # first start takes 15–20 min; serves http://127.0.0.1:8000
```

| Build | GPU |
|---|---|
| 4B Tag W4 / 4B Flash | one 24 GB GPU |
| 4B Tag | one 32 GB GPU |
| 32B Tag / Flash / E2E | one 80 GB GPU |
| **v2 29B** (4-bit) | one 32 GB GPU |
| **v2 29B** | one 80 GB GPU |

Details in the [deploy guide](https://github.com/adventists-ai/sophon-realtime). The 4B builds are good for companions and characters, but they know much less than 32B and can state wrong facts with confidence. The Mac (MLX) build uses a different protocol and is not supported yet.

For v2, follow the [v2 quick start](https://github.com/adventists-ai/sophon-realtime#quick-start) (`./serve.sh --gpu 0 --port 8000`).

In the extension settings choose **My own server**, enter the address, set **Your server runs** to v1 or v2 and click **Test connection**.

## Option 2: Adventists API

No GPU? New accounts get **3 hours of free voice chat**. Sign up with your email in the console ([global](https://api.adventists.ai/console) · [mainland China](https://api.adventists.cn/console)) and create an API key. In the settings choose **Adventists API**, pick the endpoint, paste the key, choose a model and click **Test connection**:

- **v2** (new): thinks while it talks, the smartest.
- **Tag**: most expressive (laughs, sighs, stress).
- **Flash**: fastest.
- **E2E**: end-to-end speech, natural emotion.

Tag, Flash and E2E are the 32B v1 model; v2 is 29B. The key is stored in your own SillyTavern settings and sent from your browser straight to the Adventists endpoint (as a WebSocket subprotocol, because browsers cannot add headers to WebSockets), so use it only on a machine you trust. Trial accounts can make one call at a time, up to 10 minutes each.

## Give a character its own voice

- **Your own server (v1: Tag, Flash, E2E)**: put 3–10 s of clean speech from one speaker into the server's voices folder (5–12 s for E2E), e.g. `model/voices/alice.wav`, then type `alice` as the character's voice. Tag and Flash pick it up within seconds, no restart; the clip never leaves your machine.
- **Your own v2 server**: put 3–10 s of clean speech from one speaker into the `voices/` folder next to `serve.sh` (or the folder given with `--voices`), named `clone_` plus 6–40 lowercase letters or digits, e.g. `voices/clone_alice01.wav`, then type `clone_alice01` as the character's voice. It takes effect on the next call; the clip never leaves your machine.
- **API**: record or upload 3–15 s on the console's **Voices** page (Tag, Flash, E2E and v2 all take cloned voices), then paste the `voice_…` id.
- **Only clone your own voice, or a voice you have permission to use.**

## Use

Open a one-on-one chat and click the phone button next to the message box (or the extensions menu, or type `/sophon-call`). `/sophon-call end` hangs up.

- **Use headphones.** Without them the microphone hears the reply and the model may take it for you talking.
- The browser only allows the microphone on `https://` or `localhost`: open SillyTavern at `http://localhost:8000`, not over plain http from another device.

## Settings

- **Voice** (remembered per character): built-in `chelsie`, `vivian_zh`, `brand_zh`, `brand_en`, `ryan_en`, or a custom name / cloned id as above.
- **Language**: follows the interface by default; the model also answers in the language you speak.
- **How you talk**: *Just talk* (default; the model decides when you have finished) or *Hold to talk* (hold the button in the call window, or Space). Hold to talk suits noisy rooms, speakers instead of headphones, or a microphone the model keeps missing.
- **Browser noise suppression and auto gain** (on by default). If the model keeps saying it can't hear you, try turning it off. The call window also warns you when your microphone is nearly silent.
- **Recent chat messages to include** (default 10). Replies like "I can't hear you" are left out, so the model does not start repeating them. Actions and narration in `*asterisks*` are left out, so the character speaks instead of narrating.
- **Write the character's lines to the chat** (on by default).
- **Also write my side** (off by default): uses the browser's own speech recognition (Chrome / Edge), which runs on the browser vendor's service.

Group chats are not supported yet.

## License

Apache-2.0
