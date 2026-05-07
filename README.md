# 📲 Marc — Roxanne's English Tutor (PWA)

## How to install on Roxanne's iPhone

This is a **Progressive Web App** — once deployed online, Roxanne can install it on her iPhone home screen and use it like a real app (no App Store, no subscription, no fees).

---

## 📦 What's in this bundle

| File | What it does |
|---|---|
| `index.html` | The full app — UI, lessons, AI chat, voice, interview coach |
| `manifest.json` | Tells iPhone how to install the app (icon, name, color) |
| `sw.js` | Service worker — caches the app so it works offline |
| `icon-192.png` | App icon shown on home screen (small) |
| `icon-512.png` | App icon shown on home screen (large + splash) |
| `favicon-32.png` | Browser tab icon |

**All 5 files must be hosted together at the same URL.** They reference each other relatively.

---

## 🚀 Deploy in 5 minutes — three free options

### Option 1 — Netlify Drop (easiest, recommended)

1. Go to **https://app.netlify.com/drop**
2. Drag the **whole folder** (with all 5 files inside) onto the page
3. Wait 10 seconds — Netlify gives you a free HTTPS URL like `https://flowery-kitten-12345.netlify.app`
4. Send that URL to Roxanne

✅ **Free forever** · ✅ **HTTPS automatic** · ✅ **No account needed for first deploy**

### Option 2 — GitHub Pages (best if you already have GitHub)

1. Create a new repo (e.g. `roxanne-tutor`) on github.com/Allomac
2. Upload all 5 files to the repo root
3. Settings → Pages → Source: `main` branch · Folder: `/ (root)` → Save
4. Wait 1 minute → URL is `https://allomac.github.io/roxanne-tutor/`

✅ **Free forever** · ✅ **Custom domain possible** · ✅ **Fits with your existing portfolio**

### Option 3 — Tiiny.host (no signup)

1. Zip the 5 files into one ZIP
2. Upload at **https://tiiny.host**
3. Get an instant URL

✅ **No signup** · ⚠️ **Free tier expires after 7 days** unless you create an account

---

## 📲 How Roxanne installs it on her iPhone

**MUST BE DONE IN SAFARI** — Chrome/Firefox on iPhone cannot install PWAs.

1. Open the URL you sent her in **Safari** on her iPhone
2. Wait for the app to load (a banner will pop up at the bottom with instructions)
3. Tap the **Share button** (the square with the arrow ⬆️) at the bottom of Safari
4. Scroll down in the share menu → tap **"Add to Home Screen"** ➕
5. Confirm the name "Marc" → tap **"Add"** ✅

The Marc icon now appears on her home screen. Tapping it launches the app fullscreen — no Safari URL bar, just like a native app.

---

## 🔑 Final setup (once installed)

1. Open Marc from the home screen
2. Go to **Settings** (⚙️ tab)
3. Paste your Anthropic API key (starts with `sk-ant-...`)
   - Get one at https://console.anthropic.com (~$5 covers months of use)
4. Optional: pick Marc's voice & speech speed
5. Done. Marc is ready.

---

## 💡 Tips for daily use

- **Microphone**: When she taps 🎤 the first time, iOS will ask for mic permission → "Allow"
- **Voice output**: iOS uses high-quality system voices automatically (no setup needed)
- **Offline**: The app works offline (cached) but **AI conversations need internet**. Demo mode kicks in without WiFi.
- **Storage**: The app uses about 1MB on the iPhone — nothing
- **Privacy**: Her API key + progress stay only on her device. Nothing gets sent anywhere except Anthropic for chat replies.

---

## 🆘 Troubleshooting

**"Add to Home Screen" doesn't appear in Share menu**
→ Make sure she's using Safari, not Chrome/Firefox. iOS PWAs only install from Safari.

**App shows white screen after install**
→ Make sure ALL 5 files are uploaded together at the same URL. The app needs `manifest.json` and `sw.js` to load correctly.

**Voice doesn't work**
→ iOS needs explicit permission. Settings app → Marc → Microphone → Allow

**Marc gives generic replies**
→ API key is missing or invalid. Re-paste it in Settings (it must start with `sk-ant-`).

---

Built with 💛 by Marc, for Roxanne.
