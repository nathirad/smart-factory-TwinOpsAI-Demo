<p align="center">
  <img alt="Microsoft × AIAT Hackathon 2026" src="https://img.shields.io/badge/Microsoft%20%C3%97%20AIAT%20Hackathon%202026-4th%20place%20%C2%B7%20Honorable%20Mention-22d3ee?style=flat-square&labelColor=0b1224" />
  <img alt="Demo mode" src="https://img.shields.io/badge/runs%20without%20Azure-demo%20mode-a78bfa?style=flat-square&labelColor=0b1224" />
  <img alt="Backend tests" src="https://img.shields.io/badge/backend%20tests-19%20passing-22d3ee?style=flat-square&labelColor=0b1224" />
  <a href="https://smart-factory-twinops.vercel.app"><img alt="Live demo" src="https://img.shields.io/badge/live%20demo-Vercel%20%2B%20Render-a78bfa?style=flat-square&labelColor=0b1224" /></a>
</p>

# SmartFactory TwinOps AI

**Industrial digital transformation with AI and Microsoft Azure: turning factory data into real-time decisions.**

TwinOps is an AI copilot for a factory line. It watches machine telemetry, flags abnormal behaviour early, shows which machines downstream are affected, finds the matching maintenance procedure (SOP), and drafts a work order. **A person approves every work order before it is dispatched.**

Built by a team of four students for the Microsoft × AIAT Hackathon 2026, where it placed 4th and received an Honorable Mention.

**Live demo:** [smart-factory-twinops.vercel.app](https://smart-factory-twinops.vercel.app) (frontend on Vercel, API in demo mode on Render's free tier, so the first load after a quiet period can take about a minute).

<p align="center">
  <img src="docs/assets/screens/dashboard.png" width="100%" alt="TwinOps dashboard during the Motor A demo anomaly: line health 83 needs attention, energy up 24%, OEE down 11 points, two alerts; Motor A critical with high vibration, Motor B normal, Conveyor C warning; Azure services marked simulated" />
</p>

<p align="center"><sub>Dashboard in demo mode, during the Motor A anomaly scenario.</sub></p>

## Two ways to run it

| | Demo mode (default) | Azure mode |
|---|---|---|
| Needs | Python and Node.js only | An Azure subscription and the services below |
| Telemetry | Built-in simulator | Azure IoT Hub, Microsoft Fabric |
| Digital twin | Mock dependency graph | Azure Digital Twins |
| Anomaly detection | Rules in `backend/services/anomaly_service.py` | Plus an Azure ML online endpoint (`azureml/anomaly/`) |
| SOP retrieval | Local SOP files (`backend/mock-data/SOP-Mocking/`) | Azure AI Search |
| Recommendation text | Rule-based template | Azure OpenAI, or any OpenAI key (`OPENAI_API_KEY`) |
| Agents | Simulated six-agent cascade | Azure AI Foundry Agent Service |
| Work orders | In-memory queue | CMMS webhook (e.g. Logic Apps) and Cosmos DB |

Everything in this README works in demo mode. The UI labels every Azure service as **Simulated** while it runs that way, and the reports page marks its money figures as estimates.

## Architecture (Azure)

<p align="center">
  <img src="docs/assets/architecture.jpg" width="100%" alt="TwinOpsAI end-to-end Azure architecture: factory sensors and a telemetry simulator send data to Azure IoT Hub; Microsoft Fabric Real-Time Intelligence and Azure Digital Twins feed the TwinOps backend API on Azure Container Apps with Cosmos DB and Blob Storage; a multi-agent orchestrator in Azure AI Foundry with Azure OpenAI and Azure AI Search runs six agents (Sensor, Digital Twin, Maintenance, Energy, Safety, Business Impact); approved work orders go through Logic Apps to Teams, email or a CMMS; a React dashboard on Static Web Apps serves plant operators, maintenance supervisors and business managers." />
</p>

<p align="center"><sub>Architecture slide from the team's pitch deck.</sub></p>

## Workflow in detail

```mermaid
sequenceDiagram
    autonumber
    participant S as Sensors or simulator
    participant H as IoT Hub / Fabric
    participant B as TwinOps API (FastAPI)
    participant T as Digital Twins
    participant A as Agents (Foundry)
    participant K as SOP search
    participant L as LLM
    actor O as Engineer (web app)
    participant C as CMMS / Logic Apps

    S->>H: vibration, temperature, load, energy
    H->>B: telemetry (POST /api/ingest-telemetry)
    B->>B: check thresholds, score anomaly
    B-->>O: live stream (/api/telemetry/stream) and alert
    B->>T: which machines depend on Motor A?
    T-->>B: Conveyor C, line output buffer
    B->>A: run the cascade (POST /api/agents/run)
    A->>K: find the matching SOP
    K-->>A: SOP-MA-101 to 103 excerpts
    A->>L: explain the cause from the SOP only
    L-->>A: likely cause and actions
    A->>B: recommendation and draft work order
    B-->>O: Recommendations page (GET /api/analyze)
    O->>B: Approve (POST /api/work-orders/{id}/approve)
    O->>B: Dispatch (POST /api/work-orders/{id}/dispatch)
    B->>C: send the approved order
    C-->>B: status update (/approval-callback)
    B-->>O: Work Orders and Reports pages
```

| # | Step | Endpoint | Azure service | In demo mode |
|---|---|---|---|---|
| 1 | Sensors send vibration, temperature, load and energy | `POST /api/ingest-telemetry` | IoT Hub, Fabric Real-Time Intelligence | The simulator generates readings; **Simulate Anomaly** (`POST /api/trigger-anomaly`) pushes Motor A out of range |
| 2 | Telemetry streams to the dashboard | `GET /api/telemetry/stream` (server-sent events) | Fabric | Same |
| 3 | Thresholds flag the machine: Elevated at 3.0 mm/s, 78 °C or 85% load; High at 3.5 mm/s, 82 °C or 90% | `POST /api/anomaly/detect`, `GET /api/alerts` | Azure ML online endpoint | Rules only |
| 4 | The digital twin finds what is affected downstream | `GET /api/twins/{id}/dependencies` | Azure Digital Twins | Mock graph: Motor A → Motor B → Conveyor C → output buffer |
| 5 | Six agents run in order: Sensor → Digital Twin → Maintenance → Energy → Safety → Business Impact | `POST /api/agents/run`, `GET /api/agents` | Azure AI Foundry Agent Service | Simulated cascade with a live execution log |
| 6 | The Maintenance agent retrieves the matching SOP | `GET /api/analyze` | Azure AI Search | Local SOP files |
| 7 | The model explains the likely cause and actions, using only the retrieved SOP | `GET /api/analyze` | Azure OpenAI | Rule-based text, labelled "rule-based, demo mode" |
| 8 | A work order is drafted (`WO-YYYYMMDD-0001`), priority High, due within 24 hours | `POST /api/work-orders` | Cosmos DB | In-memory queue |
| 9 | **An engineer approves it** | `POST /api/work-orders/{id}/approve` | | Same |
| 10 | The approved order is dispatched; dispatch before approval is refused with HTTP 409 | `POST /api/work-orders/{id}/dispatch` | Logic Apps → Teams, email or CMMS | Marked dispatched in the in-memory queue |
| 11 | The external system reports back | `POST /api/work-orders/{id}/approval-callback` (token protected) | Logic Apps | Not used |
| 12 | Reports show OEE, energy, downtime and ROI estimates | `GET /api/reports/*` | Fabric, Cosmos DB | Estimates from the assumptions table |

### Guardrails

- **Strict RAG:** the recommendation prompt tells the model to answer only from the retrieved SOP.
- **Human in the loop:** work orders wait for approval, and the API refuses to dispatch an unapproved order. The UI only enables **Dispatch** after **Approve**.
- **Honest labels:** simulated services show as *Simulated*, and report figures show as *Estimate*.

## Evaluation (from the team's tests)

These tests were run by the team on 18 May 2026 for the pitch. Their code and data are not in this repository.

**Anomaly detection** on [UCI AI4I 2020 Predictive Maintenance](https://archive.ics.uci.edu/dataset/601/ai4i+2020+predictive+maintenance+dataset) (10,000 records, 339 failures):

| Accuracy | Recall | Precision | False alarm rate | Avg latency |
|---:|---:|---:|---:|---:|
| 98.56% | 89.09% | **73.84%** (target 80%) | 1.11% | 4.49 ms |

|  | Predicted failure | Predicted normal |
|---|---:|---:|
| **Actual failure** | 302 | 37 |
| **Actual normal** | 107 | 9,554 |

The model catches most failures, but about one alert in four is a false alarm. Accuracy is high mostly because 96.6% of the records are normal.

**Agent recommendation**, one worked case: for Motor A at 3.45 mm/s and 78.6 °C, the agent rated the risk High (95% confidence), retrieved SOP-MA-101 and returned three actions from it (bearing lubrication, electrical connections, ventilation path). This is an example, not a benchmark.

**Backend tests:** `pytest backend/tests` passes 19 of 19 in demo mode.

## Pages

| Page | What it shows |
|---|---|
| Dashboard | Line health, energy, OEE and alerts; health cards for Motor A, Motor B and Conveyor C with per-sensor status; charts; latest telemetry; Azure service status |
| Digital Twin | Plant map, dependency impact and alert details |
| Agents | The six-agent cascade with a live execution log |
| Recommendations | AI insight and confidence, recommended actions, sensor evidence during an anomaly, and the retrieved SOP |
| Work Orders | Queue, checklist, Approve → Dispatch, and action history |
| Reports | Value metrics, cost avoidance and ROI estimates, Azure architecture, operating model and roadmap |

| Digital Twin | Agents |
|---|---|
| ![Digital Twin page: line schematic with Motor A critical, alert details and dependency impact](docs/assets/screens/digital-twin.png) | ![Agents page: six agents completed in sequence with a live execution log](docs/assets/screens/agents.png) |
| **Recommendations** | **Work Orders** |
| ![Recommendations page: anomaly at Motor A with 88% confidence, recommended actions and a draft work order](docs/assets/screens/recommendations.png) | ![Work Orders page: queue, checklist, Approve then Dispatch, action history](docs/assets/screens/work-orders.png) |

## Run it

Backend (FastAPI, demo mode by default):

```bash
cd backend
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
uvicorn main:app --host 127.0.0.1 --port 8000     # API docs at http://127.0.0.1:8000/docs
```

Frontend (React + Vite) in a second terminal, from the repository root:

```bash
npm install
npm run dev        # http://localhost:5173, /api is proxied to the backend on port 8000
```

Tests and build:

```bash
cd backend && pip install -r requirements-dev.txt && pytest -q tests
npm run build
```

### Azure mode

Copy `.env.azure.template` to `backend/.env`, set `APP_MODE=production` and `USE_AZURE=true`, and fill in the services you have: IoT Hub, Azure Digital Twins (`ADT_URL`), Cosmos DB, Key Vault, Azure OpenAI or `OPENAI_API_KEY`, Azure AI Search, and `CMMS_DISPATCH_WEBHOOK_URL` for dispatch. Services you leave unset, such as Digital Twins, AI Search or the model, fall back to their demo-mode behaviour. If the frontend is not served from the same origin as the API, set `VITE_API_BASE_URL` at build time.

### Deploy (demo mode)

- **Backend on Render:** `render.yaml` defines a free web service in Singapore that runs the API in demo mode. In the Render dashboard choose **New → Blueprint**, pick this repository and branch, and Render builds and starts it. Free services sleep when idle, so the first request after a pause can take about a minute.
- **Frontend on Vercel:** `.env.production` points the build at `https://twinops-backend.onrender.com`; `.vercelignore` uploads only the frontend. Deploy with `vercel deploy --prod`, or override `VITE_API_BASE_URL` in the Vercel project settings.

## Project structure

```text
src/                         React app: pages, components, API client, polling hooks
backend/main.py              FastAPI app and routes
backend/services/            IoT Hub, Fabric KQL, Digital Twins, Cosmos DB, Key Vault, Azure ML, anomaly rules
backend/routes/              Foundry tool routes and sensor agent
backend/foundry/             OpenAPI definition of the tools the Foundry agents call
backend/foundry_docs/        Grounding documents: scenario, ROI assumptions, work-order policy
backend/mock-data/           SOP-MA-101 to 103 and the sensor simulator
backend/tests/               API tests
azureml/anomaly/             Azure ML managed online endpoint for anomaly scoring
models/adt/                  Digital Twins models: factory, production line, machine
packages/device-simulator/   Telemetry device simulator
docs/assets/                 Architecture image and page screenshots
ui/                          Screenshots from the hackathon build
```

## Roadmap (from the pitch)

1. **Production pipeline:** move from public test data to an Azure ML endpoint and stream live telemetry through IoT Hub.
2. **Per-factory calibration:** ground the agents in each customer's SOPs and machines, and reduce false positives.
3. **Closed-loop dispatch:** let low-risk actions run automatically when confidence is high, and keep human approval for critical cases.
