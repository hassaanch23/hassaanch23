# Hi, I'm Muhammad Hassaan

### AI & Full Stack Engineer

I build AI products and agents, reinforcement learning environments for frontier models, web platforms and backends, and native iOS apps, end to end. I also contribute upstream to projects in machine learning, computer vision, speech, RL, AI agents, AI evaluation, databases, payments and web backends, including Ultralytics YOLO, XGBoost, FunASR and Apache DataFusion.

![Profile views](https://komarev.com/ghpvc/?username=hassaanch23&color=blueviolet&style=flat) [![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-blue?style=flat&logo=linkedin)](https://linkedin.com/in/imhassaan04) [![Portfolio](https://img.shields.io/badge/Portfolio-Visit-8A2BE2?style=flat&logo=vercel)](https://imhassaan04.vercel.app)

---

## Open Source Contributions

I fix wrong results, crashes, slow code and memory bugs in the tools others build on. Many of these failed silently: they gave the wrong answer without raising an error.

**93 pull requests merged, out of 209 opened across 134 repositories.** Last counted on 2 January 2027.

### Merged

| Project | Pull requests | What was fixed |
|---|---|---|
| **Apache DataFusion** | [#25654](https://github.com/apache/datafusion/pull/25654) · [#25400](https://github.com/apache/datafusion/pull/25400) · [#25402](https://github.com/apache/datafusion/pull/25402) | Row count estimates that counted only one partition, repeated sort keys in ordered aggregates, and `min(v ORDER BY k)` failing in grouped queries |
| **Apache Arrow (Rust)** | [#11144](https://github.com/apache/arrow-rs/pull/11144) | Memory safety in the Parquet reader: strings could be built from bytes that are not valid UTF-8 |
| **GreptimeDB** | [#10619](https://github.com/GreptimeTeam/greptimedb/pull/10619) | Importing a CSV file without a header row reported success but loaded nothing |
| **Prefect** | [#24645](https://github.com/PrefectHQ/prefect/pull/24645) | Unrelated transactions that shared one file lock, so nested ones never finished |
| **Langfuse** | [#15209](https://github.com/langfuse/langfuse/pull/15209) | Wrong numbers in score dashboards: histograms disagreed with NumPy on 916 of 1,200 random datasets, and pivot table totals averaged averages |
| **DeepEval** | [#2916](https://github.com/confident-ai/deepeval/pull/2916) · [#2849](https://github.com/confident-ai/deepeval/pull/2849) | Silent mis-scoring in the MathQA, DROP and BigBenchHard benchmarks, and a crash on documents with no chunks |
| **EuroEval** | [#2524](https://github.com/EuroEval/EuroEval/pull/2524) | One answer with a long run of spaces could stall the math scoring for a minute |
| **agentic_security** | [#790](https://github.com/msoedov/agentic_security/pull/790) | One dataset made safe models look like they failed half of the attacks |
| **Ultralytics YOLO** | [#28022](https://github.com/ultralytics/ultralytics/pull/28022) · [#28009](https://github.com/ultralytics/ultralytics/pull/28009) | Parking zones saved off the clicked position, and images with uppercase extensions skipped when converting a folder |
| **YOLOv5** | [#13945](https://github.com/ultralytics/yolov5/pull/13945) | Running on a list of images saved no annotated results, without a warning |
| **XGBoost** | [#13042](https://github.com/dmlc/xgboost/pull/13042) | When one callback stopped the training, the callbacks after it were skipped, so the last checkpoint could be missing |
| **Ludwig** | [#4316](https://github.com/ludwig-ai/ludwig/pull/4316) · [#4314](https://github.com/ludwig-ai/ludwig/pull/4314) · [#4313](https://github.com/ludwig-ai/ludwig/pull/4313) · [#4308](https://github.com/ludwig-ai/ludwig/pull/4308) | Categories and yes/no labels read wrongly, training rows lost when balancing classes, and output limits applied in the wrong units |
| **RecBole** | [#2253](https://github.com/RUCAIBox/RecBole/pull/2253) · [#2251](https://github.com/RUCAIBox/RecBole/pull/2251) · [#2247](https://github.com/RUCAIBox/RecBole/pull/2247) | One recommendation model trained on the wrong loss, and two whose results were measured wrongly |
| **PyPOTS** | [#1044](https://github.com/WenjieDu/PyPOTS/pull/1044) · [#1041](https://github.com/WenjieDu/PyPOTS/pull/1041) | A forecasting model that needed the future values it should predict, and a clustering model that could stop training too early |
| **FLAML (Microsoft)** | [#1753](https://github.com/microsoft/FLAML/pull/1753) | Tuning that crashed when a nested search space was used with a BlendSearch object |
| **Braindecode** | [#2034](https://github.com/braindecode/braindecode/pull/2034) | Cutting brain recordings into windows could mix overlapping trials together |
| **FunASR** | [#4328](https://github.com/modelscope/FunASR/pull/4328) · [#4325](https://github.com/modelscope/FunASR/pull/4325) · [#4322](https://github.com/modelscope/FunASR/pull/4322) · [#4320](https://github.com/modelscope/FunASR/pull/4320) · [#4319](https://github.com/modelscope/FunASR/pull/4319) · [#4316](https://github.com/modelscope/FunASR/pull/4316) · [#4314](https://github.com/modelscope/FunASR/pull/4314) · [#4311](https://github.com/modelscope/FunASR/pull/4311) | Speech recognition: wrong word timestamps, ignored sample rates, lost results, and training data repeated after a resume |
| **SenseVoice** | [#446](https://github.com/QwenAudio/SenseVoice/pull/446) · [#441](https://github.com/QwenAudio/SenseVoice/pull/441) | Wrong or empty transcripts with 16-bit model files, and a web page that joined words and crashed on music |
| **Fun-ASR** | [#245](https://github.com/QwenAudio/Fun-ASR/pull/245) | Exported captions that ended in the middle of a word |
| **FunClip** | [#298](https://github.com/modelscope/FunClip/pull/298) | Long English captions that were never split when they contained a word like "don't" |
| **WhisperLiveKit** | [#559](https://github.com/QuentinFuxa/WhisperLiveKit/pull/559) | Words glued together when using the OpenAI API |
| **ESPnet** | [#7275](https://github.com/espnet/espnet/pull/7275) · [#7274](https://github.com/espnet/espnet/pull/7274) · [#7273](https://github.com/espnet/espnet/pull/7273) | Search methods that crashed on a GPU, speech speed options that were ignored, and a speaker error rate that lost a speaker |
| **mlx-audio** | [#1406](https://github.com/Neywa-Labs/mlx-audio/pull/1406) | Live transcription results that all reported the start of the recording, so subtitles overlapped |
| **AudioSeal (Meta)** | [#130](https://github.com/facebookresearch/audioseal/pull/130) | A crash when embedding your own message on a GPU |
| **SAHI** | [#1655](https://github.com/obss/sahi/pull/1655) · [#1654](https://github.com/obss/sahi/pull/1654) · [#1651](https://github.com/obss/sahi/pull/1651) · [#1646](https://github.com/obss/sahi/pull/1646) | Red and blue swapped for Roboflow Universe models, and command line options that were ignored, crashed or were documented wrongly |
| **RF-DETR (Roboflow)** | [#1960](https://github.com/roboflow/rf-detr/pull/1960) | A crash on the hidden files macOS leaves next to photos |
| **Trackers (Roboflow)** | [#702](https://github.com/roboflow/trackers/pull/702) | Empty frames at the start of a video were not counted, so short false detections could get an ID |
| **OCRmyPDF** | [#1862](https://github.com/ocrmypdf/OCRmyPDF/pull/1862) | Pages with a custom unit size lost most of the scan's resolution |
| **Unstructured** | [#5050](https://github.com/Unstructured-IO/unstructured/pull/5050) · [#5039](https://github.com/Unstructured-IO/unstructured/pull/5039) | Words that could be joined at page or column breaks in Word files, and elements that lost their source when loaded again from JSON |
| **RAGFlow** | [#24253](https://github.com/infiniflow/ragflow/pull/24253) | Filters that did not find numbers with seven or more digits |
| **semantic-router** | [#913](https://github.com/aurelio-labs/semantic-router/pull/913) | Hybrid scores that depended on the length of the query vector, so the wrong route could win |
| **MoneyPrinterTurbo** | [#2029](https://github.com/harry0703/MoneyPrinterTurbo/pull/2029) · [#2026](https://github.com/harry0703/MoneyPrinterTurbo/pull/2026) | Music settings lost when restoring a task, and length and cost estimates that ignored pauses |
| **DeepTutor** | [#4019](https://github.com/HKUDS/DeepTutor/pull/4019) | Imported conversations contained messages the learner never typed |
| **SkillOpt (Microsoft)** | [#611](https://github.com/microsoft/SkillOpt/pull/611) | Nightly runs that could skip or repeat sessions, depending on the time zone |
| **SurfSense** | [#2572](https://github.com/MODSetter/SurfSense/pull/2572) | Tables in publicly shared documents showed up as raw text |
| **TrustGraph** | [#1477](https://github.com/trustgraph-ai/trustgraph/pull/1477) | Graph queries that ignored EXISTS conditions inside optional parts |
| **memsearch** | [#1007](https://github.com/zilliztech/memsearch/pull/1007) | Long paragraphs that were cut mid-line and stored about three times |
| **vectorbt** | [#1004](https://github.com/polakowo/vectorbt/pull/1004) | Signal statistics that crashed when all columns were in one group |
| **gymnax** | [#151](https://github.com/RobertTLange/gymnax/pull/151) · [#150](https://github.com/RobertTLange/gymnax/pull/150) | Enemies that froze at harder settings, and a benchmark in which most settings had nothing to learn |
| **Repo2RLEnv (Hugging Face)** | [#400](https://github.com/huggingface/Repo2RLEnv/pull/400) · [#395](https://github.com/huggingface/Repo2RLEnv/pull/395) | Django test files that were not recognised, and passed tests that were not counted when a project prints live logs |
| **OpenRLHF** | [#1532](https://github.com/OpenRLHF/OpenRLHF/pull/1532) | Training losses logged several times too small with dynamic batching |
| **SpecForge** | [#1432](https://github.com/sgl-project/SpecForge/pull/1432) | Preparing one dataset gave different training data on every run |
| **karotte** | [#222](https://github.com/preferencemodel/karotte/pull/222) | One malformed tool call ended the whole run |
| **gym-pybullet-drones** | [#348](https://github.com/learnsyslab/gym-pybullet-drones/pull/348) | An adaptive controller that only worked when the drone faced close to one direction |
| **Arcade Learning Environment** | [#799](https://github.com/Farama-Foundation/Arcade-Learning-Environment/pull/799) | Two Atari games that moved the wrong way or froze with continuous joystick actions |
| **Stable-Retro** | [#344](https://github.com/Farama-Foundation/Stable-Retro/pull/344) | Recordings of experimental games that could not be played back on macOS |
| **MAgent2** | [#154](https://github.com/Farama-Foundation/MAgent2/pull/154) | The global state of one environment wrote actions over the channels for position and health |
| **MPE2** | [#110](https://github.com/Farama-Foundation/MPE2/pull/110) | Environments that overwrote the caller's actions |
| **PettingZoo** | [#1633](https://github.com/Farama-Foundation/PettingZoo/pull/1633) | Agents in a multi-agent environment got kill rewards a step late, or never if the episode ended |
| **lmms-eval** | [#2021](https://github.com/EvolvingLMMs-Lab/lmms-eval/pull/2021) | Running several tasks in batches could show the model an image from another task |
| **Minari** | [#443](https://github.com/Farama-Foundation/Minari/pull/443) | Some episodes could not be saved to Arrow or Parquet because of their number type |
| **ViZDoom** | [#815](https://github.com/Farama-Foundation/ViZDoom/pull/815) · [#808](https://github.com/Farama-Foundation/ViZDoom/pull/808) | Two documented setting names that did nothing, and example scripts and a guide that crashed as written |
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
- **OpenCLIP** [#1347](https://github.com/mlfoundations/open_clip/pull/1347): models published with a custom image size or text length loaded again as a different model

### In review

93 more are open with maintainers, including [TorchRL](https://github.com/pytorch/rl/pull/4970), [BoTorch](https://github.com/meta-pytorch/botorch/pull/3638), [SageMaker Python SDK](https://github.com/aws/sagemaker-python-sdk/pull/6694), [BrowserGym](https://github.com/ServiceNow/BrowserGym/pull/454), [LeRobot](https://github.com/huggingface/lerobot/pull/5874), [Newton](https://github.com/newton-physics/newton/pull/6261), [RAGFlow](https://github.com/infiniflow/ragflow/pull/24252), [Crawl4AI](https://github.com/unclecode/crawl4ai/pull/2832), [MuJoCo](https://github.com/google-deepmind/mujoco/pull/4254), [ONNX Runtime](https://github.com/microsoft/onnxruntime/pull/34952), [PyTorch3D](https://github.com/facebookresearch/pytorch3d/pull/2081), [sktime](https://github.com/sktime/sktime/pull/12569), [Faiss](https://github.com/facebookresearch/faiss/pull/6180), [txtai](https://github.com/neuml/txtai/pull/2181), [pipecat](https://github.com/pipecat-ai/pipecat/pull/7689), [RAG-Anything](https://github.com/HKUDS/RAG-Anything/pull/598), [any-llm](https://github.com/mozilla-ai/any-llm/pull/1865), [OpenEnv](https://github.com/openenv/OpenEnv/pull/1973), [FiftyOne](https://github.com/voxel51/fiftyone/pull/8817) and [Zitadel](https://github.com/zitadel/zitadel/pull/13149).

---

## Projects

| Project | What it does | Built with |
|---|---|---|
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
| AI & Full Stack Engineer (Contract) | Atlast (Barcelona, remote) | Aug 2026 to Dec 2026 |
| iOS Developer | Keysha (remote) | Aug 2026 to Dec 2026 |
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
- **Email:** hassaan.devv@gmail.com

Open to freelance and contract work: AI products and agents, RL environments and evals, web platforms and backends, and native iOS apps.
