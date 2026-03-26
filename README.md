# 💚 ArthSathi — AI Personal Finance Mentor for India

> **"95% of Indians don't have a financial plan. ArthSathi changes that — for free."**

ArthSathi is an AI-powered personal finance mentor built for every Indian — not just HNIs. It lives inside your browser, speaks in Hindi + English, and helps confused savers become confident investors.

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)
![Claude AI](https://img.shields.io/badge/Powered%20by-Claude%20AI-orange)

---

## 🚀 The Problem

| Traditional Financial Advisor | ArthSathi |
|---|---|
| ₹25,000+/year | **Free forever** |
| Serves only HNIs (₹50L+ wealth) | **Everyone** |
| 9am–5pm, Mon–Fri | **24/7** |
| English-only | **Hindi + English** |
| Complex jargon | **Simple everyday language** |
| Appointment needed | **Instant, always-on** |

---

## ✨ Features

### 🤖 AI Mentor (Claude-Powered)
- Real conversational AI that understands Indian finance
- Speaks Hindi + English naturally ("Bilkul!", "Bahut achha!")
- India-specific advice: SIP, ELSS, PPF, NPS, 80C, home loans
- Remembers conversation context throughout the session
- Quick-reply chips for common questions

### 🔐 Auth System
- **Register** with 3-step onboarding (Account → Profile → Goals)
- **Login** with email + password (stored securely with btoa encoding)
- Session management (30-day auto-expiry)
- Demo account pre-seeded: `demo@arthsathi.in` / `demo1234`

### 📊 Dashboard
- Personalised savings/spend stats based on your income
- Net Worth tracker (Assets vs Liabilities)
- Spending breakdown by category
- Financial Health Score (0–100)

### 🎯 Goals Tracker
- Add unlimited financial goals (Home, Education, Travel, etc.)
- Visual progress bars with emoji
- Target date and amount tracking
- Persistent across sessions (localStorage)

### 💰 Budget Tracker
- Log daily expenses by category
- Running total of monthly spend
- Delete entries

### 🧮 Calculators (all working offline)
- **SIP Calculator** — Monthly SIP → Maturity value with compound growth
- **EMI Calculator** — Loan amount → Monthly EMI, total interest
- **Tax Calculator** — Old vs New regime comparison (FY 2025-26 slabs)

### 📈 Investments View
- Portfolio overview (Mutual Funds, ELSS, PPF, Index Funds)
- Invested vs current value, returns %

### 📡 Market Pulse
- Nifty 50, Sensex, Gold, USD/INR at a glance

---

## 📁 Project Structure

```
arthsathi/
├── index.html          # Main dashboard (protected route)
├── login.html          # Login page
├── register.html       # 3-step registration
├── css/
│   ├── auth.css        # Styles for login & register pages
│   └── dashboard.css   # Styles for main dashboard
├── js/
│   ├── auth.js         # Shared auth utilities (requireAuth, logout, etc.)
│   └── dashboard.js    # Dashboard logic (chat, goals, budget, calculators)
├── README.md
└── LICENSE
```

---

## 🛠️ Setup & Running Locally

### 1. Clone the repository
```bash
git clone https://github.com/YOUR_USERNAME/arthsathi.git
cd arthsathi
```

### 2. Configure your Claude API Key

ArthSathi uses the [Anthropic Claude API](https://console.anthropic.com/) for AI chat.

Open `js/dashboard.js` and find the fetch call:
```javascript
const res = await fetch('https://api.anthropic.com/v1/messages', {
  method: 'POST',
  headers: {
    'Content-Type': 'application/json',
    'x-api-key': 'YOUR_API_KEY_HERE',        // ← Add your key here
    'anthropic-version': '2023-06-01',
    'anthropic-dangerous-direct-browser-access': 'true'
  },
  ...
});
```

> **⚠️ Security Note:** For production, never expose your API key in frontend code. Use a backend proxy (Node.js/Flask/Vercel function) that keeps the key server-side. This project is a demo/prototype.

### 3. Open in browser

Since it's pure HTML/CSS/JS, you can open directly:
```bash
# Option A: Just open the file
open login.html

# Option B: Use a local server (recommended)
npx serve .
# or
python3 -m http.server 8080
```

Then visit: `http://localhost:8080/login.html`

### 4. Demo credentials
```
Email:    demo@arthsathi.in
Password: demo1234
```

---

## 🌐 Deploy to GitHub Pages

1. Push to GitHub
2. Go to **Settings → Pages**
3. Set source to `main` branch, root `/`
4. Your app will be live at: `https://YOUR_USERNAME.github.io/arthsathi/login.html`

---

## 🔧 Tech Stack

| Layer | Technology |
|---|---|
| Frontend | Pure HTML5, CSS3, Vanilla JavaScript |
| AI | Anthropic Claude API (`claude-sonnet-4-20250514`) |
| Storage | Browser `localStorage` (no backend required) |
| Fonts | Google Fonts (Syne + DM Sans) |
| Deployment | GitHub Pages / Any static host |

---

## 📸 Screenshots

| Login | Register | Dashboard | AI Chat |
|---|---|---|---|
| Clean auth with split layout | 3-step onboarding | Stats + goals + market | Hindi/English AI mentor |

---

## 🗺️ Roadmap

- [ ] Backend auth (Node.js + MongoDB)
- [ ] Real market data (NSE/BSE API)
- [ ] UPI-linked expense auto-import
- [ ] Push notifications for nudges
- [ ] PWA / Mobile app
- [ ] WhatsApp bot integration
- [ ] Multi-language (Tamil, Telugu, Kannada, Bengali)

---

## 🤝 Contributing

Pull requests are welcome! For major changes, please open an issue first.

```bash
git checkout -b feature/your-feature
git commit -m 'Add: your feature'
git push origin feature/your-feature
```

---

## 📄 License

MIT License — see [LICENSE](LICENSE) for details.

---

## 👨‍💻 Author

Built with ❤️ for India's 95% — the savers who deserve better.

> *"Make financial planning as accessible as checking WhatsApp."*

---

⭐ **Star this repo** if ArthSathi helped you think about personal finance differently!
