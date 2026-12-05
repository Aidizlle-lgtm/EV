# AI Prompt Log — Alpha / E.V. Voice Assistant Project

**Tool used:** Claude Code (Anthropic's AI coding agent), running in a cloud workspace connected to the project's GitHub repository.
**Role of the AI:** software engineer and designer. It wrote the code, ran it, tested it, and committed it, working from the prompts below.
**Role of the student:** set the goals and requirements, supplied the design mock-ups and service accounts, made the product decisions when the AI asked, and ran the app on real devices.

**Redactions:** API keys, a voice ID, and personal details (email, location) were removed. A live API key was pasted into prompt 1 by mistake; the AI advised rotating it, it was replaced, and it was never saved into the project.

Prompts are quoted as typed, including typos. Where a prompt was long, the main requirements are summarised underneath it.

---

## Phase 1 — Building the full assistant ("E.V.")

### Prompt 1 — Project specification
> "You are my senior software engineer, AI systems architect, and product designer. Build a functional personal AI assistant named E.V. I will provide my custom HTML interface and API credentials. Your job is to connect my interface to a working application and implement the capabilities below. E.V. should feel like a cinematic assistant inspired by Spider-Man technology: intelligent, composed, conversational, proactive, and slightly witty. It must remain honest about its capabilities, sources, permissions, and limitations. Do not simply give me a plan or create a simulated dashboard. Inspect my project, implement the application in stages, run it, test it, and provide clear setup instructions. Features requiring credentials or external setup must visibly say 'Setup required' until connected. …"

The prompt also included two images: a logo, and a dashboard mock-up showing an AI core, agents, a mission timeline, a system monitor, and LLM status panels. Its numbered sections asked for:
1. **Environment:** a Windows laptop first, usable from a phone; keep the interface separate from the backend and from credentials.
2. **Personality:** answer first, then detail; explain plainly; a memory the user can inspect, edit, export, and delete; never claim an action succeeded unless a tool confirms it.
3. **Architecture:** frontend, backend, a provider abstraction for AI models, a tool registry with permissions and an audit log, background jobs, document search with source references, a database, and a settings screen.
4. **Permissions:** four levels (Read, Prepare, Reversible write, External/destructive), enforced in backend code rather than in the AI's instructions. The prompt was cut off partway through this section.

It ended with a Groq API key and an ElevenLabs curl example. Both are redacted here.

**What the AI did**
- **Checked the starting point:** the repository was empty, and the HTML file hadn't been attached, so it designed the interface from the mock-up image.
- **Checked current documentation** for Groq, ElevenLabs, Gemini, and the Anthropic SDK before choosing endpoints and model names.
- **Found a network limit:** its cloud workspace blocked Groq and ElevenLabs. It did not use the pasted key, built test doubles ("mock" servers) instead, and told the student that live calls would first happen on the laptop.
- **Built in five stages,** committing after each:
  1. **Backend core:** Python + FastAPI, a SQLite database, passcode login with CSRF protection, and a provider layer for Groq, OpenAI, Gemini, OpenRouter, Ollama, and Anthropic Claude.
  2. **Tools and permissions:** 24 tools with validated inputs, and the four permission levels enforced in code. An approval is tied to the exact arguments the user saw. Every tool has a timeout, and every attempt is written to an audit log. The streaming chat engine supports cancellation.
  3. **Services:** memory, tasks, a calendar, a knowledge base (PDF/DOCX/text with cited search), background workflows, weather, GitHub, ElevenLabs voice, Groq Whisper speech-to-text, and email over SMTP.
  4. **Interface:** a futuristic dashboard modelled on the mock-up, with a chat drawer, approval cards, a voice panel, and a phone layout.
  5. **Release:** tests, a browser walkthrough, the README, and a Windows launcher (`start_ev.bat`).

**How it was tested**
- **Automated tests:** 46 tests with pytest, using fake AI providers so no network or real keys were needed.
- **End-to-end:** Playwright drove Chromium through first-run setup → streamed chat → a tool call → the approval card → Approve → the task appearing in the database, at both laptop and phone sizes.
- **Sight check:** the AI looked at screenshots and fixed what it saw, such as oversized icons and wrapped titles.

**Bugs found and fixed during testing**
- **Tool parameters lost:** a schema-cleaning function deleted any tool parameter named `title`.
- **Enter cancelled replies:** pressing Enter while the AI was replying cancelled the reply.
- **Wrong key used:** the app picked up a GitHub token from the shell environment instead of reading only its own `.env` file.
- **Slow approvals:** an approval clicked from a worker thread wasn't thread-safe and could take 15 seconds to register. A regression test was added for this, and the AI showed that the test fails without the fix.

---

### Prompt 2
> "got those 3 done now do i link it to html"

**AI response:** confirmed that the student had finished setup (rotated the key, installed it, connected Groq and ElevenLabs). It explained that the custom HTML file had still not been shared, gave three ways to send it, and explained why the HTML can't just be double-clicked: the browser needs the backend to reach keys, files, and the microphone.

### Prompt 3
> "How do I run this on iphone"

**AI response:** step-by-step instructions for two options:
- **Tailscale (recommended):** a private HTTPS address, which the iPhone needs before it allows microphone access.
- **Same Wi-Fi:** works for typing only.

It also flagged an untested risk: iPhones block audio that doesn't start from a tap.

### Prompt 4
> "Is it it possible to connect to my fire stick and and Alexa"

**AI response:** researched the options and compared them in a table:
- Fire TV can be controlled over the local network using ADB, Android's debugging connection.
- Alexa has no official API for controlling other devices.
- A custom Alexa Skill would need E.V. exposed to the internet, and every answer would have to arrive within 8 seconds.

It recommended the low-risk options first.

### Prompt 5
> "I want ev to be talking to me off the Alexa and it can control the ev"

**Clarifying questions asked by the AI, and the student's answers:**
| Question | Answer |
|---|---|
| What should be controlled? | E.V. controls the TV |
| Allow a public internet entry point for an Alexa skill? | No internet exposure |
| Allow approvals by voice? | App only |

**What the AI built**
- **Fire TV integration over ADB:** remote buttons, opening apps, and a status check. It runs fixed command lists only and validates package names, which blocks command injection.
- **"Run without asking" switch** per tool, for small reversible actions. Destructive tools can never skip approval.
- **The Echo as a speaker:** instructions for pairing it over Bluetooth so E.V.'s voice plays through it.

**Tests:** 56 total. A fake `adb` program was used in a full browser test ("Pause the TV" → approval → the `keyevent` command reaching the device).

---

## Phase 2 — Standalone final-project version ("Alpha")

### Prompt 6
> "Hey Claude, can we rebuild this as another HTML file? And obviously we'll link different API keys for it. We'll just link one. I'll make a new Grok one and a new voice. I need to turn it in for my final, and I just want one that has nothing with our information. rephase outcome for best answer"

**How the AI interpreted it:** build a brand-new, self-contained, single HTML file with no keys and no personal data, where anyone can enter their own AI key and voice at runtime. "Grok" was read as Groq, the provider used throughout; xAI Grok was also supported in case that was meant.

### Prompts 7–8 (sent while the AI was working)
> "when building the new one tell me what need new name new interfacve dashboard"
> "also we should add a google docs that show some one when they downlaod the file how to swt it up"

**Clarifying questions asked by the AI, and the student's answers:**
| Question | Answer |
|---|---|
| Name? | **Alpha** |
| Look? | New color theme (cyan/violet) |

**What the AI built: `alpha-assistant.html`, one file with nothing to install**
- **AI chat:** streams replies from an OpenAI-compatible API (Groq, xAI, or any compatible server). It includes Load models / Test buttons and readable messages for errors such as a wrong key, a missing model, a rate limit, or a blocked network.
- **Voice input:** Groq Whisper transcription that stops automatically when the speaker pauses, with the browser's speech recognition as a fallback.
- **Voice output:** ElevenLabs, with the browser's voice as a fallback. Audio is "unlocked" on the first tap so iPhones will play it.
- **Privacy:** keys are entered in a Settings drawer and stored only in that browser, with an "Erase all data" button. The AI scanned the file to confirm it contains no keys, voice IDs, names, or locations.
- **Dashboard:** an animated canvas "AI core", a status light, a systems readout, and a phone-friendly layout.
- **Setup guide:** `SETUP-GUIDE.md`. The Google Doc version couldn't be created because the Google Drive connection needed the student to sign in again.

**How it was tested:** a mock AI server with browser CORS headers, plus Playwright at laptop and phone sizes. The test covered the wrong-key error, Load models, Save → status ONLINE, two streamed replies, hiding the model's hidden reasoning text, chat history surviving a reload, and no sideways scrolling on phone. Real Groq and ElevenLabs could not be reached from the AI's workspace, so the student was told to do a full run-through on the presentation computer.

### Prompt 9
> "were is it"

**AI response:** gave the location of the files (in the chat and in the repository's `final/` folder), with download steps. It retried creating the Google Doc, but Drive still required sign-in, so it gave instructions for making the Doc by hand.

### Prompt 10
> "can you create a prompt log for my profesoor of what we did but try not to make simple so he cn copy our work"

**AI response:** this document.

---

## Reproducing the work
1. Give an AI coding agent prompts 1–5 above, along with a dashboard mock-up image, to rebuild the full E.V. app. The README in the repository's root documents how to set it up.
2. Give it prompts 6–8 to produce the standalone Alpha file.
3. Run `python -m pytest` in the repository to repeat the automated tests (56 for E.V.). Open `final/alpha-assistant.html` in Chrome to try Alpha.

## Practices the AI followed (and why)
- **Asked before guessing** on decisions that belonged to the student (name, look, internet exposure, voice approvals), and **used sensible defaults** for reversible engineering choices.
- **Was honest about limits:** it said clearly what was tested against mocks rather than the real services, and labelled unbuilt features "Not built yet" instead of faking them.
- **Kept secrets out of the code:** keys live only in a local `.env` file or the browser, and an automated test fails if a key is ever committed.
- **Proved the bugs were real:** it reproduced each bug and confirmed the fix, and in one case showed a new test failing without the fix.
