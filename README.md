<img src="assets/banner.webp" alt="Rajiv Agarwal. On the right, the waveform of MONDAY's boot sound runs into six real Rocket-Land landing paths that end inside amber framing marks around the pad." width="100%" />

I build voice-first assistants and software that acts on live inputs, from a spoken request to a rocket's sensor feed. I'm a third-year IT undergraduate at Fr. C. Rodrigues Institute of Technology (FCRIT), Navi Mumbai, and I'm looking for AI engineering, ML and software development internships.

[Portfolio](https://rajiv-agarwal-portfolio.vercel.app/) · [LinkedIn](https://www.linkedin.com/in/rajiv-agarwal221/) · [Email](mailto:workspace220106@gmail.com)

> **722 commits · 102 active days · 36 public repos · 3 outside repos** <sub>(Mar – Dec 2026, counted from git history)</sub>

<br />

## Selected work

### MONDAY

A voice assistant for a Windows laptop that sends each request to the cheapest model that can handle it.

<img src="assets/monday.webp" alt="MONDAY's interface running locally: a particle reactor in Three.js, a telemetry rail, the mic waveform and a composer with the lane picker set to Auto." width="100%" />

Say *"Hey Monday, where is my resume?"* and the action agent (`gpt-oss-120b` on Groq) runs its `find_file` tool over Desktop, Documents and Downloads and names the newest match. *"Play lofi on YouTube"* opens the video with no model call. Harder work is routed to Claude Code, Codex, a local llama.cpp model or Hermes Agent.

**Proof:** a Node bridge with eight lanes, SQLite memory, approval-gated plans and 179 automated tests.

**[Read how MONDAY handles a request →](https://github.com/rajivagarwal221/Monday-AI#how-a-request-is-handled)**
<br /><sub>React · Three.js / GLSL · Node · Groq · Claude Agent SDK · Whisper and Kokoro in the browser</sub>

<br />

### Rocket-Land

Lands a gimballed rocket on a pad in a MuJoCo 6-DOF simulation, using only the 16 sensor values a real vehicle would have.

<img src="assets/rocket-land.webp" alt="Left: the Rocket-Land Blender scene, a rocket descending over the landing pad inside amber tracking marks. Right: side view of six held-out flights from 9 to 13 metres, each curving down onto the pad." width="100%" />

Wind, gusts, engine lag, sensor delay and noise are all switched on. Classical guidance beat two learned SAC residual policies in testing, so the controller that ships has no learned weights.

**Proof:** 99.3% precise landings over 754 held-out flights (RTK sensing, wind ≤ 4 m/s). Built as a 2-person team; I wrote 40 of 53 commits.

**[See the landing audit →](https://github.com/rajivagarwal221/Rocket-Land#-where-it-stands-v29)**
<br /><sub>Python · MuJoCo · Gymnasium · Stable-Baselines3 (SAC) · Blender</sub>

<br />

## More work

**TRADELINE** · Offline Bitcoin forensics
<br />Clusters wallets, runs six laundering-pattern detectors and a 120-tree Isolation Forest, and explains each risk score on a 3D graph, with no network calls. Built solo for the Smart India Hackathon.
<br />[Open the demo](https://tradeline-psi.vercel.app/) · [Code](https://github.com/rajivagarwal221/SIH-project-) · <sub>TypeScript · React · Three.js</sub>

**AHAAR** · Computer vision for the kitchen
<br />Photograph your fridge: a YOLOv11 detector trained on 107 Indian pantry classes finds the ingredients, then 450 recipes are ranked against your pantry and each family member's health. Offline PWA in 10 Indian languages, built by a team of three.
<br />[Open the app](https://aahar-six.vercel.app/) · [Code](https://github.com/rajivagarwal221/Aahar-Kitchen-System) · <sub>YOLOv11 · FastAPI · React · PWA</sub>

**Yojana-Sarthi** · RAG for government schemes
<br />Answers eligibility questions about 85 Maharashtra welfare schemes in English, Hindi and Marathi, with each answer citing its source documents. The pipeline scrapes, chunks, embeds into FAISS and grounds Gemini. Solo build, 66 commits.
<br />[Open the portal](https://yojana-sarthi-sand.vercel.app/) · [Code](https://github.com/rajivagarwal221/Yojana-Sarthi) · <sub>FastAPI · FAISS · Gemini · React</sub>

**Aakash Enterprises** · Client POS and inventory
<br />Replaced a beverage distributor's spreadsheets with checkout, stock, customer credit and revenue reports. One OpenAPI spec generates the typed client hooks. I wrote 83 of 84 commits.
<br />[Open the app](https://aakash-enterprises-frontend.vercel.app/) · [Code](https://github.com/rajivagarwal221/Aakash-Enterprises) · <sub>Express 5 · PostgreSQL · Drizzle · OpenAPI</sub>

**PacPay** · Gamified finance for students
<br />Earn XP, clear missions and climb leaderboards against your own spending. A Gemini coach reads rank, XP and behaviour score, and falls back to a local model when the cloud is down. Built by a team of four at ITM Hackathon 2026.
<br />[Code](https://github.com/rajivagarwal221/PacPay) · <sub>Next.js · Firebase · Gemini · PWA</sub>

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

<br />

## Contributions outside my account

| Repository | What I did | My commits |
|---|---|---|
| [jawaanquizziz/Fracture](https://github.com/jawaanquizziz/Fracture/commits?author=rajivagarwal221) · VALMON, a 2-player Unity 6 creature-catching game | Creature roaming, over-the-shoulder battle camera, battle audio, HUD layout, battle-engine docs | 10 of 29 |
| [jawaanquizziz/ITM_Hackathon_2026_4Hackers](https://github.com/jawaanquizziz/ITM_Hackathon_2026_4Hackers/commits?author=rajivagarwal221) · PacPay at ITM Hackathon 2026 | AI agent manager and the standalone agent planner portal | 6 of 57 |
| [Kevin24156/rocket-land](https://github.com/Kevin24156/rocket-land/commits?author=rajivagarwal221) · the team repo for Rocket-Land | SAC training with a classical safety shield (V20), precision experiments, PPO/SAC evaluation, project restructure and README | 7 of 11 |

<br />

## Tech stack

Counted from the `package.json` and `requirements` files of my public repos. The number is how many repos use it.

| Layer | What I use |
|---|---|
| **Languages** | TypeScript · JavaScript · Python · SQL · Kotlin · Dart · C# · PHP · Solidity · GLSL |
| **Frontend** | React <sub>22</sub> · Tailwind <sub>21</sub> · Framer Motion <sub>18</sub> · Vite <sub>16</sub> · Next.js <sub>10</sub> · Zustand <sub>9</sub> · TanStack Query <sub>3</sub> · PWA |
| **3D** | Three.js <sub>7</sub> · React Three Fiber <sub>6</sub> · GLSL · Blender · Unity |
| **Backend and data** | Node.js · FastAPI <sub>4</sub> · Express <sub>3</sub> · Flask · Firebase <sub>8</sub> · PostgreSQL <sub>3</sub> · Prisma <sub>2</sub> · Drizzle · SQLite · Redis · Docker <sub>3</sub> |
| **LLMs and agents** | Gemini <sub>5</sub> · Claude Agent SDK <sub>3</sub> · Groq · Ollama · llama.cpp · LangChain · FAISS · RAG |
| **ML and control** | PyTorch <sub>3</sub> · YOLOv11 <sub>2</sub> · OpenCV <sub>2</sub> · MediaPipe <sub>2</sub> · scikit-learn · TensorFlow · MuJoCo · Gymnasium · Stable-Baselines3 · NumPy <sub>6</sub> |
| **Testing and tools** | Vitest <sub>5</sub> · Playwright · Git · Vercel · Figma · Power BI |

<br />

## Where my commits went

| Repo | My commits | | Repo | My commits |
|---|---:|---|---|---:|
| Aahar-Kitchen-System | 104 | | Rocket-Land | 40 |
| Aakash-Enterprises | 83 | | Hackathon-2 | 39 |
| Yojana-Sarthi | 67 | | Agentic-Setup-Monday (MONDAY) | 35 |
| AI-EXPO-Hackathon | 60 | | Awaken-IQ | 33 |
| Personal-Portfolio | 45 | | SIH-project- (TRADELINE) | 29 |

Busiest months: November 2026 (183 commits), June (132) and September (121).

<br />

## Experience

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

<br />

## Leadership

**Program Committee Head**, IEEE FCRIT · **Joint Technical Head**, AI & Deep Learning Club, FCRIT (built the site for Hack on Track 2026, a 24-hour national hackathon) · **Finance & Sponsorship Head**, Agnel Cyber Cell · **NSS Volunteer**, FCRIT

<br />

## Let's talk

I'm looking for AI engineering, ML and software development internships. If you're hiring, [email me](mailto:workspace220106@gmail.com) or [message me on LinkedIn](https://www.linkedin.com/in/rajiv-agarwal221/).
