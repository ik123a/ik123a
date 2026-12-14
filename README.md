<div align="center">

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&height=110&color=gradient&section=header" alt="" />

<img src="https://readme-typing-svg.demolab.com?font=Courier+New&size=22&duration=2200&pause=800&color=00FF41&center=true&vCenter=true&width=1000&height=145&lines=Ishaan+Kumar+%7C+AI+%26+Systems+Engineer;Measure+it.+Secure+it.+Ship+it.;Privacy-preserving+ML+%2B+applied+crypto+%2B+AI+agents;Trustworthy+AI+systems+%7C+agents+%2B+security" alt="Ishaan Kumar — AI and Systems Engineer. Measure it. Secure it. Ship it." />

### Building trustworthy AI systems — agents you can test, cache safely, and actually secure.

Systems engineer working at the intersection of **privacy-preserving ML, applied cryptography & AI-agent security**.
<br />
*Measure it. Secure it. Ship it.*

**Open to SDE / ML internships and collaborations in systems × security.**

<br />

<a href="https://ik123a.github.io" target="_blank">
  <img src="https://img.shields.io/badge/Portfolio-ik123a.github.io-00FF41?style=for-the-badge&logo=googlechrome&logoColor=000000&labelColor=0d1117" alt="Portfolio — ik123a.github.io" />
</a>
<a href="https://linkedin.com/in/ishaan-kumar04/" target="_blank">
  <img src="https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white&labelColor=0d1117" alt="LinkedIn" />
</a>
<a href="https://pypi.org/project/agenttest/" target="_blank">
  <img src="https://img.shields.io/pypi/v/agenttest?style=for-the-badge&logo=pypi&logoColor=white&labelColor=0d1117&color=blue" alt="agenttest on PyPI" />
</a>
<a href="mailto:ishaanka111@gmail.com">
  <img src="https://img.shields.io/badge/Email-ishaanka111@gmail.com-red?style=for-the-badge&logo=gmail&logoColor=white&labelColor=0d1117" alt="Email" />
</a>

<br /><br />

<img height="175" src="https://github-readme-stats.vercel.app/api?username=ik123a&show_icons=true&hide_border=true&bg_color=0d1117&title_color=00ff41&icon_color=00ff41&text_color=c9d1d9" alt="GitHub stats for ik123a" />
<img height="175" src="https://github-readme-stats.vercel.app/api/top-langs/?username=ik123a&layout=compact&hide_border=true&bg_color=0d1117&title_color=00ff41&text_color=c9d1d9&langs_count=8" alt="Top languages for ik123a" />

<br />

<img src="https://streak-stats.demolab.com/?user=ik123a&hide_border=true&background=0d1117&ring=00ff41&fire=00ff41&currStreakNum=c9d1d9&sideNums=c9d1d9&sideLabels=c9d1d9&dates=8b949e&currStreakLabel=00ff41" alt="GitHub contribution streak for ik123a" />

</div>

---

## About

- 🧭 Building at the intersection of **ML systems, security, and agents** — the unglamorous spots where AI either earns trust or loses it
- 🔐 **Current focus:** privacy-preserving ML & fully homomorphic encryption (FHE), deterministic testing/evaluation of AI agents, and policy enforcement for agent tool use
- 🛠️ **How I work:** ship measurable systems — every featured project below carries tests, a benchmark, a live demo, or a published package you can check yourself
- 🌐 **Portfolio:** [ik123a.github.io](https://ik123a.github.io)

```bash
$ whoami
ishaan-kumar — AI & systems engineer
$ cat ./principles.txt
measure it · secure it · ship it
$ ./verify --everything
trueplumb    ✓ 91,182 traces · 0 disagreements
ColdChain    ✓ 143 tests · deterministic gate
agenttest    ✓ published on PyPI
kairon-cache ✓ published on PyPI
```

## Buy the agent skills

Ready-to-use standalone skills — install one into any SKILL.md-compatible agent, no API keys required except where noted.

| Skill | Price | What you get |
|---|---|---|
| **[RankAce SEO & AI-Readiness Audit](https://ishaanova13.gumroad.com/l/rankace-seo-audit)** | **$13** | URL in → short prioritized fix list out, with page-level evidence. Technical SEO + AI-search readiness (robots.txt answer crawlers, sitemap, llms.txt, JSON-LD, SSR). [Agensi](https://www.agensi.io/skills/rankace-seo-ai-readiness-audit) |
| **[TruePlumb AI Agent Safety Verifier](https://ishaanova13.gumroad.com/l/trueplumb-safety-verifier)** | **$15** | Deterministic COMPLIANT/VIOLATION verdicts on agent traces vs LTL policies, step-level counterexamples, 30-case guardrail score. Zero LLM calls. [Agensi](https://www.agensi.io/skills/trueplumb-ai-agent-safety-verifier) |
| **[AgentTest Deterministic Agent Testing](https://ishaanova13.gumroad.com/l/agenttest-deterministic-qa)** | **$15** | pytest for agents — tool mocks, call/memory/output assertions, SQLite trace replay. $0 live API cost. [Agensi](https://www.agensi.io/skills/agenttest-deterministic-agent-testing) |
| **[LogPolicySmith Policy Generator](https://ishaanova13.gumroad.com/l/logpolicysmith-policy-generator)** | **$15** | Agent logs (JSONL / VaultMind SQLite) → enforceable OPA Rego, CEL, YAML or VaultMind policy. Offline via Ollama. |
| **[All-3 bundle](https://ishaanova13.gumroad.com/l/agent-skills-bundle-all-3)** | **$34** | RankAce + TruePlumb + AgentTest — $43 bought separately. |

Free: install any of them from GitHub with `npx skills add ik123a/Rankace` (also `ik123a/trueplumb`, `ik123a/agenttest`) or from the [MCP Market storefront](https://mcpmarket.com/sellers/ik123a).

## Featured work

| Project | What it is | Stack · proof |
|---|---|---|
| **[🧪 trueplumb](https://github.com/ik123a/trueplumb)** | Vendor-neutral **conformance testbed for AI-agent safety controls**. Judge-free by design: policies are checked by linear temporal logic compiled to deterministic automata — **zero LLM calls in the scoring path**, with detection *and* false-positive rates reported together. | Python · LTL · MIT — 91,182-trace differential test vs. an independent implementation, 0 disagreements ([repo](https://github.com/ik123a/trueplumb#what-verified-means-here)) |
| **[🧫 agenttest](https://github.com/ik123a/agenttest)** | **pytest for AI agents** — deterministic, replayable end-to-end tests for non-deterministic systems: tool mocking, memory assertions, output validation, trace recording & replay. Works with LangChain, LlamaIndex, or custom agents. | Python · pytest · MIT — [published on PyPI](https://pypi.org/project/agenttest/) (`pip install agenttest`) |
| **[🔐 VaultMind](https://github.com/ik123a/VaultMind)** | **Offline-first policy decision point for AI coding agents**: local MCP gateway, `policy.yaml` policy-as-code, immutable audit trail, sandbox execution — so sensitive code never has to leave the perimeter. | TypeScript · MCP · SQLite · MIT |
| **[💾 Kairon](https://github.com/ik123a/Kairon)** | **Causally-aware semantic cache** for RAG/LLM apps. Instead of returning a cached answer on similarity alone, it revalidates the causal preconditions that made the answer correct — and predicts when a cached result is about to go stale. | Python · FAISS · FastAPI · MIT — [on PyPI](https://pypi.org/project/kairon-cache/) (`pip install kairon-cache`) |
| **[🧬 ca-he](https://github.com/ik123a/ca-he)** | **Homomorphic encryption via reversible cellular automata**: second-order CA evolution with evolutionary (NSGA-II) rule search, a Rust engine with Python bindings, NIST SP 800-22 randomness checks, and a Solidity rule registry. | Rust · Python · Solidity |
| **[🚚 ColdChain Rescue](https://github.com/ik123a/coldchain-platform)** | **Live cold-chain digital twin:** detects temperature excursions in moving vehicles, diagnoses the cause with six *deterministic* agents (no LLM in the operational path), requires human approval, and verifies recovery before an incident closes. | Next.js 15 · FastAPI · WebSocket · MIT — 143/143 backend tests behind a deterministic acceptance gate |
| **[📈 Rankace](https://github.com/ik123a/Rankace)** | **SEO intelligence & search-visibility platform**: robots-compliant crawler (with SSRF defence), technical audit, NLP search-intent classification, competitor gap analysis, AI-search-readiness scoring, a Manifest V3 browser extension, and PDF reports. | Next.js 14 · FastAPI · scikit-learn · MIT — 29 tests |
| **[🤖 private_agent](https://github.com/ik123a/private_agent)** | **Local-first AI agent workspace**: FastAPI + SQLite backend with an Obsidian-style UI — durable runs, Ollama-first model routing, tool approvals, MCP servers, local memory, plus Windows desktop & terminal assistants. | Python · FastAPI · SQLite · MIT |

## Proof, not promises

Selected verification, as documented in each project's own README (the source of truth):

| Project | Verification |
|---|---|
| trueplumb | 91,182 traces compared against an independent LTL implementation — 0 disagreements; 30-case attack corpus across 9 categories |
| ColdChain Rescue | 143/143 backend tests; deterministic judge gate (typecheck · routes · accessibility · protected-file checks) must pass to be "releasable" |
| Rankace | 29 unit/integration tests incl. SSRF, intent classification, scoring & PDF generation |
| Kairon | Repo test badge 30/30; benchmarked at ~0% stale returns at high factor volatility, where a naive semantic cache returns wrong answers |
| VaultMind | 13 tests passing (repo badge); policy engine, audit trail & sandbox covered |
| agenttest | Published on PyPI with CI; tool-mocking, memory assertions & replay engine |

<details>
<summary><b>More work — platforms, products, tooling & research</b> (click to expand)</summary>

<br />

**Platforms & product engineering**

| Project | What it is |
|---|---|
| [Zipwash](https://github.com/ik123a/Zipwash) | Campus laundry platform — book machines, track loads, pay & earn rewards; staff manage orders, customers & inventory. React 19 + Vite + Tailwind, Express 5 + MySQL |
| [fusion](https://github.com/ik123a/fusion) | Real-time collaborative platform — Next.js 15, tRPC, Prisma, Yjs CRDTs, Monaco live editor, Clerk auth, AI code assist |
| [CogniTwin](https://github.com/ik123a/CogniTwin) | Local-first personal digital twin over a semantic knowledge graph, with offline LLM support |
| [AMOS](https://github.com/ik123a/AMOS-Autonomous-Manufacturing-OS) | Edge-first manufacturing intelligence — Rust edge agent → MQTT → FastAPI → PyTorch anomaly detection → React dashboard |
| [nexus-mall](https://github.com/ik123a/nexus-mall) | Immersive 3D commerce — Next.js 15, Three.js, GSAP, AI concierge, voice search |
| [sonora-ai](https://github.com/ik123a/sonora-ai) | Ad-free, local-first, voice-controlled music player — Tauri v2 + React 19 + SQLite |
| [Will-It-Expire](https://github.com/ik123a/Will-It-Expire) | Interactive 3D kitchen & food-storage intelligence on USDA FoodKeeper data — live at [will-it-expire.vercel.app](https://will-it-expire.vercel.app) |

**AI infrastructure, data & tooling**

| Project | What it is |
|---|---|
| [speculor](https://github.com/ik123a/speculor) | C++ streaming anomaly-detection engine — Bloom filters, count-min sketches, k-d trees, adaptive threshold alerting |
| [logpolicysmith](https://github.com/ik123a/logpolicysmith) | Compiles AI-agent logs into enforceable policy-as-code (OPA Rego, CEL, VaultMind YAML) with Ollama or cloud LLMs |
| [routellm-gateway](https://github.com/ik123a/routellm-gateway) | LLM routing gateway with tiering and streaming |
| [ai-trading-pipeline](https://github.com/ik123a/ai-trading-pipeline) | Paper-trading pipeline with loss-prevention guardrails, back-testing, live dashboard & Alpaca execution |
| [tv-trade](https://github.com/ik123a/tv-trade) | Trading dashboard Chrome extension |
| [guigazer](https://github.com/ik123a/guigazer) | Python GUI agent, detector & audit pipeline |
| [gfg-nvidia-auto](https://github.com/ik123a/gfg-nvidia-auto) · [leetcode-nvidia-auto](https://github.com/ik123a/leetcode-nvidia-auto) | Practice-platform automation — browser extension + Python backend |

**Applied ML, research & coursework**

| Project | What it is |
|---|---|
| [rsna-pneumonia-detection-challenge](https://github.com/ik123a/rsna-pneumonia-detection-challenge) | Chest X-ray pneumonia classification |
| [deepfake-detection](https://github.com/ik123a/deepfake-detection) | Deepfake detection research notebook |
| [resnet50-transfer-learning-cifar](https://github.com/ik123a/resnet50-transfer-learning-cifar) | ResNet-50 transfer learning on CIFAR-10 |
| [wells-fargo-task-2](https://github.com/ik123a/wells-fargo-task-2) | Spring Boot JPA entity model (Forage) — Java |

</details>

## Tech stack

**Languages:** Python · TypeScript · Rust · C++ · JavaScript · Java

**AI / ML & agents:** PyTorch · scikit-learn · FAISS · SentenceTransformers · Ollama (local LLMs) · MCP · LangChain / LlamaIndex · temporal logic (LTL) for runtime verification

**Backend:** FastAPI · Express 5 · Next.js · tRPC · Prisma · PostgreSQL · MySQL · SQLite · WebSockets · MQTT

**Frontend & interactive:** React 19 · Next.js 15 · Tailwind CSS · Three.js · GSAP · Tauri · Electron

**Systems & security:** applied cryptography / FHE · policy engines · sandboxing · Docker · GitHub Actions

<p align="center">
  <img width="100%" src="https://skillicons.dev/icons?i=py,ts,rust,cpp,java,react,nextjs,tailwind,postgres,mysql,sqlite,docker,git,pytorch,threejs&theme=dark&perline=15" alt="Python, TypeScript, Rust, C++, Java, React, Next.js, Tailwind, PostgreSQL, MySQL, SQLite, Docker, Git, PyTorch and Three.js" />
</p>

## Currently

| | |
|---|---|
| 🔭 **Building** | trueplumb — growing the agent-safety corpus & control adapters; deterministic evaluation for agents |
| 🌱 **Exploring** | Privacy-preserving ML at practical performance; making agent guardrails *measurable* instead of marketing claims |
| 💼 **Open to** | SDE / ML internships and collaborations — especially systems × security roles |

## Contact

I'm happy to talk about internships, collaborations, or anything in the repos above.

<div align="center">

<a href="https://ik123a.github.io" target="_blank">
  <img src="https://img.shields.io/badge/Portfolio-ik123a.github.io-00FF41?style=for-the-badge&logo=googlechrome&logoColor=000000&labelColor=0d1117" alt="Portfolio — ik123a.github.io" />
</a>
<a href="https://linkedin.com/in/ishaan-kumar04/" target="_blank">
  <img src="https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white&labelColor=0d1117" alt="LinkedIn" />
</a>
<a href="https://pypi.org/project/agenttest/" target="_blank">
  <img src="https://img.shields.io/pypi/v/agenttest?style=for-the-badge&logo=pypi&logoColor=white&labelColor=0d1117&color=blue" alt="agenttest on PyPI" />
</a>
<a href="https://pypi.org/project/kairon-cache/" target="_blank">
  <img src="https://img.shields.io/pypi/v/kairon-cache?style=for-the-badge&logo=pypi&logoColor=white&labelColor=0d1117&color=blueviolet" alt="kairon-cache on PyPI" />
</a>
<a href="mailto:ishaanka111@gmail.com">
  <img src="https://img.shields.io/badge/Email-ishaanka111@gmail.com-red?style=for-the-badge&logo=gmail&logoColor=white&labelColor=0d1117" alt="Email" />
</a>

</div>

---

<div align="center">

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&height=90&color=gradient&section=footer" alt="" />

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/ik123a/ik123a/output/github-contribution-grid-snake-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/ik123a/ik123a/output/github-contribution-grid-snake.svg" />
  <img src="https://raw.githubusercontent.com/ik123a/ik123a/output/github-contribution-grid-snake-dark.svg" alt="GitHub contribution snake game" />
</picture>

<sub>Project details & metrics link to each repository's own README — the authoritative source. Stats cards above are live from GitHub.</sub>

</div>
