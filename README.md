# Ngoc Thanh Nguyen, PhD

### AI engineering, from research to real operational workflows

**I build AI systems that connect model outputs to evidence, evaluation, and human decisions.**

I'm a **Software Engineer II at Microsoft** with a **PhD in Computer Science** and **10+ years in software engineering**. My work connects production AI agents, backend systems, and applied machine learning for industrial data.

Before Microsoft, I researched marine sensor-data quality at Western Norway University of Applied Sciences and built financial systems at CODIX and real-time embedded software at Renesas.

[Explore my projects](#selected-projects) | [Technical focus](#technical-focus) | [Connect on LinkedIn](https://www.linkedin.com/in/ngoc-thanh-nguyen-b39b87118/)

---

## Selected projects

### 1. AdapAD
**Detect anomalies without assuming the sensor stream stays the same.**

A semi-supervised, **concept-drift-adaptive anomaly detector** for univariate marine sensor streams. The repository includes expert-labelled data, benchmark results, validation experiments, and replication instructions.

Published in **Internet of Things, 2024**. My PhD work also integrated AdapAD into the Azure-hosted Smart Ocean platform.

**Focus:** Python, streaming time series, concept drift, industrial data quality.

[Code and experiments](https://github.com/ntnguyen-so/AdapAD_alg) | [Published paper](https://www.sciencedirect.com/science/article/pii/S254266052400355X)

### 2. MuMSAD
**Choose an anomaly detector that can help explain what went wrong.**

An interpretable AutoML framework for selecting among **10 multivariate anomaly detectors**. It supports marine data-quality control and root-cause analysis, including identification of malfunctioning sensors.

The repository includes deep-learning and feature-based selectors, benchmark tooling, and reproducibility guides.

**Focus:** Python, multivariate time series, model selection, interpretable anomaly detection.

[Code and methods](https://github.com/ntnguyen-so/MuMSAD_framework) | [Research paper](https://inria.hal.science/hal-05630535/file/ieeebigdata25-marineanomalies.pdf)

### 3. Subsea Lens
**From a wall of pressure alerts to an evidence-backed inspection decision.**

A full-stack, multi-agent demonstration for subsea pipeline monitoring. Three agents assess sensor quality, investigate possible causes, and assemble an operator report; an additional review checks the report against its sources.

The dashboard brings together a simulated **11.2 km pipeline network, 112 pressure instruments**, evidence references, and replayable evaluations. Saved evaluation playback works without a Copilot account.

**Stack:** Python, FastAPI, LangGraph, GitHub Copilot SDK, TypeScript, PostgreSQL, OpenTelemetry.

[Code and demo setup](https://github.com/ntnguyen-so/subsea-integrity-copilot) | [One-page brief](https://github.com/ntnguyen-so/subsea-integrity-copilot/blob/main/docs/ONE_PAGE_BRIEF.pdf) | [Evaluation evidence](https://github.com/ntnguyen-so/subsea-integrity-copilot/blob/main/docs/RESULTS.md)

![Subsea Lens dashboard showing a suspected leak, inspection priorities, and separate sensor-quality concerns](https://raw.githubusercontent.com/ntnguyen-so/subsea-integrity-copilot/main/docs/assets/brief-agent-assisted.png)

*Synthetic-data demonstration, not a deployed safety system. Engineers review findings before acting.*

### 4. Inspection Finding Triage
**Let the model propose. Let the code validate. Let the engineer approve.**

A Python workflow that turns **21 offshore inspection findings** and an equipment registry into structured draft maintenance tickets. The model proposes assessments and planning text; deterministic checks validate evidence and coverage, calculate urgency, and apply review rules.

The complete batch is written only when every finding has a valid ticket. Otherwise, the previous output stays unchanged. Tickets remain drafts requiring human approval.

**Stack:** Python, Azure OpenAI, GitHub Copilot SDK, JSON Schema.

[Code and walkthrough](https://github.com/ntnguyen-so/inspection-finding-triage) | [Architecture and decisions](https://github.com/ntnguyen-so/inspection-finding-triage/blob/main/DESIGN.md) | [Recorded evaluations](https://github.com/ntnguyen-so/inspection-finding-triage/tree/main/eval/results)

*Engineering case study; not a claim of live offshore deployment.*

---

## Technical focus

| Area | Technologies and engineering focus |
| --- | --- |
| AI agents | LangGraph, LangChain, MCP, Microsoft Foundry, evidence-backed workflows |
| Backend and cloud | Python / FastAPI, TypeScript / Node.js, Azure, SQL / KQL, PostgreSQL |
| Applied ML | PyTorch, scikit-learn, time-series analysis, anomaly detection, AutoML |
| Reliability | Evaluation, schema validation, human-review boundaries, OpenTelemetry, Langfuse |
| Systems | C/C++, MATLAB/Simulink integration, financial systems, industrial sensor data |

## Research to engineering

My PhD, **Engineering of Software for Automatic Marine Data Quality Control**, focused on making sensor-data analysis useful beyond a research experiment: adaptive detection, interpretable reasoning, and integration into working systems.

[PhD thesis](https://nva.sikt.no/registration/019a4e0e27ac-8956b637-ef89-49b7-a45c-ae180965d2f8) | [Smart Ocean platform](https://smartoceanplatform.github.io/)

**Interested in production agents, applied ML, and industrial AI?** [Let's connect](https://www.linkedin.com/in/ngoc-thanh-nguyen-b39b87118/).
