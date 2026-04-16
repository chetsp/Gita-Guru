# 🦚 Gita Guru — Bhagavad Gita for Everyone

> An AI-powered, multilingual Bhagavad Gita learning app for children and adults of all ages — with animated characters, comic story mode, streaks, badges, and audio narration.

---

## 🌟 Live Demo

Deploy via GitHub Pages → `https://YOUR_USERNAME.github.io/gita-guru/`

---

## 📸 Features

### 📖 Learn Mode
- Explains **all 18 chapters** and every verse in child-friendly language
- **26+ languages** — English, Hindi, Tamil, Telugu, Bengali, Sanskrit, Spanish, French, Arabic, Japanese, Chinese, and many more
- Original **Sanskrit verse** displayed for every selection
- AI-generated explanations include a fun story analogy, a life lesson, and a "Try This Today" activity

### 🎨 Story / Comic Mode
- Pick any chapter and generate a **4-panel illustrated comic story**
- Each panel has scene emojis, a caption, and a child-friendly narrative
- Fully translated into any of the 26+ supported languages

### 🔊 Audio Narration
- Text-to-speech reads the explanation aloud in the selected language
- Play, Pause, Resume, and Stop controls
- Adjustable playback speed (0.5× to 1.5×) — great for young learners
- Automatically picks a voice matched to the selected language

### 🔥 Streaks & Gamification
- **Daily streak tracker** — see which days this week you've learned
- **XP system** — earn 25 XP per verse, 40 XP for Story Mode
- **6 levels** — Seeker → Student → Warrior → Devotee → Sage → Guru
- **12 unlockable badges** — First Step, On Fire!, Polyglot, Gita Guru, and more
- **Badge toast notifications** with confetti 🎉

### 🎭 Animated Krishna Character
- Hand-crafted SVG Krishna with peacock feather, flute, and golden crown
- Reacts to every action — speaks, bobs, and delivers messages in the speech bubble

---

## 🚀 Getting Started

### Prerequisites
- A modern browser (Chrome, Firefox, Safari, Edge)
- An **Anthropic API key** — get one at [console.anthropic.com](https://console.anthropic.com)

### Run Locally

```bash
# 1. Clone the repo
git clone https://github.com/YOUR_USERNAME/gita-guru.git
cd gita-guru

# 2. Open in browser
open gita-guru-v2.html
# OR use a local server:
npx serve .
```

> **Note:** The app calls the Anthropic API directly from the browser. This works out of the box on claude.ai artifacts. For standalone hosting, you may need a proxy to protect your API key (see Deployment section).

---

## 🌍 Supported Languages

| Region | Languages |
|--------|-----------|
| 🇮🇳 India | Hindi, Tamil, Telugu, Bengali, Kannada, Malayalam, Marathi, Gujarati, Punjabi, Urdu |
| 🌏 Asia | Japanese, Chinese, Korean, Indonesian, Vietnamese, Thai |
| 🌍 Global | English, Spanish, French, German, Portuguese, Russian, Arabic, Italian, Turkish, Swahili |

---

## 🏗️ Tech Stack

| Layer | Technology |
|-------|------------|
| Frontend | Vanilla HTML, CSS, JavaScript (no framework) |
| AI Engine | Anthropic Claude (`claude-sonnet-4-20250514`) |
| Fonts | Google Fonts — Baloo 2, Cinzel Decorative, Noto Sans |
| Audio | Web Speech API (built into browser) |
| Storage | sessionStorage (in-session progress) |
| Hosting | GitHub Pages |

---

## 📂 File Structure

```
gita-guru/
├── gita-guru-v2.html    # Main app — single file, zero dependencies
├── README.md            # This file
└── (optional) index.html → rename gita-guru-v2.html for cleaner URLs
```

---

## 🎖️ Badge System

| Badge | Icon | How to Earn |
|-------|------|-------------|
| First Step | 🌱 | Explain your first verse |
| Curious Seeker | 🔍 | Learn 5 verses |
| Young Scholar | 📚 | Learn 10 verses |
| Dharma Warrior | ⚔️ | Explore 3 chapters |
| Devoted One | ❤️ | Reach Chapter 12 (Bhakti Yoga) |
| On Fire! | 🔥 | Maintain a 3-day streak |
| Week Warrior | 🌟 | Maintain a 7-day streak |
| Polyglot | 🌍 | Learn in 3 different languages |
| Wise Sage | 🧙 | Learn 25 verses |
| Gita Guru | 🦚 | Master 50 verses |
| Chapter Master | 🏛️ | Explore all 18 chapters |
| Storyteller | 🎭 | Use Story Mode |

---

## 🌐 Deployment to GitHub Pages

```bash
# 1. Rename for cleaner URL (optional)
mv gita-guru-v2.html index.html

# 2. Initialize and push
git init
git add .
git commit -m "🕉️ Launch Gita Guru"
git remote add origin https://github.com/YOUR_USERNAME/gita-guru.git
git branch -M main
git push -u origin main

# 3. Enable GitHub Pages
# → Settings → Pages → Deploy from branch → main → / (root) → Save
```

Your app will be live at: `https://YOUR_USERNAME.github.io/gita-guru/`

---

## 🔐 API Key Security

The current setup calls the Anthropic API directly from the browser (suitable for personal use and claude.ai artifacts). For public deployment:

**Option A — Serverless proxy (recommended)**
```
Browser → Your Vercel/Netlify function → Anthropic API
```
Store your key as an environment variable, never in client-side code.

**Option B — Rate-limited backend**
Deploy a simple Node.js/Express server that forwards requests with your key server-side.

---

## 📖 The Bhagavad Gita — Quick Reference

| Chapter | Name | Topic |
|---------|------|-------|
| 1 | Arjuna's Dilemma | Arjuna feels sad and confused before the battle |
| 2 | Sankhya Yoga | Krishna explains the eternal soul and duty |
| 3 | Karma Yoga | Doing duties without expecting rewards |
| 4 | Jnana Yoga | The path of knowledge and wisdom |
| 5 | Karma Sanyasa | Renouncing the fruits of action |
| 6 | Dhyana Yoga | Meditation and self-control |
| 7 | Jnana Vijnana | Knowing God in all things |
| 8 | Aksara Brahma | The eternal, the imperishable |
| 9 | Raja Vidya | The royal knowledge and secret |
| 10 | Vibhuti Yoga | God's divine glories and powers |
| 11 | Visvarupa | Arjuna sees God's universal form |
| 12 | Bhakti Yoga | The path of devotion and love |
| 13 | Kshetra Yoga | The body, soul, and the knower |
| 14 | Gunatraya | Three qualities of nature |
| 15 | Purushottama | The supreme person |
| 16 | Daivasura | Divine and demonic natures |
| 17 | Sraddhatraya | Three types of faith |
| 18 | Moksha Yoga | Liberation and the final teaching |

---

## 🤝 Contributing

Contributions are welcome! Ideas for future features:
- Quiz mode with stars after each verse
- Offline mode with cached explanations
- Parent dashboard and progress reports
- Voice input ("Krishna, what does Chapter 4 say about anger?")
- More character animations and scenes

To contribute:
1. Fork the repo
2. Create a feature branch: `git checkout -b feature/quiz-mode`
3. Commit your changes: `git commit -m '✨ Add quiz mode'`
4. Push and open a Pull Request

---

## 📜 License

This project is open source under the [MIT License](LICENSE).

The Bhagavad Gita is an ancient Hindu scripture in the public domain. AI-generated explanations are for educational purposes.

---

## 🙏 Acknowledgements

- **Anthropic Claude** — AI explanations and story generation
- **Bhagavad Gita** — eternal wisdom from the Mahabharata
- **Google Fonts** — Baloo 2, Cinzel Decorative, Noto Sans
- **Web Speech API** — browser-native audio narration

---

<p align="center">
  Made with 🧡 and 🕉️ for learners everywhere<br>
  <em>"Let right deeds be thy motive, not the fruit which comes from them." — Bhagavad Gita 2.47</em>
</p>
