<img src="assets/banner.webp" alt="Rajiv Agarwal. On the right, the waveform of MONDAY's boot sound runs into six real Rocket-Land landing paths that end inside amber framing marks around the pad." width="100%" />

I build voice-first assistants and software that acts on live inputs, from a spoken request to a rocket's sensor feed. I'm an IT student in Mumbai looking for AI engineering, ML and software development internships.

[Portfolio](https://rajiv-agarwal-portfolio.vercel.app/) · [LinkedIn](https://www.linkedin.com/in/rajiv-agarwal221/) · [Email](mailto:workspace220106@gmail.com)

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

<br />

## Experience

**Machine Learning Intern, FlyRank AI** · Jul – Sep 2026
<br />Built and evaluated LLM agent workflows for search-intelligence products, covering prompt design, retrieval tuning and evaluation.

**AI Intern, Interacto AI Solutions** · Dec 2025 – Feb 2026, Pune
<br />Integrated ML features into production pipelines in Python.

<br />

## Let's talk

I'm looking for AI engineering, ML and software development internships. If you're hiring, [email me](mailto:workspace220106@gmail.com) or [message me on LinkedIn](https://www.linkedin.com/in/rajiv-agarwal221/).
