# AgriPulse AI (কৃষি সহকারী)

A Bangla farming assistant for Bangladesh: crop disease help, weather, market info, and a voice assistant
that listens to the farmer (Bangla) and answers by voice.

Live site: https://chimerical-faloodeh-36958d.netlify.app/?fbclid=IwY2xjawWKWX1leHRuA2FlbQIxMABwZG9mBWJyaWQRMXpKenZBTjlhZHRjTWZDU2tzcnRjBmFwcF9pZBAyMjIwMzkxNzg4MjAwODkyAAEfywU3w6WrvD6sOqs7G68QO6LfAUYk1U206SwpXD6duAgkmMEWnLZs4PfgcUc_aem_nH6Mw2OHz2q5L2gMe-lKCg#home

## What is in this repo

| File | What it does |
|---|---|
| `index.html` | The whole app (single file: pages, knowledge base, voice assistant) |
| `config.js` | Small site settings (demo mode, API path) |
| `netlify/functions/ai.js` | Server function. Keeps the API key secret. Does chat, photo diagnosis, speech-to-text, text-to-speech |
| `netlify.toml` | Netlify settings: routes `/api/ai` to the function, allows the microphone |
| `.env.example` | Shows which secret is needed (never commit the real one) |
| `.gitignore` | Keeps secrets and junk out of Git |

## How the voice assistant works

1. Farmer taps the mic and speaks Bangla.
2. Chrome/Edge/Android: the browser's speech recognition is used. iPhone or when it fails: audio is recorded and sent to `/api/ai` (speech-to-text).
3. The app answers from its built-in knowledge base first, then from the AI server for anything else.
4. The answer is read aloud. If the phone/PC has a Bangla voice it is used; if not, the server voice is used.

## Deploy (Netlify)

1. Push this repo to GitHub.
2. Netlify > Add new site > Import from Git > pick this repo. Leave build command empty, publish directory `.`
3. Site configuration > Environment variables > add `GEMINI_API_KEY` (get one at https://aistudio.google.com/apikey)
4. Deploys > Trigger deploy. Open the site, the "Diagnose" page should say **Live AI on**.

## Run locally

```bash
npm i -g netlify-cli
cp .env.example .env      # put your key inside
netlify dev
```

## Notes

- Microphone needs HTTPS (Netlify gives this) and the browser permission set to Allow.
- This gives farming guidance, not a lab diagnosis. For pesticides, always read the label and ask the local agriculture officer (Krishi Call Center: 16123).
- The `/api/ai` endpoint uses your API key. Consider setting a usage limit in Google AI Studio.

## License

Add a license before making the repo public (for example MIT).
