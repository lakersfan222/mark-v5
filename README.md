# MARK v4 — Watermark Studio
### AI-powered watermark tool for @shopmainstreetsneakers

---

## What It Does

MARK automatically adds your Instagram watermark to sneaker photos. It uses AI (Claude Vision) to analyze each photo, identify the shot type, and place the watermark precisely on the shoe — matching the exact placement style of @shopmainstreetsneakers across all 7 angles.

**Supported shot types:**
- 👟 Side Profile — watermark on the midsole
- ⬆️ Front Facing — centered across the lace area
- ↩️ Back / Heel — centered on the heel collar
- 🔽 Top Down — centered across the mid-lace region
- ⬇️ Sole / Bottom — centered on the upper outsole
- 🔍 Detail / Macro — upper portion of the detail
- ✋ Hand-held — midsole left edge

---

## Deploy to Vercel (Free)

### Step 1 — Upload to Vercel
1. Go to **vercel.com** and sign up for a free account
2. From your dashboard, drag the `mark-v4` folder directly onto the page
3. Vercel detects the project automatically — click **Deploy**
4. You'll get a live URL like `mark-v4-abc123.vercel.app`

### Step 2 — Add your Anthropic API Key
The AI detection requires an API key. Without it the app falls back to basic heuristic placement.

1. In your Vercel project, go to **Settings → Environment Variables**
2. Add a new variable:
   - **Name:** `ANTHROPIC_API_KEY`
   - **Value:** your API key from [console.anthropic.com](https://console.anthropic.com) → API Keys
3. Click **Save**
4. Go to **Deployments** → click the three dots on your latest deploy → **Redeploy**

### Step 3 — Install as app on iPhone
1. Open your Vercel URL in **Safari** (must be Safari, not Chrome)
2. Tap the **Share button** (box with arrow ↑ at the bottom)
3. Tap **"Add to Home Screen"** — or tap **"Open as Web App"** if prompted
4. Tap **Add** — the MARK icon appears on your home screen
5. Open it — runs fullscreen like a native app

---

## How to Use

1. Tap **+ Add Photos** to select photos from your camera roll
2. The AI analyzes each photo and places the watermark automatically
3. Check the thumbnail strip — each photo shows its detected shot type
4. Tap any thumbnail to preview it
5. Tap **Apply** when ready
6. Tap **↓ Save** under each photo, or **↓ Download All**

**Settings (⚙️ tab):**
- Change watermark text (default: `@shopmainstreetsneakers`)
- Adjust opacity, size, color, font, bold, shadow
- Switch between **Auto (AI)** and **Manual** placement mode
- In Manual mode, tap a shot type card to override the AI

---

## How the AI Placement Works

Every photo is sent to Claude Vision via a secure Vercel serverless function (`/api/detect`). The AI has been trained on 10 reference photos from @shopmainstreetsneakers and returns:

```json
{ "shot_type": "side_profile", "x": 0.10, "y": 0.41, "anchor": "left" }
```

The watermark is then stamped at those exact coordinates on the full-resolution image. Because the AI looks at each photo individually, it adjusts for variations in framing — the watermark always lands on the shoe, not in empty background.

---

## Project Structure

```
mark-v4/
├── api/
│   └── detect.js        ← Vercel serverless function (Claude Vision API proxy)
├── public/
│   ├── index.html       ← Full app (single file — all HTML, CSS, JS)
│   ├── manifest.json    ← PWA manifest (enables "Add to Home Screen")
│   ├── sw.js            ← Service worker (offline support)
│   └── icons/
│       ├── icon-192.png
│       └── icon-512.png
├── vercel.json          ← Vercel routing config
└── README.md
```

---

## Privacy

- Photos are processed locally in your browser — they are never stored anywhere
- Each photo is temporarily sent to the Claude API for shot-type analysis, then immediately discarded
- Your Vercel URL is unlisted — only people you share the link with can access it
- Anthropic does not store images submitted via the API

---

## Cost

- **Vercel hosting:** Free (Hobby plan)
- **Anthropic API:** ~$0.001–0.003 per photo analyzed (very cheap — 11 photos costs less than a cent)
- Get your API key and usage details at [console.anthropic.com](https://console.anthropic.com)
