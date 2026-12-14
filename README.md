<img src="assets/hero.svg" width="100%" alt="Rajiv Agarwal. AI engineering, ML and software, Mumbai. A typed line cycles through what he builds, MONDAY's boot-sound waveform pulses in cyan, and six real Rocket-Land landing paths draw down onto the pad inside amber tracking brackets." />

I build voice-first assistants and software that acts on live inputs, from a spoken request to a rocket's sensor feed. I'm a third-year IT undergraduate at Fr. C. Rodrigues Institute of Technology (FCRIT), Navi Mumbai, and I'm looking for AI engineering, ML and software development internships.

<a href="https://rajiv-agarwal-portfolio.vercel.app/"><img src="https://img.shields.io/badge/Portfolio-121417?style=for-the-badge&logo=vercel&logoColor=F5F2EA" alt="Portfolio" /></a> <a href="https://www.linkedin.com/in/rajiv-agarwal221/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=data:image/svg%2bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI+PHBhdGggZmlsbD0id2hpdGUiIGQ9Ik0yMC40NSAyMC40NWgtMy41NnYtNS41N2MwLTEuMzMtLjAzLTMuMDQtMS44NS0zLjA0LTEuODUgMC0yLjEzIDEuNDUtMi4xMyAyLjk0djUuNjdIOS4zNVY5aDMuNDF2MS41NmguMDVjLjQ4LS45IDEuNjQtMS44NSAzLjM3LTEuODUgMy42IDAgNC4yNyAyLjM3IDQuMjcgNS40NnY2LjI4ek01LjM0IDcuNDNhMi4wNiAyLjA2IDAgMSAxIDAtNC4xMyAyLjA2IDIuMDYgMCAwIDEgMCA0LjEzek03LjEyIDIwLjQ1SDMuNTZWOWgzLjU2djExLjQ1ek0yMi4yMiAwSDEuNzdDLjc5IDAgMCAuNzcgMCAxLjcydjIwLjU2QzAgMjMuMjMuNzkgMjQgMS43NyAyNGgyMC40NWMuOTggMCAxLjc4LS43NyAxLjc4LTEuNzJWMS43MkMyNCAuNzcgMjMuMiAwIDIyLjIyIDB6Ii8+PC9zdmc+" alt="LinkedIn" /></a> <a href="mailto:workspace220106@gmail.com"><img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>


<img src="assets/divider.svg" width="100%" alt="" />

## ⚡ Selected work

### 🎙️ MONDAY

A voice assistant for a Windows laptop that sends each request to the cheapest model that can handle it.

<img src="assets/monday.webp" alt="MONDAY's interface running locally: a particle reactor in Three.js, a telemetry rail, the mic waveform and a composer with the lane picker set to Auto." width="100%" />

Say *"Hey Monday, where is my resume?"* and the action agent (`gpt-oss-120b` on Groq) runs its `find_file` tool over Desktop, Documents and Downloads and names the newest match. *"Play lofi on YouTube"* opens the video with no model call. Harder work is routed to Claude Code, Codex, a local llama.cpp model or Hermes Agent.

**Proof:** a Node bridge with eight lanes, SQLite memory, approval-gated plans and 179 automated tests.

**[Read how MONDAY handles a request →](https://github.com/rajivagarwal221/Monday-AI#how-a-request-is-handled)**
<br /><br /><img src="https://img.shields.io/badge/React-121417?style=flat-square&logo=react&logoColor=61DAFB" alt="React" /> <img src="https://img.shields.io/badge/Three.js-121417?style=flat-square&logo=threedotjs&logoColor=white" alt="Three.js" /> <img src="https://img.shields.io/badge/GLSL-121417?style=flat-square&logo=opengl&logoColor=white" alt="GLSL" /> <img src="https://img.shields.io/badge/Node.js-121417?style=flat-square&logo=nodedotjs&logoColor=5FA04E" alt="Node.js" /> <img src="https://img.shields.io/badge/Groq-121417?style=flat-square&logo=lightning&logoColor=F55036" alt="Groq" /> <img src="https://img.shields.io/badge/Claude_Agent_SDK-121417?style=flat-square&logo=claude&logoColor=D97757" alt="Claude Agent SDK" /> <img src="https://img.shields.io/badge/Whisper-121417?style=flat-square&logo=huggingface&logoColor=FFD21E" alt="Whisper" />

<br />

### 🚀 Rocket-Land

Lands a gimballed rocket on a pad in a MuJoCo 6-DOF simulation, using only the 16 sensor values a real vehicle would have.

<img src="assets/rocket-land.webp" alt="Left: the Rocket-Land Blender scene, a rocket descending over the landing pad inside amber tracking marks. Right: side view of six held-out flights from 9 to 13 metres, each curving down onto the pad." width="100%" />

Wind, gusts, engine lag, sensor delay and noise are all switched on. Classical guidance beat two learned SAC residual policies in testing, so the controller that ships has no learned weights.

**Proof:** 99.3% precise landings over 754 held-out flights (RTK sensing, wind ≤ 4 m/s). Built as a 2-person team; I wrote 40 of 53 commits.

**[See the landing audit →](https://github.com/rajivagarwal221/Rocket-Land#-where-it-stands-v29)**
<br /><br /><img src="https://img.shields.io/badge/Python-121417?style=flat-square&logo=python&logoColor=3776AB" alt="Python" /> <img src="https://img.shields.io/badge/MuJoCo-121417?style=flat-square&logo=rocket&logoColor=F0A23B" alt="MuJoCo" /> <img src="https://img.shields.io/badge/Gymnasium-121417?style=flat-square&logo=openaigym&logoColor=white" alt="Gymnasium" /> <img src="https://img.shields.io/badge/Stable--Baselines3-121417?style=flat-square&logo=pytorch&logoColor=EE4C2C" alt="Stable-Baselines3" /> <img src="https://img.shields.io/badge/Blender-121417?style=flat-square&logo=blender&logoColor=E87D0D" alt="Blender" />

<img src="assets/divider.svg" width="100%" alt="" />

## 🧩 More work

🔗 **TRADELINE** · Offline Bitcoin forensics
<br />Clusters wallets, runs six laundering-pattern detectors and a 120-tree Isolation Forest, and explains each risk score on a 3D graph, with no network calls. Built solo for the Smart India Hackathon.
<br />[Open the demo](https://tradeline-psi.vercel.app/) · [Code](https://github.com/rajivagarwal221/SIH-project-) <br /><img src="https://img.shields.io/badge/TypeScript-121417?style=flat-square&logo=typescript&logoColor=3178C6" alt="TypeScript" /> <img src="https://img.shields.io/badge/React-121417?style=flat-square&logo=react&logoColor=61DAFB" alt="React" /> <img src="https://img.shields.io/badge/Three.js-121417?style=flat-square&logo=threedotjs&logoColor=white" alt="Three.js" /> <img src="https://img.shields.io/badge/Isolation_Forest-121417?style=flat-square&logo=scikitlearn&logoColor=F7931E" alt="Isolation Forest" />

🥘 **AHAAR** · Computer vision for the kitchen
<br />Photograph your fridge: a YOLOv11 detector trained on 107 Indian pantry classes finds the ingredients, then 450 recipes are ranked against your pantry and each family member's health. Offline PWA in 10 Indian languages, built by a team of three.
<br />[Open the app](https://aahar-six.vercel.app/) · [Code](https://github.com/rajivagarwal221/Aahar-Kitchen-System) <br /><img src="https://img.shields.io/badge/YOLOv11-121417?style=flat-square&logo=ultralytics&logoColor=0B23A9" alt="YOLOv11" /> <img src="https://img.shields.io/badge/FastAPI-121417?style=flat-square&logo=fastapi&logoColor=009688" alt="FastAPI" /> <img src="https://img.shields.io/badge/React-121417?style=flat-square&logo=react&logoColor=61DAFB" alt="React" /> <img src="https://img.shields.io/badge/PWA-121417?style=flat-square&logo=pwa&logoColor=5A0FC8" alt="PWA" />

🇮🇳 **Yojana-Sarthi** · RAG for government schemes
<br />Answers eligibility questions about 85 Maharashtra welfare schemes in English, Hindi and Marathi, with each answer citing its source documents. The pipeline scrapes, chunks, embeds into FAISS and grounds Gemini. Solo build, 66 commits.
<br />[Open the portal](https://yojana-sarthi-sand.vercel.app/) · [Code](https://github.com/rajivagarwal221/Yojana-Sarthi) <br /><img src="https://img.shields.io/badge/FastAPI-121417?style=flat-square&logo=fastapi&logoColor=009688" alt="FastAPI" /> <img src="https://img.shields.io/badge/FAISS-121417?style=flat-square&logo=meta&logoColor=0467DF" alt="FAISS" /> <img src="https://img.shields.io/badge/Gemini-121417?style=flat-square&logo=googlegemini&logoColor=8E75B2" alt="Gemini" /> <img src="https://img.shields.io/badge/LangChain-121417?style=flat-square&logo=langchain&logoColor=white" alt="LangChain" /> <img src="https://img.shields.io/badge/React-121417?style=flat-square&logo=react&logoColor=61DAFB" alt="React" />

🧾 **Aakash Enterprises** · Client POS and inventory
<br />Replaced a beverage distributor's spreadsheets with checkout, stock, customer credit and revenue reports. One OpenAPI spec generates the typed client hooks. I wrote 83 of 84 commits.
<br />[Open the app](https://aakash-enterprises-frontend.vercel.app/) · [Code](https://github.com/rajivagarwal221/Aakash-Enterprises) <br /><img src="https://img.shields.io/badge/Express_5-121417?style=flat-square&logo=express&logoColor=white" alt="Express 5" /> <img src="https://img.shields.io/badge/PostgreSQL-121417?style=flat-square&logo=postgresql&logoColor=4169E1" alt="PostgreSQL" /> <img src="https://img.shields.io/badge/Drizzle-121417?style=flat-square&logo=drizzle&logoColor=C5F74F" alt="Drizzle" /> <img src="https://img.shields.io/badge/OpenAPI-121417?style=flat-square&logo=openapiinitiative&logoColor=6BA539" alt="OpenAPI" />

🕹️ **PacPay** · Gamified finance for students
<br />Earn XP, clear missions and climb leaderboards against your own spending. A Gemini coach reads rank, XP and behaviour score, and falls back to a local model when the cloud is down. Built by a team of four at ITM Hackathon 2026.
<br />[Code](https://github.com/rajivagarwal221/PacPay) <br /><img src="https://img.shields.io/badge/Next.js-121417?style=flat-square&logo=nextdotjs&logoColor=white" alt="Next.js" /> <img src="https://img.shields.io/badge/Firebase-121417?style=flat-square&logo=firebase&logoColor=DD2C00" alt="Firebase" /> <img src="https://img.shields.io/badge/Gemini-121417?style=flat-square&logo=googlegemini&logoColor=8E75B2" alt="Gemini" /> <img src="https://img.shields.io/badge/PWA-121417?style=flat-square&logo=pwa&logoColor=5A0FC8" alt="PWA" />

<details>
<summary><b>14 more projects</b></summary>
<br />

| Project | What it is | Stack |
|---|---|---|
| [Hush](https://github.com/rajivagarwal221/Monday) | Local-first AI to-do app with voice capture and an agent that works on tasks | React · Dexie · Kotlin |
| [AI EXPO](https://github.com/rajivagarwal221/AI-EXPO-Hackathon) | 3D hackathon platform: runner avatars, crew codes, QR hack pass, 66 tests | React Three Fiber · Zustand · Vitest |
| [Awaken IQ](https://github.com/rajivagarwal221/Awaken-IQ) | Client student and parent portal with Razorpay checkout (33 of 44 commits) | Express · Prisma · PostgreSQL |
| [HypoClip](https://github.com/rajivagarwal221/HypoClip) | Long video to short clips, plus my live-stream clipping and Groq provider | FastAPI · Next.js · Redis · Docker |
| [SplitSmart](https://github.com/rajivagarwal221/SplitSmart) | Bill splitting with a debt simplifier and UPI settle-up links | Next.js · Zustand · Firebase |
| [Sidhi Florals](https://github.com/rajivagarwal221/Sidhi-Florals) | Billing, stock and bouquet builder for a working flower shop | TypeScript · PWA |
| [Flora](https://github.com/rajivagarwal221/flora-flutter) | The flower-shop system in Flutter for Android and web | Flutter · Dart · Firestore |
| [GeoResearch Pipeline](https://github.com/rajivagarwal221/Research-Website) | One command: web research, audit, script and an IEEE LaTeX paper | Python · Gemini · Groq |
| [Jarvis AI](https://github.com/rajivagarwal221/Jarvis-ai) | Local AI coding stack behind one OpenAI-compatible endpoint | Ollama · LiteLLM · FastAPI |
| [Attention Lab](https://github.com/rajivagarwal221/Attention-Is-All-You-Need-Implementation) | Transformer attention in NumPy without autograd, with a browser lab | Python · NumPy |
| [Financial Agent Planner](https://github.com/rajivagarwal221/Financial-Agent-Planner) | Finance chat that answers from your own goals and spending | Next.js · Gemini · Firebase |
| [Aquapure](https://github.com/rajivagarwal221/Aquapure) | Water-quality dashboard on live USGS and EPA data | Next.js · TypeScript |
| [LuxeCity AI Glow](https://github.com/rajivagarwal221/AI-Buildathon) | Mumbai salon discovery with an AI beauty advisor | React · Vite · Firebase |
| [Smart Agri IoT](https://github.com/rajivagarwal221/Smart-IOT-Based-Agricultural-System) | Sensor telemetry and advisories for small farms | Python · YOLO · scikit-learn |

</details>

<img src="assets/divider.svg" width="100%" alt="" />

## 🤝 Contributions

<img src="assets/contrib.svg" width="100%" alt="Contributions. Outside my account: jawaanquizziz/Fracture 10 of 29 commits; jawaanquizziz/ITM_Hackathon_2026_4Hackers 6 of 57; Kevin24156/rocket-land 7 of 11. Built on open source: adewaskar/jarvis (1.1k stars) became MONDAY with 35 of my commits; FujiwaraChoki/supoclip (4.5k stars) became HypoClip." />

**See the commits:** [Fracture](https://github.com/jawaanquizziz/Fracture/commits?author=rajivagarwal221) · [ITM Hackathon PacPay](https://github.com/jawaanquizziz/ITM_Hackathon_2026_4Hackers/commits?author=rajivagarwal221) · [rocket-land](https://github.com/Kevin24156/rocket-land/commits?author=rajivagarwal221) · [MONDAY on jarvis](https://github.com/rajivagarwal221/Agentic-Setup-Monday/commits/main) · [HypoClip on SupoClip](https://github.com/rajivagarwal221/HypoClip)

<img src="assets/divider.svg" width="100%" alt="" />

## 🛠️ Tech stack

<img src="assets/stack.svg" width="100%" alt="Tech stack with logos, grouped by layer, each with the number of my public repos that use it. Languages: TypeScript 20, JavaScript 27, Python 10, Kotlin, Dart, C#, PHP, Solidity, GLSL. Frontend: React 22, Tailwind 21, Framer Motion 18, Vite 16, Next.js 10, Zustand 9, TanStack Query, PWA. 3D and games: Three.js 7, React Three Fiber 6, Blender, Unity. Backend and data: Node.js, FastAPI 4, Express 3, Flask, Firebase 8, PostgreSQL 3, Prisma, Drizzle, SQLite, Redis, Docker 3. LLMs and agents: Gemini 5, Claude SDK 3, Groq, Ollama, OpenAI API, LangChain, FAISS, Transformers. ML and control: PyTorch 3, YOLOv11, OpenCV, MediaPipe, scikit-learn, TensorFlow, MuJoCo, Gymnasium, Stable-Baselines3, NumPy 6. Ship and test: Vitest 5, Playwright, Git, GitHub, Vercel, Figma, Razorpay." />

<img src="assets/divider.svg" width="100%" alt="" />

## 📈 Where my commits went

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/rajivagarwal221/rajivagarwal221/output/snake-dark.svg" />
  <img src="https://raw.githubusercontent.com/rajivagarwal221/rajivagarwal221/output/snake-light.svg" width="100%" alt="My GitHub contribution graph, animated: a snake moves across the grid eating each day's contributions. Regenerated every 12 hours." />
</picture>

<img src="assets/activity.svg" width="100%" alt="722 commits across 39 repos from March to December 2026, 102 active days, best streak 6 days, 3 outside repos. Busiest month November with 183 commits. Most commits: Aahar-Kitchen-System 104, Aakash-Enterprises 83, Yojana-Sarthi 67, AI-EXPO-Hackathon 60, Personal-Portfolio 45, Rocket-Land 40." />

<img src="assets/divider.svg" width="100%" alt="" />

## 💼 Experience

<img src="assets/timeline.svg" width="100%" alt="Experience timeline from May 2025 to now: Web Developer Intern at ONJI, NSS Volunteer, Finance and Sponsorship Head at Agnel Cyber Cell, AI Intern at Interacto AI, Scrum Master at ONJI, Joint Technical Head of the AI and DL Club, Full-stack Intern at AwakenIQ, Program Committee Head at IEEE FCRIT, ML Intern at FlyRank AI, and Chief Operating Officer at ONJI." />

<details>
<summary><b>Role details</b></summary>
<br />

**Chief Operating Officer, ONJI** · Aug 2026 – present, remote
<br />Lead delivery for an 8-person engineering team at 90%+ on-time sprints and run technical hiring (3 engineers hired). Built the intern management portal on Next.js and Firebase.

**Machine Learning Intern, FlyRank AI** · Jul – Sep 2026
<br />Built and evaluated LLM agent workflows for search-intelligence products, covering prompt design, retrieval tuning and evaluation.

**Full-stack Developer Intern, AwakenIQ** · Jun – Jul 2026
<br />Sole developer of a student and parent portal for 200+ students: auth, enrolment, attendance, feedback and Razorpay checkout on Node and Express.

**Scrum Master, ONJI** · Dec 2025 – Sep 2026
<br />Ran standups, sprint planning, retrospectives and technical recruitment for a distributed team.

**AI Intern, Interacto AI Solutions** · Dec 2025 – Feb 2026, Pune
<br />Integrated ML features into production pipelines in Python.

**Web Developer Intern, ONJI** · May – Aug 2025
<br />Built responsive React interfaces; lazy loading and code-splitting cut page load by 40%.

</details>

<img src="assets/divider.svg" width="100%" alt="" />

## 🎖️ Leadership

**Program Committee Head**, IEEE FCRIT · **Joint Technical Head**, AI & Deep Learning Club, FCRIT (built the site for Hack on Track 2026, a 24-hour national hackathon) · **Finance & Sponsorship Head**, Agnel Cyber Cell · **NSS Volunteer**, FCRIT

<img src="assets/divider.svg" width="100%" alt="" />

## 📬 Let's talk

<img src="https://img.shields.io/badge/STATUS-OPEN_TO_INTERNSHIPS-3CC8DA?style=for-the-badge&labelColor=121417" alt="Status: open to internships" />

I'm looking for AI engineering, ML and software development internships. If you're hiring, [email me](mailto:workspace220106@gmail.com) or [message me on LinkedIn](https://www.linkedin.com/in/rajiv-agarwal221/).
