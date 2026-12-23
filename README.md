# 🎬 ReelMint — AI Viral Clip Studio

Turn long YouTube videos into viral vertical clips for **Instagram Reels, YouTube Shorts, and TikTok**—complete with live karaoke captions, active-speaker framing, real `.srt` subtitle export, and creator-friendly **INR (₹)** pricing.

> **Live Demo:** `https://<your-github-username>.github.io/reelmint-demo/` *(replace with your GitHub Pages link)*

---

## ✨ Key Features

* **YouTube URL & Instant Sample Videos:** Paste any YouTube link (with real embedded playback) or test immediately with built-in sample podcasts and interviews.
* **AI Viral Hook Detection:** Automatically surfaces top-scoring moments with timestamps, viral scores, and editable transcripts.
* **Live 9:16 Vertical Studio Preview:** Real-time karaoke-style word highlighting with customizable aspect ratios (`9:16`, `1:1`, `4:5`), caption placement, highlight colors, layout splits, and one-click filler-word removal (`um`, `uh`, `like`).
* **5 Creator Caption Templates:** *Hormozi Bold*, *Clean Minimal*, *Neon Pop*, *Podcast Split*, and *Cinematic*.
* **Real `.SRT` Caption Export:** Generate and download properly formatted `.srt` subtitle files directly from your edited transcripts.
* **Indian Rupee (INR) Pricing & Checkout Flow:**
  * **Starter Creator Pass:** ₹150 flat (GST inclusive) for **60 processing minutes** (~20 viral Reels, 1080p HD, no watermark, credits never expire).
  * Monthly/Yearly plans (`Creator` & `Pro Studio`) plus pay-as-you-go credit top-ups.
  * Interactive **UPI / QR**, **Credit/Debit Card**, and **NetBanking** checkout with promo codes (`MINT20`, `INDIA10`), optional business GSTIN, and downloadable GST receipts.
* **Zero Build Step:** Built as a single self-contained `index.html` file with automatic browser `localStorage` persistence for credits, clips, and payment history.

---

## 🚀 Quick Start (Host on GitHub Pages)

1. Rename `clipsyou.html` to **`index.html`** and place it in the root of this repository alongside this `README.md`.
2. Push both files to your GitHub repository (`main` branch).
3. Go to **Settings → Pages**.
4. Under **Build and deployment → Branch**, select **`main`** and **`/ (root)`**, then click **Save**.
5. Your live customer demo will be online within a minute at:
   ```
   https://<your-github-username>.github.io/<repository-name>/
   ```

---

## 💻 Run Locally

No dependencies or build tools required:

```bash
git clone https://github.com/<your-github-username>/<repository-name>.git
cd <repository-name>
```

Double-click `index.html` (or serve with any static server like `npx serve .`) to open **ReelMint** in your browser.

---

## 🎯 Customer Demo Tips

* **Fresh Pitch Every Time:** Open your live link in an **Incognito / Private window** so new prospects see the clean `0 mins · ₹150` onboarding experience.
* **Promo Codes to Demo:** Try `MINT20` (20% off) or `INDIA10` (10% off) during checkout.
* **Interactive Transcript Editing:** Edit any word in a moment's transcript box to show the 9:16 karaoke preview updating live.

---

## 🛠️ Tech Stack

* **Frontend:** HTML5, Tailwind CSS (CDN), Vanilla JavaScript, Lucide Icons
* **Persistence:** Browser `localStorage` (ready to connect to Supabase/Firebase + Razorpay backend for production)

---

## 📄 License

This project is intended for product demonstration and commercial development by **ReelMint**.