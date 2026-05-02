# English Coach — Voice-Based English Tutor

A voice-first English conversation coach. Speak, get corrections, build fluency.

## Quick Deploy (3 paths, pick one)

### 🚀 Path 1: StackBlitz (fastest, 60 seconds)

1. Go to **https://stackblitz.com**
2. Click **"Create new"** → choose **"Vite + React"**
3. Replace the default files with the files from this folder
4. It auto-installs and gives you a public URL — open it on your phone

### 🚀 Path 2: CodeSandbox

1. Go to **https://codesandbox.io**
2. Click **"Create"** → **"Vite + React"** template
3. Drag-drop this entire folder into the file tree
4. Click the URL preview, open on phone

### 🚀 Path 3: Vercel (production-quality, free)

1. Push this folder to a new GitHub repo
2. Go to **https://vercel.com**, sign in with GitHub
3. Click **"New Project"** → select your repo
4. Click **"Deploy"** — done in 30 seconds
5. You get a permanent URL like `your-app.vercel.app`

## Local Development

```bash
npm install
npm run dev
```

Open the URL it prints (usually `http://localhost:5173`).

## How to Use

1. Open the app — first thing you'll see is a prompt to add an API key
2. Tap the **⚙️ settings** icon
3. Either:
   - **Paste your Anthropic API key** (get one at https://console.anthropic.com/settings/keys), pick **Haiku 4.5** for cheapest testing, OR
   - **Enable Demo Mode** to test the mic without an API key (the coach just echoes your speech back)
4. Tap the big mic button
5. Allow mic permission when the browser asks
6. Speak naturally — when you're done with your turn, say **"over over over"** clearly
7. The coach replies with voice + text, with corrections shown inline
8. Tap the 📄 document icon anytime to see your full error report

## Browser Support

- ✅ Chrome (desktop + Android)
- ✅ Edge (desktop)
- ✅ Safari (iOS + macOS)
- ❌ Firefox (Web Speech API not supported)

## Cost

If using your own API key with **Haiku 4.5**, expect roughly **$0.01–$0.03 per back-and-forth**. $5 of credits = a LOT of practice sessions.

## Files

- `src/EnglishCoach.jsx` — main component (all the logic)
- `src/main.jsx` — React entry point
- `src/index.css` — Tailwind setup
- `index.html` — HTML shell
- `package.json` — dependencies
- `vite.config.js` — build config
- `tailwind.config.js` + `postcss.config.js` — styling

## Privacy

Your API key is stored ONLY in browser sessionStorage on your own device. It's sent directly to Anthropic's API — never to any third-party server. Close the tab and it's gone.
