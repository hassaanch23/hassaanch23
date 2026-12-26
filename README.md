# Hi, I'm Muhammad Hassaan

### AI & Full Stack Engineer

I build LLM agents, reinforcement learning environments for frontier models, and full stack products end to end. I also contribute upstream to the AI evaluation, RL and data infrastructure projects I depend on.

![Profile views](https://komarev.com/ghpvc/?username=hassaanch23&color=blueviolet&style=flat) [![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-blue?style=flat&logo=linkedin)](https://linkedin.com/in/imhassaan04) [![Portfolio](https://img.shields.io/badge/Portfolio-Visit-8A2BE2?style=flat&logo=vercel)](https://imhassaan04.vercel.app)

---

## Currently

- **AI & Full Stack Engineer @ Spotter** (US, remote): Django, DRF and PostgreSQL features with React and TypeScript frontends for a transportation management platform
- **AI & Full Stack Engineer (Contract) @ Atlast** (Barcelona, remote): an agentic AI recruiter platform
- **iOS Developer @ Keysha** (remote): Swift and SwiftUI on a voice assistant for people with ADHD
- **Founder of [Zumeal](https://zumeal.app)**: an AI calorie tracker for iPhone and Android, coming soon

---

## Open Source Contributions

I look for correctness bugs that fail silently: code that returns the wrong answer without raising an error.

**24 pull requests merged, out of 107 opened across 67 repositories.** Last counted on 27 December 2026.

### Merged

| Project | Pull requests | What was fixed |
|---|---|---|
| **Apache DataFusion** | [#25654](https://github.com/apache/datafusion/pull/25654) · [#25400](https://github.com/apache/datafusion/pull/25400) · [#25402](https://github.com/apache/datafusion/pull/25402) | Row count estimates that counted only one partition, repeated sort keys in ordered aggregates, and `min(v ORDER BY k)` failing in grouped queries |
| **Apache Arrow (Rust)** | [#11144](https://github.com/apache/arrow-rs/pull/11144) | Memory safety in the Parquet reader: strings could be built from bytes that are not valid UTF-8 |
| **Langfuse** | [#15209](https://github.com/langfuse/langfuse/pull/15209) | Wrong numbers in score dashboards: histograms disagreed with NumPy on 916 of 1,200 random datasets, and pivot table totals averaged averages |
| **DeepEval** | [#2916](https://github.com/confident-ai/deepeval/pull/2916) · [#2849](https://github.com/confident-ai/deepeval/pull/2849) | Silent mis-scoring in the MathQA, DROP and BigBenchHard benchmarks, and a crash on documents with no chunks |
| **PettingZoo** | [#1633](https://github.com/Farama-Foundation/PettingZoo/pull/1633) | Agents in a multi-agent environment got kill rewards a step late, or never if the episode ended |
| **lmms-eval** | [#2021](https://github.com/EvolvingLMMs-Lab/lmms-eval/pull/2021) | Running several benchmarks in batches could show the model an image from another benchmark |
| **Minari** | [#443](https://github.com/Farama-Foundation/Minari/pull/443) | Some episodes could not be saved to Arrow or Parquet because of their number type |
| **ViZDoom** | [#808](https://github.com/Farama-Foundation/ViZDoom/pull/808) | Gymnasium example scripts and a guide that crashed as written |
| **Future AGI** | [#1624](https://github.com/future-agi/future-agi/pull/1624) · [#1641](https://github.com/future-agi/future-agi/pull/1641) | Spearman correlation with tied inputs, and average precision that could exceed 1.0 |
| **rust_decimal** | [#891](https://github.com/paupino/rust-decimal/pull/891) · [#892](https://github.com/paupino/rust-decimal/pull/892) | Wrong remainders for divisors wider than 64 bits, and a panic when formatting large precisions |
| **Moov ACH** | [#1923](https://github.com/moov-io/ach/pull/1923) | Reversing a payment file left international batches unreversed without an error |
| **InsForge** | [#1786](https://github.com/InsForge/InsForge/pull/1786) · [#1749](https://github.com/InsForge/InsForge/pull/1749) · [#1740](https://github.com/InsForge/InsForge/pull/1740) | A cache invalidation race, tool call messages without content, and token usage for streaming completions |
| **Easy!Appointments** | [#1982](https://github.com/alextselegidis/easyappointments/pull/1982) · [#1981](https://github.com/alextselegidis/easyappointments/pull/1981) | Missing address fields in appointment emails, and related records returned in the wrong API format |
| **Radius** | [#477](https://github.com/sandbox-technologies/radius/pull/477) | The chat showed an option's value as the search query for some `rg` and `grep` flags |
| **TraceRoot** | [#1352](https://github.com/traceroot-ai/traceroot/pull/1352) | Every trace sent in wrote to the same API key row; now at most once every five minutes |
| **Opik (Comet ML)** | [#8120](https://github.com/comet-ml/opik/pull/8120) | Removed an orphaned CI workflow |

### Landed through a maintainer's pull request, with credit

- **Instructor** [#2597](https://github.com/567-labs/instructor/pull/2597): docs lint failures cut from 34 to 18, shipped in 1.17.0
- **TraceRoot** [#1593](https://github.com/traceroot-ai/traceroot/pull/1593): Anthropic model pricing
- **Future AGI** [#3975](https://github.com/future-agi/future-agi/pull/3975): guardrails that reported "No PII detected" for text they never scanned

### In review

62 more are open with maintainers, including [TorchRL](https://github.com/pytorch/rl/pull/4970), [BoTorch](https://github.com/meta-pytorch/botorch/pull/3638), [SageMaker Python SDK](https://github.com/aws/sagemaker-python-sdk/pull/6694), [BrowserGym](https://github.com/ServiceNow/BrowserGym/pull/454), [LeRobot](https://github.com/huggingface/lerobot/pull/5874), [Newton](https://github.com/newton-physics/newton/pull/6261), [RAGFlow](https://github.com/infiniflow/ragflow/pull/24252), [Crawl4AI](https://github.com/unclecode/crawl4ai/pull/2832), [Unstructured](https://github.com/Unstructured-IO/unstructured/pull/5039), [OpenRLHF](https://github.com/OpenRLHF/OpenRLHF/pull/1532), [pipecat](https://github.com/pipecat-ai/pipecat/pull/7689), [RAG-Anything](https://github.com/HKUDS/RAG-Anything/pull/598), [any-llm](https://github.com/mozilla-ai/any-llm/pull/1865), [OpenEnv](https://github.com/openenv/OpenEnv/pull/1973), [FiftyOne](https://github.com/voxel51/fiftyone/pull/8817) and [Zitadel](https://github.com/zitadel/zitadel/pull/13149).

---

## Projects

| Project | What it does | Built with |
|---|---|---|
| **[Zumeal](https://zumeal.app)** (coming soon) | Turns a photo of a meal into an estimate of calories and macros that you check, edit and log | Expo, TypeScript, Supabase, Claude vision |
| **[ELD Trip Planner](https://github.com/hassaanch23/eld-trip-planner)** ([live](https://eld-trip-planner-red.vercel.app)) | Plans a truck trip under US Hours of Service rules and fills in the driver's daily logs, checked by an independent verifier | Django REST Framework, React, TypeScript |
| **[Fuel Route Optimizer](https://github.com/hassaanch23/fuel-route-optimizer)** | Finds the cheapest places to refuel along a US truck route with one routing call | Django REST Framework, OSRM, Leaflet |
| **[RentGuard](https://github.com/hassaanch23/rentguard)** | Screens car rental requests with a rules engine and an LLM, explains the risk and drafts the reply | React, Node.js, MongoDB, Llama 3.3 |
| **[Recall AI](https://github.com/hassaanch23/RecallAI)** | iPhone notes app that answers only from your own notes, and says when the answer is not there | SwiftUI, Firebase, FastAPI |
| **[Voice AI Agent](https://github.com/hassaanch23/ai-voice-agent)** | Realtime voice assistant with a 550 ms round trip | Python, FastAPI, WebSockets |

More on the [portfolio](https://imhassaan04.vercel.app/#/work).

---

## Tech Stack

**Backend & AI**

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Django](https://img.shields.io/badge/Django-092E20?style=for-the-badge&logo=django&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![NestJS](https://img.shields.io/badge/NestJS-E0234E?style=for-the-badge&logo=nestjs&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-5FA04E?style=for-the-badge&logo=nodedotjs&logoColor=white)
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white)
![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=for-the-badge&logo=langgraph&logoColor=white)
![Jest](https://img.shields.io/badge/Jest-C21325?style=for-the-badge&logo=jest&logoColor=white)

**Frontend**

![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)
![Vue.js](https://img.shields.io/badge/Vue.js-35495E?style=for-the-badge&logo=vuedotjs&logoColor=4FC08D)
![Nuxt](https://img.shields.io/badge/Nuxt-002E3B?style=for-the-badge&logo=nuxt&logoColor=00DC82)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white)
![Vitest](https://img.shields.io/badge/Vitest-6E9F18?style=for-the-badge&logo=vitest&logoColor=white)

**Mobile**

![Swift](https://img.shields.io/badge/Swift-F05138?style=for-the-badge&logo=swift&logoColor=white)
![React Native](https://img.shields.io/badge/React_Native-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Expo](https://img.shields.io/badge/Expo-000020?style=for-the-badge&logo=expo&logoColor=white)

**Data & Infra**

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white)
![Prisma](https://img.shields.io/badge/Prisma-2D3748?style=for-the-badge&logo=prisma&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-FF4438?style=for-the-badge&logo=redis&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Google Cloud](https://img.shields.io/badge/Google_Cloud-4285F4?style=for-the-badge&logo=googlecloud&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-844FBA?style=for-the-badge&logo=terraform&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=for-the-badge)
![Sentry](https://img.shields.io/badge/Sentry-362D59?style=for-the-badge&logo=sentry&logoColor=white)

---

## Experience

| Role | Company | Period |
|---|---|---|
| AI & Full Stack Engineer | Spotter (US, remote) | Oct 2026 to present |
| AI & Full Stack Engineer (Contract) | Atlast (Barcelona, remote) | Aug 2026 to present |
| iOS Developer | Keysha (remote) | Aug 2026 to present |
| AI Research Engineer, RL (Contract) | Tensium (London, remote) | Jun 2026 to Oct 2026 |
| Software Engineer (Contract) | AfterQuery Experts (remote) | May 2026 to Sep 2026 |
| AI / Backend Developer | Techfy (remote) | Jul 2025 to Jun 2026 |
| Software Engineering Expert (Contract) | Mercor (San Francisco, remote) | Nov 2023 to Feb 2026 |

**Education:** BS Software Engineering, FAST National University of Computer and Emerging Sciences, Lahore

---

## GitHub Analytics

<div align="center">

<img height="170" src="https://github-stats-extended.vercel.app/api?username=hassaanch23&show_icons=true&include_all_commits=true&hide_rank=true&hide=stars&theme=tokyonight&hide_border=true" alt="GitHub stats" />
<img height="170" src="https://github-stats-extended.vercel.app/api/top-langs/?username=hassaanch23&layout=compact&hide=jupyter%20notebook,html&theme=tokyonight&hide_border=true" alt="Top languages" />

<img src="https://trophy.ryglcloud.net/?username=hassaanch23&theme=tokyonight&no-frame=true&row=1&column=-1&rank=SECRET,SSS,SS,S,AAA,AA,A,B&margin-w=8" alt="GitHub trophies" />

<!-- Activity graph: the upstream host (github-readme-activity-graph.vercel.app) has returned
     402 DEPLOYMENT_DISABLED since Aug 2026. Uncomment once it is back:
<img src="https://github-readme-activity-graph.vercel.app/graph?username=hassaanch23&theme=tokyo-night&hide_border=true&area=true" alt="Contribution activity graph" />
-->

</div>

---

## Connect

- **Portfolio:** https://imhassaan04.vercel.app
- **LinkedIn:** https://linkedin.com/in/imhassaan04
- **GitHub:** https://github.com/hassaanch23
- **Email:** imhassaan04@gmail.com

Open to freelance and contract work in AI, backend and full stack development.
