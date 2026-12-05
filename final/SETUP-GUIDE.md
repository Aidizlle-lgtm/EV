# Alpha AI Assistant — Setup Guide

Alpha is a voice-enabled AI assistant that runs entirely in one file: **alpha-assistant.html**. You can type or talk to it, and it can answer out loud. Setup takes about 10 minutes.

## What you need
- A computer with **Google Chrome** or **Microsoft Edge** (best support for voice).
- An internet connection.
- A free **Groq API key** (required, for the AI brain).
- An **ElevenLabs API key and voice ID** (optional, for a custom, realistic voice).

## Step 1 — Download the file
Save **alpha-assistant.html** somewhere easy to find, like your Desktop or Documents folder. The file contains no API keys or personal information; you add your own keys in Step 4.

## Step 2 — Get a Groq API key (required)
1. Go to [console.groq.com/keys](https://console.groq.com/keys) and sign in (a free account works).
2. Click **Create API Key**, give it a name such as "Alpha", and copy the key.
3. Keep it private. Anyone with this key can use your Groq account.

*Using xAI Grok instead?* Get a key from xAI's developer console and choose **xAI (Grok)** as the provider in Step 4.

## Step 3 — Get an ElevenLabs voice (optional)
1. Sign in at [elevenlabs.io](https://elevenlabs.io).
2. Open your profile or settings and create an **API key**. Copy it.
3. Go to **Voices**, pick a voice, and copy its **Voice ID**.

If you skip this step, Alpha uses your browser's built-in voice instead.

## Step 4 — Open Alpha and connect it
1. Double-click **alpha-assistant.html**. It opens in your web browser.
2. Click the **gear icon** (top right) to open Settings.
3. Under **AI model**, choose **Groq**, paste your Groq key, then click **Load models** and pick a model in the Model box.
4. Click **Test**. You should see "Connected to Groq".
5. *(Optional)* Under **Voice**, paste your ElevenLabs key and voice ID, then click **Test voice**.
6. *(Optional)* Enter the name you want Alpha to call you, and choose a reply length.
7. Click **Save**. The status at the top changes from **SETUP REQUIRED** to **ONLINE**.

## Step 5 — Use it
- **Type** a message and press Enter. To stop a reply partway, press the send button again (it turns into a stop button).
- **Talk:** tap the microphone, speak, then pause. Alpha transcribes what you said, answers, and reads the answer aloud. The first time, your browser asks for microphone permission: click **Allow**.
- Tick **Speak replies** to have typed answers read aloud too, or click **Read aloud** under any answer.
- The **trash icon** clears the conversation.

## If the microphone doesn't work
Some browsers only allow the microphone on pages served from "localhost". If the mic won't start after double-clicking the file:
1. Install Python from [python.org/downloads](https://www.python.org/downloads/) if you don't have it.
2. Open a terminal (Command Prompt on Windows) in the folder that contains alpha-assistant.html.
3. Run: `python -m http.server 8000`
4. Open **http://localhost:8000/alpha-assistant.html** in your browser.

Because the page now loads from a different address, the browser treats it as a new site, so you'll need to enter your keys in Settings again.

## Troubleshooting

| Message | What to do |
|---|---|
| "rejected the API key" | The key is wrong, revoked, or expired. Paste a fresh one in Settings. |
| "couldn't find that model" | Click **Load models** and pick a model from the list. |
| "rate limit or quota reached" | Wait a minute and try again. |
| "Couldn't reach Groq / ElevenLabs" | Check your internet. School or work networks sometimes block these services; try a home network or a phone hotspot. |
| Voice sounds robotic | That's the browser voice. Add ElevenLabs details in Settings for a realistic voice. |
| No sound on iPhone | Tap the microphone or a button first; iPhones only allow sound after a tap. |

## Privacy
- Your keys are stored only in your own browser. Untick "Remember settings and keys on this device" to forget them when the tab closes.
- Messages go directly from your browser to the AI service you chose; there is no other server.
- **Erase all Alpha data** in Settings removes your keys and conversation from the browser.
- Never type your keys into the HTML file itself, and don't share a copy of the file that has keys in it.

## How it works
- **Brain:** streams answers from an OpenAI-compatible chat API (Groq, xAI Grok, or another compatible server).
- **Ears:** Groq Whisper speech-to-text, or the browser's own speech recognition.
- **Voice:** ElevenLabs text-to-speech, or the browser's built-in voice.
- **Interface:** plain HTML, CSS, and JavaScript with an animated AI-core visual. Nothing to install and no build step.
