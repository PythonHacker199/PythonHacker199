<!-- ░░ header ░░ -->
<p align="center">
  <img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:0d1117,50:1f6feb,100:8957e5&height=200&section=header&text=Suprabha%20Ghosh&fontSize=46&fontColor=ffffff&animation=fadeIn&fontAlignY=36&desc=build%20%C2%B7%20break%20%C2%B7%20ship&descSize=18&descAlignY=58" />
</p>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=20&duration=2800&pause=900&color=58A6FF&center=true&vCenter=true&width=620&lines=%24+whoami+%E2%86%92+Suprabha+Ghosh;backend+builder+%C2%B7+AI+integrator;%F0%9F%A5%89+3rd+Prize+%E2%80%94+NIVARA+AI;member+%40+The+CodeBreakers+Club;currently+compiling%3A+JARVIS..." alt="typing intro" />
</p>

<p align="center">
  <a href="mailto:pythonhacker9@gmail.com"><img src="https://img.shields.io/badge/Email-0d1117?style=for-the-badge&logo=gmail&logoColor=EA4335" /></a>
  <a href="https://www.linkedin.com/in/suprabha-ghosh-a9a164335/"><img src="https://img.shields.io/badge/LinkedIn-0d1117?style=for-the-badge&logo=linkedin&logoColor=0A66C2" /></a>
  <img src="https://komarev.com/ghpvc/?username=PythonHacker199&style=for-the-badge&color=1f6feb&label=PROFILE+VIEWS" />
</p>

```text
      .--------.        suprabha@PythonHacker199
     / .------. \       ------------------------
    / /        \ \      Host      : RCOEM, Nagpur
    | |        | |      Branch    : ECS, Year 1
    | |        '-'      Club      : The CodeBreakers Club
  .-'-'------------.    Role      : backend builder, AI integrator
  |   .--------.   |    Langs     : Python, C, C++, TypeScript
  |   | >_ 01  |   |    Stack     : React, FastAPI, Firebase, Flutter
  |   '--------'   |    Live apps : 5
  |    [ #  # ]    |    Trophies  : 3rd Prize @ Shrijan (NSS)
  '----------------'    Building  : JARVIS
                        Learning  : DSA, competitive programming
                        Uptime    : shipping since before college
                        Status    : [||||||||||------] compiling...
```

> I build things, break them, and fix them before the deadline.
> First-year ECS at RCOEM. Writing code since before college.

---

## 🔓 `cd ~/codebreakers`

Joined **The CodeBreakers Club**. I write the minutes for club meetings and applied for the **Technical (frontend + backend)**, **Competitive Programming**, and **Content** domains.

---

## 🛠️ `ls ~/projects`

> Tap any project to expand it.

<details>
<summary><b>🌤️ DhariniGPT</b>: bilingual AI weather intelligence · <i>Team AETHERX · I built the backend</i></summary>
<br/>

<a href="https://dharinigpt.vercel.app"><img src="https://img.shields.io/badge/%E2%96%B6_live-0d1117?style=for-the-badge&logoColor=white" /></a>

- **FastAPI backend:** weather/AQI proxy with SQLite caching, geocoding, saved locations, AI chat endpoint
- **Swappable AI layer:** OpenAI, Anthropic, or Gemini via a single `AI_PROVIDER` env var, tested end-to-end on all three
- **Built to fail gracefully:** if the backend is down, the frontend calls Open-Meteo directly
- Team features: forecasts, US AQI, 5-minute alerts, Leaflet live map with wind/rain/USGS quakes, a "living sky" UI

```mermaid
flowchart LR
  UI[React frontend] -->|"/api/weather"| API[FastAPI]
  UI -.->|"backend down"| OM[(Open-Meteo)]
  API --> DB[(SQLite cache)] --> OM
  API -->|"/api/weather/chat"| P{{AI_PROVIDER}}
  P --> O[OpenAI]
  P --> A[Anthropic]
  P --> G[Gemini]
```

`FastAPI` `Python` `SQLite` `React` `TypeScript` `Leaflet`

</details>

<details>
<summary><b>🏛️ NIVARA AI</b>: multilingual welfare navigator · <i>🥉 3rd Prize, Shrijan (NSS) · Team Saras</i></summary>
<br/>

<a href="https://nivara-team-saras.web.app/"><img src="https://img.shields.io/badge/%E2%96%B6_live-0d1117?style=for-the-badge&logoColor=white" /></a>

*"From need to benefit."* AI-assisted, multilingual app that helps citizens complete government welfare scheme applications. It checks **document readiness** and flags likely rejection causes before they submit.

`AI` `Multilingual` `Firebase` `Civic Tech`

</details>

<details>
<summary><b>🎉 Evently</b>: AI event planner · <i>PromptWars · solo</i></summary>
<br/>

<a href="https://evently-214949745569.asia-south1.run.app/"><img src="https://img.shields.io/badge/%E2%96%B6_live-0d1117?style=for-the-badge&logoColor=white" /></a>

Describe a wedding, birthday, or community event and Evently generates a **personalised event plan**. Built solo and deployed on **Google Cloud Run**.

`AI` `Google Cloud Run`

</details>

<details>
<summary><b>✅ LIXR Fitness AI</b>: offline-first habit tracker PWA · <i>solo</i></summary>
<br/>

<a href="https://lixr-fitness.web.app/"><img src="https://img.shields.io/badge/%E2%96%B6_live-0d1117?style=for-the-badge&logoColor=white" /></a>

- Firebase cloud sync, calendar heatmap, analytics, achievements, drag-and-drop
- Custom ink/paper design system (Fraunces + Manrope)
- **3 architecture pivots:** React Native/Expo → browser React → Vite PWA
- Fixed bugs in the leveling formula, persistence layer, and heatmap date ranges; trimmed the bundle

`React` `TypeScript` `Vite` `Tailwind` `Firebase` `PWA`

</details>

<details>
<summary><b>📂 Awarna</b>: the smart hybrid organizer · <i>team project</i></summary>
<br/>

<a href="https://awarnaorganiser.web.app/"><img src="https://img.shields.io/badge/%E2%96%B6_live-0d1117?style=for-the-badge&logoColor=white" /></a>

A physical indexed binder + a mobile app that tells you **where the paper original physically is** (binder + pocket), not just what it is. AI/OCR scanning auto-fills document details.

`Flutter` `OCR` `AI`

</details>

<details>
<summary><b>🗣️ Civic Feedback → Infra Priorities</b>: GDG program hackathon · <i>team of 4 · backend lead</i></summary>
<br/>

Multilingual Digital Public Good that collects citizen requests via voice, text, and messaging apps and ranks them into infrastructure priorities. I own **backend & integration** on Firebase with Gemini, Cloud Speech-to-Text, and Vertex AI.

`Firebase` `Gemini` `Vertex AI` `Speech-to-Text`

</details>

<details>
<summary><b>🤖 JARVIS</b>: voice-powered AI agent for my laptop · <i>🚧 building now</i></summary>
<br/>

A voice assistant that can use the terminal, create files, send messages, and operate my Windows laptop. **It acts only after I approve each action.** Runs at zero cost on free APIs (OpenRouter) or local models.

`Python` `LLM agents` `OpenRouter`

</details>

<details>
<summary><b>📈 Quant trading systems</b>: Python, weekly/monthly horizon · <i>🚧 in progress</i></summary>
<br/>

Moved from Pine Script to Python for full control over data and backtesting. Yahoo Finance data pipeline. Next up: a **NIFTY momentum strategy** and a **crypto order-book microstructure** project.

`Python` `yfinance`

</details>

---

## 🏆 `cat quest_log.md`

| Event | What I built | Role | Result |
|---|---|---|---|
| Shrijan (NSS) | NIVARA AI | Team Saras | 🥉 **3rd Prize** |
| PromptWars | Evently | Solo | Live on Cloud Run |
| GDG Civic-Tech program | Civic feedback platform | Backend lead | Submitted |
| Hackathon, Team AETHERX | DhariniGPT | Backend | Live on Vercel |
| IBM Bob 2.0 (lablab.ai) | 48-hour build | Solo | Participated |
| Titan Watch Face Challenge 2026 | Watch faces in Figma | Solo | Participated |

---

## ⚙️ `which --all tools`

<p align="center">
  <img src="https://skillicons.dev/icons?i=py,c,cpp,ts,js,react,vite,tailwind,threejs,flutter,dart,fastapi,firebase,sqlite,gcp,vercel,git,figma,obsidian&perline=10&theme=dark" />
</p>

---

## 📡 `git log --stat`

<p align="center">
  <img height="160" src="https://github-readme-stats.vercel.app/api?username=PythonHacker199&show_icons=true&theme=tokyonight&hide_border=true" />
  <img height="160" src="https://streak-stats.demolab.com?user=PythonHacker199&theme=tokyonight&hide_border=true" />
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/PythonHacker199/PythonHacker199/output/github-snake-dark.svg" />
    <img alt="snake eating my contribution graph" src="https://raw.githubusercontent.com/PythonHacker199/PythonHacker199/output/github-snake.svg" />
  </picture>
</p>

<p align="center">
  <img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:8957e5,50:1f6feb,100:0d1117&height=110&section=footer" />
</p>
