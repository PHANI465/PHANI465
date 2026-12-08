<div align="center">

# Phaneendra Gavara

**AI/ML Engineer · Data Scientist · Visiting Researcher**

[Portfolio][portfolio] · [Résumé][resume] · [LinkedIn][linkedin] · [Contact][contact]

[Featured projects](#featured-projects) · [Skills in practice](#skills-in-practice) · [Research and education](#research-and-education)

</div>

I build real-time ML systems, tools that help people use AI more effectively, and evaluation pipelines that catch regressions. I’m based in Tempe, Arizona and open to AI/LLM Engineer, ML Engineer, and Data Scientist roles.

## Featured projects

### VisionGuard · Real-time video activity monitoring

VisionGuard tracks people in live or recorded video and explains which signals triggered each alert. The full pipeline achieved **90.6% accuracy across 10 activities** in leave-one-clip-out evaluation and ran at **128 ms p95 per frame** on a laptop CPU.

[Try it on your camera][visionguard-try] · [Case study][visionguard-case] · [Source code][visionguard-repo]

### Token Guru · AI prompt costs and context

Token Guru estimates what an AI prompt will cost, recommends a model for the task, and shows how much of the context window is in use. Its installable web app and companion Chrome extension share a TypeScript core that runs in the browser. Rule-based shortening reduced token counts by **16–38%** on sample prompts. The web app is live, and the extension was submitted to the Chrome Web Store.

[Try the web app][token-guru-demo] · [Case study][token-guru-case]

### AgentForge Sentinel · Financial investigation workbench

The document reviewer runs in the browser and points each discrepancy back to its page, spreadsheet cell, or document block. A separate workbench uses synthetic transactions and requires human approval before a simulated action.

[Live demo][sentinel-demo] · [Case study][sentinel-case]

### AgentForge · Platform for running and evaluating AI agents

AgentForge gives agents tools, policy checks, and spend limits. I tested the platform on AWS EKS with Terraform and Helm, traced agent execution in Grafana, and tore down the cloud environment afterward.

[Case study][agentforge-case] · [Source code][agentforge-repo]

### ASU LLM Evaluation Pipeline

A push-triggered workflow evaluates a university RAG chatbot with RAGAS. Six quality gates cover answer quality, latency, and cost, with results recorded in a dashboard.

[Evaluation workflow][eval-workflow] · [Case study][eval-case] · [Source code][eval-repo]

## Skills in practice

Click a skill to see the source file or the relevant architecture walkthrough.

### AI and machine learning

| Skill | How I used it |
| --- | --- |
| [PyTorch][visionguard-training] · [MediaPipe][visionguard-flow] · [OpenVINO][visionguard-flow] | **VisionGuard** uses a trained hand-gesture classifier and combines landmark tracking with quantized object detection in the CPU pipeline. |
| [Prompt engineering][token-guru-flow] · [Model selection][token-guru-flow] | **Token Guru** classifies prompts by task, suggests a model and a cheaper starting point, and shortens prompts while preserving requirements such as numbers and negations. |
| [LangChain][eval-rag] · [Pinecone][eval-rag] · [RAGAS][eval-evaluator] | **ASU LLM Evaluation** retrieves university content, scores answers for groundedness and relevance, and records the results. |
| [LangGraph][bean-flow] · [Claude API][bean-flow] · [MCP][bean-flow] | **Republic of Bean** routes orders and inventory questions through agents that call structured tools backed by PostgreSQL. |
| [OpenAI API][portfolio-assistant] | **Sparky** uses the OpenAI API to stream answers with context from the portfolio’s project catalog and available retrieval results. |
| [scikit-learn][heart-flow] · [Pandas][heart-flow] | **Heart Disease Detection** prepares the Cleveland dataset and compares logistic regression, random forest, and K-nearest neighbors. |
| [Hugging Face][voice-evidence] | **AI Voice Turing Test** uses transcript sentiment alongside audio features to help distinguish human and AI-generated calls. |

### Backend, data, and cloud

| Skill | How I used it |
| --- | --- |
| [Python][visionguard-rules] · [FastAPI][visionguard-events] · [PostgreSQL][visionguard-db] | **VisionGuard** evaluates alert rules in Python, exposes events through FastAPI, and defines session and event storage in PostgreSQL. |
| [SQL][insighthub-schema] · [Azure][insighthub-azure] · [Bicep][insighthub-azure] | **InsightHub** models 230,000+ rows with a star schema and defines Azure infrastructure in Bicep. |
| [Redis][agentforge-flow] · [OpenTelemetry][agentforge-tracing] · [Grafana][agentforge-grafana] | **AgentForge** uses Redis in its runtime and records agent execution traces and metrics for inspection. |
| [Go][agentforge-go] | **AgentForge** includes a Go command-line client for working with agents and evaluations. |
| [AWS][agentforge-infra] · [Kubernetes][agentforge-infra] · [Terraform][agentforge-infra] | **AgentForge** provisions its AWS infrastructure and EKS cluster through Terraform modules. |
| [Docker][visionguard-docker] · [GitHub Actions][eval-workflow] | **VisionGuard** packages its backend in a container. **ASU LLM Evaluation** runs an evaluation workflow on GitHub pushes. |
| [NumPy][shade-flow] · [OpenCV][shade-flow] | **Shaded Route Planning** estimates changing street-level shade and ranks walking routes by coverage. |

### Frontend and product

| Skill | How I used it |
| --- | --- |
| [TypeScript][token-guru-flow] · [React][token-guru-flow] · [Vite][token-guru-case] · [Chrome extensions][token-guru-flow] · [Progressive Web Apps][token-guru-flow] | **Token Guru** shares a browser-based analysis core between an installable web app and overlays for ChatGPT, Claude, and Gemini. |
| [React Native][honest-app] · [Expo][honest-app] · [Hono][honest-flow] · [SQLite][honest-storage] | **Honest Learn** shares one learning app across web and mobile and uses SQLite for its standalone mode. |
| [Next.js][portfolio-assistant] · [Vercel][portfolio] | **This portfolio** pairs a Next.js site with an interactive Work archive, a Digital Lab, and a streaming assistant. |
| [JavaScript][insighthub-tailwind] · [Tailwind CSS][insighthub-tailwind] | **InsightHub** configures the dashboard’s Tailwind theme and content paths in JavaScript. |

## More projects

| Project | What I built |
| --- | --- |
| [InsightHub][insighthub-case] | An Azure analytics dashboard that combines SQL-backed business metrics with hybrid retrieval. [Live demo][insighthub-demo] |
| [Honest Learn][honest-case] | A hint-first learning app for web and mobile. Learners work through three levels of hints, and parents manage sensitive settings. [Source code][honest-repo] |
| [Industrial AI Copilot][industrial-case] | A monitoring dashboard that turns abnormal readings from four sensors into alerts and maintenance work orders. [Source code][industrial-repo] |
| [TravelIQ][travel-case] | An itinerary planner that uses route optimization, crowd forecasting, and a feasibility check. [Source code][travel-repo] |
| [Republic of Bean][bean-case] | An ordering assistant with inventory, order, and FAQ tools. [Source code][bean-repo] |
| [Crowd Anomaly Detection][crowd-case] | A computer-vision project that flags unusual crowd movement and shows the flagged regions in heatmaps. [Source code][crowd-repo] |
| [AI Voice Turing Test][voice-case] | A classifier for human and AI-generated calls that placed third at the ASU Social Bias Hackathon. |
| [This portfolio][portfolio] | A project archive with interactive architecture walkthroughs, an AI assistant, and a separate [Digital Lab][lab]. [Architecture walkthrough][portfolio-assistant] |

## Research and education

- **Visiting Researcher, Arizona State University** · I work with Prof. Swathi Punathumkandi at the School of Computing and Augmented Intelligence on Blockchain × AI and Blockchain × Quantum Computing. I authored [The Quantum-Blockchain Connection][research-guide] to explain the foundations behind four directions our group is exploring.
- **M.S. Data Science, Analytics and Engineering, Arizona State University** · May 2026 · GPA 3.90/4.0.
- **AWS Certified Solutions Architect – Associate** · [Verify credential][aws-solutions]
- **AWS Certified AI Practitioner** · [Verify credential][aws-ai]
- **Anthropic coursework** · AI Fluency Framework & Foundations, Introduction to Claude Cowork, Claude Code 101, and Claude 101.

<details>
<summary>Claude Code toolkit</summary>

I use Superpowers for planning, test-driven development, and review, Impeccable for frontend critique, Diagram Design for architecture diagrams, Graphify for codebase maps, Humanizer for editing, and Security Audit for defensive code review.

</details>

[portfolio]: https://phaneendragavara.dev/
[resume]: https://phaneendragavara.dev/resume
[linkedin]: https://linkedin.com/in/phaneendra-gavara
[contact]: https://phaneendragavara.dev/contact
[lab]: https://phaneendragavara.dev/?version=digital-lab
[portfolio-assistant]: https://phaneendragavara.dev/projects/ai-portfolio#architecture
[visionguard-try]: https://visionguard-five-xi.vercel.app/try
[visionguard-case]: https://phaneendragavara.dev/projects/visionguard
[visionguard-flow]: https://phaneendragavara.dev/projects/visionguard#architecture
[visionguard-repo]: https://github.com/PHANI465/visionguard
[visionguard-training]: https://github.com/PHANI465/visionguard/blob/main/scripts/train_gestures.py
[visionguard-rules]: https://github.com/PHANI465/visionguard/blob/main/backend/anomaly/rules.py
[visionguard-events]: https://github.com/PHANI465/visionguard/blob/main/backend/api/routers/events.py
[visionguard-db]: https://github.com/PHANI465/visionguard/blob/main/backend/db/migrations/versions/0001_initial_schema.py
[visionguard-docker]: https://github.com/PHANI465/visionguard/blob/main/Dockerfile.backend
[token-guru-demo]: https://token-guru.vercel.app/
[token-guru-case]: https://phaneendragavara.dev/projects/token-guru
[token-guru-flow]: https://phaneendragavara.dev/projects/token-guru#architecture
[sentinel-demo]: https://agentforge-sentinel.vercel.app/
[sentinel-case]: https://phaneendragavara.dev/projects/agentforge-sentinel
[agentforge-case]: https://phaneendragavara.dev/projects/agentforge
[agentforge-flow]: https://phaneendragavara.dev/projects/agentforge#architecture
[agentforge-repo]: https://github.com/PHANI465/AGENTFORGE
[agentforge-infra]: https://github.com/PHANI465/AGENTFORGE/blob/main/infra/terraform/main.tf
[agentforge-tracing]: https://github.com/PHANI465/AGENTFORGE/blob/main/services/agent-runtime/tracing.py
[agentforge-grafana]: https://github.com/PHANI465/AGENTFORGE/blob/main/infra/docker/grafana/dashboards/agentforge.json
[agentforge-go]: https://github.com/PHANI465/AGENTFORGE/blob/main/packages/cli-go/cmd/agents.go
[eval-case]: https://phaneendragavara.dev/projects/asu-llm-eval
[eval-repo]: https://github.com/PHANI465/asu-llm-eval
[eval-workflow]: https://github.com/PHANI465/asu-llm-eval/blob/main/.github/workflows/eval.yml
[eval-rag]: https://github.com/PHANI465/asu-llm-eval/blob/main/src/rag_pipeline.py
[eval-evaluator]: https://github.com/PHANI465/asu-llm-eval/blob/main/src/evaluator.py
[insighthub-case]: https://phaneendragavara.dev/projects/insighthub
[insighthub-demo]: https://insighthub-five.vercel.app/
[insighthub-schema]: https://github.com/PHANI465/insighthub/tree/main/database/schema
[insighthub-azure]: https://github.com/PHANI465/insighthub/blob/main/infra/main.bicep
[insighthub-tailwind]: https://github.com/PHANI465/insighthub/blob/main/frontend/tailwind.config.js
[honest-case]: https://phaneendragavara.dev/projects/honest-learn
[honest-flow]: https://phaneendragavara.dev/projects/honest-learn#architecture
[honest-app]: https://github.com/PHANI465/honest-learn/blob/main/app/package.json
[honest-storage]: https://github.com/PHANI465/honest-learn/blob/main/app/src/local/sqlite-adapter.ts
[honest-repo]: https://github.com/PHANI465/honest-learn
[industrial-case]: https://phaneendragavara.dev/projects/industrial-ai-copilot
[industrial-repo]: https://github.com/PHANI465/Tracker-Hacker
[travel-case]: https://phaneendragavara.dev/projects/traveliq
[travel-repo]: https://github.com/PHANI465/TravelIQ
[bean-case]: https://phaneendragavara.dev/projects/republic-of-bean
[bean-flow]: https://phaneendragavara.dev/projects/republic-of-bean#architecture
[bean-repo]: https://github.com/PHANI465/Republic-of-Bean
[crowd-case]: https://phaneendragavara.dev/projects/anomaly-detection
[crowd-repo]: https://github.com/PHANI465/CrowdAnomalyDetection
[voice-case]: https://phaneendragavara.dev/projects/ai-voice-turing
[voice-evidence]: https://phaneendragavara.dev/projects/ai-voice-turing#decisions
[heart-flow]: https://phaneendragavara.dev/projects/heart-disease-detection#architecture
[shade-flow]: https://phaneendragavara.dev/projects/shaded-route-planning#architecture
[research-guide]: https://claude.ai/artifact/TuuJifpnnqbJ6s5gmKqzGz
[aws-solutions]: https://www.credly.com/badges/f8d45105-4913-4ebb-9353-36635ff76f65/public_url
[aws-ai]: https://www.credly.com/badges/c4f2a25d-6ba4-4349-a5e2-de8bf03459f3
