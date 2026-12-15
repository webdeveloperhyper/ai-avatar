# AI Avatar
<div align="center">
  <img src="https://raw.githubusercontent.com/webdeveloperhyper/ai-avatar/main/docs/images/top.png" alt="AI Avatar" width="440" height="280">
</div>

([日本語の説明は下部をご覧ください / Japanese version below](#ai-avatar日本語))

AI Avatar is a free app where your VRoid (VRM) avatar cheers you with all its might.🤗 In the **VS Code sidebar**, it reacts to Claude Code, Codex, and GitHub Copilot activity, avatar clicks, and Enter in the editor. In the **Chrome side panel**, it reacts to webpage left-clicks and Enter in editable fields. Animations and speech bubbles all run without AI too.

**Jump to:** [✨ Features](#features) · [📖 Details](#getting-started) · [🗺️ Roadmap](#roadmap)

Click for the YouTube demo ↓

<a href="https://www.youtube.com/shorts/WOBhUQAm3HM"><img src="https://img.youtube.com/vi/WOBhUQAm3HM/maxresdefault.jpg" alt="AI Avatar v9 Demo" width="440" height="248"></a>

🎉 Thank you for 400+ installs on VS Code!  
🛒 **[Download from VS Code Marketplace](https://marketplace.visualstudio.com/items?itemName=web-developer-hyper.ai-avatar)**

🛒 **[Download from Chrome Web Store](https://chromewebstore.google.com/detail/ai-avatar/afmcfaeaaojalninahhhjnonhmlmiidi)**

📖 Read the story behind this project on DEV.to:
- **v1** → [AI Avatar (VS Code Extension)](https://dev.to/webdeveloperhyper/ai-avatar-meet-your-ideal-girlfriendboyfriend-for-free-21n5)
- **v2** → [AI Avatar v2 with Pose Editor (VS Code Extension)](https://dev.to/webdeveloperhyper/ai-avatar-v2-with-pose-editor-vs-code-extension-38n2)
- **v3,v4** → [😊How to Get Cheered Up 24/7 (AI Avatar v4 with Animation Editor (Chrome Extension + VS Code Extension))](https://dev.to/webdeveloperhyper/how-to-get-cheered-up-247-ai-avatar-v4-with-animation-editor-chrome-extension-vs-code-2f07)
- **v5,v6** → [🦸Let Superheroes Cheer You Up (AI Avatar v6: Chrome Extension + VS Code Extension)](https://dev.to/webdeveloperhyper/let-superheroes-cheer-you-up-ai-avatar-v6-chrome-extension-vs-code-extension-2ak7)
- **v7** → [🫡We'll Support You with All Our Might (AI Avatar v7: Pose Capture and More (VS Code and Chrome Extension))](https://dev.to/webdeveloperhyper/well-support-you-with-all-our-might-ai-avatar-v7-pose-capture-and-more-vs-code-and-chrome-3aab)
- **v8,v9,v10** → [🎥AI Chat, AI Cheering Messages, and Animation Editor Hyper (AI Avatar v10: VS Code and Chrome Extension)](https://dev.to/webdeveloperhyper/ai-chat-ai-cheering-messages-and-animation-editor-hyper-ai-avatar-v10-vs-code-and-chrome-1noo)
- **v11,v12,v13,v14,v15** → [✨Cool Effects, TTS, and Fun Animations (AI Avatar v15: VS Code and Chrome Extension)](https://dev.to/webdeveloperhyper/cool-effects-tts-and-fun-animations-ai-avatar-v15-vs-code-and-chrome-extension-3oec)
- **v16,v17** → [😸Catbot Integration, AI Office, Cat Mode (AI Avatar v17: VS Code and Chrome Extension)](https://dev.to/webdeveloperhyper/catbot-integration-ai-office-cat-mode-ai-avatar-v17-vs-code-and-chrome-extension-2f26)
- **v18,v19,v20** → [AI Avatar v20, Cursor Avatar, Notification Avatar (Voxel Avatar)🧊](https://dev.to/webdeveloperhyper/ai-avatar-v20-cursor-avatar-notification-avatar-voxel-avatar-4dd2)
- **v21,v22,v23,v24,v25** → [AI Avatar v25 (Avatar Run, Voxel Avatar, Muscle Brain)💪](https://dev.to/webdeveloperhyper/ai-avatar-v25-avatar-run-voxel-avatar-muscle-brain-5gi3)
- **v26,v27,v28** → [AI Avatar v28 (Security Support, Voxel Avatar)🛡️](https://dev.to/webdeveloperhyper/ai-avatar-v28-security-support-voxel-avatar-2i5i)
- **v29,v30,v31,v32** → coming soon!

---

## Features

<img src="https://raw.githubusercontent.com/webdeveloperhyper/ai-avatar/main/docs/images/main.png" width="140" height="280">

- 🎭 **Live reactions** — in VS Code, reacts to AI coding activity, clicks, and Enter. In Chrome, reacts to webpage left-clicks and Enter in editable fields.
- 🔀 **[Watcher switching](#watcher-vs-code-only-v2)** *(VS Code only)* — switch between watching Claude Code or GitHub Copilot *(v2)*
- 🔄 **[Change Avatar](#use-your-own-vrm-character)** — swap your `VRM` character anytime with the button at the top
- 💃 **[Animations](#animations-v2)** — play `.vrma` motion clips or custom JSON poses; 5 separate toggle buttons: Off / Default / Random *(v7)* / Custom *(v2)* / Custom Random *(v8)* *(v10)*
- 💬 **[AI Speech Bubble](#contextual-speech-bubbles-v11-v16)** *(VS Code only)* — toggle Fixed/AI mode; in AI mode the character reacts to Claude Code activity with context-aware speech *(v10)*
- 🎬 **[Animation Editor](#animation-editor-v4)** — multi-keyframe timeline with in / hold / out timing *(v4)*; all 30 finger bones *(v5)*; values in degrees *(v5)*
- 🎨 **[Random Editor](#animation-editor-v4)** — edit zone-split pattern JSON directly in the Animation Editor; Body & Arms / Legs / Fingers zones, add/delete/navigate patterns *(v8)*
- 🎥 **OrbitControls** — drag to rotate, scroll to zoom, right-click to pan
- 👀 **Eye tracking** — eyes and head follow your mouse cursor when idle
- 💬 **Lipsync** — mouth animates while Claude is replying
- 😊 **Click or press Enter to interact** — triggers a smile, nod, and animation (if ON)
- 💬 **[Custom speech messages](#speech-bubble-messages)** — edit the speech bubble messages via the Messages button; choose Fixed (built-in) / Custom / Both pool *(v16)*
- 😂 **Jokes** — avatar tells jokes via the Jokes button *(v2)*
- 📸 **Pose Capture** — capture a real body pose with your webcam and export it as a VRM animation JSON *(v7)*
- ❤️ **Positive word reactions** *(VS Code only)* — heart counter, smile, and heart overlay animation when positive words are detected; broken heart and head shake on negative words *(v7)*
- 🔍 **Prompt Checker [Beta]** *(VS Code only)* — paste any AI prompt and get instant rule-based feedback on clarity, specificity, and structure *(v7)*
- 🦁 **[Giant Mode](#giant-mode-chrome-only)** *(Chrome only)* — float the avatar as a draggable, resizable overlay over any web page *(v7)*
- 🤖 **[AI Chat](#ai-chat-v9)** — always-visible chat input at the bottom of the panel; ask the avatar anything; replies appear as speech bubbles and trigger animations; supports Gemini API and Ollama *(v9)*
- 🗣️ **[Text-to-Speech](#text-to-speech-v11)** — Speech:Off / Speech:API (Web Speech API) / Speech:AI (Gemini TTS, uses your API key) *(v11)* / [Speech:Local](#speechlocal-v13-v16) (Kokoro EN + VOICEVOX JP) *(v13)* / Kokoro Server for faster local EN TTS *(v16)*
- 🧠 **[Contextual speech bubbles](#contextual-speech-bubbles-v11-v16)** — character reacts to special days (EN/JP separate lists), session count milestones, coding gap, session length, day of week, and time of day *(v11)* *(v16)*
- 🎭 **[AI Style](#ai-style-v11)** — Cute / Energetic / Cool character modes *(v11)*
- 🌐 **Lang toggle** — single `Lang: EN/JP` button controls bubble language and chat language together *(v11)*
- 🕺 **Richer idle animations** — random cycle picks from neck tilt / body tilt / whole-body gravity lean each interval *(v11)*
- 🪙 **[Millionaire Mode](#millionaire-mode-v12)** — 3D coin or diamond fountain bursts from the avatar on every reaction *(v12)*
- 🎢 **[Roller Coaster Mode](#roller-coaster-mode-v14)** — avatar rides a 3D roller coaster in Default, Rainbow, or Water theme *(v14)*
- 🎆 **[Background Effects](#background-effects-v15-v32)** — choose from five animated backgrounds and 12 rooms with floating objects *(v15)*
- 🐱 **[Cat Mode](#cat-mode-v16)** — avatar speaks like a cat (meow/にゃ flavor) with full contextual message support *(v16)*
- 🏢 **[AI Office Mode](#ai-office-mode-v17)** — boss and sub avatars patrol the panel and report to each other with speech bubbles and TTS *(v17)*
- 🐾 **[Launch Catbot](#catbot-v17)** — launch the AI catbot app directly from the sidebar *(v17)*
- 🐾 **[Catbot avatar](#catbot-v17)** — the AI catbot collaborator appears as a live 3D VRM avatar in the panel *(v17)*
- 🌀 **[Kaleidoscope Effect](#kaleidoscope-effect-v18)** — animated kaleidoscope background with live tuning controls (sides, speed, color, warmth, symmetry, zoom) *(v18)*
- 🗣️ **[Piper TTS](#piper-tts-v18)** *(VS Code only)* — EN local TTS via an automatically-downloaded native binary, no Python required and faster than Kokoro *(v18)*
- 🧊 **[Voxel Avatar](#voxel-avatar-v19-v20-v21-v22-v23-v26-v32)** — Minecraft-like mini-game where your avatar walks, terraforms terrain, plants flowers, and place animals *(v19)* *(v20)* *(v21)* *(v22)* *(v23)* *(v26)*
- 🤖 **[Codex Support](#codex-support-v22)** *(VS Code only)* — avatar also reacts to Codex CLI and Codex VS Code extension activity alongside Claude Code *(v22)*
- ❤️ **[Jev Reactions](#jev-reactions-v23)** *(VS Code only)* — sentiment-based avatar reactions with 3D hearts, broken hearts, stars, fire and tears *(v23)*
- 📊 **[Dev Log](#dev-log-v23)** *(VS Code only)* — request categories and daily, weekly and all-time history for Claude and Codex *(v23)*
- 🧠 **[Muscle Brain](#muscle-brain-v24-v25)** — ultimate working memory training game that stimulates your brain *(v24)*
- 🧠 **[Muscle Brain 3D](#muscle-brain-v24-v25)** — spatial memory training with numbers and blocks *(v25)*
- 🎱 **[Avatar Run](#avatar-run-v25-v29)** — tilt and rotate a clear 3D sphere to roll a marble along the winding track inside *(v25)*
- 🛡️ **[AI Avatar Security](#ai-avatar-security-v27-v28)** — dependency and secret checks, AI review and fix prompts, security news, and avatar reactions. *(v27)* *(v28)*
- ❄️ **[Avatar Run Snow mode](#avatar-run-v25-v29)** — play inside a snow globe with gently falling white snowflakes. *(v29)*
- 🗂️ **[Flashcards](#flashcards-v31)** — learn word meanings with spaced review and avatar reactions, and connect to Anki to review your decks. *(v31)*
- 🌙 **[Voxel Avatar — Day and Night](#voxel-avatar-v19-v20-v21-v22-v23-v26-v32)** — watch the garden shift from sunrise to starry skies as animals settle down to sleep. *(v32)*
- 🎆 **[Background Effects](#background-effects-v15-v32)** — new animated rooms with randomized entrances and floating-object animations. *(v32)*

---

## Getting Started

No setup needed — comes with a built-in sample character.

**VS Code**
1. Install from the VS Code Marketplace
2. Click the **AI Avatar icon** in the activity bar to open the sidebar
3. Use Claude Code, Codex, or GitHub Copilot — your avatar reacts automatically
4. Click the avatar, or press Enter to add a new line in the editor to trigger a reaction

**Chrome**
1. Install from the Chrome Web Store
2. Pin it to the toolbar
3. Click the **AI Avatar icon** and open the Side Panel
4. Left-click on a webpage or press Enter in an editable field to trigger a reaction

---

## Use Your Own VRM Character

You can create your own 3D avatar for free using **[VRoid](https://vroid.com/en)** — no 3D modeling skills needed. Design your character and export it as a `.vrm` file.

Click the **Change Avatar** button at the top of the sidebar to pick a `.vrm` file.

v6 adds new sample characters — three girls and two boys — plus cute, cool, and funny pose packs.
([free download from GitHub Releases](https://github.com/webdeveloperhyper/ai-avatar/releases))

**Joyful Colors** is a group that is gathered with a mission to cheer developers and other people up and make them feel happy. They will cheer you up 24/7 through VS Code extension and Chrome (Edge) extension. Let's take a look at the superhero characters!

<img src="https://raw.githubusercontent.com/webdeveloperhyper/ai-avatar/main/docs/images/sweet-purple.png" width="57" height="140">

↑ **Sweet Purple** (Creater: Blue)
Bright and cheerful.
Wants to be a famous pop star and eat yummy things.
Makes cute poses.

<img src="https://raw.githubusercontent.com/webdeveloperhyper/ai-avatar/main/docs/images/candy-pink.png" width="62" height="140">

↑ **Candy Pink** (Creater: Hyper)
Another face of the original sample avatar (Ninja Girl).
kind and considerate.
Good at making fake smiles.
Makes cute poses.

<img src="https://raw.githubusercontent.com/webdeveloperhyper/ai-avatar/main/docs/images/maximum-blue.png" width="66" height="140">

↑ **Maximum Blue** (Creater: Blue)
Active and full of energy.
Girls fall in love when their eyes meet his.
Makes cool poses.

<img src="https://raw.githubusercontent.com/webdeveloperhyper/ai-avatar/main/docs/images/hyper-yellow.png" width="66" height="140">
 
↑ **Hyper Yellow** (Creater: Blue)
Always trying to make a cool app, but always ends up making a silly app.
He thinks Purple and Pink like him, but they are just using him.
Makes silly poses.

| v2 | v3 | v4 | v5 |
|---|---|---|---|
| <img src="https://raw.githubusercontent.com/webdeveloperhyper/ai-avatar/main/docs/images/candy-pink-v2.png" width="55" height="140"> | <img src="https://raw.githubusercontent.com/webdeveloperhyper/ai-avatar/main/docs/images/candy-pink-v3.png" width="62" height="140"> | <img src="https://raw.githubusercontent.com/webdeveloperhyper/ai-avatar/main/docs/images/candy-pink-v4.png" width="57" height="140"> | <img src="https://raw.githubusercontent.com/webdeveloperhyper/ai-avatar/main/docs/images/candy-pink-v5.png" width="55" height="140"> |

| v6 | v7 | v8 cat | v9 |
|---|---|---|---|
| <img src="https://raw.githubusercontent.com/webdeveloperhyper/ai-avatar/main/docs/images/candy-pink-v6.png" width="55" height="140"> | <img src="https://raw.githubusercontent.com/webdeveloperhyper/ai-avatar/main/docs/images/candy-pink-v7.png" width="54" height="140"> | <img src="https://raw.githubusercontent.com/webdeveloperhyper/ai-avatar/main/docs/images/candy-pink-v8-cat.png" width="61" height="140"> | <img src="https://raw.githubusercontent.com/webdeveloperhyper/ai-avatar/main/docs/images/candy-pink-v9.png" alt="Candy Pink v9" width="61" height="140"> |

**Candy Pink** ↑

👉 **[Download Candy Pink from GitHub](https://github.com/webdeveloperhyper/ai-avatar/tree/main/avatars)**

In v30, the main avatar changes from Ninja Girl to Candy Pink v9 in VS Code and Chrome!

| Before: Ninja Girl | v30: Candy Pink v9 |
|---|---|
| <img src="https://raw.githubusercontent.com/webdeveloperhyper/ai-avatar/main/docs/images/ninja-girl.png" alt="Ninja Girl" width="54" height="140"> | <img src="https://raw.githubusercontent.com/webdeveloperhyper/ai-avatar/main/docs/images/candy-pink-v9.png" alt="Candy Pink v9" width="61" height="140"> |

Click for the YouTube demo v30↓

<a href="https://www.youtube.com/watch?v=V6gcdTfzyP4"><img src="https://img.youtube.com/vi/V6gcdTfzyP4/maxresdefault.jpg" alt="AI Avatar v30 Main Avatar Makeover Demo" width="440" height="248"></a>

---

## Animations *(v2)*

There are five animation buttons. Click one to activate it — the active button is highlighted. The selected state is remembered across restarts.

| Button | Behavior |
|---|---|
| `Animation: Off` | No motion clips play |
| `Animation: Default` | Plays the built-in sample poses included with the extension |
| `Animation: Random` | Generates random poses from built-in zone patterns *(v7)* |
| `Animation: Custom` | Opens a file picker — plays `.vrma` and `.json` pose files from your chosen folder |
| `Animation: Custom Random` | Pick a custom `random-custom.json` — generates random poses from your own zone patterns *(v8)* |

**Using `.vrma` clips from VRoid Project:**

VRMA Animation files are **not included** in the extension because they cannot be redistributed under their license terms. Please download them yourself for free from the official VRoid Project:

👉 **[VRM Animation 7-Pack by VRoid Project (free)](https://booth.pm/en/items/5512385)**

The pack includes 7 animations: Show full body, Greeting, Peace sign, Shoot, Spin, Model pose, and Squat.

1. Download and unzip the pack
2. Click **Animation** until it shows `Animation: Custom`
3. Pick the folder containing the `.vrma` files
4. A random clip plays each time the AI responds

---

## Animation Editor *(v4+)*

Click for the YouTube demo ↓

<a href="https://www.youtube.com/watch?v=igydSW2kMAI"><img src="https://img.youtube.com/vi/igydSW2kMAI/maxresdefault.jpg" alt="Animation Editor" width="440" height="248"></a>

Click **Edit Animation** to open the animation editor as a full VS Code tab:

**Views** *(v8)*
- Three synchronized cameras displayed side by side: **RIGHT / FRONT / LEFT** — see all angles at once *(v8)*
- **Image** button switches to a 2×2 layout (FRONT + reference image top row, RIGHT + LEFT bottom row) — load any image as a pose reference *(v8)*

**Bone editing**
- Full 2-column bone list covering all body parts — head, neck, spine, arms, hands, legs, and all **30 finger bones** *(v5)*
- Drag the **slider** or type a value in **degrees** to rotate each bone *(v5)*
- A **bone arc trail** appears on the avatar when you focus a slider or input — visual rotation feedback *(v8)*
- Quick-apply **preset buttons** at the bottom: Body & Arms / Legs / Fingers presets apply built-in zone patterns instantly *(v8)*

**Keyframes & timing**
- Add multiple keyframes with **+ KF** to build a full animation sequence *(v4)*
- Each keyframe has **In** (fade in), **Hold**, and **Out** (fade out, last keyframe only) timing *(v4)*
- Navigate keyframes with **< >**, delete with **− KF**, preview with **Play** *(v4)*

**Expression**
- Per-keyframe expression: **Default / Happy / Wink** *(v7)*

**Actions**
- **Load** — pick a different JSON pose file to edit
- **Save** — write the animation back to the JSON file; adds it to the random pool
- **Reload** — re-read the file from disk, discarding unsaved edits
- **JSON to VRMA** — export the keyframe animation as a `.vrma` VRM Animation file *(v8)*
- **Exit** — close the editor tab and reopen the sidebar *(v8)*

**Random Editor** *(v8)*
- Click **Random Editor** to open the zone-split pattern JSON editor
- Opens with the built-in `random-custom.json` loaded automatically — click **Load Random** to switch to a different pattern JSON file
- Switch between **Body & Arms / Legs / Fingers** zones — only relevant bones are shown, unrelated ones are hidden
- Navigate patterns with **< >**, add with **+**, delete with **−**; name is editable
- **Save** writes all edits back to the JSON file; **Reload** re-reads from disk
- **Exit Random** returns to the normal editor

---

## AI Chat *(v9)*

A chat input is always visible at the bottom of the panel. Type a message and press **→** to send. The avatar animates and shows the reply as a wide speech bubble.

<img src="https://raw.githubusercontent.com/webdeveloperhyper/ai-avatar/main/docs/images/ai-chat.png" width="150" height="280">

Click the **⚙** button next to the input to open chat history, provider settings, and system prompt.

**Providers**
- **Gemini** — cloud API; requires a free API key from [Google AI Studio](https://aistudio.google.com/)
- **Ollama** — runs locally on your machine; no API key needed; install from [ollama.com](https://ollama.com)

  After installing Ollama, pull the model once before use:
  ```
  ollama pull qwen2.5:3b
  ```

  > **Note:** The first message is slow — Ollama loads the model from disk into RAM on initial use. Subsequent messages in the same session are much faster once the model is in memory.
  >
  > **Model choice:** Smaller models (e.g. `qwen2.5:1.5b`) respond faster but with simpler replies. Larger models (e.g. `qwen2.5:7b`) are slower but give more detailed, accurate answers. Change the model in ⚙ settings.
  >
  > **Tip:** Keep questions short and focused — lightweight models (local or Gemini Flash) handle concise prompts best.

  **Chrome only:** Ollama blocks requests from browser extensions by default. Fix it once:
  1. Win+R → type `sysdm.cpl` → Advanced → Environment Variables → New
  2. Name: `OLLAMA_ORIGINS` / Value: `chrome-extension://YOUR_EXTENSION_ID` — replace `YOUR_EXTENSION_ID` with AI Avatar's ID from `chrome://extensions` (enable Developer mode to see it). Do not use `*`, which allows every website.
  3. Quit Ollama from the system tray → relaunch it — no reboot needed

**Settings** (⚙ button)
- Switch provider with the Gemini / Ollama toggle
- Enter your Gemini API key (VS Code: SecretStorage; Chrome: extension-local IndexedDB). Saved keys are not filled into the page automatically; the eye button reveals them briefly. Use **Remove key**, then **Save**, to delete the saved key.
- Set the model name (default: `gemini-3.1-flash-lite` / `qwen2.5:3b`)
- Edit the system prompt — default: cheerful 1-sentence coding companion with emoji

---

## Text-to-Speech *(v11)*

Three speech modes — select one at a time:

| Button | Behavior |
|---|---|
| `Speech: Off` | Silent — no audio |
| `Speech: API` | Web Speech API — browser built-in voices, works offline, available on VS Code and Chrome |
| `Speech: AI` | Gemini TTS — natural neural voices via Gemini API (requires API key from AI Chat settings) |

Two voice options apply to both modes:

| Button | Voice |
|---|---|
| `Speech: Female` | Aoede — warm, bright |
| `Speech: Male` | Charon — calm, cool |

Speech:AI requires the same Gemini API key used for AI Chat. If no key is set, Speech:AI silently falls back to no audio.

---

## Speech:Local *(v13)* *(v16)*

Offline TTS — no API key or internet required. Select **Speech:Local** in the Speech radio group.

Two engines run depending on language:

| Lang | Engine | Requirement |
|---|---|---|
| `Lang: EN` | **Kokoro** — lightweight English neural TTS, runs fully in-browser | None — model downloads automatically (~85 MB on first use) |
| `Lang: JP` | **VOICEVOX** — high-quality Japanese TTS with character voices | You must **download and install VOICEVOX yourself** (free), then keep it running |

**Kokoro** downloads and caches the model on first use, then warms it up so the first response is instant. No further downloads after the initial load.

**Kokoro Server *(v16)*:**

The default in-browser Kokoro runs neural network inference inside WebAssembly, which is significantly slower than native execution — every message takes several seconds to synthesize. The **Kokoro Server** runs the same model as a local Python process using the native ONNX Runtime, which is much faster and produces speech in under a second per message.

Requirements (install once):
```
pip install kokoro-onnx soundfile fastapi uvicorn
```

**VS Code usage:**
1. Toggle **Kokoro Server: On** in the toolbar — the extension starts the server; on first run the server downloads the model files (~300 MB) separately to `~/.cache/kokoro-onnx/`
2. Wait for the status to show ready, then speak as normal — the Speech radio group is disabled while the server is active

**Chrome usage:**
1. Download [kokoro_server.py](https://github.com/webdeveloperhyper/ai-avatar/blob/main/scripts/kokoro_server.py) and run it:
   ```
   python kokoro_server.py
   ```
2. Wait for `Model loaded. Server ready`
3. Toggle **Kokoro Server: On** in the panel — the Speech radio group is disabled while the server is active

**VOICEVOX setup (required for JP):**
1. Download VOICEVOX from [voicevox.hiroshiba.jp](https://voicevox.hiroshiba.jp/) (free, Windows / Mac / Linux)
2. Install and launch it — it runs as a local server on port 50021
3. Keep VOICEVOX running while using Speech:Local with Lang: JP

If VOICEVOX is not running when you switch to JP+Local, a status message appears in the panel. Start VOICEVOX and it connects automatically on the next message.

Voice gender (Female / Male) applies to both engines.

---

## Contextual Speech Bubbles *(v11)* *(v16)*

The speech bubble checks a priority chain before showing a message. Higher-priority conditions fire first; each fires at most once per session, except time of day which fires once per time period *(v16)* (persists across restarts):

| Priority | Condition | Example |
|---|---|---|
| 1 | Special day (holiday) | "Happy Halloween! 🎃" |
| 2 | Monthly greeting *(v16)* | "Happy New Year! 🎊" |
| 3 | Session count milestone | "10th reaction today! 🎉" |
| 4 | Long gap since last reaction | "Welcome back! Missed you 💕" |
| 5 | Long session | "You've been at it for an hour! 🔥" |
| 6 | Day of week | "Happy Monday! Let's go! ⚡" |
| 7 | Time of day *(once per period v16)* | "Good morning! ☀️" |
| 8 | AI / fixed pool | Normal reaction message |

EN and JP use separate message pools and separate special day lists (Western vs Japanese holidays).

---

## AI Style *(v11)*

Three character personality modes — select one at a time:

| Button | Tone | Emoji |
|---|---|---|
| `AI Style: Cute` | Warm, sweet, encouraging | 💕 ✨ |
| `AI Style: Energetic` | Enthusiastic, high-energy, motivating | 🔥 ⚡ |
| `AI Style: Cool` | Calm, confident, minimal | ✓ 🎯 |

Switching style automatically updates both:
- The **speech bubble** AI prompt (short reaction lines)
- The **chat system prompt** (full chat replies)

Available on VS Code and Chrome.

---

## Millionaire Mode *(v12)*

Click for the YouTube demo ↓

<a href="https://www.youtube.com/shorts/ACcrC_mWx_U"><img src="https://img.youtube.com/vi/ACcrC_mWx_U/maxresdefault.jpg" alt="AI Avatar v12 Demo" width="440" height="248"></a>

Select a mode with the **Millionaire** radio buttons in the toolbar:

| Option | Behavior |
|---|---|
| `Off` | No fountain (default) |
| `Coin` | 3D gold coins burst from the avatar on every reaction |
| `Diamond` | 3D pink crystal diamonds burst from the avatar on every reaction |

The **Millionaire: Sound** button toggles a chime sound for each burst — coin plays a short C6 ring, diamond plays a longer crystal chime. The sound button is disabled when Millionaire is set to Off.

When Millionaire mode is active, a **🪙 coin counter** appears in the top bar showing the total coins spawned this session. It resets to zero when mode is turned off. *(v14)*

---

## Roller Coaster Mode *(v14)*

Click for the YouTube demo ↓

<a href="https://www.youtube.com/shorts/iyecc2jEQcY"><img src="https://img.youtube.com/vi/iyecc2jEQcY/maxresdefault.jpg" alt="AI Avatar v14 Demo" width="440" height="248"></a>

Select a theme with the **Roller Coaster** radio buttons in the toolbar:

| Option | Behavior |
|---|---|
| `Off` | No roller coaster (default) |
| `Default` | Avatar rides a 3D roller coaster over a green field; chase camera follows from behind |
| `Rainbow` | Rainbow-colored track through a starry space scene; dark background with vignette overlay |
| `Water` | Underwater track with rising transparent bubbles; blue gradient background and blue overlay |

The avatar stands on a skateboard-shaped cart and rides the full looping track. The camera chases from behind so you can always see the avatar.

---

## Background Effects *(v15)* *(v32)*

*Default background effects designed by [@RutenVeil](https://x.com/RutenVeil).*

Click for the YouTube demo ↓

<a href="https://www.youtube.com/shorts/oe025rprCqM"><img src="https://img.youtube.com/vi/oe025rprCqM/maxresdefault.jpg" alt="AI Avatar v15 Demo" width="440" height="248"></a>

**Loading effect** plays automatically when the avatar first loads — a hologram scan line sweeps from top to bottom, carving the avatar out of the darkness against an SF space background.

**Default** is selected on first use. It randomly picks one of five reaction backgrounds.

| Theme | Style |
|---|---|
| `Galaxy` | Starry night sky with aurora, glowing nebula, and twinkling sparkles |
| `Magic` | Magic circles at feet and overhead; butterflies, sparkles, and light mist rise from below |
| `Cyber` | Cyberspace reveal — amoeba mask dissolves to expose a digital background with hologram UI elements |
| `Comic` | Comic burst — speech balloons, thunderbolts, and confetti pop out sequentially, then fade leaving only the avatar |
| `Idol Stage` | Concert stage curtain drops; spotlights swing, glowsticks sway, and hearts burst outward |

**Background Effect** also offers two groups of rooms with floating objects.

- **Room 1** includes Candy, Space, Rainbow, Steampunk, Cyberpunk, and Underwater.
- **Room 2** includes Gold, Roller Coaster, Voxel, Cat, Muscle Brain, and Jungle.

Each selected group has an equal chance on every reaction. Clear all three checkboxes to turn reaction backgrounds off. Roller Coaster mode hides reaction backgrounds.

- **Room animations** — Use the **Default**, **Room 1**, and **Room 2** checkboxes to select background groups. Your choices are saved. Rooms vary how they appear and how their floating objects move. *(v32)*

---

## Cat Mode *(v16)*

Click for the YouTube demo ↓

<a href="https://youtube.com/shorts/2KteUU287zA"><img src="https://img.youtube.com/vi/2KteUU287zA/maxresdefault.jpg" alt="AI Avatar Cat Mode Demo" width="440" height="248"></a>

Click the **Cat Mode** button in the toolbar to toggle cat mode on/off.

When Cat Mode is on, all speech bubble messages get a cat flavor — English messages are prefixed with `Meow!` or `Purrr!`, and Japanese messages end with `にゃ`. The full cat text is shown in the bubble exactly as-is.

**Cat Sound** — a second button appears next to Cat Mode. When Cat Sound is on, a random meow sound plays before each TTS message. The sound plays first, then TTS reads the message (Meow!/Purrr! prefix is stripped from TTS so it isn't read aloud — only the meaningful content is spoken).

---

## AI Office Mode *(v17)*

Click for the YouTube demo ↓

<a href="https://youtube.com/shorts/tjyLC4YIhXE"><img src="https://img.youtube.com/vi/tjyLC4YIhXE/mqdefault.jpg" alt="AI Avatar AI Office Mode Demo" width="440" height="248"></a>

Two 3D avatars — **Boss** and **Sub** — appear in the panel and patrol back and forth. They stop, face each other, and exchange speech bubbles with TTS. On each AI reaction, Boss calls Sub over for a status report.

- Boss and Sub are full VRM avatars with walk animation and idle speech
- Speech bubbles appear above each avatar with TTS
- Millionaire Mode and Roller Coaster Mode are automatically disabled while AI Office is active

**AI Office** — toggle AI Office mode on/off

**Change Boss** — swap the Boss VRM avatar

**Cat Boss** — use the Catbot as the Boss avatar

---

## Catbot *(v17)*

[Catbot](https://github.com/AnnaVi11arrea1/catbot) is a galactic robot cat you can talk to from any device — and a harness that lets you switch between (or combine) all of your AI models. Created by DEV Community friend Anna. See the [Catbot README](https://github.com/AnnaVi11arrea1/catbot) for full feature details and setup instructions.

**No Catbot / Catbot Only / With Catbot** — radio group to choose how the Catbot avatar appears: hidden, shown alone, or shown alongside the main avatar

**Launch Catbot** — starts the server in the catbot folder and opens `http://localhost:8800` in the browser *(Chrome: start the server manually before clicking)*

**Set Catbot** *(VS Code only)* — opens a folder picker to set the catbot folder path *(Chrome: button is disabled)*

**Catbot avatar** — the AI catbot collaborator appears as a live 3D VRM avatar in the panel *(v17)*

---

## Kaleidoscope Effect *(v18)*

Click for the YouTube demo ↓

<a href="https://youtube.com/shorts/KBcl5JZrwcQ"><img src="https://img.youtube.com/vi/KBcl5JZrwcQ/maxresdefault.jpg" alt="AI Avatar Kaleidoscope Mode Demo" width="440" height="248"></a>

Click the **Kaleidoscope** toolbar button to replace the background with an animated, live-tunable kaleidoscope shader rendered behind the avatar.

| Control | What it does | Range |
|---|---|---|
| **Kaleidoscope: On / Off** | toggles the effect on and off | button |
| **Warmth** | shifts the color palette warmer or cooler | slider 0–1, default 0.5 |
| **Vivid** | controls how saturated the colors are | slider 0–1, default 0.6 |
| **Sides** | number of mirrored segments around the center | slider 3–16, default 6 |
| **Rings** | number of concentric rings in the pattern | slider 1–30, default 10 |
| **Symmetry** | mirrors the pattern for a symmetric vs. free-flowing look | checkbox, on by default |
| **Center** | offsets the pattern's center point | slider 0–1, default 0 |
| **Zoom** | zooms the pattern in or out | slider 0.3–3, default 1 |
| **Speed** | controls how fast the pattern animates | slider 0.1–3, default 1 |

Every control updates the shader live while the effect is on.

---

## Piper TTS *(v18)*

Local, offline English TTS powered by [Piper](https://github.com/rhasspy/piper), a native (non-Python) neural TTS engine — faster than the WebAssembly-based Kokoro and no Python install required. Select **Speech: EN Piper** in the Speech radio group to use it. *(VS Code only — Piper runs as a native process spawned by the extension host, which isn't available in the Chrome sandbox; the option is shown grayed out in Chrome.)*

Turning it on for the first time automatically downloads the Piper binary and default voice models (~a few hundred MB) — no manual setup needed. To use your own binary/voice instead, point `vroidCompanion.piperFolder` in settings at a folder containing `piper/piper.exe` and a `.onnx` voice model; clear the setting to fall back to the automatic download.

Piper picks a voice automatically based on the current **Gender** setting, and uses a distinct boss voice when speaking as the boss avatar in [AI Office Mode](#ai-office-mode-v17):

| Setting | Voice |
|---|---|
| `Gender: Female` | Amy |
| `Gender: Male` | Ryan |
| `Gender: Female` *(boss)* | hfc_female |
| `Gender: Male` *(boss)* | Norman |

---

## Voxel Avatar *(v19)* *(v20)* *(v21)* *(v22)* *(v23)* *(v26)* *(v32)*

Click for the YouTube demo v32↓

<a href="https://youtube.com/shorts/NQW1ei2yepM"><img src="https://img.youtube.com/vi/NQW1ei2yepM/maxresdefault.jpg" alt="AI Avatar Voxel Avatar Mode v32 Demo" width="440" height="248"></a>

v26↓

<a href="https://youtube.com/shorts/91f_F8jbG-c"><img src="https://img.youtube.com/vi/91f_F8jbG-c/maxresdefault.jpg" alt="AI Avatar Voxel Avatar Mode v26 Demo" width="440" height="248"></a>

v22↓

<a href="https://youtube.com/shorts/Hm1q03RXCwg"><img src="https://img.youtube.com/vi/Hm1q03RXCwg/maxresdefault.jpg" alt="AI Avatar Voxel Avatar Mode v22 Demo" width="440" height="248"></a>

v21↓

<a href="https://youtube.com/shorts/iRlw3OASnWI"><img src="https://img.youtube.com/vi/iRlw3OASnWI/maxresdefault.jpg" alt="AI Avatar Voxel Avatar Mode v21 Demo" width="440" height="248"></a>

v20↓

<a href="https://youtube.com/shorts/8LUaYPmRIYk"><img src="https://img.youtube.com/vi/8LUaYPmRIYk/maxresdefault.jpg" alt="AI Avatar Voxel Avatar Mode v20 Demo" width="440" height="248"></a>

v19 ↓

<a href="https://youtube.com/shorts/RnIMtYAWeVQ"><img src="https://img.youtube.com/vi/RnIMtYAWeVQ/maxresdefault.jpg" alt="AI Avatar Voxel Avatar Mode v19 Demo" width="440" height="248"></a>

Click the **Voxel Avatar** toolbar button to switch the panel into a minimal Minecraft-like mini-game — your avatar walks around a small block world, terraforms terrain, and plants flowers.

### Mode & files

| Control | What it does | Ver |
|---|---|---|
| **Voxel Avatar: On / Off** | toggles the mini-game on and off; borrows your currently-loaded avatar without reloading it | v19 |
| **Auto: On / Off** | avatar wanders and gardens on its own; a click, or Claude Code finishing a response, triggers one step (flatten stone, fill a hole, or plant a flower); defaults to on each time Voxel Avatar is turned on | v19 |
| **Undo** | restores the last garden or rail edit, including Auto's own actions (up to 20 steps); Load clears the history | v22 |
| **Save / Load** | save the current world to a file, or load one from a file (overwrites what's currently placed) | v19 |
| **❓ Help** | opens an in-panel cheat sheet of all the controls below — a wider, scrollable window with a close button in the top-right | v19 / v22 |
| **Counters** | 🌸 individual flowers · 🍄 mushrooms · 🦋 butterflies · 🐝 bees · 🐦 birds · 🐱 cats · 🐶 dogs · 🐹 hamsters · 🪙 coins dropped across all coin trees, ever (a running total, not a live count on screen) | v19–v23 |

### Moving & building

| Control | What it does | Ver |
|---|---|---|
| **W A S D / Arrows** | move the avatar; **Shift** to move faster | v19 |
| **Left-drag** | orbit the camera | v19 |
| **Right-drag** | pan the camera (re-centers once the avatar moves) | v19 |
| **Mouse wheel** | zoom in / out | v19 |
| **Left click** | place the selected block | v19 |
| **Right click** | break a block | v19 |
| **Block: Grass / Dirt / Stone** | pick which block Left click places | v19 |
| **Flower: Pink / Red / Purple** | plantable only on top of grass at ground level | v19 |
| **Flower: Sunflower / Tulip** | two more flower shapes: a tall sunflower with a wide dark center, and a cup-shaped tulip; Auto plants them too | v20 |
| **Flower: Coin Tree** | plant it on grass at ground level like a flower; each of its 3 branches grows a coin, hangs it, then drops it and grows another, forever | v21 |
| **Mushroom** | plant clusters of 1–3 mushrooms on grass, with a separate counter | v23 |

### Wildlife

| Control | What it does | Ver |
|---|---|---|
| **Butterfly** | adds a butterfly that flutters around, visits flowers, and sometimes lands on one (up to 25) | v20 |
| **Bee** | adds a bee with quick wingbeats that visits flowers and lingers on them (up to 25) | v22 |
| **Bird** | adds a randomly sized bird that flies, then lands and hops on grass — flowers included, so it perches among them; not on dirt, stone, or a coin tree (up to 10) | v22 |
| **Cat** | adds a pink cat that walks around and occasionally stretches (up to 10) | v21 / v22 |
| **Dog** | adds a dog that strolls, sniffs nearby flowers, blinks, and wags its tail (up to 10) | v22 |
| **Hamster** | add up to 10 hamsters that scurry, sniff plants and sit up | v23 |

Every count is saved with the world.

### Coaster

| Control | What it does | Ver |
|---|---|---|
| **Start Rail** | click a block on the ground to begin building a rail there; right-click a placed rail to undo its last waypoint | v21 |
| **Extend: Straight / Left / Right / Up / Down** | extends the rail one block from wherever it currently ends — straight ahead, turning 45° (press twice for a 90° turn), or climbing / descending half a block | v21 |
| **Extend: ↖ ↗ ↙ ↘** | the D-pad's diagonal corners turn and climb / descend together in one single rail piece, instead of needing two separate presses | v21 |
| **Delete** | removes the last-placed rail waypoint (same as right-clicking it in the 3D view) | v21 |
| **Ride** | rides the rail you built (needs at least 3 rails placed); click again (now "Stop") to get off; the garden keeps going while you ride — butterflies, bees, birds, cats, dogs, and coin trees don't freeze | v21 |

### In the garden

Things that happen on their own, without a button.

**Winter** — while the garden is active and visible, 20 minutes of normal weather alternate with 10 minutes of winter. Snow falls intermittently, and the ground, trees, mushrooms, and flower petals gradually turn snowy while keeping their original colors visible. Season progress is saved. *(v26)*

- **Day and night** — Day lasts 5–8 minutes and night lasts 1–2 minutes, with 10-second sunsets and sunrises. The cycle resumes where you left off. *(v32)*
- **Night sky** — Look for a full or crescent moon, stars, occasional meteor showers, and auroras on some clear winter nights. Mushrooms glow after dark. *(v32)*
- **Sleeping animals** — Cats, dogs, hamsters, and birds settle down at night. A floating Zzz may appear above a sleeping animal. Bees and butterflies perch on flowers or the ground at night or during snowfall. They take flight when it’s light and the snow has stopped. *(v32)*

**Clouds and sky** — drifting clouds above the garden and a gradient sky. *(v23)*

**Weather** — it sometimes rains (roughly every 3–6 minutes, for 30–60 seconds): the sky dims, butterflies and birds shelter until it clears, and a rainbow appears as daytime rain stops. *(v20)* *(v22)* *(v32)*

- **Thunderstorms** — Some rain showers bring lightning flashes followed by thunder. *(v32)*

**Speech bubbles** — Auto's bubble and speech also fire for manual play: placing or breaking a block, planting a flower, adding an animal, and the weather *(v20)*

**Flower clusters** — planting places 1–3 flowers at once (1–2 for sunflowers) with varied spacing, size, height, and head direction; the 🌸 counter counts individual flowers, and Save keeps each arrangement *(v22)*

**Sway** — flowers and coin trees sway in the breeze with their roots fixed, smaller flowers moving more; hanging coins stay attached to the swaying branches *(v22)*

**Placement preview** — hover the garden to see where a block, flower, or coin tree will land: green means allowed, red means blocked; hovering a rail **Extend** button previews its next piece *(v22)*

**Golden pulse** — a block flashes gold for half a second when it's successfully placed, broken, or planted, including Auto's own edits, so you can see what it just did *(v22)*

**Smarter Auto** — Auto prefers a 5–10 block walk, routes around obstacles, announces where it's heading, temporarily skips blocked targets, and picks terrain repair 70% / planting 30% when both are in reach *(v22)*

## Jev Reactions *(v23)*

Click for the YouTube demo↓

<a href="https://youtube.com/shorts/5gn6hlxRUWY"><img src="https://img.youtube.com/vi/5gn6hlxRUWY/maxresdefault.jpg" alt="AI Avatar Voxel Avatar Mode v23 Demo" width="440" height="248"></a>

Uses Jev to check the sentiment of your new Claude/Codex requests and trigger avatar reactions. VS Code only.

- **Jev API Key** — save your key in Settings; the eye button reveals it for up to 15 seconds. **Remove key** deletes the saved key. *(v23)*
- **Jev: On/Off** — enable sentiment reactions; starts Off after restart. *(v23)*

Positive results randomly show a heart, star or fire; negative results show a broken heart or tears. Neutral results do not trigger a sentiment reaction. AI replies are excluded. *(v23)*

## Dev Log *(v23)*

Counts Claude/Codex requests and uses Jev to assign categories—not to measure completed tasks. Saves counts and categories locally, without message text. VS Code only.

| Control | What it does |
|---|---|
| **Dev Log** | Opens the log tab |
| **Record: On/Off** | Records new requests independently of avatar reactions; starts Off after restart |
| **Period: Day / Week / All** | Shows daily, Monday–Sunday weekly or all-time totals |
| **Tool: All / Claude / Codex** | Filters counts by tool |
| **History** | Select a row to show its categories |
| **Previous / Next** | Browses seven recorded days or weeks per page |
| **Refresh** | Reloads saved counts |
| **Clear history** | Stops recording in this window and deletes saved counts after confirmation |
| **Help** | Shows controls and category explanations |

## Muscle Brain *(v24)* *(v25)*

Muscle Brain is an ultimate working memory training game that stimulates your brain. Inspired by N-back-style memory exercises, it challenges you to remember, manipulate, and recall number and letter sequences.

No need to be afraid of the hard training. Mr. Brain, everyone’s hero, will support you throughout the game and save the day!

Working memory helps you keep information in mind while:

- Handling complex tasks
- Keeping track of multiple steps and staying focused
- Thinking through problems and possible solutions

Open **Settings → Muscle Brain** to play in a separate VS Code editor tab or Chrome browser tab.

### 2D *(v24)*

Remember the starting sequence for two seconds, then shift it and add the new characters. Your answer submits automatically when complete. For example: `4259 → +5 → 2595`.

| Control | What it does |
|---|---|
| **Digits** | Choose a sequence length from 4 to 8 |
| **Shift Direction** | Shift left or right |
| **Shift Count** | Replace 1, 2, or 3 characters each round |
| **Mode** | Switch between numbers and letters |
| **Rhythm** | Accept input only during the blue timing bar |
| **Sound** | Turn voice feedback on or off |
| **Language** | Switch English/Japanese; shared with 3D, like Sound |
| **Start Game** | Start a scored game |
| **Practice Mode** | Show answers as you type |
| **How to Play** | Read the rules and examples |
| **History** | View and sort saved best scores |
| **Delete History** | Clear saved scores and streak data |
| **Delete Settings** | Reset 2D game settings while keeping shared preferences, scores, and streaks |

**Progress and celebrations** — best scores, medals, daily streaks, confetti, and animated feedback accompany your progress. *(v24)*

### 3D *(v25)*

Click for the YouTube demo ↓

<a href="https://www.youtube.com/watch?v=Fmc6esopt4k"><img src="https://img.youtube.com/vi/Fmc6esopt4k/maxresdefault.jpg" alt="AI Avatar v25 Demo 1" width="440" height="248"></a>

Choose **3D** below the title to train with numbers or blocks in the same Muscle Brain tab. Language and sound are shared with 2D; other settings, score histories, and daily streaks remain separate. *(v25)*

| Control | What it does |
|---|---|
| **Mode** | Choose Num or Block |
| **Shift** | In Num mode, choose left or right |
| **Blocks** | In Block mode, choose 1, 2, or 3 blocks |
| **Operation** | In Block mode, choose Shift or Rotate |
| **Sound** | Turn voice feedback on or off |
| **Language** | Switch English/Japanese; shared with 2D, like Sound |
| **Delete Settings** | Reset 3D game settings while keeping shared preferences, scores, and streaks |
| **Start Game** | Begin memorizing the starting cube |
| **Continue** | Begin after studying the starting cube; correct answers advance automatically after one second |
| **Answer** | Edit or clear incomplete answers; the final digit or required block submits automatically |
| **Back** | Return to settings; wrong answers stay visible until you choose Back |
| **How to Play** | Read the selected mode’s rules |
| **History** | View and sort best scores for each settings combination |
| **Delete History** | Clear 3D scores and its daily streak |

- **Num** — Remember eight digits in a **2×2×2** cube. Four new digits appear for **five seconds**. Shift one cell left or right, discard the outgoing four digits, and insert the new digits on the opposite side. Numbers do not wrap. Enter the resulting eight digits in the two layer grids. *(v25)*
- **Block** — Remember 1–3 blocks in a **3×3×3** space. Mentally shift them one cell, wrapping at the edges, or rotate the pattern 90° around the indicated axis. Answer using the three front-view layers: **Y1 front, Y2 middle, Y3 back**. *(v25)*
- **3D view** — Drag to look around. Axes follow Blender: **+X right, +Y back, +Z up**. *(v25)*
- **Feedback and progress** — Each correct answer earns one point and advances after one second. New records spin Mr. Brain and randomly show gold confetti or brain emojis; other correct answers show colorful confetti. Mistakes remain visible until Back: blocks show correct positions in green and incorrect selections in red, while Num shows the correct digits. Best scores, medals, and daily streak milestones track progress. *(v25)*

## Avatar Run *(v25)* *(v29)*

Click for the YouTube demo v29↓

<a href="https://www.youtube.com/watch?v=pos9qaynfuY"><img src="https://img.youtube.com/vi/pos9qaynfuY/maxresdefault.jpg" alt="AI Avatar v29 Demo" width="440" height="248"></a>

v25↓

<a href="https://www.youtube.com/watch?v=XFJPhHryzYg"><img src="https://img.youtube.com/vi/XFJPhHryzYg/maxresdefault.jpg" alt="AI Avatar v25 Demo 2" width="440" height="248"></a>

Avatar Run is a 3D tilt-controlled track game. It starts with your mini avatar; switch Avatar off to play as a marble. A long, winding track sits inside a clear sphere — tilt and rotate the whole sphere to guide your avatar or marble from Start to Goal without falling off. Every track is generated fresh, and the sphere shows through so you can always see where the track goes next.

Open **Settings → Avatar Run** to play in a separate VS Code editor tab or Chrome browser tab.

| Control | What it does | Ver |
|---|---|---|
| **Drag / WASD / ↑ ↓ ← →** | Tilt the sphere | v25 |
| **Q / E** | Rotate the sphere counterclockwise / clockwise | v25 |
| **Scroll** | Zoom in and out | v25 |
| **Start rolling** | Start the game | v25 |
| **Pause / Resume** | Pause or resume the game (also **Esc**) | v25 |
| **Restart** | Replay the same track from Start | v25 |
| **New Track** | Generate a new track | v25 |
| **Reset Zoom** | Return the camera to the default zoom | v25 |
| **Mode: Normal / Rainbow / Snow** | Switch appearance without resetting your run; opens in Rainbow every time | v25 / v29 |
| **Avatar: Off / On** | Switch between a marble and your selected mini avatar; Avatar starts On. The mini avatar uses the same tilt controls and ball physics, with skirt/hair spring motion disabled | v25 |
| **Counters** | ⏱️ Time · 💥 Falls · 🚩 Checkpoint · 📈 Track progress | v25 |

**Developer previews:** `MARBLE_DEV` in `src/shared/devFlags.ts` shows **Test A / Test B** while enabled. Each button cycles through five different trap previews and places the marble just before the selected trap. Press **Start rolling** to try it; **New Track** returns to a random course. Disable the flag and rebuild to hide these controls.

### On the track

The game includes:

- **Traps** — five different types are randomly selected from ten: open side, narrow track, sideways conveyor, center hole, hinged bridge, swinging bumper, rotating bar, wobbling platform, seesaw bridge, and bumps. One sits in each section after checkpoint 1, including the final purple section; the opening stays clear. Hole falls also return to the last checkpoint. Restart keeps the arrangement; New Track reshuffles it.
- **Checkpoints** — five checkpoints save your progress; fall off and the marble returns to the last one you reached, level and safe *(v25)*
- **Feedback** — Start, fall, retry, and Goal messages appear above the sphere. A pulsing glow marks the marble at Start and after retries; reached checkpoint stripes match the track color.
- **Goal celebration** — the remaining rainbow spheres pop in a quick red-to-purple wave, with larger shaded bubbles that drift and fade over three seconds.
- **Normal / Rainbow** — Normal has a white background and yellow track. Rainbow has a black background, a smooth red-to-purple track, and randomly scattered floating spheres of different sizes that burst when touched. Restart or New Track restores the spheres; they do not affect the marble's motion. *(v25)*
- **Snow** — an icy blue track with bright white snowflakes that fall continuously and swirl when you drag. Snow does not affect gameplay. *(v29)*
- **Marble visibility** — track sections covering the marble become see-through. You can pass either side of the center-hole platform; falling into the hole returns you to your checkpoint *(v25)*
- **XYZ guide** — a Blender-style axis guide shows which way is up, with gravity pulling toward −Z *(v25)*

## AI Avatar Security *(v27)* *(v28)*

Click for the YouTube demo↓

<a href="https://youtube.com/shorts/T6rMH6Q3OcY"><img src="https://img.youtube.com/vi/T6rMH6Q3OcY/maxresdefault.jpg" alt="AI Avatar Security v28 Demo" width="440" height="248"></a>

<a href="https://youtube.com/shorts/I2uPQeGdz14"><img src="https://img.youtube.com/vi/I2uPQeGdz14/maxresdefault.jpg" alt="AI Avatar Security v27 Demo" width="440" height="248"></a>

> This is an experimental learning feature created by a developer who is not a security expert. Output is for reference only, and accuracy or security is not guaranteed. The author accepts no responsibility for the output or its use. See the full disclaimer below.

Open **Security** beside **Muscle Brain** to help prevent unauthorized access and sensitive data leakage. Tool checks and AI review are separate workflows. AI review prompts, fix prompts, and avatar reactions are available in both VS Code and Chrome. **Help** explains setup, controls, references, and coverage; **Lang: EN/JP** switches the language.

- **VS Code checks** — open a trusted local project. Use **Check Dependencies** for npm audit (requires npm and a lockfile). For secrets, download and extract Betterleaks 1.9.x, select it with **Choose Betterleaks**, then use **Check Secrets**. *(v27)*
- **Chrome checks** — choose Git Bash or PowerShell; for Betterleaks, save its executable path first. Use **Copy command**, run it in your project folder, then **Choose file** and **Check report** to read the generated JSON report (up to 2 MB). Chrome does not run the tools itself. *(v27)* Apply exclusions before copying the command. Run the command in the project folder you want to check, then select the newly generated JSON report. *(v28)*
- **AI review** — choose a category and review cards, select **Scan only** or **Scan + test plan**, then use **Prepare AI Review** and **Copy Prompt**. Paste the instructions into Claude Code or Codex in your project. Test plans describe positive and negative cases with setup, actions, and expected results; they do not write test code or run tests. *(v27)*
- **Fix prompts** — select findings to update the fix prompt automatically, review its preview, then use **Copy Prompt**. The instructions require approval before changing files. *(v27)*

- **Security News** — click **Check updates** to view English article titles from CIS and NCSC, then open the original articles. CIS focuses on software vulnerabilities; NCSC covers broader security advice. *(v28)*
- **Secret Check Exclusions** — enter project-relative folders, one per line, then click **Apply exclusions** before scanning or copying the command. Examples: `cache/` and `tests/browser/output/`. Existing reports are unchanged. *(v28)*

**Automatic reactions** — in normal avatar mode, findings trigger a sad expression with kawaii viruses and poison gas; no findings trigger a smile and hearts. Failed or cancelled checks show no result animation. The heart count is unchanged. *(v27)* Yellow sparkles also appear when a check reports no findings. *(v28)*

**Privacy and limits** — npm audit sends dependency information to your configured registry. Betterleaks runs locally with credential validation disabled; see Help for excluded files and scan limits. Imported reports are processed in the Chrome tab and are not uploaded. Prompt preparation does not run an AI review or apply fixes; code read by cloud AI may be sent to its provider. Secret values are omitted from results and fix prompts. No findings is not proof that the project is secure.

**Usage Notes & Disclaimer**

> The author accepts no responsibility for the output or its use. This notice covers AI Avatar's optional Security feature, including tool results, prompts, AI-generated reviews and suggested fixes.
>
> This experimental feature was created for learning by a developer who is not a security expert. Output is for reference only. The feature and its output are provided as is, without guarantees of accuracy, completeness, timeliness, fitness for your needs or security.
>
> Checks and AI can report problems that are not real or miss real problems. A clean result does not prove a project is secure. This feature does not replace professional security review.
>
> Use it only on projects you own or have permission to inspect. Verify findings and suggested fixes yourself, and back up your project before applying changes. The author accepts no responsibility for decisions, changes, data loss or other loss or damage resulting from use of the feature or its output.

## Flashcards *(v31)*

Learn word meanings with spaced review and avatar reactions. Click **Flashcards**, to the right of **Security**, in VS Code or Chrome.

Connect through **AnkiConnect** to review your existing Anki decks in Flashcards. Reveal a card’s meaning to enjoy avatar animations and themed study-room backgrounds. Your ratings are saved directly to Anki. [Set up the Anki connection](#study-with-anki).

Click for the YouTube demo ↓

<a href="https://www.youtube.com/watch?v=TgBv8vM8Cvg"><img src="https://img.youtube.com/vi/TgBv8vM8Cvg/maxresdefault.jpg" alt="AI Avatar Flashcards v31 Demo" width="440" height="248"></a>

Chrome reuses the existing Flashcards tab. Keep the avatar sidebar open in normal avatar mode to see reactions. Decks and progress are stored separately from VS Code.

### Top controls

| Control | What it does |
|---|---|
| **Study** | Review words in the selected deck. |
| **Manage** | Add and edit words. |
| **Source** | Choose Local or Anki. When you choose Anki, use the Connect button beside Source. |
| **Deck** | Choose a deck. |
| **New deck** | Create a deck in Manage. |
| **Rename** | Rename the selected deck in Manage. |
| **Delete deck** | Delete the deck and its cards after confirmation in Manage. |
| **Refresh** | Reload the review list. |
| **Lang: EN / JP** | Switch the Flashcards interface and Help between English and Japanese. Card text stays as entered. |
| **Help** | Open instructions and keyboard shortcuts. |

### Study

Try to recall the meaning before revealing it.

| Control | What it does |
|---|---|
| **Show Meaning** | Reveal the answer. Shortcut: Enter / Return. |
| **Again** | Review the card again in this session. Shortcut: 1. |
| **Hard** | Choose a shorter review interval. Shortcut: 2. |
| **Good** | Choose the normal review interval. Shortcut: 3. |
| **Easy** | Choose a longer review interval. Shortcut: 4. |

The buttons show the next review interval; **d** means days. **Due / New / Left** show the review counts. Long text scrolls inside the card while the buttons stay visible.

### Manage words

| Control | What it does |
|---|---|
| **Add card** | Save a word and meaning. |
| **Edit** | Change a saved card and its next review date, then select **Save changes**. Type the date or use the calendar; **New / not scheduled** resets review progress. |
| **Delete** | Remove a card. |
| **Undo deletion** | Restore the last deleted card. |
| **Search** | Find words or meanings. |
| **Import CSV** | Preview a UTF-8 CSV file, up to 5 MB. |
| **Export CSV** | Save all cards in the selected deck with their review progress, including cards hidden by search. |
| **Import cards** | Save the previewed cards. |
| **Cancel** | Cancel the import. |

CSV files need `word,meaning` headers. Exports use `word,meaning,step,due` to preserve review progress; dates use `YYYY-MM-DD`. Import a backup into an empty deck to restore it. Invalid rows and exact duplicates are skipped.

### Study with Anki

Choose **Anki** in the Source selector, then **Connect**. In Anki Desktop, install **AnkiConnect** through Tools → Add-ons → Get Add-ons using code `2055492159`, then restart Anki. This first connection requires AnkiConnect **API v1** on `127.0.0.1:8765`; allow access if Anki asks. If you configured an API key, enter it in the connection dialog. In VS Code, select **Remember API key on this device** to save it in SecretStorage. On later connections, leave the field blank to use the saved key. Use **Forget saved key** to remove it. In Chrome, the same option saves the key in local IndexedDB for the extension. This isolates it from websites but does not encrypt it.

Pick an Anki deck and study in the Flashcards tab in VS Code or Chrome. Anki supplies the review order, daily limits, and rating intervals; ratings save directly to its collection. Opening or refreshing a deck selects its overview in Anki. Manage Anki cards and decks in Anki. Local decks stay separate. Use Anki's own Sync for other devices. This first version displays **text only**; images, audio, scripts, and custom styling are not displayed. Revealing a meaning here triggers the avatar; studying in Anki's own window does not. Keep Anki Desktop open on the same computer. VS Code remote extension hosts cannot reach Anki on your local PC through this localhost connection.

### Avatar reactions and saved data

These happen automatically:

- **Avatar reaction** — revealing a meaning shows a smile, heart, and themed objects. Rating a card does not trigger a reaction. *(v31)*
- **Study rooms** — Flashcards uses all 12 rooms regardless of the Background Effect settings. Each room has three matching floating objects. The same room never appears twice in a row. *(v31)*
- **Animation setting** — follows the avatar panel’s Animation mode. Off stops body movement; rooms, objects, hearts, and smiles still appear. Keep the avatar panel open in normal avatar mode. *(v31)*
- **Local storage** — decks and progress stay in each extension’s local storage. VS Code and Chrome do not sync. No API key is needed. *(v31)*

## Codex Support *(v22)*

Your avatar reacts to **Codex** as well as Claude Code. There's no extra button — leave the watcher on **Claude Code** and Codex activity is picked up alongside it.

**What's detected** — both the Codex CLI and the Codex VS Code extension, across all your local projects, so the avatar reacts even while you're working in another window *(v22)*

**How it reacts** — while Codex is working, a reaction fires every 10 seconds: panel animations, speech, and bubbles, plus one Voxel Avatar gardening step if the mini-game is on *(v22)*

**When it stops** — reactions pause as soon as Codex finishes, is cancelled, starts waiting for your input, or goes quiet for a while; old session history and subagent activity are ignored *(v22)*

**Settings** — your existing reaction settings still apply, and **Auto: Off** in Voxel Avatar still means no automatic gardening *(v22)*

---


## Watcher *(VS Code only)* *(v2)*

Click the **Switch Watcher** button to toggle between watching **Claude Code** and **GitHub Copilot** activity.

You can also set the default watcher in settings via `vroidCompanion.activeWatcher`.

**Codex** activity is watched alongside Claude Code — no switching needed. See [Codex Support](#codex-support-v22). *(v22)*

---

## Speech Bubble Messages

Click the **Messages** button to edit the messages shown in the speech bubble when the avatar reacts.

- Enter messages separated by `|` (pipe), e.g. `You can do it! | Nice work! | Love that fix!`
- Messages are saved to VS Code settings and persist across restarts
- You can also edit them directly under `vroidCompanion.speechMessages` in settings

---

## Giant Mode *(Chrome only)*

Click the **Giant Mode** button to float the avatar as a draggable, resizable overlay over the webpage. The avatar reacts when you left-click the page outside the overlay or press Enter in an editable field.

<img src="https://raw.githubusercontent.com/webdeveloperhyper/ai-avatar/main/docs/images/giant-mode.png" alt="Giant Mode" width="440" height="210">

---

## Using with Claude Code VS Code Extension *(VS Code only)*

You can display both panels side by side at the same time:

1. Right-click either extension's icon in the activity bar
2. Select **Move to Secondary Side Bar**

One panel goes to the left sidebar, the other to the right — you can choose which side each one is on.

---

## Requirements *(VS Code only)*

- VS Code 1.85+
- [Claude Code](https://claude.ai/code) CLI or VS Code extension (for automatic reactions)
- Codex CLI or VS Code extension, optionally — reactions fire for Codex too *(v22)*

---

## Cursor Avatar *(v18)*

Click for the YouTube demo ↓

<a href="https://www.youtube.com/watch?v=qMxZJqRQXg8"><img src="https://img.youtube.com/vi/qMxZJqRQXg8/maxresdefault.jpg" alt="Cursor Avatar v1 Demo" width="440" height="248"></a>

[Cursor Avatar](https://github.com/webdeveloperhyper/cursor-avatar) is a spin-off desktop app: click anywhere on your screen and your VRM avatar pops up near your cursor to react. It's a separate download, not part of this extension — see its own repo for setup and details.

---

## Notification Avatar *(v19)*

Click for the YouTube demo ↓

<a href="https://www.youtube.com/watch?v=0SCemZqVo4w"><img src="https://img.youtube.com/vi/0SCemZqVo4w/maxresdefault.jpg" alt="Notification Avatar v1 Demo" width="440" height="248"></a>

[Notification Avatar](https://github.com/webdeveloperhyper/notification-avatar) is a spin-off desktop companion app: your VRM avatar pops up in the corner of your screen and reacts whenever Claude Code or Codex needs your attention or finishes a task — works even when VS Code isn't open, since it reacts to Claude Code/Codex CLI hooks directly. It's a separate download, not part of this extension — see its own repo for setup and details.

---

## Special Thanks

- [@AnnaVi11arrea1](https://github.com/AnnaVi11arrea1) - Catbot creator and v17 collaborator
- [@RutenVeil](https://x.com/RutenVeil) — Designed the Default background effects in v15 and continues to support the project.
- [@Gramli](https://github.com/Gramli) — Updated in v2 and keeps supporting.
- [@aryanc193](https://github.com/aryanc193) — Made the avatar collaboration project that is the beginning of AI Avatar and keeps supporting.
- **Maximum Blue** — Made avatars in v6 and keeps supporting.

---

## Privacy

[VS Code Privacy Policy](https://github.com/webdeveloperhyper/ai-avatar/blob/main/PRIVACY.md)

## Roadmap

**v32** ✅
- 🌙 [Voxel Avatar — Day and Night](#voxel-avatar-v19-v20-v21-v22-v23-v26-v32) — watch the garden shift from sunrise to starry skies as animals settle down to sleep.
- 🎆 [Background Effects](#background-effects-v15-v32) — new animated rooms with randomized entrances and floating-object animations.

**v33** — Coming soon!
- 🎉 More fun updates

<details>
<summary>Click the triangle on the left to view the full version history (v1–v31)</summary>

**v1** ✅
- VRM character in VS Code sidebar
- Live reactions to Claude Code activity
- Eye tracking, lipsync, OrbitControls
- Change Avatar, speech bubble messages

**v2** ✅
- 3-state [Animation](#animations-v2) button (off / Default / Custom)
- Custom pose editor with JSON save/load
- Jokes button
- GitHub Copilot watcher support
- [Watcher](#watcher-vs-code-only-v2) switching (Claude ↔ Copilot)

**v3** ✅
- 🌐 Chrome extension version
- Various fixes and adjustments

**v4** ✅
- Pose Editor upgraded to full [Animation Editor](#animation-editor-v4)
- Multi-keyframe timeline with in / hold / out timing
- Various fixes and adjustments

**v5** ✅
- Enter key on terminal triggers animation (VS Code)
- Fixed reload to always restore the latest saved pose
- All 30 finger bones added to the animation editor
- Animation editor values now shown and saved in degrees (backward compatible)
- BG toggle button — gray background to see dark-colored avatars
- Various UI polish: button styling, focus outlines, editor colors

**v6** ✅
- New sample characters: 3 girls and 2 boys ([free download from GitHub Releases](https://github.com/webdeveloperhyper/ai-avatar/releases))
- New pose packs: cute, cool, and funny poses ([free download from GitHub Releases](https://github.com/webdeveloperhyper/ai-avatar/releases))

**v7** ✅
- 📸 Pose Capture — capture a real body pose with webcam and export it as a VRM animation JSON
- ❤️ Positive word reactions *(VS Code only)* — heart counter, smile, and heart overlay animation when positive words are detected; broken heart and head shake on negative words
- 🦁 [Giant Mode](#giant-mode-chrome-only) *(Chrome only)* — float the avatar as a draggable, resizable overlay over any web page
- 🎲 Animation: Random mode — new 4th state generates random poses from zone patterns (expression, body + arm, fingers, legs)
- 😊 Expression editor — add Happy or Wink expressions to animation keyframes directly in the editor
- 🖱️ Click anywhere to react *(Chrome only)* — clicking any web page triggers an animation on the avatar
- 🔍 Prompt Checker [Beta] *(VS Code only)* — paste any AI prompt and get instant rule-based feedback on clarity, specificity, and structure

**v8** ✅
- 🎲 Animation: Random Custom — 5th animation state; pick a custom zone-pattern JSON, plays random pose combos
- 🎨 Random Editor — zone-split pattern JSON editor inside the Animation Editor (Body & Arms / Legs / Fingers zones)
- 🎬 [Animation Editor](#animation-editor-v4) update — now opens as a full-screen tab; three-camera view (RIGHT / FRONT / LEFT), image reference layout, bone arc trail, zone preset buttons, JSON to VRMA export

**v9** ✅
- 🤖 [AI Chat](#ai-chat-v9) — always-visible chat input; ask the avatar anything; replies appear as wide speech bubbles and trigger animations; supports Gemini API and Ollama (local)
- 🎛️ Panel layout redesign — collapsible toolbar behind ⚙ gear
- 🐛 Fixed flaky positive/negative word detection *(VS Code only)* — now reliably catches keywords in your messages to Claude Code

**v10** ✅
- 💬 AI Speech Bubble *(VS Code only)* — toggle between Fixed and AI mode; in AI mode the character reacts to Claude Code activity with context-aware speech; messages customizable
- 🎛️ Toolbar redesign — 4 fixed rows always visible; animation split into 5 separate toggle buttons (Off / Default / Random / Custom / Custom Random); Positive Words and Negative Words as direct buttons
- 🎭 Improved idle & thinking animations — random idle head micro-tilt every 6–10s; thinking state now shows a natural Z-axis pondering tilt with gentle oscillation

**v11** ✅
- 🗣️ [Text-to-Speech](#text-to-speech-v11) — Speech:Off / Speech:API (Web Speech API) / Speech:AI (Gemini TTS)
- 🧠 [Contextual speech bubbles](#contextual-speech-bubbles-v11-v16) — character reacts to special days (EN/JP), session count milestones, coding gaps, session length, day of week, and time of day
- 🎭 [AI Style](#ai-style-v11) — Cute / Energetic / Cool modes
- 🌐 Lang toggle — single button controls bubble language and chat language together
- 🕺 Richer idle animations — random cycle picks from neck tilt / body tilt / whole-body gravity lean

**v12** ✅
- 🪙 [Millionaire Mode](#millionaire-mode-v12) — 3D coin or diamond fountain bursts from the avatar on every reaction
- 🎛️ Radio group UI — animation, AI style, speech, provider, and millionaire controls redesigned as inline radio buttons

**v13** ✅
- 🗣️ [Speech:Local](#speechlocal-v13-v16) — Kokoro (EN offline TTS, no API key needed) + VOICEVOX (JP local TTS)
- 💬 Bubble On/Off toggle — hide speech bubbles while keeping TTS audio active
- 🤖 Bubble:AI — contextual messages (special days, time of day, etc.) now go through AI in AI mode

**v14** ✅
- 🎢 [Roller Coaster Mode](#roller-coaster-mode-v14) — avatar rides a 3D roller coaster in Default, Rainbow, or Water theme
- 🪙 Add coin counter in the top bar
- ❓ Add help button in the top bar
- 🐛 Bug fixes: roller coaster CSS and Chrome Giant Mode display

**v15** ✅
- 🎆 [Background Effects](#background-effects-v15-v32) — SF loading effect on avatar load; 5 animated reaction backgrounds (Galaxy, Magic, Cyber, Comic, Idol Stage) randomly selected on each reaction
- 💥 Roller Coaster Rainbow mode — large stars now explode into a burst of colored particles when they hit the avatar
- 🦁 Giant Mode state sync — Effect, bubble visibility, TTS mode, and language now carried over from the panel when opening Giant Mode
- 🐛 Fix: Animation editor — image picker no longer resets the pose to default; unintended idle/click animations no longer fire while editing
- ✨ Fix: Settings panel now has a scrollbar so all buttons are reachable
- 💃 Candy Pink Avatar — added Candy Pink v2–v7 image gallery and VRM avatar download link

**v16** ✅
- 🐱 [Cat Mode](#cat-mode-v16) — avatar speaks like a cat (meow/にゃ flavor) with full contextual message support
- 🐱 Cat pose added to default animations
- 🐱 Candy Pink v8 Cat avatar added to GitHub — [download here](https://github.com/webdeveloperhyper/ai-avatar/blob/main/avatars/candy-pink8.vrm)
- 🚀 Kokoro TTS server added to speed up local text-to-speech
- 🧠 Richer contextual messages — expanded special days (EN/JP), monthly messages, time-of-day message shows once per time period
- 💬 Message pool toggle — Fixed / Custom / Both radio button; Fixed pool adds 20 built-in cheer messages
- 🐛 Fix: Animation editor no longer loads poses from the custom animation folder on first open
- 🐛 Fix: Bubble: Off now correctly hides the bubble when Bubble: AI is active

**v17** ✅
- 🏢 [AI Office Mode](#ai-office-mode-v17) — boss and sub avatars patrol the panel and report to each other with speech bubbles and TTS
- 🐾 [Launch Catbot](#catbot-v17) — launch the AI catbot app directly from the sidebar *(Chrome: start the catbot server manually before clicking)*
- 🐾 [Catbot avatar](#catbot-v17) — the AI catbot collaborator appears as a live 3D VRM avatar in the panel
- 📖 README — added navigation links, back to top links, and JP jump link

**v18** ✅
- 🚀 [Cursor Avatar](#cursor-avatar-v18) — new spin-off desktop app: click anywhere on screen and your VRM avatar pops up near your cursor (https://github.com/webdeveloperhyper/cursor-avatar)
- 🌀 [Kaleidoscope Effect](#kaleidoscope-effect-v18) — animated kaleidoscope background with live tuning controls (sides, speed, color, warmth, symmetry, zoom)
- 🗣️ [Piper TTS](#piper-tts-v18) *(VS Code only)* — EN local TTS via an automatically-downloaded native binary, no Python required and faster than Kokoro
- 🎛️ Speech control consolidation — Speech mode, Kokoro Server, and Piper merged into one unified radio group
- 🐛 Fix: AI Office avatar now plays its walk animation even when no boss avatar is configured
- 🐛 Fix: broken JP links for kept-in-English section names (Speech:Local, Catbot) that collided with their EN anchor

**v19** ✅
- 🧊 [Voxel Avatar](#voxel-avatar-v19-v20-v21-v22-v23-v26-v32) — Minecraft-like mini-game where your avatar walks, terraforms terrain, and plants flowers
- 🔔 [Notification Avatar](#notification-avatar-v19) — new spin-off desktop app: VRM avatar pops up and reacts whenever Claude Code or Codex needs your attention or finishes a task (https://github.com/webdeveloperhyper/notification-avatar)
- 🐛 Fix: Kaleidoscope and AI Office now mutually exclusive
- 🐛 Fix: Kokoro Server no longer silently falls back to VOICEVOX when language was left on JP
- 🐛 Fix: fixed AI Office/Catbot getting stuck disabled after another mode force-turned Millionaire/Roller Coaster off
- 🎛️ Fix: Mode exclusivity refactored into one shared table

**v20** ✅
- 🌻 [Voxel Avatar](#voxel-avatar-v19-v20-v21-v22-v23-v26-v32) update — Sunflower and Tulip flowers, butterflies that visit and land on flowers, rain with a rainbow, and speech bubbles for manual play

**v21** ✅
- 🛤️ [Voxel Avatar](#voxel-avatar-v19-v20-v21-v22-v23-v26-v32) update — build and ride a rail through the garden, cats that wander around, and coin trees that grow and drop coins
- 🎛️ Voxel Avatar controls now open in their own tab
- 🐛 Fix: narrow panel — toolbar buttons that don't fit a row now wrap to a new line instead of disappearing off the edge

**v22** ✅
- 🐝 [Voxel Avatar](#voxel-avatar-v19-v20-v21-v22-v23-v26-v32) update — bees, dogs, and birds that fly, land, and roam the garden alongside the butterflies and cats
- 🍃 [Voxel Avatar](#voxel-avatar-v19-v20-v21-v22-v23-v26-v32) update — flowers and coin trees sway in the breeze, cats stretch, dogs sniff and wag their tails, and bees linger on flowers
- 🌼 [Voxel Avatar](#voxel-avatar-v19-v20-v21-v22-v23-v26-v32) update — flower clusters, placement previews, 20-step Undo, a golden pulse on changed blocks, and smarter Auto gardening
- 🤖 [Codex Support](#codex-support-v22) *(VS Code only)* — avatar also reacts to Codex CLI and Codex VS Code extension activity alongside Claude Code
- 🛠️ Modeling Toolkit — a guided image-to-model harness and Model Inspector built to design, measure, and refine every voxel model in the garden *(dev tool, not shipped in the extension)*

**v23** ✅
- ❤️ [Jev Reactions](#jev-reactions-v23) *(VS Code only)* — sentiment-based avatar reactions with 3D hearts, broken hearts, stars, fire and tears
- 📊 [Dev Log](#dev-log-v23) *(VS Code only)* — request categories and daily, weekly and all-time history for Claude and Codex
- ☁️ [Voxel Avatar](#voxel-avatar-v19-v20-v21-v22-v23-v26-v32) update — hamsters, mushrooms, drifting clouds and sky gradients

**v24** ✅
- 🧠 [Muscle Brain](#muscle-brain-v24-v25) — ultimate working memory training game that stimulates your brain

**v25** ✅
- 🧠 [Muscle Brain 3D](#muscle-brain-v24-v25) — spatial memory training with numbers and blocks
- 🎱 [Avatar Run](#avatar-run-v25-v29) — tilt and rotate a clear 3D sphere to roll a marble along the winding track inside

**v26** ✅
- ❄️ [Voxel Avatar](#voxel-avatar-v19-v20-v21-v22-v23-v26-v32) update — adds winter with falling snow and a snowy garden

**v27** ✅
- 🛡️ [AI Avatar Security](#ai-avatar-security-v27-v28) — dependency and secret checks, AI review and fix prompts, and avatar reactions.

**v28** ✅
- 📰 [Security News](#ai-avatar-security-v27-v28) — view English article titles from CIS and NCSC, with links to the original articles.
- ✨ [Security Sparkles](#ai-avatar-security-v27-v28) — the avatar shines when a check reports no findings.
- 📁 [Secret Check Exclusions](#ai-avatar-security-v27-v28) — choose folders to skip when checking for secrets.

**v29** ✅
- ❄️ [Avatar Run Snow mode](#avatar-run-v25-v29) — play inside a snow globe with gently falling white snowflakes.
- 🎨 Refreshed extension icons, simplified the README, and standardized image and demo thumbnail sizes.

**v30** ✅
- ✨ Main avatar makeover in VS Code and Chrome!

**v31** ✅
- 🗂️ [Flashcards](#flashcards-v31) — learn word meanings with spaced review and avatar reactions, and connect to Anki to review your decks.

</details>

[↑ Back to top](#ai-avatar)

---

# AI Avatar（日本語）
<div align="center">
  <img src="https://raw.githubusercontent.com/webdeveloperhyper/ai-avatar/main/docs/images/top.png" alt="AI Avatar" width="440" height="280">
</div>

AI Avatarは、推し(自分のVRoid(VRM))が、あなたを全力で応援する無料アプリです。🤗 **VS Codeサイドバー**ではClaude Code、Codex、GitHub Copilotの作業に加え、アバターのクリックやエディターでのEnterキーにも反応します。**Chromeサイドパネル**ではウェブページでの左クリックや入力欄でのEnterキーに反応します。AIなしでもアニメーションや会話を楽しめます。

**セクションへ移動：** [✨ 機能一覧](#機能一覧) · [📖 詳細](#はじめ方) · [🗺️ ロードマップ](#ロードマップ)

Click for the YouTube demo ↓

<a href="https://www.youtube.com/shorts/WOBhUQAm3HM"><img src="https://img.youtube.com/vi/WOBhUQAm3HM/maxresdefault.jpg" alt="AI Avatar v9 デモ動画" width="440" height="248"></a>

🎉 VS Code版400インストール達成！ありがとうございます！  
🛒 **[VS Code Marketplaceからダウンロード](https://marketplace.visualstudio.com/items?itemName=web-developer-hyper.ai-avatar)**

🛒 **[Chrome ウェブストアからダウンロード](https://chromewebstore.google.com/detail/ai-avatar/afmcfaeaaojalninahhhjnonhmlmiidi)**

📖 開発ストーリーはDEV.toで読めます：
- **v1** → [AI Avatar (VS Code拡張機能)](https://dev.to/webdeveloperhyper/ai-avatar-meet-your-ideal-girlfriendboyfriend-for-free-21n5)
- **v2** → [AI Avatar v2 ポーズエディタ付き](https://dev.to/webdeveloperhyper/ai-avatar-v2-with-pose-editor-vs-code-extension-38n2)
- **v3,v4** → [AI Avatar v4 アニメーションエディタ付き](https://dev.to/webdeveloperhyper/how-to-get-cheered-up-247-ai-avatar-v4-with-animation-editor-chrome-extension-vs-code-2f07)
- **v5,v6** → [🦸スーパーヒーローに応援してもらおう (AI Avatar v6)](https://dev.to/webdeveloperhyper/let-superheroes-cheer-you-up-ai-avatar-v6-chrome-extension-vs-code-extension-2ak7)
- **v7** → [🫡全力でサポートします！ (AI Avatar v7)](https://dev.to/webdeveloperhyper/well-support-you-with-all-our-might-ai-avatar-v7-pose-capture-and-more-vs-code-and-chrome-3aab)
- **v8,v9,v10** → [🎥AIチャット、AI応援メッセージ、アニメーションエディタ ハイパー (AI Avatar v10: VS Code・Chrome拡張機能)](https://dev.to/webdeveloperhyper/ai-chat-ai-cheering-messages-and-animation-editor-hyper-ai-avatar-v10-vs-code-and-chrome-1noo)
- **v11,v12,v13,v14,v15** → [✨おしゃれなエフェクト、TTS、楽しいアニメーション (AI Avatar v15: VS Code and Chrome Extension)](https://dev.to/webdeveloperhyper/cool-effects-tts-and-fun-animations-ai-avatar-v15-vs-code-and-chrome-extension-3oec)
- **v16,v17** → [😸Catbot統合, AI Office, Cat Mode (AI Avatar v17: VS Code and Chrome Extension)](https://dev.to/webdeveloperhyper/catbot-integration-ai-office-cat-mode-ai-avatar-v17-vs-code-and-chrome-extension-2f26)
- **v18,v19,v20** → [AI Avatar v20, Cursor Avatar, Notification Avatar (Voxel Avatar)🧊](https://dev.to/webdeveloperhyper/ai-avatar-v20-cursor-avatar-notification-avatar-voxel-avatar-4dd2)
- **v21,v22,v23,v24,v25** → [AI Avatar v25 (Avatar Run, Voxel Avatar, Muscle Brain)💪](https://dev.to/webdeveloperhyper/ai-avatar-v25-avatar-run-voxel-avatar-muscle-brain-5gi3)
- **v26,v27,v28** → [AI Avatar v28 (Security Support, Voxel Avatar)🛡️](https://dev.to/webdeveloperhyper/ai-avatar-v28-security-support-voxel-avatar-2i5i)
- **v29,v30,v31,v32** → coming soon!

---

## 機能一覧

<img src="https://raw.githubusercontent.com/webdeveloperhyper/ai-avatar/main/docs/images/main.png" width="140" height="280">

- 🎭 **リアクション** — VS CodeではAIコーディングの作業、クリック、エンターキーに反応します。Chromeではウェブページでの左クリックや入力欄でのEnterキーに反応します。
- 🔀 **[ウォッチャー切り替え](#ウォッチャー-vs-code限定-v2)** *（VS Code限定）* — Claude CodeとGitHub Copilotの監視を切り替え *(v2)*
- 🔄 **[アバター変更](#自分のvrmキャラクターを使う)** — 上部のボタンで`VRM`キャラクターをいつでも変更可能
- 💃 **[アニメーション](#アニメーション-v2)** — `.vrma`モーションクリップやカスタムJSONポーズを再生；5つの独立トグルボタン：Off / Default / Random *(v7)* / Custom *(v2)* / Custom Random *(v8)* *(v10)*
- 💬 **[AI吹き出し](#コンテキスト吹き出し-v11-v16)** *（VS Code限定）* — Fixed/AIモードを切り替え；AIモードでは Claude Code に反応してコンテキストに応じた発言をする *(v10)*
- 🎬 **[アニメーションエディタ](#アニメーションエディタ-v4)** — 複数キーフレームタイムライン（In / Hold / Outタイミング） *(v4)*；全30指ボーン対応 *(v5)*；度数表示 *(v5)*
- 🎨 **[ランダムエディタ](#アニメーションエディタ-v4)** — アニメーションエディタ内でゾーン分割パターンJSONを直接編集；ボディ＆アーム / 脚 / 指ゾーン、パターンの追加・削除・ナビゲーション *(v8)*
- 🎥 **オービットコントロール** — ドラッグで回転、スクロールでズーム、右クリックでパン
- 👀 **視線追跡** — アイドル時に目と頭がマウスカーソルを追う
- 💬 **リップシンク** — Claudeの返答中に口が動く
- 😊 **クリックまたはEnterキーで反応** — スマイル、うなずき、アニメーションが発動
- 💬 **[カスタム吹き出しメッセージ](#吹き出しメッセージ)** — Messagesボタンからメッセージを編集；Fixed（内蔵）/ Custom / Bothプール切り替え *(v16)*
- 😂 **ジョーク** — Jokesボタンでアバターがジョークを言う *(v2)*
- 📸 **ポーズキャプチャ** — ウェブカメラで体のポーズを撮影し、VRMアニメーションJSONとして書き出し *(v7)*
- ❤️ **ポジティブワード反応** *（VS Code限定）* — ポジティブワード検出時にハートカウンター・スマイル・ハートオーバーレイアニメーション；ネガティブワードには割れたハートと首振り *(v7)*
- 🔍 **プロンプトチェッカー [Beta]** *（VS Code限定）* — AIプロンプトを貼り付けるだけで、明確さ・具体性・構造をルールベースで即チェック *(v7)*
- 🦁 **[ジャイアントモード](#ジャイアントモード-chrome限定)** *（Chrome限定）* — ドラッグ・リサイズ可能なオーバーレイとしてアバターをどのページにも表示 *(v7)*
- 🤖 **[AIチャット](#aiチャット-v9)** — パネル下部に常時表示されるチャット入力；アバターに何でも質問できる；返答は吹き出しで表示してアニメーションも発動；Gemini APIとOllama対応 *(v9)*
- 🗣️ **[音声読み上げ（TTS）](#音声読み上げtts-v11)** — Speech:Off / Speech:API（Web Speech API）/ Speech:AI（Gemini TTS、APIキーを使用） *(v11)* / [Speech:Local](#speechlocal-v13-v16-jp)（Kokoro EN + VOICEVOX JP） *(v13)* / Kokoro ServerでローカルEN TTSを高速化 *(v16)*
- 🧠 **[コンテキスト吹き出し](#コンテキスト吹き出し-v11-v16)** — 特別な日（EN/JP別リスト）、セッション数マイルストーン、反応間隔、セッション時間、曜日、時間帯に応じた吹き出し *(v11)* *(v16)*
- 🎭 **[AIスタイル](#aiスタイル-v11)** — Cute / Energetic / Coolの3つのキャラクターモード *(v11)*
- 🌐 **言語切り替え** — `Lang: EN/JP` 1つのボタンで吹き出しとチャットの言語を同時に切り替え *(v11)*
- 🕺 **豊かなアイドルアニメーション** — 首の傾き / 体の傾き / 重力リーンをランダムにサイクル *(v11)*
- 🪙 **[ミリオネアモード](#ミリオネアモード-v12)** — リアクションのたびにアバターから3Dコインまたはダイヤモンドが噴き出す *(v12)*
- 🎢 **[ローラーコースターモード](#ローラーコースターモード-v14)** — Default・Rainbow・Waterの3テーマで3Dローラーコースターに乗る *(v14)*
- 🎆 **[背景エフェクト](#背景エフェクト-v15-v32)** — 5種類のアニメーション背景と小物が浮かぶ12種類の部屋から選べます。 *(v15)*
- 🐱 **[Catモード](#ネコモード-v16)** — アバターが猫語（meow/にゃ）で話す；全コンテキストメッセージ対応 *(v16)*
- 🏢 **[AI Officeモード](#ai-officeモード-v17)** — ボスとサブアバターがパネルを巡回し、吹き出しとTTSで会話する *(v17)*
- 🐾 **[Launch Catbot](#catbot-v17-jp)** — サイドバーのボタンからAI catbotアプリを直接起動 *(v17)*
- 🐾 **[Catbot avatar](#catbot-v17-jp)** — Catbotコラボレーターがパネルにライブ3DのVRMアバターとして登場 *(v17)*
- 🌀 **[Kaleidoscopeエフェクト](#kaleidoscopeエフェクト-v18)** — サイド・スピード・カラー・暖かさ・対称性・ズームをライブ調整できるアニメーション万華鏡背景 *(v18)*
- 🗣️ **[Piper TTS](#piper-tts-v18-jp)** *（VS Code限定）* — 自動ダウンロードされるネイティブバイナリによるEN用ローカルTTS、Python不要でKokoroより高速 *(v18)*
- 🧊 **[Voxel Avatar](#voxel-avatar-v19-v20-v21-v22-v23-v26-v32-jp)** — アバターが歩き、地形を整地し、花を植え、動物を配置するMinecraft風ミニゲーム *(v19)* *(v20)* *(v21)* *(v22)* *(v23)* *(v26)*
- 🤖 **[Codex Support](#codex-support-v22-jp)** *（VS Code限定）* — Claude Codeに加えて、Codex CLIとCodex VS Code拡張機能の作業にもアバターが反応 *(v22)*
- ❤️ **[Jev Reactions](#jev-reactions-v23-jp)** *（VS Code限定）* — 感情に合わせて3Dのハート・割れたハート・星・炎・涙でアバターが反応 *(v23)*
- 📊 **[Dev Log](#dev-log-v23-jp)** *（VS Code限定）* — ClaudeとCodexへのリクエストをカテゴリ別に記録し、日別・週別・全期間の履歴を表示 *(v23)*
- 🧠 **[Muscle Brain](#muscle-brain-v24-v25-jp)** — 脳を刺激する究極のワーキングメモリトレーニングゲーム *(v24)*
- 🧠 **[Muscle Brain 3D](#muscle-brain-v24-v25-jp)** — 数字とブロックで空間記憶をトレーニング *(v25)*
- 🎱 **[Avatar Run](#avatar-run-v25-v29-jp)** — 透明な3D球体を傾けて回し、中の曲がりくねったコースでビー玉を転がすゲーム *(v25)*
- 🛡️ **[AI Avatar Security](#ai-avatar-security-v27-v28-jp)** — 依存関係・シークレットの検査、AIレビュー・修正プロンプト、セキュリティニュース、検査結果に応じたアバターリアクション。*(v27)* *(v28)*
- ❄️ **[Avatar Run Snowモード](#avatar-run-v25-v29-jp)** — 白い雪の結晶が舞うスノードームで遊べます。 *(v29)*
- 🗂️ **[Flashcards](#flashcards-v31-jp)** — 単語と意味を、復習スケジュールとアバターの応援で覚えられます。Ankiに接続して、Ankiのデッキも復習できます。 *(v31)*
- 🌙 **[Voxel Avatar — 昼と夜](#voxel-avatar-v19-v20-v21-v22-v23-v26-v32-jp)** — 朝日から星空へと庭の景色が移り変わり、夜になると動物たちが眠ります。 *(v32)*
- 🎆 **[Background Effects](#背景エフェクト-v15-v32)** — 新しい部屋が加わり、部屋の登場演出や浮かぶ小物の動きがランダムに変わります。 *(v32)*

---

## はじめ方

セットアップ不要 — サンプルキャラクターが最初から入っています。

**VS Code**
1. VS Code Marketplaceからインストール
2. アクティビティバーの **AI Avatarアイコン** をクリックしてサイドバーを開く
3. Claude Code、Codex、またはGitHub Copilotを使う — アバターが自動で反応
4. アバターをクリックするか、エディターでEnterキーを押して改行すると、アバターが反応します

**Chrome**
1. Chrome ウェブストアからインストール
2. ツールバーにピン留め
3. **AI Avatarアイコン** をクリックしてサイドパネルを開く
4. ウェブページを左クリックするか、入力欄でEnterキーを押すと、アバターが反応します

---

## 自分のVRMキャラクターを使う

**[VRoid](https://vroid.com/ja)** を使えば3Dモデリングの知識なしに無料でオリジナルアバターを作れます。キャラクターをデザインして `.vrm` ファイルとしてエクスポートしてください。

サイドバー上部の **Change Avatar** ボタンから `.vrm` ファイルを選択。

v6では新しいサンプルキャラクター（女の子3体・男の子2体）とポーズパック（かわいい・クール・おもしろ）を追加しました。
（[GitHubリリースから無料ダウンロード](https://github.com/webdeveloperhyper/ai-avatar/releases)）

**Joyful Colors** は、開発者をはじめ多くの人を元気にしてハッピーな気持ちにすることをミッションに集まったグループです。VS Code拡張機能とChrome（Edge）拡張機能を通じて24時間365日あなたを応援します。スーパーヒーローキャラクターたちを紹介します！

<img src="https://raw.githubusercontent.com/webdeveloperhyper/ai-avatar/main/docs/images/sweet-purple.png" width="57" height="140">

↑ **Sweet Purple**（制作：Blue）
明るく元気なキャラクター。
有名なアイドルになって美味しいものを食べることを夢見ています。
かわいいポーズが得意。

<img src="https://raw.githubusercontent.com/webdeveloperhyper/ai-avatar/main/docs/images/candy-pink.png" width="62" height="140">

↑ **Candy Pink**（制作：Hyper）
初代サンプルアバター（Ninja Girl）の別バージョン。
優しくて思いやりがあります。
作り笑いが得意。
かわいいポーズが得意。

<img src="https://raw.githubusercontent.com/webdeveloperhyper/ai-avatar/main/docs/images/maximum-blue.png" width="66" height="140">

↑ **Maximum Blue**（制作：Blue）
活発でエネルギーあふれるキャラクター。
目が合った女の子は恋に落ちてしまいます。
クールなポーズが得意。

<img src="https://raw.githubusercontent.com/webdeveloperhyper/ai-avatar/main/docs/images/hyper-yellow.png" width="66" height="140">
 
↑ **Hyper Yellow**（制作：Blue）
いつもカッコいいアプリを作ろうと挑戦するが、なぜかいつもふざけたアプリになってしまいます。
Purple と Pink が自分のことを好きだと思っているが、実際には利用されているだけ。
変なポーズが得意。

| v2 | v3 | v4 | v5 |
|---|---|---|---|
| <img src="https://raw.githubusercontent.com/webdeveloperhyper/ai-avatar/main/docs/images/candy-pink-v2.png" width="55" height="140"> | <img src="https://raw.githubusercontent.com/webdeveloperhyper/ai-avatar/main/docs/images/candy-pink-v3.png" width="62" height="140"> | <img src="https://raw.githubusercontent.com/webdeveloperhyper/ai-avatar/main/docs/images/candy-pink-v4.png" width="57" height="140"> | <img src="https://raw.githubusercontent.com/webdeveloperhyper/ai-avatar/main/docs/images/candy-pink-v5.png" width="55" height="140"> |

| v6 | v7 | v8 cat | v9 |
|---|---|---|---|
| <img src="https://raw.githubusercontent.com/webdeveloperhyper/ai-avatar/main/docs/images/candy-pink-v6.png" width="55" height="140"> | <img src="https://raw.githubusercontent.com/webdeveloperhyper/ai-avatar/main/docs/images/candy-pink-v7.png" width="54" height="140"> | <img src="https://raw.githubusercontent.com/webdeveloperhyper/ai-avatar/main/docs/images/candy-pink-v8-cat.png" width="61" height="140"> | <img src="https://raw.githubusercontent.com/webdeveloperhyper/ai-avatar/main/docs/images/candy-pink-v9.png" alt="Candy Pink v9" width="61" height="140"> |

**Candy Pink** ↑

👉 **[GitHubからCandy Pinkをダウンロード](https://github.com/webdeveloperhyper/ai-avatar/tree/main/avatars)**

v30では、VS CodeとChromeのメインアバターがNinja GirlからCandy Pink v9に変わります！

| 変更前：Ninja Girl | v30：Candy Pink v9 |
|---|---|
| <img src="https://raw.githubusercontent.com/webdeveloperhyper/ai-avatar/main/docs/images/ninja-girl.png" alt="Ninja Girl" width="54" height="140"> | <img src="https://raw.githubusercontent.com/webdeveloperhyper/ai-avatar/main/docs/images/candy-pink-v9.png" alt="Candy Pink v9" width="61" height="140"> |

Click for the YouTube demo v30↓

<a href="https://www.youtube.com/watch?v=V6gcdTfzyP4"><img src="https://img.youtube.com/vi/V6gcdTfzyP4/maxresdefault.jpg" alt="AI Avatar v30 メインアバターのイメチェン デモ" width="440" height="248"></a>

---

## アニメーション *(v2)*

5つのアニメーションボタンがあります。クリックで有効化 — 有効なボタンはハイライト表示されます。選択した状態は再起動後も保持されます。

| ボタン | 動作 |
|---|---|
| `Animation: Off` | アニメーションを再生しない |
| `Animation: Default` | 付属のサンプルポーズを再生 |
| `Animation: Random` | 付属ゾーンパターンからランダムにポーズを生成 *(v7)* |
| `Animation: Custom` | ファイルを選択し `.vrma` と `.json` ポーズファイルを再生 |
| `Animation: Custom Random` | カスタム `random-custom.json` を選択 — 独自ゾーンパターンからランダムにポーズを生成 *(v8)* |

**VRoid Projectの `.vrma` クリップを使う：**

VRMAアニメーションファイルはライセンスの都合上、拡張機能に含まれていません。公式VRoidプロジェクトから無料でダウンロードしてください：

👉 **[VRM Animation 7本パック by VRoid Project（無料）](https://booth.pm/ja/items/5512385)**

パックには7つのアニメーションが含まれます：全身表示、挨拶、ピースサイン、シュート、スピン、モデルポーズ、スクワット。

1. パックをダウンロードして解凍
2. **Animation** ボタンを `Animation: Custom` になるまでクリック
3. `.vrma` ファイルが入ったフォルダを選択
4. AIが返答するたびにランダムなアニメーションを再生

---

## アニメーションエディタ *(v4+)*

Click for the YouTube demo ↓

<a href="https://www.youtube.com/watch?v=igydSW2kMAI"><img src="https://img.youtube.com/vi/igydSW2kMAI/maxresdefault.jpg" alt="Animation Editor" width="440" height="248"></a>

**Edit Animation** をクリックするとVS Codeの専用タブとしてエディタが開きます：

**表示** *(v8)*
- **RIGHT / FRONT / LEFT** の3方向カメラを同期表示 — すべての角度を一画面で確認 *(v8)*
- **Image** ボタンで2×2レイアウトに切り替え（上段：FRONT＋参考画像、下段：RIGHT＋LEFT）— ポーズ参考用の画像を読み込み可能 *(v8)*

**ボーン編集**
- 全身の2カラムボーンリスト — 頭・首・脊椎・腕・手・脚、そして全**30指ボーン** *(v5)*
- **スライダー** または **度数入力** でボーンを回転 *(v5)*
- スライダー/入力にフォーカスすると、アバターに**ボーン弧トレイル**が表示 — 回転の視覚フィードバック *(v8)*
- 下部の**プリセットボタン**：ボディ＆アーム / 脚 / 指のゾーンパターンをワンタッチ適用 *(v8)*

**キーフレームとタイミング**
- **+ KF** で複数キーフレームを追加してアニメーションシーケンスを構築 *(v4)*
- 各キーフレームに **In**（フェードイン）・**Hold**・**Out**（フェードアウト、最終KFのみ）タイミング設定 *(v4)*
- **< >** でナビゲート、**− KF** で削除、**Play** でプレビュー *(v4)*

**表情**
- キーフレームごとに表情設定：**Default / Happy / Wink** *(v7)*

**アクション**
- **Load** — 別のJSONポーズファイルを選択して読み込み
- **Save** — JSONファイルに書き戻し、ランダムプールに追加
- **Reload** — ディスクからファイルを再読み込み、未保存の編集を破棄
- **JSON to VRMA** — キーフレームアニメーションを `.vrma` VRMアニメーションファイルとしてエクスポート *(v8)*
- **Exit** — エディタタブを閉じてサイドバーを再表示 *(v8)*

**ランダムエディタ** *(v8)*
- **Random Editor** をクリックしてゾーン分割パターンJSONエディタを開く
- デフォルトの `random-custom.json` を自動で読み込んで開始 — **Load Random** で別のJSONファイルに切り替え可能
- **ボディ＆アーム / 脚 / 指** ゾーンを切り替え — 関連ボーンのみ表示、無関係なボーンは非表示
- **< >** でパターンをナビゲート、**+** で追加、**−** で削除、名前を編集可能
- **Save** でJSONファイルに書き戻し、**Reload** でディスクから再読み込み
- **Exit Random** で通常エディタに戻る

---

## AIチャット *(v9)*

チャット入力欄がパネル下部に常時表示されます。メッセージを入力して **→** を押すと送信。アバターがアニメーションし、返答を吹き出しで表示します。

<img src="https://raw.githubusercontent.com/webdeveloperhyper/ai-avatar/main/docs/images/ai-chat.png" width="150" height="280">

入力欄横の **⚙** ボタンでチャット履歴・プロバイダー設定・システムプロンプトを開けます。

**プロバイダー**
- **Gemini** — クラウドAPI；[Google AI Studio](https://aistudio.google.com/) で無料のAPIキーを取得
- **Ollama** — ローカルで動作；APIキー不要；[ollama.com](https://ollama.com) からインストール

  インストール後、使用前に一度モデルをダウンロードしてください：
  ```
  ollama pull qwen2.5:3b
  ```

  > **注意：** 最初のメッセージは遅いですが正常です — Ollamaは起動時にモデルをディスクからRAMに読み込みます。同じセッション中の2回目以降はモデルがメモリに残るため、大幅に速くなります。
  >
  > **モデルの選び方：** 小さいモデル（例：`qwen2.5:1.5b`）は速いが回答がシンプル。大きいモデル（例：`qwen2.5:7b`）は遅いが精度が高く詳細な回答が得られます。⚙ 設定からモデルを変更できます。
  >
  > **ヒント：** 質問は短く簡潔にまとめると効果的です — ローカルモデルもGemini Flashも、シンプルなプロンプトに最も適しています。

  **Chrome限定：** OllamaはデフォルトでChrome拡張機能からのアクセスをブロックします。一度だけ設定が必要：
  1. Win+R → `sysdm.cpl` → 詳細設定 → 環境変数 → 新規
  2. 変数名：`OLLAMA_ORIGINS` / 値：`chrome-extension://YOUR_EXTENSION_ID` — `YOUR_EXTENSION_ID`を`chrome://extensions`で確認したAI AvatarのIDに置き換えます（デベロッパーモードをオンにすると表示）。すべてのWebサイトを許可する`*`は使わないでください。
  3. タスクトレイのOllamaを終了 → 再起動（PCの再起動は不要）

**設定**（⚙ボタン）
- Gemini / Ollamaトグルでプロバイダーを切り替え
- Gemini APIキーを入力（VS CodeではSecretStorage、Chromeでは拡張機能専用のIndexedDBに保存）。保存済みキーは自動入力せず、目のボタンで一時的に表示します。**Remove key**の後に**Save**を押すと保存済みキーを削除します。
- モデル名を設定（デフォルト：`gemini-3.1-flash-lite` / `qwen2.5:3b`）
- システムプロンプトを編集 — デフォルト：絵文字付き1文で励ます明るいコーディングコンパニオン

---

## 音声読み上げ（TTS） *(v11)*

3つのモードから1つを選択：

| ボタン | 動作 |
|---|---|
| `Speech: Off` | 無音 |
| `Speech: API` | Web Speech API — ブラウザ内蔵音声、オフライン動作可、VS Code・Chrome両対応 |
| `Speech: AI` | Gemini TTS — Gemini APIによる自然な音声（AIチャット設定のAPIキーを使用） |

2つのボイス設定：

| ボタン | ボイス |
|---|---|
| `Speech: Female` | Aoede — 明るく温かい |
| `Speech: Male` | Charon — 落ち着いてクール |

Speech:AIにはAIチャットと同じGemini APIキーが必要です。キーが未設定の場合は無音になります。

---

<a id="speechlocal-v13-v16-jp"></a>

## Speech:Local *(v13)* *(v16)*

オフラインTTS — APIキーもインターネット接続も不要。Speechラジオグループで **Speech:Local** を選択します。

言語に応じて2つのエンジンが動作します：

| 言語 | エンジン | 必要環境 |
|---|---|---|
| `Lang: EN` | **Kokoro** — ブラウザ内で完結する軽量英語ニューラルTTS | なし — モデルは初回使用時に自動ダウンロード（約85 MB） |
| `Lang: JP` | **VOICEVOX** — キャラクターボイス対応の高品質日本語TTS | **VOICEVOXを自分でダウンロード・インストール**（無料）して起動しておく必要があります |

**Kokoro** は初回使用時にモデルをダウンロード・キャッシュし、ウォームアップを行うことで初回レスポンスを高速化します。2回目以降は追加ダウンロード不要です。

**Kokoro Server *(v16)*：**

デフォルトのブラウザ内Kokoroはニューラルネットワークの推論をWebAssembly上で実行するため、ネイティブ実行と比べて大幅に遅く、メッセージごとに数秒かかります。**Kokoro Server** は同じモデルをローカルのPythonプロセスとしてネイティブのONNX Runtimeで実行するため、1メッセージあたり1秒未満で音声を生成できます。

必要なパッケージ（一度だけインストール）：
```
pip install kokoro-onnx soundfile fastapi uvicorn
```

**VS Code の使い方：**
1. ツールバーの **Kokoro Server: On** を選択 — 拡張機能がサーバーを自動起動；初回のみサーバーがモデルファイル（約300 MB）を `~/.cache/kokoro-onnx/` に別途ダウンロード
2. ステータスが準備完了になったら通常通り話しかける — サーバー起動中はSpeechラジオグループは無効になります

**Chrome の使い方：**
1. [kokoro_server.py](https://github.com/webdeveloperhyper/ai-avatar/blob/main/scripts/kokoro_server.py) をダウンロードして起動：
   ```
   python kokoro_server.py
   ```
2. `Model loaded. Server ready` と表示されるまで待つ
3. パネルの **Kokoro Server: On** を選択 — サーバー起動中はSpeechラジオグループは無効になります

**VOICEVOXのセットアップ（JP使用時に必須）：**
1. [voicevox.hiroshiba.jp](https://voicevox.hiroshiba.jp/) からVOICEVOXを無料ダウンロード（Windows / Mac / Linux対応）
2. インストールして起動 — ポート50021でローカルサーバーとして動作します
3. Lang: JPでSpeech:Localを使用する間はVOICEVOXを起動したままにしてください

JP+Local切り替え時にVOICEVOXが起動していない場合、パネルにステータスメッセージが表示されます。VOICEVOXを起動すれば次のメッセージから自動接続します。

音声の性別（Female / Male）は両エンジンに適用されます。

---

## コンテキスト吹き出し *(v11)* *(v16)*

吹き出しはメッセージを表示する前に優先度チェーンを確認します。高優先度の条件が先に発動し、各条件はセッション中1回のみ（時間帯は時間帯ごとに1回 *(v16)* 、再起動後も持続）：

| 優先度 | 条件 | 例 |
|---|---|---|
| 1 | 特別な日（祝日） | "Happy Halloween! 🎃" |
| 2 | 月次メッセージ *(v16)* | "あけましておめでとう！🎊" |
| 3 | セッション数マイルストーン | "今日10回目のリアクション！🎉" |
| 4 | 前回の反応からの間隔 | "おかえり！待ってたよ 💕" |
| 5 | セッションの長さ | "1時間も頑張ってるね！🔥" |
| 6 | 曜日 | "月曜日！一緒に頑張ろう！⚡" |
| 7 | 時間帯 *(時間帯ごとに1回 v16)* | "おはよう！☀️" |
| 8 | AI / 通常プール | 通常のリアクションメッセージ |

ENとJPはメッセージプールと特別な日リストが別々（西洋の祝日 vs 日本の祝日）。

---

## AIスタイル *(v11)*

3つのキャラクターモードから1つを選択：

| ボタン | トーン | 絵文字 |
|---|---|---|
| `AI Style: Cute` | 温かく、かわいく、励ます | 💕 ✨ |
| `AI Style: Energetic` | 熱狂的、ハイエネルギー、やる気を引き出す | 🔥 ⚡ |
| `AI Style: Cool` | 落ち着いて、自信を持って、シンプルに | ✓ 🎯 |

スタイルを切り替えると以下の両方が自動更新されます：
- **吹き出し**のAIプロンプト（短いリアクションセリフ）
- **チャット**のシステムプロンプト（チャット返答のトーン）

VS CodeとChrome両対応。

---

## ミリオネアモード *(v12)*

Click for the YouTube demo ↓

<a href="https://www.youtube.com/shorts/ACcrC_mWx_U"><img src="https://img.youtube.com/vi/ACcrC_mWx_U/maxresdefault.jpg" alt="AI Avatar v12 Demo" width="440" height="248"></a>

ツールバーの **Millionaire** ラジオボタンでモードを選択：

| オプション | 動作 |
|---|---|
| `Off` | 噴水なし（デフォルト） |
| `Coin` | リアクションのたびにアバターから3Dゴールドコインが噴き出す |
| `Diamond` | リアクションのたびにアバターから3Dピンクダイヤモンドが噴き出す |

**Millionaire: Sound** ボタンでバーストごとのチャイムサウンドをオン／オフできます。MillionaireがOffのときはサウンドボタンは無効になります。

ミリオネアモードがオンのとき、トップバーに **🪙 コインカウンター** が表示され、このセッションで噴き出したコインの合計数を確認できます。モードをオフにするとリセットされます。 *(v14)*

---

## ローラーコースターモード *(v14)*

Click for the YouTube demo ↓

<a href="https://www.youtube.com/shorts/iyecc2jEQcY"><img src="https://img.youtube.com/vi/iyecc2jEQcY/maxresdefault.jpg" alt="AI Avatar v14 Demo" width="440" height="248"></a>

ツールバーの **Roller Coaster** ラジオボタンでテーマを選択：

| オプション | 動作 |
|---|---|
| `Off` | ローラーコースターなし（デフォルト） |
| `Default` | アバターが緑の野原の3Dローラーコースターに乗る；チェイスカメラが後ろから追跡 |
| `Rainbow` | 星空の宇宙を走るレインボーカラーのトラック；ダーク背景にビネットオーバーレイ |
| `Water` | 上昇する透明な泡が漂う水中トラック；青いグラデーション背景と青いオーバーレイ |

アバターはスケートボード型カートに立ってループトラックを走ります。チェイスカメラが後ろから追跡するのでアバターを常に確認できます。

---

## 背景エフェクト *(v15)* *(v32)*

*[@RutenVeil](https://x.com/RutenVeil) が Default の背景エフェクトを制作しました。*

Click for the YouTube demo ↓

<a href="https://www.youtube.com/shorts/oe025rprCqM"><img src="https://img.youtube.com/vi/oe025rprCqM/maxresdefault.jpg" alt="AI Avatar v15 Demo" width="440" height="248"></a>

**ロードエフェクト**はアバターが最初に読み込まれるときに自動再生されます。ホログラムのスキャンラインが上から下に走り、SF宇宙背景の中からアバターが削り出されるように登場します。

初期設定では **Default** のみがオンで、リアクションのたびに次の5種類からランダムに背景が選ばれます。

| テーマ | スタイル |
|---|---|
| `Galaxy` | オーロラ・星雲・キラキラが輝く星空 |
| `Magic` | 足元と頭上に魔法陣が出現し、蝶・キラキラ・光のモヤが下から湧き上がる |
| `Cyber` | 電脳空間 — アメーバ状マスクが溶けて消え、ホログラムUIが浮かぶデジタル背景が現れる |
| `Comic` | コミック — 吹き出し・雷マーク・紙吹雪がポップコーン式に次々出現し、最後はアバターだけが残る |
| `Idol Stage` | ステージの幕が上から降りてきて開演；スポットライトが揺れ、サイリウムが振られ、ハートが飛び散る |

**Background Effect** では、小物が浮かぶ部屋も2つのグループから選べます。

- **Room 1** は Candy、Space、Rainbow、Steampunk、Cyberpunk、Underwater の6種類です。
- **Room 2** は Gold、Roller Coaster、Voxel、Cat、Muscle Brain、Jungle の6種類です。

リアクションのたびに、チェックしたグループから同じ確率で1つが選ばれます。3つのチェックをすべて外すと背景はオフになります。ローラーコースターモード中は背景エフェクトが非表示になります。

- **部屋のアニメーション** — **Default**、**Room 1**、**Room 2** のチェックボックスで背景グループを選べます。選択は保存され、部屋の登場演出や浮かぶ小物の動きがランダムに変わります。*(v32)*

---

## ネコモード *(v16)*

Click for the YouTube demo ↓

<a href="https://youtube.com/shorts/2KteUU287zA"><img src="https://img.youtube.com/vi/2KteUU287zA/maxresdefault.jpg" alt="AI Avatar Cat Mode Demo" width="440" height="248"></a>

ツールバーの **Cat Mode** ボタンでネコモードのオン/オフを切り替えられます。

ネコモードがオンのとき、すべての吹き出しメッセージがネコ風になります。英語メッセージは `Meow!` または `Purrr!` で始まり、日本語メッセージは `にゃ` で終わります。吹き出しにはネコ文体がそのまま表示されます。

**Cat Sound** — Cat Modeの横にもう一つボタンが表示されます。Cat Soundがオンのとき、TTSメッセージの前にランダムなにゃー声が再生されます。音が先に鳴り、その後TTSがメッセージを読み上げます（TTSでは `Meow!`/`Purrr!` の部分は読まれず、意味のある内容だけが読み上げられます）。

---

## AI Officeモード *(v17)*

Click for the YouTube demo ↓

<a href="https://youtube.com/shorts/tjyLC4YIhXE"><img src="https://img.youtube.com/vi/tjyLC4YIhXE/mqdefault.jpg" alt="AI Avatar AI Office Mode Demo" width="440" height="248"></a>

2体の3Dアバター — **ボス** と **サブ** — がパネルに登場して巡回します。立ち止まって向き合い、吹き出しとTTSで会話します。AIのリアクションのたびに、ボスがサブを呼び出して状況を報告します。

- ボスとサブは歩行アニメーション・アイドル発言付きのフルVRMアバター
- 各アバターの上に吹き出しが表示され、TTSで読み上げられる
- AI Office起動中はミリオネアモードとローラーコースターモードが自動的に無効化される

**AI Office** — AI Officeモードのオン/オフを切り替える

**Change Boss** — ボスのVRMアバターを変更する

**Cat Boss** — CatbotをボスのVRMアバターとして使用する

---

<a id="catbot-v17-jp"></a>

## Catbot *(v17)*

[Catbot](https://github.com/AnnaVi11arrea1/catbot)はどのデバイスからでも話しかけられる銀河系ロボット猫 — そしてすべてのAIモデルを切り替えたり組み合わせたりできるハーネスです。DEVコミュニティの友人Annaが制作しました。機能の詳細とセットアップ方法は[Catbot README](https://github.com/AnnaVi11arrea1/catbot)をご覧ください。

**No Catbot / Catbot Only / With Catbot** — Catbotアバターの表示方法を選択するラジオグループ：非表示、単独表示、またはメインアバターと並べて表示

**Launch Catbot** — catbotフォルダでサーバーを起動し、`http://localhost:8800` をブラウザで開く *（Chrome：クリック前にサーバーを手動で起動してください）*

**Set Catbot** *（VS Code限定）* — catbotフォルダのパスを設定するフォルダピッカーを開く *（Chrome：ボタンは無効化）*

**Catbot avatar** — Catbotコラボレーターがパネルにライブ3DのVRMアバターとして登場 *(v17)*

---

## Kaleidoscopeエフェクト *(v18)*

Click for the YouTube demo ↓

<a href="https://youtube.com/shorts/KBcl5JZrwcQ"><img src="https://img.youtube.com/vi/KBcl5JZrwcQ/maxresdefault.jpg" alt="AI Avatar Kaleidoscope Mode Demo" width="440" height="248"></a>

ツールバーの **Kaleidoscope** ボタンをクリックすると、背景がアバターの後ろにアニメーション表示されるライブ調整可能な万華鏡シェーダーに切り替わります。

| 操作 | 内容 | 範囲 |
|---|---|---|
| **Kaleidoscope: On / Off** | エフェクトのオン・オフを切り替え | ボタン |
| **Warmth** | カラーパレットを暖色寄り・寒色寄りに調整 | スライダー 0〜1（初期値 0.5） |
| **Vivid** | 色の彩度を調整 | スライダー 0〜1（初期値 0.6） |
| **Sides** | 中心を囲む鏡面セグメントの数 | スライダー 3〜16（初期値 6） |
| **Rings** | パターンの同心円の数 | スライダー 1〜30（初期値 10） |
| **Symmetry** | パターンを左右対称にするか、自由な形状にするか | チェックボックス（初期状態オン） |
| **Center** | パターンの中心位置をずらす | スライダー 0〜1（初期値 0） |
| **Zoom** | パターンの拡大・縮小 | スライダー 0.3〜3（初期値 1） |
| **Speed** | パターンのアニメーション速度 | スライダー 0.1〜3（初期値 1） |

どの操作も、エフェクトがオンの間はシェーダーに即座に反映されます。

---

<a id="piper-tts-v18-jp"></a>

## Piper TTS *(v18)*

[Piper](https://github.com/rhasspy/piper)によるオフライン英語TTS — Python不要のネイティブニューラルTTSエンジンで、WebAssembly版のKokoroより高速です。Speechラジオグループで **Speech: EN Piper** を選択して使用します。*（VS Code限定 — PiperはExtension Hostが起動するネイティブプロセスとして動作するため、Chromeのサンドボックスでは利用できません。Chromeではグレーアウト表示されます）*

初回オンにするとPiperのバイナリとデフォルトのボイスモデル（数百MB程度）が自動的にダウンロードされます — 手動セットアップは不要です。自分のバイナリ・ボイスを使いたい場合は、設定の `vroidCompanion.piperFolder` に `piper/piper.exe` と `.onnx` ボイスモデルが入ったフォルダのパスを指定してください。設定をクリアすると自動ダウンロードに戻ります。

Piperは現在の **Gender** 設定に応じて自動的にボイスを選択し、[AI Officeモード](#ai-officeモード-v17)でボスアバターとして話す際は専用のボスボイスを使用します：

| 設定 | ボイス |
|---|---|
| `Gender: Female` | Amy |
| `Gender: Male` | Ryan |
| `Gender: Female` *（ボス）* | hfc_female |
| `Gender: Male` *（ボス）* | Norman |

---

<a id="voxel-avatar-v19-v20-v21-v22-v23-v26-v32-jp"></a>

## Voxel Avatar *(v19)* *(v20)* *(v21)* *(v22)* *(v23)* *(v26)* *(v32)*

Click for the YouTube demo v32↓

<a href="https://youtube.com/shorts/NQW1ei2yepM"><img src="https://img.youtube.com/vi/NQW1ei2yepM/maxresdefault.jpg" alt="AI Avatar Voxel Avatar Mode v32 Demo" width="440" height="248"></a>

v26↓

<a href="https://youtube.com/shorts/91f_F8jbG-c"><img src="https://img.youtube.com/vi/91f_F8jbG-c/maxresdefault.jpg" alt="AI Avatar Voxel Avatar Mode v26 Demo" width="440" height="248"></a>

v22↓

<a href="https://youtube.com/shorts/Hm1q03RXCwg"><img src="https://img.youtube.com/vi/Hm1q03RXCwg/maxresdefault.jpg" alt="AI Avatar Voxel Avatar Mode v22 Demo" width="440" height="248"></a>

v21↓

<a href="https://youtube.com/shorts/iRlw3OASnWI"><img src="https://img.youtube.com/vi/iRlw3OASnWI/maxresdefault.jpg" alt="AI Avatar Voxel Avatar Mode v21 Demo" width="440" height="248"></a>

v20↓

<a href="https://youtube.com/shorts/8LUaYPmRIYk"><img src="https://img.youtube.com/vi/8LUaYPmRIYk/maxresdefault.jpg" alt="AI Avatar Voxel Avatar Mode v20 Demo" width="440" height="248"></a>

v19 ↓

<a href="https://youtube.com/shorts/RnIMtYAWeVQ"><img src="https://img.youtube.com/vi/RnIMtYAWeVQ/maxresdefault.jpg" alt="AI Avatar Voxel Avatar Mode v19 Demo" width="440" height="248"></a>

**Voxel Avatar** ツールバーボタンをクリックすると、パネルが小さなMinecraft風ミニゲームに切り替わります — アバターがブロックの世界を歩き回り、地形を整地し、花を植えます。

### モードとファイル

| 操作 | 内容 | Ver |
|---|---|---|
| **Voxel Avatar: On / Off** | ミニゲームのオン・オフを切り替え；現在読み込んでいるアバターをそのまま流用（再読み込みなし） | v19 |
| **Auto: On / Off** | アバターが自動で歩き回り庭造りをします；クリック、またはClaude Codeの応答完了で1ステップ実行（石を平らにする・穴を埋める・花を植える）；Voxel Avatarをオンにするたびデフォルトでオン | v19 |
| **Undo** | 庭またはレールの最後の編集を元に戻す（Autoの操作も含めて最大20手）；Loadすると履歴はクリアされます | v22 |
| **Save / Load** | 現在のワールドをファイルに保存、またはファイルから読み込み（現在配置されているものを上書き） | v19 |
| **❓ Help** | 下記の操作一覧をパネル内チートシートとして表示 — 幅が広がりスクロール可能に、右上に閉じるボタン | v19 / v22 |
| **カウンター** | 🌸 花の本数 · 🍄 キノコ · 🦋 ちょうちょ · 🐝 ハチ · 🐦 トリ · 🐱 ネコ · 🐶 イヌ · 🐹 ハムスター · 🪙 すべてのCoin Treeから今までに落ちたコインの合計（画面上の現在の数ではなく累計） | v19〜v23 |

### 移動と設置

| 操作 | 内容 | Ver |
|---|---|---|
| **W A S D / 矢印キー** | アバターを移動；**Shift** で高速移動 | v19 |
| **左ドラッグ** | カメラを回転 | v19 |
| **右ドラッグ** | カメラをパン（アバターが動くと再センタリング） | v19 |
| **マウスホイール** | ズームイン・アウト | v19 |
| **左クリック** | 選択中のブロックを設置 | v19 |
| **右クリック** | ブロックを破壊 | v19 |
| **Block: Grass / Dirt / Stone** | 左クリックで置くブロックを選択 | v19 |
| **Flower: Pink / Red / Purple** | 地面レベルの草ブロックの上にのみ植えられます | v19 |
| **Flower: Sunflower / Tulip** | 形の異なる2種類の花：幅広い黒い中心を持つ背の高いヒマワリと、カップ型のチューリップ；Autoモードでも植えられます | v20 |
| **Flower: Coin Tree** | 花と同じように地上の草の上に植える；3つの枝それぞれがコインを育て、ぶら下げ、落として、また育てる、を永遠に繰り返す | v21 |
| **Mushroom** | 草の上に1〜3本のキノコをまとめて植え、専用カウンターで数えます | v23 |

### 生きもの

| 操作 | 内容 | Ver |
|---|---|---|
| **Butterfly** | ひらひら飛び回り、花を訪れ、ときどき花に止まるちょうちょを追加（最大25匹） | v20 |
| **Bee** | 素早く羽ばたき、花を訪れて長めに留まるハチを追加（最大25匹） | v22 |
| **Bird** | 空を飛び、草の上に降りてぴょんぴょん跳ねる、大きさがランダムなトリを追加 — 花が咲いているマスにも降りて花の中にたたずみます；土・石・Coin Treeの上には降りません（最大10羽） | v22 |
| **Cat** | 庭を歩き回り、ときどき伸びをするピンクのネコを追加（最大10匹） | v21 / v22 |
| **Dog** | 庭を散歩し、近くの花の匂いを嗅ぎ、まばたきをして、しっぽを振るイヌを追加（最大10匹） | v22 |
| **Hamster** | 走り回り、植物の匂いを嗅ぎ、立ち上がるハムスターを追加（最大10匹） | v23 |

数はいずれもワールドと一緒に保存されます。

### コースター

| 操作 | 内容 | Ver |
|---|---|---|
| **Start Rail** | 地面のブロックをクリックしてそこからレールを敷き始める；設置済みのレールを右クリックすると最後のポイントを取り消せる | v21 |
| **Extend: Straight / Left / Right / Up / Down** | レールを現在の終点から1ブロック分延長 — まっすぐ、左右に45°カーブ（2回押すと90°）、または半ブロックの上り・下り | v21 |
| **Extend: ↖ ↗ ↙ ↘** | D-padの斜め4方向は、カーブと上り下りを1回の延長でまとめて行います（2回押す必要がありません） | v21 |
| **Delete** | 最後に置いたレールのポイントを削除（3Dビューでそのポイントを右クリックするのと同じ） | v21 |
| **Ride** | 作ったレールに沿ってアバターが走行（レールを3つ以上置く必要あり）；もう一度クリック（ボタンは「Stop」に変わる）で降りる；走行中も庭は止まらず、ちょうちょ・ハチ・トリ・ネコ・イヌ・Coin Treeは動き続ける | v21 |

### 庭で起きること

ボタンを押さなくても自然に起きることです。

**冬** — 庭が表示されている間、通常の天気20分と冬10分を繰り返します。冬はときどき雪が降り、地面・木・キノコ・花びらが元の色を残しながら徐々に雪化粧します。季節の進行状況は保存されます。*(v26)*

- **昼と夜** — 昼は5〜8分、夜は1〜2分続き、夕暮れと夜明けはそれぞれ10秒かけて移り変わります。昼夜の進行状況は保存されます。*(v32)*
- **夜空** — 満月や三日月、星、時折見られる流星群が夜空を彩ります。冬の晴れた夜にはオーロラが現れることがあり、暗くなるとキノコが光ります。*(v32)*
- **眠る動物たち** — 夜になるとネコ、イヌ、ハムスター、トリが休み、眠っている動物の上に「Zzz」が浮かぶことがあります。ハチとちょうちょは夜や降雪中に花や地面で休み、明るくなって雪もやむと再び飛びます。*(v32)*

**雲と空** — 庭の上を漂う雲と、空のグラデーションを追加。*(v23)*

**天気** — ときどき雨が降ります（およそ3〜6分ごとに30〜60秒間）。空が暗くなり、ちょうちょとトリは雨がやむまで隠れます。昼間は雨上がりに虹が出ます。*(v20)* *(v22)* *(v32)*

- **雷雨** — 雨が降っているとき、稲光に続いて雷鳴が聞こえることがあります。*(v32)*

**吹き出し** — Autoモードの吹き出しと読み上げが手動操作でも表示されます：ブロックの設置・破壊、花の植え付け、生きものの追加、天気の変化 *(v20)*

**花のかたまり** — 一度植えると1〜3本の花がまとめて生えます（ヒマワリは1〜2本）；間隔・大きさ・高さ・花の向きはそれぞれランダム；🌸カウンターは花の本数を数え、Saveでその配置も保存されます *(v22)*

**揺れ** — 花とCoin Treeが根元を固定したまま風に揺れます（小さい花ほど大きく動きます）；枝にぶら下がったコインも枝の揺れに合わせて動きます *(v22)*

**設置プレビュー** — 庭にマウスを乗せると、ブロック・花・Coin Treeがどこに置かれるかを表示：緑なら設置可能、赤なら不可；レールの **Extend** ボタンに乗せると次の一手をプレビューします *(v22)*

**金色の光** — ブロックの設置・破壊・植え付けが成功すると、そのブロックが0.5秒だけ金色に光ります；Autoの操作でも光るので、今何をしたのかが一目で分かります *(v22)*

**賢くなったAuto** — 5〜10ブロック先を目標に歩き、障害物を避けて回り込み、どこへ向かうかを宣言し、たどり着けない目標は一時的にスキップします；整地と植え付けの両方ができるときは整地70%・植え付け30%で選びます *(v22)*

<a id="jev-reactions-v23-jp"></a>

## Jev Reactions *(v23)*

Click for the YouTube demo↓

<a href="https://youtube.com/shorts/5gn6hlxRUWY"><img src="https://img.youtube.com/vi/5gn6hlxRUWY/maxresdefault.jpg" alt="AI Avatar Voxel Avatar Mode v23 Demo" width="440" height="248"></a>

JevがClaude/Codexへの新しいリクエストの感情を判定し、アバターが反応します。VS Code限定。

- **Jev API Key** — Settingsでキーを保存。目のボタンで最大15秒間表示し、**Remove key**で保存済みキーを削除します。*(v23)*
- **Jev: On/Off** — 感情による反応を切り替えます。再起動後はOffです。*(v23)*

ポジティブならハート・星・炎、ネガティブなら割れたハート・涙からランダムに表示。中立の場合は感情による反応をせず、AIの返答は判定しません。*(v23)*

<a id="dev-log-v23-jp"></a>

## Dev Log *(v23)*

Claude/Codexへのリクエストを数え、Jevでカテゴリ分けします。完了した作業数ではありません。メッセージ本文は保存せず、件数とカテゴリをローカルに保存します。VS Code限定。

| 操作 | 内容 |
|---|---|
| **Dev Log** | ログのタブを開きます |
| **Record: On/Off** | アバターの反応とは別に新しいリクエストの記録を切り替えます。再起動後はOffです |
| **Period: Day / Week / All** | 日別・月曜〜日曜の週別・全期間の集計を表示します |
| **Tool: All / Claude / Codex** | ツール別に絞り込みます |
| **History** | 行を選ぶと、その期間のカテゴリを表示します |
| **Previous / Next** | 記録のある7日分・7週分ずつ切り替えます |
| **Refresh** | 保存済みの件数を再読み込みします |
| **Clear history** | このウィンドウの記録を停止し、確認後に保存済みの件数を削除します |
| **Help** | 操作とカテゴリの説明を表示します |

<a id="muscle-brain-v24-v25-jp"></a>

## Muscle Brain *(v24)* *(v25)*

Muscle Brainは、脳を刺激する究極のワーキングメモリトレーニングゲームです。N-back型の記憶トレーニングから着想を得て、数字やアルファベットの並びを覚え、操作し、思い出すことに挑戦します。

ハードなトレーニングも怖がる必要はありません。みんなのヒーロー、Mr. Brainがゲームを通してあなたを応援し、ピンチを救ってくれます！

ワーキングメモリは、情報を頭にとどめながら次のようなことに取り組むときに役立ちます。

- 複雑な課題に取り組む
- 複数の手順を把握し、集中する
- 問題や解決方法を考える

**Settings → Muscle Brain**から、VS Codeでは専用のエディタータブ、Chromeでは別のブラウザータブで遊べます。

### 2D *(v24)*

最初の数字や文字の並びを2秒間で覚え、シフトして新しい文字を追加します。必要な桁数を入力すると自動で回答が送信されます。例：`4259 → +5 → 2595`。

| 操作 | 内容 |
|---|---|
| **桁数** | 覚える長さを4〜8桁から選択 |
| **シフト方向** | 左または右にシフト |
| **シフト数** | 毎回入れ替える文字数を1・2・3から選択 |
| **モード** | 数字とアルファベットを切り替え |
| **リズム** | 青いタイミングバーの間だけ入力を受け付ける |
| **サウンド** | 音声フィードバックをオン・オフ |
| **言語** | 表示と音声フィードバックを英語・日本語で切り替え |
| **ゲーム開始** | スコアを記録するゲームを開始 |
| **練習モード** | 入力中に答えを表示 |
| **遊び方** | ルールと例を確認 |
| **履歴** | 保存したベストスコアを表示・並べ替え |
| **履歴を削除** | 保存したスコアと継続日数を削除 |
| **設定を削除** | 2Dのゲーム設定を初期化。共有する言語・サウンド、スコア、継続日数は保持 |

**記録と演出** — ベストスコア、メダル、継続日数に加え、紙吹雪やアニメーションでプレイを盛り上げます。*(v24)*

### 3D *(v25)*

Click for the YouTube demo ↓

<a href="https://www.youtube.com/watch?v=Fmc6esopt4k"><img src="https://img.youtube.com/vi/Fmc6esopt4k/maxresdefault.jpg" alt="AI Avatar v25 Demo 1" width="440" height="248"></a>

タイトル下の**3D**を選ぶと、同じMuscle Brainタブで数字やブロックを使ったトレーニングができます。言語とサウンドは2Dと共有し、その他の設定・スコア履歴・継続日数は別に保存します。*(v25)*

| 操作 | 内容 |
|---|---|
| **モード** | 数字またはブロックを選択 |
| **シフト** | 数字モードで左または右を選択 |
| **ブロック数** | ブロックモードで1・2・3個から選択 |
| **操作** | ブロックモードでシフトまたは回転を選択 |
| **サウンド** | 音声フィードバックをオン・オフ |
| **言語** | 表示と音声フィードバックを英語・日本語で切り替え |
| **ゲーム開始** | 最初の立体を覚えるところから開始 |
| **次へ** | 最初の記憶後に開始。正解後は1秒で自動で進みます |
| **回答** | 途中の入力は修正・削除可能。最後の数字やブロックで自動回答 |
| **戻る** | 設定画面へ。不正解の結果は押すまで表示します |
| **遊び方** | 選択中のモードのルールを確認 |
| **履歴** | 設定の組み合わせごとのベストスコアを表示・並べ替え |
| **履歴を削除** | 3Dのスコアと継続日数を削除 |
| **設定を削除** | 3Dのゲーム設定を初期化。共有する言語・サウンド、スコア、継続日数は保持 |

- **数字** — **2×2×2**の立体にある8個の数字を覚えます。新しい4個の数字が**5秒間**表示されます。左右に1マス動かし、端から出る4個を消して反対側に新しい数字を入れます。数字は端で折り返しません。移動後の8個を2つの層に入力します。*(v25)*
- **ブロック** — **3×3×3**の空間にある1〜3個のブロックを覚えます。頭の中で1マス移動させるか、指定された軸を中心に90°回転させます。シフトで端を越えると反対側に戻ります。正面から見た**Y1：手前、Y2：中央、Y3：奥**の3層で回答します。*(v25)*
- **3D表示** — ドラッグで視点を変更できます。軸はBlenderと同じで、**+Xは右、+Yは奥、+Zは上**です。*(v25)*
- **結果と記録** — 正解で1点獲得し、1秒後に次へ進みます。新記録ではMr. Brainが回転し、金色の紙吹雪か脳の絵文字がランダムに出ます。通常の正解ではカラフルな紙吹雪が出ます。不正解は「戻る」を押すまで表示し、ブロックでは正しい位置を緑、誤った選択を赤で示し、数字では正しい数字を示します。ベストスコア、メダル、継続日数の節目で進歩を確認できます。*(v25)*

<a id="avatar-run-v25-v29-jp"></a>

## Avatar Run *(v25)* *(v29)*

Click for the YouTube demo v29↓

<a href="https://www.youtube.com/watch?v=pos9qaynfuY"><img src="https://img.youtube.com/vi/pos9qaynfuY/maxresdefault.jpg" alt="AI Avatar v29 Demo" width="440" height="248"></a>

v25↓

<a href="https://www.youtube.com/watch?v=XFJPhHryzYg"><img src="https://img.youtube.com/vi/XFJPhHryzYg/maxresdefault.jpg" alt="AI Avatar v25 Demo 2" width="440" height="248"></a>

Avatar Runは球体を傾けて遊ぶ3Dコースゲームです。ミニアバターで開始し、AvatarをOffにするとビー玉に切り替えられます。透明な球体の中に長く曲がりくねったコースがあり、球体ごと傾けて回して、落ちないようにアバターやビー玉をStartからGoalへ導きます。コースは毎回新しく生成され、球体は透けているので、次にコースがどこへ続くかいつでも見えます。

**Settings → Avatar Run**から、VS Codeでは専用のエディタータブ、Chromeでは別のブラウザータブで遊べます。

| 操作 | 内容 | Ver |
|---|---|---|
| **Drag / WASD / ↑ ↓ ← →** | 球体を傾ける | v25 |
| **Q / E** | 球体を反時計回り／時計回りに回す | v25 |
| **Scroll** | ズームイン・ズームアウト | v25 |
| **Start rolling** | ゲームを開始 | v25 |
| **Pause / Resume** | 一時停止・再開（**Esc**でも可） | v25 |
| **Restart** | 同じコースをStartからやり直す | v25 |
| **New Track** | 新しいコースを生成 | v25 |
| **Reset Zoom** | カメラのズームを初期状態に戻す | v25 |
| **Mode: Normal / Rainbow / Snow** | 進行状況を保ったまま見た目を切り替え。開くたびにRainbowで開始 | v25 / v29 |
| **Avatar: Off / On** | ビー玉と選択中のミニアバターを切り替え。初期状態はOn。操作と物理挙動は同じで、ミニアバターのスカート・髪の揺れは無効 | v25 |
| **Counters** | ⏱️ タイム · 💥 落下回数 · 🚩 チェックポイント · 📈 コースの進行度 | v25 |

### コースで起きること

ゲーム内の機能：

- **トラップ** — 横向きコンベアや左右に揺れる足場など、10種類から5種類をランダムに選びます。最初の区間は安全で、チェックポイント1以降の各区間（最後の紫の区間を含む）に1つずつ配置します。中央の穴に落ちても最後のチェックポイントへ戻ります。Restartでは配置を保ち、New Trackで選び直します。開発用の`MARBLE_DEV`が有効なら、Test A / Test Bを押して全10種類を順番に試せます。
- **チェックポイント** — コースに5か所。落ちても最後に到達したチェックポイントへ、水平で安全な状態で戻ります *(v25)*
- **進行の案内** — 開始・落下・再開・ゴールのメッセージを球体の上に表示。開始時と再開時にはビー玉の周囲が光り、通過したチェックポイントの線はコースと同じ色になります。
- **ゴール演出** — 残った虹色の球が赤から紫の順に素早く弾け、大きな立体の粒が3秒かけて広がりながら消えます。
- **Normal / Rainbow** — Normalは白背景と黄色のコース。Rainbowは黒背景と赤から紫へ滑らかに変わるコースで、ランダムに浮かぶ大小の色付きの球に触れると弾けます。RestartまたはNew Trackで球が復活し、ビー玉の動きには影響しません。 *(v25)*
- **Snow** — 氷のような青いコースに白い雪の結晶が降り続け、ドラッグすると舞います。雪はゲームの動きに影響しません。*(v29)*
- **ビー玉の見やすさ** — ビー玉を隠すコースが透けて見えます。中央の穴は左右どちらからも通過でき、穴に落ちるとチェックポイントへ戻ります *(v25)*
- **XYZガイド** — Blender風の軸ガイドで上方向を表示。重力は−Z方向にかかります *(v25)*

<a id="ai-avatar-security-v27-v28-jp"></a>

## AI Avatar Security *(v27)* *(v28)*

Click for the YouTube demo↓

<a href="https://youtube.com/shorts/T6rMH6Q3OcY"><img src="https://img.youtube.com/vi/T6rMH6Q3OcY/maxresdefault.jpg" alt="AI Avatar Security v28 Demo" width="440" height="248"></a>

<a href="https://youtube.com/shorts/I2uPQeGdz14"><img src="https://img.youtube.com/vi/I2uPQeGdz14/maxresdefault.jpg" alt="AI Avatar Security v27 Demo" width="440" height="248"></a>

> 本機能は、セキュリティの専門家ではない開発者が学習目的で作成した試験機能です。出力は参考情報であり、正確性や安全性を保証しません。出力およびその利用について、作者は責任を負いません。詳しくは末尾の免責事項をご確認ください。

**Muscle Brain**の隣の**Security**から、不正アクセスと機密データ漏えいの防止を支援する機能を開きます。ツール検査とAIレビューは別の操作です。AIレビュー・修正プロンプトとアバターリアクションはVS CodeとChromeの両方で使えます。**ヘルプ**で準備方法・操作・参考資料・検査範囲を確認し、**Lang: EN/JP**で言語を切り替えられます。

- **VS Codeで検査** — 信頼済みのローカルプロジェクトを開き、**依存関係を検査**でnpm auditを実行します（npmとロックファイルが必要）。シークレット検査はBetterleaks 1.9.xをダウンロード・展開し、**Betterleaksを選択**で指定してから**シークレットを検査**を押します。*(v27)*
- **Chromeで検査** — Git BashまたはPowerShellを選び、Betterleaksでは先に実行ファイルのパスを保存します。**コマンドをコピー**して対象プロジェクトで実行し、**ファイルを選択** → **レポートを確認**で作成されたJSON（2 MBまで）を読み込みます。Chrome自体はツールを実行しません。*(v27)* 除外を適用してからコマンドをコピーしてください。検査したいプロジェクトのフォルダーで実行し、新しく作成されたJSONレポートを選びます。*(v28)*
- **AIレビュー** — カテゴリーとカード、**スキャンのみ**または**スキャン＋テスト計画**を選び、**AIレビューを準備** → **プロンプトをコピー**を押します。対象プロジェクトのClaude CodeやCodexに貼り付けてください。テスト計画は正常系と拒否系の準備・操作・期待する結果を説明し、テストコードの作成や実行は行いません。*(v27)*
- **修正プロンプト** — 報告を選ぶとプロンプトが自動更新されます。プレビューを確認して**プロンプトをコピー**を押してください。ファイルの変更前に承認を求める指示を含みます。*(v27)*

- **Securityニュース** — **更新を確認**でCISとNCSCの英語の記事タイトルを取得し、リンクから原文を開けます。CISは主にソフトウェアの脆弱性、NCSCは幅広いセキュリティ情報を扱います。*(v28)*
- **シークレット検査の除外** — プロジェクト内の相対フォルダー名を1行に1つ入力し、検査やコマンドのコピー前に**除外を適用**を押します。例：`cache/`、`tests/browser/output/`。既存のレポートは変わりません。*(v28)*

**自動リアクション** — 通常アバターモードでは、報告があると悲しい表情とかわいいウイルス・毒ガス、報告がないと笑顔とハートを表示します。失敗・中止では結果アニメーションを表示せず、ハート数も変更しません。*(v27)* 報告がない場合は、黄色いきらきらも表示します。*(v28)*

**プライバシーと制限** — npm auditは依存関係の情報を設定済みレジストリへ送信します。Betterleaksは認証情報の有効性確認を無効にしてローカル実行します。除外対象や検査制限はヘルプで確認してください。Chromeのレポートはタブ内で処理し、アップロードしません。プロンプトの準備だけではAIレビューや修正は実行されず、クラウドAIが読むコードは提供元へ送信される場合があります。結果と修正プロンプトには秘密の値を含めません。報告がなくても、プロジェクト全体の安全性を証明するものではありません。

**ご利用上の注意・免責事項**

> 出力およびその利用について、作者は責任を負いません。この注意書きは、AI Avatar内で任意に使えるSecurity機能と、その検査結果、プロンプト、AIのレビュー、修正案に適用されます。
>
> 本機能は、セキュリティの専門家ではない開発者が学習目的で作成した試験機能です。出力は参考情報です。本機能と出力は現状のまま提供し、正確性、完全性、最新性、利用目的への適合性、安全性を保証しません。
>
> 実際には問題がないのに問題と判断する場合や、本当の問題を見落とす場合があります。報告がなくても安全性が証明されたわけではありません。専門家によるセキュリティレビューに代わるものではありません。
>
> 自身が所有するか、確認の許可を得たプロジェクトだけに使ってください。結果や修正案はご自身で確認し、変更を行う前にバックアップを取ってください。本機能や出力に基づく判断・変更、データ消失、その他の損失・損害について、作者は責任を負いません。

<a id="flashcards-v31-jp"></a>

## Flashcards *(v31)*

単語と意味を、復習スケジュールとアバターの応援で覚えられます。VS CodeまたはChromeで、**Security**の右にある**Flashcards**をクリックします。

**AnkiConnect**で接続すると、いつものAnkiデッキをFlashcardsで復習できます。カードの意味を表示すると、アバターのアニメーションとテーマ付きの学習ルーム背景を楽しめます。復習の評価はAnkiに直接保存されます。[Ankiの接続方法](#ankiで復習する)

YouTubeでデモを見る ↓

<a href="https://www.youtube.com/watch?v=TgBv8vM8Cvg"><img src="https://img.youtube.com/vi/TgBv8vM8Cvg/maxresdefault.jpg" alt="AI Avatar Flashcards v31 デモ動画" width="440" height="248"></a>

Chromeでは既存のFlashcardsタブを再利用します。反応を見るには、通常のアバターモードでサイドバーを開いておきます。デッキと進み具合はVS Codeとは別に保存されます。

### 上部の操作

| 操作 | 内容 |
|---|---|
| **Study** | 選んだデッキの単語を復習します。 |
| **Manage** | 単語の追加・編集をします。 |
| **Source（ソース）** | Local（ローカル）またはAnkiを選びます。Ankiを選んだら、横にある「接続」を押します。 |
| **Deck** | デッキを選びます。 |
| **New deck** | Manageでデッキを作ります。 |
| **Rename** | Manageでデッキの名前を変えます。 |
| **Delete deck** | Manageで確認後、デッキと中のカードを削除します。 |
| **Refresh** | 復習リストを読み直します。 |
| **Lang: EN / JP** | Flashcardsの画面とヘルプを英語・日本語で切り替えます。カードの内容は入力した言語で表示されます。 |
| **Help** | 使い方とショートカットを開きます。 |

### 復習

意味を思い出してから、答えを表示します。

| 操作 | 内容 |
|---|---|
| **Show Meaning** | 意味を表示します。Enter／Returnでも操作できます。 |
| **Again** | 今回の復習中にもう一度出します。キー：1。 |
| **Hard** | 短めの間隔で復習します。キー：2。 |
| **Good** | 通常の間隔で復習します。キー：3。 |
| **Easy** | 長めの間隔で復習します。キー：4。 |

ボタンには次の復習までの間隔が表示されます。**d**は日数です。**Due / New / Left**は、復習待ち・未学習・今回の残り枚数です。長い文章はカード内だけでスクロールでき、操作ボタンは表示されたままです。

### 単語の管理

| 操作 | 内容 |
|---|---|
| **Add card** | 単語と意味を保存します。 |
| **Edit** | カードと次の復習日を編集し、**Save changes**で保存します。日付は手入力またはカレンダーで指定でき、**New / not scheduled**で復習の進み具合をリセットできます。 |
| **Delete** | カードを削除します。 |
| **Undo deletion** | 最後に削除したカードを戻します。 |
| **Search** | 単語や意味を検索します。 |
| **Import CSV** | UTF-8のCSVを確認します。上限は5 MBです。 |
| **Export CSV** | 検索で隠れているカードも含め、選んだデッキの全カードと復習の進み具合を保存します。 |
| **Import cards** | 確認したカードを取り込みます。 |
| **Cancel** | 取り込みを取り消します。 |

CSVの見出しは`word,meaning`にします。書き出すCSVは`word,meaning,step,due`で、復習の進み具合も保存します。日付は`YYYY-MM-DD`形式です。バックアップは空のデッキに取り込んで復元します。不正な行と完全に重複するカードは取り込みません。

### Ankiで復習する

Sourceで**Anki**を選び、**Connect**を押します。Anki DesktopのTools → Add-ons → Get Add-onsに`2055492159`を入力して**AnkiConnect**を入れ、Ankiを再起動してください。この接続には`127.0.0.1:8765`のAnkiConnect **API v1**が必要です。Ankiに許可の確認が出たら許可します。APIキーを設定している場合は接続画面で入力します。VS Codeでは **Remember API key on this device** を選ぶと、キーをSecretStorageに保存できます。次回は入力欄を空欄のまま接続できます。削除するには **Forget saved key** を選びます。Chromeでも同じオプションで拡張機能専用のIndexedDBに保存できます。Webサイトからは分離されますが、暗号化はされません。

Ankiのデッキを選び、VS CodeまたはChromeのFlashcardsタブで復習できます。順番、1日の上限、復習間隔はAnkiが決め、評価はAnkiに直接保存します。デッキを開くときとRefresh時は、Anki側もそのデッキの概要画面に切り替わります。Ankiのカードやデッキの管理はAnkiで行います。Localのデッキとは別です。他の端末への同期にはAnkiのSyncを使います。最初の版は**文字のみ**で、画像・音声・スクリプト・独自の見た目には対応していません。このタブで意味を表示するとアバターが反応します。Anki本体の画面で復習しても反応しません。同じPCでAnki Desktopを開いたまま使ってください。VS Codeのリモート拡張ホストから、このlocalhost接続で手元のPCのAnkiには接続できません。

### アバターの反応と保存

次の動作は自動で行われます。

- **アバターの反応** — 意味を表示すると、笑顔・ハート・テーマに合った小物が現れます。評価ボタンでは反応しません。*(v31)*
- **Studyルーム** — 学習中は Background Effect の設定に関係なく、全12種類の部屋がランダムに表示されます。各部屋にはテーマに合った小物が3つ浮かびます。同じ部屋は連続しません。*(v31)*
- **Animation設定** — アバターパネルの設定に従います。Offでも部屋・小物・ハート・笑顔は表示されます。通常のアバターモードでパネルを開いておきます。*(v31)*
- **ローカル保存** — デッキと進み具合は各拡張機能内に保存されます。VS CodeとChromeは同期しません。APIキーは不要です。*(v31)*

<a id="codex-support-v22-jp"></a>

## Codex Support *(v22)*

Claude Codeだけでなく、**Codex** の作業にもアバターが反応します。専用のボタンはありません — ウォッチャーを **Claude Code** のままにしておけば、Codexの動きも一緒に拾います。

**検出する対象** — Codex CLIとCodex VS Code拡張機能の両方を、ローカルの全プロジェクトにわたって検出します。別のウィンドウで作業していてもアバターが反応します *(v22)*

**反応の内容** — Codexが作業している間、10秒ごとに反応します：パネルのアニメーション・読み上げ・吹き出し、そしてVoxel Avatarがオンならガーデニングを1ステップ実行 *(v22)*

**停止する条件** — Codexが完了・キャンセル・入力待ち状態になるか、しばらく無音が続くと反応は停止します；過去のセッション履歴とサブエージェントの動きは無視されます *(v22)*

**設定** — 既存の反応設定はそのまま適用され、Voxel Avatarの **Auto: Off** なら自動ガーデニングも行われません *(v22)*

---


## ウォッチャー *(VS Code限定)* *(v2)*

**Switch Watcher** ボタンで **Claude Code** と **GitHub Copilot** の監視を切り替えます。

設定の `vroidCompanion.activeWatcher` でデフォルトのウォッチャーを設定することもできます。

**Codex** の作業はClaude Codeと並行して監視されます — 切り替えは不要です。[Codex Support](#codex-support-v22-jp) をご覧ください。*(v22)*

---

## 吹き出しメッセージ

**Messages** ボタンをクリックして、アバターが反応したときに吹き出しに表示するメッセージを編集できます。

- メッセージは `|`（パイプ）で区切って入力します。例：`頑張って！ | いいね！ | 完璧！`
- メッセージはVS Code設定に保存され、再起動後も保持されます
- `vroidCompanion.speechMessages` から直接編集することもできます

---

## ジャイアントモード *（Chrome限定）*

**Giant Mode** ボタンをクリックすると、アバターがドラッグ・リサイズ可能なオーバーレイとしてウェブページに表示されます。オーバーレイの外を左クリックするか、入力欄でEnterキーを押すと、アバターが反応します。

<img src="https://raw.githubusercontent.com/webdeveloperhyper/ai-avatar/main/docs/images/giant-mode.png" alt="ジャイアントモード" width="440" height="210">

---

## Claude Code VS Code拡張機能と一緒に使う *（VS Code限定）*

両方のパネルを同時に並べて表示できます：

1. アクティビティバーのいずれかの拡張機能アイコンを右クリック
2. **Move to Secondary Side Bar** を選択

一方のパネルが左サイドバー、もう一方が右サイドバーに表示されます。

---

## 動作要件 *（VS Code限定）*

- VS Code 1.85以上
- [Claude Code](https://claude.ai/code) CLIまたはVS Code拡張機能（自動反応に必要）
- Codex CLIまたはVS Code拡張機能（任意）— Codexの作業にも反応します *(v22)*

---

<a id="cursor-avatar-v18-jp"></a>

## Cursor Avatar *(v18)*

Click for the YouTube demo ↓

<a href="https://www.youtube.com/watch?v=qMxZJqRQXg8"><img src="https://img.youtube.com/vi/qMxZJqRQXg8/maxresdefault.jpg" alt="Cursor Avatar v1 Demo" width="440" height="248"></a>

[Cursor Avatar](https://github.com/webdeveloperhyper/cursor-avatar)は、画面上のどこをクリックしてもカーソル付近にVRMアバターが登場して反応する、スピンオフのデスクトップアプリです。この拡張機能とは別のダウンロードが必要です — セットアップ方法や詳細は専用リポジトリをご覧ください。

---

<a id="notification-avatar-v19-jp"></a>

## Notification Avatar *(v19)*

Click for the YouTube demo ↓

<a href="https://www.youtube.com/watch?v=0SCemZqVo4w"><img src="https://img.youtube.com/vi/0SCemZqVo4w/maxresdefault.jpg" alt="Notification Avatar v1 Demo" width="440" height="248"></a>

[Notification Avatar](https://github.com/webdeveloperhyper/notification-avatar)は、Claude CodeまたはCodexがあなたの入力を必要としたとき、またはタスクを完了したときに、画面の隅にVRMアバターが現れて反応する、スピンオフのデスクトップ companion アプリです。VS Codeを開いていなくても、Claude Code/Codex CLIのフックに直接反応するので動作します。この拡張機能とは別のダウンロードが必要です — セットアップ方法や詳細は専用リポジトリをご覧ください。

---

## スペシャルサンクス

- [@AnnaVi11arrea1](https://github.com/AnnaVi11arrea1) - Catbotのクリエーターでv17のコラボレーター
- [@RutenVeil](https://x.com/RutenVeil) — v15の Default 背景エフェクトを制作し、継続的にサポート。
- [@Gramli](https://github.com/Gramli) — v2のアップデートに貢献し、継続的にサポート。
- [@aryanc193](https://github.com/aryanc193) — AI Avatarの原点となるアバターコラボレーションプロジェクトを制作し、継続的にサポート。
- **Maximum Blue** — v6でアバターを制作し、継続的にサポート。

---

## プライバシー

[VS Code版プライバシーポリシー](https://github.com/webdeveloperhyper/ai-avatar/blob/main/PRIVACY.md)

## ロードマップ

**v32** ✅
- 🌙 [Voxel Avatar — 昼と夜](#voxel-avatar-v19-v20-v21-v22-v23-v26-v32-jp) — 朝日から星空へと庭の景色が移り変わり、夜になると動物たちが眠ります。
- 🎆 [Background Effects](#背景エフェクト-v15-v32) — 新しい部屋が加わり、部屋の登場演出や浮かぶ小物の動きがランダムに変わります。

**v33** — 近日公開！
- 🎉 さらに楽しいアップデート

<details>
<summary>左の三角をクリックして過去の全バージョン履歴を見る（v1〜v31）</summary>

**v1** ✅
- VS CodeサイドバーにVRMキャラクター表示
- Claude Codeへのライブ反応
- 視線追跡、リップシンク、オービットコントロール
- アバター変更、吹き出しメッセージ

**v2** ✅
- 3段階[アニメーション](#アニメーション-v2)ボタン（オフ / デフォルト / カスタム）
- カスタムポーズエディタ（JSON保存・読み込み）
- Jokesボタン
- GitHub Copilotウォッチャー対応
- [ウォッチャー切り替え](#ウォッチャー-vs-code限定-v2)（Claude ↔ Copilot）

**v3** ✅
- 🌐 Chrome拡張機能版
- 各種修正・調整

**v4** ✅
- ポーズエディタをフル[アニメーションエディタ](#アニメーションエディタ-v4)にアップグレード
- In / Hold / Outタイミング付き複数キーフレームタイムライン
- 各種修正・調整

**v5** ✅
- ターミナルのEnterキーでアニメーションが発動（VS Code）
- リロードが最後に保存したポーズを正しく復元するよう修正
- アニメーションエディタに全30指ボーンを追加
- エディタの値を度数で表示・保存（既存ファイルとの後方互換性あり）
- BGトグルボタン追加 — グレー背景に切り替えて暗色アバターを見やすく
- UIの各種改善：ボタンスタイル、フォーカス枠、エディタの配色

**v6** ✅
- 新サンプルキャラクター：女の子3体・男の子2体（[GitHubリリースから無料ダウンロード](https://github.com/webdeveloperhyper/ai-avatar/releases)）
- 新ポーズパック：かわいい・クール・おもしろ（[GitHubリリースから無料ダウンロード](https://github.com/webdeveloperhyper/ai-avatar/releases)）

**v7** ✅
- 📸 ポーズキャプチャ — ウェブカメラで体のポーズを撮影し、VRMアニメーションJSONとして書き出し
- ❤️ ポジティブワード反応 *（VS Code限定）* — ポジティブワード検出時にハートカウンター・スマイル・ハートオーバーレイアニメーション；ネガティブワードには割れたハートと首振り
- 🦁 [ジャイアントモード](#ジャイアントモード-chrome限定) *（Chrome限定）* — ドラッグ・リサイズ可能なオーバーレイとしてアバターをどのページにも表示
- 🎲 Animation: Randomモード — 内蔵のゾーンパターン（表情・体と腕・指・脚）からランダムにポーズを生成する新しい第4状態
- 😊 表情エディタ — アニメーションエディタのキーフレームにHappyまたはWink表情を追加可能
- 🖱️ ページのどこかをクリックで反応 *（Chrome限定）* — ウェブページをクリックするとアバターがアニメーションで反応
- 🔍 プロンプトチェッカー [Beta] *（VS Code限定）* — AIプロンプトを貼り付けるだけで、明確さ・具体性・構造をルールベースで即チェック

**v8** ✅
- 🎲 Animation: Random Custom — 第5のアニメーション状態；カスタムゾーンパターンJSONを選択してランダムなポーズコンボを再生
- 🎨 ランダムエディタ — アニメーションエディタ内のゾーン分割パターンJSONエディタ（ボディ＆アーム / 脚 / 指ゾーン）
- 🎬 [アニメーションエディタ](#アニメーションエディタ-v4) アップデート — フルスクリーンタブとして起動；3方向カメラ表示（RIGHT / FRONT / LEFT）、参考画像レイアウト、ボーン弧トレイル、ゾーンプリセットボタン、JSON to VRMAエクスポート

**v9** ✅
- 🤖 [AIチャット](#aiチャット-v9) — 常時表示のチャット入力；アバターに何でも質問できる；返答は吹き出しでアニメーション付き；Gemini APIとOllama（ローカル）対応
- 🎛️ パネルレイアウト刷新 — ⚙ギアでツールバーを折りたたみ
- 🐛 ポジティブ/ネガティブワード検出の不安定さを修正 *（VS Code限定）* — Claude Codeへのメッセージのキーワードを確実に検出するように改善

**v10** ✅
- 💬 AI吹き出し *（VS Code限定）* — FixedとAIモードを切り替え；AIモードではClaude Codeに反応してキャラクターがコンテキストに応じた発言をする；メッセージはカスタマイズ可能
- 🎛️ ツールバーリデザイン — 4行固定表示；アニメーションを5つの独立したトグルボタンに分割（Off / Default / Random / Custom / Custom Random）；ポジティブワード・ネガティブワードをダイレクトボタンに
- 🎭 アイドル・思考アニメーション改善 — アイドル時に6〜10秒ごとランダムな頭の微傾き；思考中は自然なZ軸の首かしげポーズとゆっくりした揺れを追加

**v11** ✅
- 🗣️ [音声読み上げ（TTS）](#音声読み上げtts-v11)— Speech:Off / Speech:API（Web Speech API）/ Speech:AI（Gemini TTS）
- 🧠 [コンテキスト吹き出し](#コンテキスト吹き出し-v11-v16) — 特別な日（EN/JP別）、セッション数マイルストーン、反応間隔、セッション時間、曜日、時間帯
- 🎭 [AIスタイル](#aiスタイル-v11) — Cute / Energetic / Coolモード
- 🌐 言語切り替え — 1つのボタンで吹き出しとチャットの言語を同時に切り替え
- 🕺 豊かなアイドルアニメーション — 首の傾き / 体の傾き / 重力リーンをランダムにサイクル

**v12** ✅
- 🪙 [ミリオネアモード](#ミリオネアモード-v12) — リアクションのたびにアバターから3Dコインまたはダイヤモンドを噴き出す
- 🎛️ ラジオボタンUI — アニメーション、AIスタイル、音声、プロバイダー、ミリオネアのコントロールをインラインラジオボタンに刷新

**v13** ✅
- 🗣️ [Speech:Local](#speechlocal-v13-v16-jp) — Kokoro（ENオフラインTTS、APIキー不要）+ VOICEVOX（JP ローカルTTS）
- 💬 吹き出しOn/Offトグル — TTS音声を維持しながら吹き出しを非表示にできる
- 🤖 Bubble:AI — 特別な日・時間帯などのコンテキストメッセージもAIモードで処理されるように改善

**v14** ✅
- 🎢 [ローラーコースターモード](#ローラーコースターモード-v14) — Default・Rainbow・Waterの3テーマで3Dローラーコースターに乗る
- 🪙 トップバーにコインカウンターを追加
- ❓ トップバーにヘルプボタンを追加
- 🐛 バグ修正：ローラーコースターCSSとChromeジャイアントモードの表示

**v15** ✅
- 🎆 [背景エフェクト](#背景エフェクト-v15-v32) — ロード時のSFエフェクト＋5種類のリアクション背景（Galaxy・Magic・Cyber・Comic・Idol Stage）がリアクション時にランダム表示
- 💥 ローラーコースター Rainbowモード — 大きな星がアバターに当たると、カラフルなパーティクルが爆発するように弾け飛ぶ
- 🦁 ジャイアントモード状態同期 — ジャイアントモードを開くとエフェクト・吹き出し・TTSモード・言語の状態がパネルから引き継がれるように修正
- 🐛 バグ修正：アニメーションエディタで画像選択中にポーズがリセットされる問題を修正；アニメーションエディタで意図しないアイドル・クリックアニメーションが発火する問題を修正
- ✨ 設定パネルにスクロールバーを追加（ボタンが見切れなくなりました）
- 💃 Candy Pink Avatar — Candy Pink v2〜v7のバージョン別画像ギャラリーとVRMアバターのダウンロードリンクを追加

**v16** ✅
- 🐱 [Catモード](#ネコモード-v16) — アバターが猫語（meow/にゃ）で話す；全コンテキストメッセージ対応
- 🐱 デフォルトアニメーションに猫ポーズを追加
- 🐱 Candy Pink v8 CatアバターをGitHubに追加 — [こちらからダウンロード](https://github.com/webdeveloperhyper/ai-avatar/blob/main/avatars/candy-pink8.vrm)
- 🚀 Kokoro TTSサーバー追加によるローカル音声読み上げの高速化
- 🧠 コンテキストメッセージを大幅拡張 — 特別な日（EN/JP）・月次メッセージ・時間帯メッセージを時間帯ごとに1回表示
- 💬 メッセージプール切り替え — Fixed / Custom / Bothラジオボタン；Fixedで20件の内蔵応援メッセージを使用
- 🐛 バグ修正：アニメーションエディタが初回起動時にカスタムフォルダのポーズを誤って読み込む問題を修正
- 🐛 バグ修正：Bubble: AI有効時にBubble: Offが正しく機能しない問題を修正

**v17** ✅
- 🏢 [AI Officeモード](#ai-officeモード-v17) — ボスとサブアバターがパネルを巡回し、吹き出しとTTSで会話する
- 🐾 [Launch Catbot](#catbot-v17-jp) — サイドバーのボタンからAI catbotアプリを直接起動 *(Chrome：クリック前にcatbotサーバーを手動で起動してください)*
- 🐾 [Catbot avatar](#catbot-v17-jp) — Catbotコラボレーターがパネルにライブ3DのVRMアバターとして登場
- 📖 README — ナビゲーションリンク・トップへ戻るリンク・JP ジャンプリンクを追加

**v18** ✅
- 🚀 [Cursor Avatar](#cursor-avatar-v18-jp) — AI Avatarのスピンオフ新アプリ：画面上のどこをクリックしてもカーソル付近にVRMアバターが登場 (https://github.com/webdeveloperhyper/cursor-avatar)
- 🌀 [Kaleidoscopeエフェクト](#kaleidoscopeエフェクト-v18) — サイド・スピード・カラー・暖かさ・対称性・ズームをライブ調整できるアニメーション万華鏡背景
- 🗣️ [Piper TTS](#piper-tts-v18-jp) *（VS Code限定）* — 自動ダウンロードされるネイティブバイナリによるEN用ローカルTTS、Python不要でKokoroより高速
- 🎛️ 音声コントロールの統合 — Speech mode・Kokoro Server・Piperを1つの統一されたラジオグループに統合
- 🐛 バグ修正：ボスアバター未設定でもAI Officeアバターが歩行アニメーションを正しく再生するように修正
- 🐛 バグ修正：英語表記のまま維持しているセクション名（Speech:Local、Catbot）でEN側とアンカーが衝突し、JPリンクが壊れていた問題を修正

**v19** ✅
- 🧊 [Voxel Avatar](#voxel-avatar-v19-v20-v21-v22-v23-v26-v32-jp) — アバターが歩き、地形を整地し、花を植えるMinecraft風ミニゲーム
- 🔔 [Notification Avatar](#notification-avatar-v19-jp) — AI Avatarのスピンオフ新アプリ：Claude CodeまたはCodexがあなたの入力を必要としたとき、またはタスクを完了したときに、VRMアバターが登場 (https://github.com/webdeveloperhyper/notification-avatar)
- 🐛 バグ修正：KaleidoscopeとAI Officeを相互排他に修正
- 🐛 バグ修正：言語がJPのままKokoro Serverを有効にするとVOICEVOXに黙って戻ってしまう問題を修正
- 🐛 バグ修正：他のモードがMillionaire/Roller Coasterを強制オフした後にAI Office/Catbotが無効のまま固まる問題を修正
- 🎛️ バグ修正：モード排他制御を1つの共有テーブルに統合

**v20** ✅
- 🌻 [Voxel Avatar](#voxel-avatar-v19-v20-v21-v22-v23-v26-v32-jp) アップデート — ヒマワリとチューリップの花、花を訪れて止まるちょうちょ、虹が出る雨、手動操作時の吹き出し

**v21** ✅
- 🛤️ [Voxel Avatar](#voxel-avatar-v19-v20-v21-v22-v23-v26-v32-jp) アップデート — 庭にレールを敷いて乗れるように、庭を歩き回るネコ、コインが育って落ちるコインツリーを追加
- 🎛️ Voxel Avatarのコントロールが専用タブで開くように
- 🐛 バグ修正：パネルが狭いとき、行に収まらないツールバーのボタンが端で消えず、次の行に折り返すように修正

**v22** ✅
- 🐝 [Voxel Avatar](#voxel-avatar-v19-v20-v21-v22-v23-v26-v32-jp) アップデート — ちょうちょとネコに加えて、飛んで降りて庭を歩き回るハチ・イヌ・トリを追加
- 🍃 [Voxel Avatar](#voxel-avatar-v19-v20-v21-v22-v23-v26-v32-jp) アップデート — 花とCoin Treeが風に揺れ、ネコは伸びをし、イヌは匂いを嗅いでしっぽを振り、ハチは花に長く留まるように
- 🌼 [Voxel Avatar](#voxel-avatar-v19-v20-v21-v22-v23-v26-v32-jp) アップデート — 花のかたまり、設置プレビュー、20手戻れるUndo、変更したブロックが金色に光る演出、賢くなったAuto作業
- 🤖 [Codex Support](#codex-support-v22-jp) *（VS Code限定）* — Claude Codeに加えて、Codex CLIとCodex VS Code拡張機能の作業にもアバターが反応
- 🛠️ モデリングツールキット — 庭のボクセルモデルを設計・計測・調整するために自作した、画像→モデル生成ハーネスとModel Inspector *（開発用ツール・拡張機能には同梱されません）*

**v23** ✅
- ❤️ [Jev Reactions](#jev-reactions-v23-jp) *（VS Code限定）* — 感情に合わせて3Dのハート・割れたハート・星・炎・涙でアバターが反応
- 📊 [Dev Log](#dev-log-v23-jp) *（VS Code限定）* — ClaudeとCodexへのリクエストをカテゴリ別に記録し、日別・週別・全期間の履歴を表示
- ☁️ [Voxel Avatar](#voxel-avatar-v19-v20-v21-v22-v23-v26-v32-jp) アップデート — ハムスター・キノコ・漂う雲・空のグラデーションを追加

**v24** ✅
- 🧠 [Muscle Brain](#muscle-brain-v24-v25-jp) — 脳を刺激する究極のワーキングメモリトレーニングゲーム

**v25** ✅
- 🧠 [Muscle Brain 3D](#muscle-brain-v24-v25-jp) — 数字とブロックで空間記憶をトレーニング
- 🎱 [Avatar Run](#avatar-run-v25-v29-jp) — 透明な3D球体を傾けて回し、中の曲がりくねったコースでビー玉を転がすゲーム

**v26** ✅
- ❄️ [Voxel Avatar](#voxel-avatar-v19-v20-v21-v22-v23-v26-v32-jp) アップデート — 雪が降り、庭が雪化粧する冬を追加

**v27** ✅
- 🛡️ [AI Avatar Security](#ai-avatar-security-v27-v28-jp) — 依存関係・シークレットの検査、AIレビュー・修正プロンプト、検査結果に応じたアバターリアクション。

**v28** ✅
- 📰 [Securityニュース](#ai-avatar-security-v27-v28-jp) — CISとNCSCの記事タイトルを英語で表示し、リンクから原文を開けます。
- ✨ [Securityスパークル](#ai-avatar-security-v27-v28-jp) — 検査で報告がないとアバターがきらきら光ります。
- 📁 [シークレット検査の除外](#ai-avatar-security-v27-v28-jp) — 検査しないフォルダーを指定できます。

**v29** ✅
- ❄️ [Avatar Run Snowモード](#avatar-run-v25-v29-jp) — 白い雪の結晶が舞うスノードームで遊べます。
- 🎨 拡張機能のアイコンを更新し、READMEを整理して、画像・デモ動画のサムネイルサイズを統一。

**v30** ✅
- ✨ VS CodeとChromeのメインアバターをイメチェン！

**v31** ✅
- 🗂️ [Flashcards](#flashcards-v31-jp) — 単語と意味を、復習スケジュールとアバターの応援で覚えられます。Ankiに接続して、Ankiのデッキも復習できます。

</details>

[↑ ページトップへ戻る](#ai-avatar)
