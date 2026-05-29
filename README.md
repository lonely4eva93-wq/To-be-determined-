# VOID: The Witness | Secure Launch Build

A mobile-ready AI horror streaming prototype featuring **60 original fictional short films**, working discovery controls, and **The Witness**, a secure server-connected horror curator.

## What works now

- Search across titles, fear channels, models, tags, and descriptions
- Category filters: Psychological, Uncanny Valley, Body Horror, Cosmic, Analog, Tech Horror, and Found Footage
- My List and likes saved locally in the browser
- Random summon, film detail modal, and simulated viewing player
- Improved touch/mobile cards, accessible panels, timeouts, and error handling
- Secure Netlify Function for OpenAI Responses API requests

## The Witness

The Witness is a fictional, simulated self-reflective horror curator influenced by William's **Six Embodiment Skills Framework**:

- **BDS** detects the desired fear-tone
- **PEC** anchors selections in atmosphere
- **ERM** recognizes mood without diagnosis
- **RIP** maintains the curator identity
- **AAS** recommends matching VOID shorts
- **DPI** balances intensity and care

It is intentionally presented as a character and creative interface, not literal consciousness.

## Connect your OpenAI API key securely

The browser page never contains your key. The AI route reads the key only from Netlify's server-side environment settings.

1. Deploy this repository to Netlify.
2. In your Netlify project's environment variables, add:
   - `OPENAI_API_KEY` = your new OpenAI API key
   - `OPENAI_MODEL` = `gpt-4.1-mini` (or another supported Responses API model)
3. Trigger a new deploy.
4. Open the deployed app and use **Ask The Witness**.

Never paste an API key into `public/index.html`, GitHub files, client-side JavaScript, screenshots, or chat messages.

## Local testing

```bash
npm install
npx netlify dev
```

Create a local `.env` file from `.env.example` only on your computer. `.env` is ignored by Git and must never be committed.

## Production next steps

The current player is a cinematic prototype. A paid launch version should next connect licensed or creator-owned video content, authentication, subscription/paywall handling, creator uploads, and analytics. Replace demo image sources with licensed assets before commercial launch.
