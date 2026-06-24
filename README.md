# 🌿 Healthy Life — Vitamins & Minerals Advisor
### by iCreators

> An AI-powered, evidence-based vitamins and minerals clinical advisory web application. Built for healthcare practitioners, wellness coaches, and health-conscious individuals.

---

## 📋 Table of Contents

- [Project Overview](#project-overview)
- [Features](#features)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [How It Works](#how-it-works)
- [Deployment Guide — Vercel](#deployment-guide--vercel)
- [Environment Variables](#environment-variables)
- [API Route](#api-route)
- [Knowledge Base](#knowledge-base)
- [Safety Rules](#safety-rules)
- [UI Design System](#ui-design-system)
- [Responsive Breakpoints](#responsive-breakpoints)
- [Future Development Ideas](#future-development-ideas)
- [Known Limitations](#known-limitations)
- [Credits & Sources](#credits--sources)

---

## 🧭 Project Overview

**Healthy Life** is a stateless, single-page web application that provides personalised vitamins and minerals nutritional advice using AI (Groq API with Llama 3.3 70B). 

Users fill in a health profile form (age, sex, diet, symptoms, goals, medications) and receive a structured, evidence-based nutritional assessment. They can also ask free-form questions in the chat tab.

The app has **no database**, **no user accounts**, and **no data storage** — every session starts fresh. The Groq API key is stored securely as a Vercel server-side environment variable and is never exposed to the browser.

---

## ✨ Features

| Feature | Description |
|---|---|
| **Health profile intake form** | Collects age, sex, life stage, diet, symptoms, goals, medications, supplements |
| **Personalised AI assessment** | Submits full profile to AI and returns structured nutritional assessment |
| **Free-form chat** | Ask any question about vitamins, minerals, food sources, drug interactions |
| **Quick topic cards** | 6 pre-built question cards for common health queries |
| **Fixed layout** | Header, tabs, and input bar are all fixed — only content scrolls |
| **Fully responsive** | Works on desktop, tablet, and mobile |
| **Dark mode** | Automatic dark mode via CSS `prefers-color-scheme` |
| **No login required** | Completely open, no accounts or auth |
| **Serverless API proxy** | API key hidden on server — never exposed in browser |
| **AI safety rules** | 10 hardcoded clinical guardrails in every AI call |

---

## 🛠 Tech Stack

| Layer | Technology | Purpose |
|---|---|---|
| **Frontend** | HTML5 + CSS3 + Vanilla JS | Single file, no framework needed |
| **Icons** | Tabler Icons (CDN) | UI icons throughout the app |
| **AI Model** | Llama 3.3 70B via Groq API | Fast, free inference |
| **API Proxy** | Vercel Serverless Function (Node.js) | Hides API key from browser |
| **Hosting** | Vercel (free tier) | Global CDN, zero config deployment |
| **Fonts** | System font stack | No external font dependency |

---

## 📁 Project Structure

```
healthylife/
│
├── index.html          # Complete frontend — all HTML, CSS, and JS in one file
│
├── api/
│   └── chat.js         # Vercel serverless function — proxies requests to Groq API
│
└── README.md           # This file — full project documentation
```

> **Important:** The `api/` folder must be at the root level. Vercel automatically detects it and deploys `chat.js` as a serverless function at the `/api/chat` endpoint.

---

## ⚙️ How It Works

### User Flow

```
User opens app
      │
      ▼
Fills in My Profile form (age, sex, diet, symptoms, goals, meds, supplements)
      │
      ▼
Clicks "Get my personalised nutrition advice"
      │
      ▼
App builds a structured prompt from the profile data
      │
      ▼
Frontend sends POST to /api/chat (our serverless function)
      │
      ▼
api/chat.js reads GROQ_API_KEY from Vercel env, calls Groq API
      │
      ▼
Groq returns AI response
      │
      ▼
Frontend formats and displays the response in the chat panel
```

### API Call Chain

```
Browser → /api/chat (Vercel serverless) → Groq API → Llama 3.3 70B → Response
```

The browser **never contacts Groq directly**. The API key lives only on the server.

---

## 🚀 Deployment Guide — Vercel

### Prerequisites
- A free [Vercel account](https://vercel.com)
- A free [Groq API key](https://console.groq.com) (starts with `gsk_`)
- A free [GitHub account](https://github.com)

### Step 1 — Set up GitHub repository

1. Go to [github.com](https://github.com) and create a new repository named `healthylife`
2. Upload your files maintaining this exact structure:
   ```
   healthylife/
   ├── index.html
   ├── api/
   │   └── chat.js
   └── README.md
   ```
3. Commit and push

### Step 2 — Deploy to Vercel

1. Go to [vercel.com](https://vercel.com) and sign in
2. Click **Add New → Project**
3. Click **Import** next to your `healthylife` GitHub repository
4. Leave all settings as default — Vercel auto-detects the `api/` folder
5. Click **Deploy**
6. Wait ~30 seconds — your app is live at `healthylife.vercel.app`

### Step 3 — Add your Groq API key

1. In Vercel dashboard → your project → **Settings** tab
2. Click **Environment Variables** in the left sidebar
3. Click **Add New**:
   - **Name:** `GROQ_API_KEY`
   - **Value:** your full Groq key (e.g. `gsk_abc123...`)
   - **Environments:** Production, Preview, Development (select all)
4. Click **Save**
5. Go to **Deployments** tab → click the 3-dot menu on latest deployment → **Redeploy**
6. Done — your app is live and the API key is securely hidden

### Step 4 — Optional: Custom domain

1. Vercel dashboard → your project → **Settings → Domains**
2. Add your domain (e.g. `healthylife.icreators.com`)
3. Follow DNS instructions — free SSL certificate included

---

## 🔑 Environment Variables

| Variable | Value | Where to get it |
|---|---|---|
| `GROQ_API_KEY` | `gsk_...` | [console.groq.com](https://console.groq.com) → API Keys → Create API Key |

> **Security note:** This key is only ever read by `api/chat.js` on the server. It is never sent to the browser or included in any HTML, CSS, or JS files.

---

## 🔌 API Route

### `POST /api/chat`

**File:** `api/chat.js`

**Purpose:** Acts as a secure proxy between the frontend and the Groq API. Reads the `GROQ_API_KEY` environment variable and forwards the request to Groq.

**Request body** (sent from `index.html`):
```json
{
  "model": "llama-3.3-70b-versatile",
  "max_tokens": 900,
  "temperature": 0.4,
  "messages": [
    { "role": "system", "content": "..." },
    { "role": "user", "content": "..." }
  ]
}
```

**Response:** Passes through the full Groq API response object.

**Error handling:**
- Returns `405` if method is not POST
- Returns `500` if `GROQ_API_KEY` is not set
- Passes through Groq error status codes

**To swap AI provider:** Replace the fetch URL in `api/chat.js` from `https://api.groq.com/openai/v1/chat/completions` to any OpenAI-compatible endpoint (OpenAI, Together AI, OpenRouter, etc.) and update the Authorization header accordingly.

---

## 📚 Knowledge Base

The AI system prompt embeds the full NutriSage knowledge base covering:

### Vitamins Covered (13)
| Vitamin | Key Notes |
|---|---|
| A (Retinol / Beta-Carotene) | Fat-soluble; UL 3000 mcg; toxic in excess; beta-carotene + smoking = lung cancer risk |
| B1 (Thiamine) | Depleted by alcohol; Wernicke's risk |
| B2 (Riboflavin) | Light-sensitive; migraine prevention at 400mg |
| B3 (Niacin) | Flushing above 30mg; pellagra prevention |
| B5 (Pantothenic Acid) | Found in almost all foods; deficiency rare |
| B6 (Pyridoxine) | UL 100mg; sensory neuropathy above UL |
| B7 (Biotin) | Falsifies lab tests above 1mg; avidin in raw eggs blocks absorption |
| B9 (Folate / Folic Acid) | Critical in pregnancy; masks B12 deficiency |
| B12 (Cobalamin) | Only in animal foods; vegans must supplement; silent neurological damage |
| C (Ascorbic Acid) | Iron absorption synergy; UL 2000mg |
| D (Calciferol D2/D3) | Requires Mg and K2; D3 preferred; check blood levels |
| E (Tocopherol) | High dose + warfarin = contraindicated |
| K (K1/K2) | K2 MK-7 best form; critical with warfarin |

### Minerals Covered (14)
| Mineral | Key Notes |
|---|---|
| Calcium | Separate from iron 2-4h; max 500mg per dose |
| Magnesium | Deficiency in 50-60% of people; essential for Vit D activation |
| Iron | Most common deficiency worldwide; pair with Vit C |
| Zinc | Depletes copper above 25mg/day |
| Selenium | Brazil nuts highly variable; narrow therapeutic window |
| Iodine | Critical in pregnancy; sea salt NOT iodised |
| Potassium | Needs magnesium to maintain levels |
| Sodium | Excess is the problem; focus on reduction |
| Copper | Depleted by excess zinc supplementation |
| Manganese | Dietary deficiency rare |
| Chromium | Modest blood sugar benefit; evidence limited |
| Fluoride | Via water and toothpaste mainly |
| Phosphorus | Abundant in diet; rarely deficient |
| Boron | Bone metabolism cofactor |

### Key Drug-Nutrient Interactions in System Prompt
- Metformin → depletes B12 (monitor annually)
- PPIs (omeprazole) → deplete Mg and B12
- Warfarin → Vit K antagonism; high Vit E contraindicated
- Thiazide diuretics → deplete Mg and K
- Isoniazid (TB drug) → depletes B6 and niacin
- Levodopa → do not combine with high-dose B6
- Anticonvulsants → deplete folate, Vit D, biotin

---

## 🛡 Safety Rules

Ten clinical guardrails are hardcoded into the AI system prompt and fire on every request:

1. **B12 + Folate masking** — Never treat anaemia with folate without checking B12 first
2. **Iron toxicity screen** — Never recommend iron to men or post-menopausal women without confirmed deficiency
3. **Warfarin interaction** — Always flag Vit K and high-dose Vit E for anticoagulant users
4. **Zinc-Copper depletion** — Always co-supplement copper if Zinc > 25mg/day
5. **Biotin lab interference** — Stop biotin 48-72h before blood tests
6. **Vitamin D trio** — Always pair Vit D with Magnesium and K2
7. **Smoker beta-carotene** — Never recommend high-dose beta-carotene to smokers
8. **Pregnancy ULs** — Vit A retinol max 3000 mcg; iodine and folate critical
9. **Lab testing first** — Always recommend blood tests before supplementing iron, D, B12, zinc
10. **Consult doctor** — Every response ends with a reminder to consult a healthcare professional

---

## 🎨 UI Design System

### Colour Palette
```css
--green:        #1D9E75   /* Primary brand green */
--green-dark:   #0F6E56   /* Hover states */
--green-light:  #E1F5EE   /* Selected state backgrounds */
--green-mid:    #5DCAA5   /* Typing dots, accents */
--green-deep:   #085041   /* Text on green backgrounds */
--bg:           #F4F7F4   /* Page background */
--surface:      #ffffff   /* Cards, header, input bar */
--surface2:     #F0F4F1   /* Input field background */
--text:         #1a1f1a   /* Primary text */
--text2:        #4a5a4a   /* Secondary text */
--text3:        #7a8a7a   /* Placeholder, hints */
```

### Dark Mode
All colours automatically switch via `@media (prefers-color-scheme: dark)` — no JS needed.

### Typography
- **Font stack:** `-apple-system, BlinkMacSystemFont, 'Segoe UI', system-ui, sans-serif`
- **Section labels:** 12px, 700 weight, uppercase, letter-spacing 0.06em
- **Button text:** 13–14px, 600 weight
- **Chat bubbles:** 15–16px, 1.8 line-height
- **Response sections (desktop):** 16–17px, 700 weight, green colour

### Fixed Layout Heights
```css
--header-h:  76px   /* Top header */
--tab-h:     52px   /* Tab bar */
--input-h:   90px   /* Bottom input bar */
```

### Logo
Custom inline SVG — stylised human figure/plant hybrid:
- Circle head with central dot
- Vertical stem body
- Two branching arms representing growth
- Small branch leaves at top
- Gradient fill: `#1D9E75` to `#085041`

---

## 📱 Responsive Breakpoints

| Breakpoint | Changes |
|---|---|
| `> 860px` | Max content width 860-900px, centred; larger font sizes in chat |
| `≤ 640px` | Header and tab heights reduced; padding reduced; 4-col grid → 2-col |
| `≤ 380px` | 2-col and 3-col grids → 1-col |

---

## 🔮 Future Development Ideas

### Short Term
- [ ] **PDF report export** — Generate downloadable nutrition report from profile + AI response
- [ ] **Print view** — Clean print stylesheet for clinicians
- [ ] **Share button** — Copy AI response as formatted text
- [ ] **Response regeneration** — Retry button on AI responses
- [ ] **Character counter** — Show remaining tokens or word count

### Medium Term
- [ ] **Supplement timing planner** — Visual morning/midday/evening schedule builder
- [ ] **Drug interaction checker** — Dedicated tab; user enters medications and gets full interaction report
- [ ] **Food source finder** — Search by nutrient and get ranked food table with quantities
- [ ] **Symptom checker** — Map symptoms to likely deficiencies with priority ranking
- [ ] **Lab results upload** — Parse uploaded blood test PDF and contextualise results

### Long Term
- [ ] **User accounts + Supabase** — Save conversation history and supplement plans
- [ ] **Multi-language support** — Claude translation layer for non-English users
- [ ] **Clinician mode** — Generate formal clinical report (Word/PDF) with citations
- [ ] **Vector search (Pinecone)** — RAG pipeline over the full NutriSage reference document
- [ ] **Mobile app** — React Native wrapper for iOS and Android
- [ ] **White-label API** — Embed as widget in third-party health apps
- [ ] **n8n automation** — Follow-up reminders, lab test alerts, email reports

### AI Model Upgrades
- Swap `llama-3.3-70b-versatile` for any OpenAI-compatible model by updating `api/chat.js`
- Consider `claude-sonnet-4-6` via Anthropic API for stronger clinical reasoning
- Add streaming responses for faster perceived performance

---

## ⚠️ Known Limitations

| Limitation | Details |
|---|---|
| **No memory between sessions** | Stateless — refresh clears all conversation history |
| **Groq rate limits** | Free tier has per-minute and per-day token limits — may throttle under heavy use |
| **No file upload** | Cannot accept blood test PDFs or supplement label photos in current version |
| **English only** | System prompt and UI are English-only |
| **No real-time data** | AI knowledge has a training cutoff — drug interaction info should be verified |
| **Not a medical device** | App is for educational purposes only — not a substitute for clinical advice |
| **Groq free tier** | If traffic increases significantly, paid Groq tier may be needed |

---

## 📖 Credits & Sources

### Knowledge Base Sources
- **NIH Office of Dietary Supplements (ODS)** — Fact Sheets for Health Professionals (2024)
- **World Health Organization (WHO)** — Micronutrient Guidelines
- **Academy of Nutrition and Dietetics** — Position Papers
- **PMC / PubMed** — Peer-reviewed literature
- **Mayo Clinic** — Clinical Reference
- **GoodRx Clinical Reference** — Drug-nutrient interactions

### Original Blueprint
Based on the **NutriSage AI Blueprint** — a professional AI use-case design document covering:
- 6-tool system architecture (Claude, n8n, Gemini, Pinecone, React, Supabase)
- RAG knowledge retrieval pipeline design
- 10 clinical safety guardrail specifications
- Full input/output design specifications
- System prompt template for AI vitamin/mineral advisory agents

### Tools & Services
- [Groq](https://groq.com) — Free AI inference API
- [Vercel](https://vercel.com) — Free hosting and serverless functions
- [Tabler Icons](https://tabler.io/icons) — Open source icon library

---

## 📄 Licence

&copy; 2025 iCreators. All rights reserved.

Built with care for people who want to understand their nutritional health.

---

> **Medical Disclaimer:** Healthy Life is for educational and informational purposes only. It is not a substitute for professional medical advice, diagnosis, or treatment. Always seek the advice of your physician or other qualified health provider before starting any supplement or making changes to your diet or medication.
