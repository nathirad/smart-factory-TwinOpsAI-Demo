<p align="center">
  <img alt="Microsoft × AIAT Hackathon 2026" src="https://img.shields.io/badge/Microsoft%20%C3%97%20AIAT%20Hackathon%202026-4th%20place%20%C2%B7%20Honorable%20Mention-22d3ee?style=flat-square&labelColor=0b1224" />
  <a href="https://smart-factory-alpha.vercel.app"><img alt="Live demo" src="https://img.shields.io/badge/live%20demo-Vercel-22d3ee?style=flat-square&labelColor=0b1224" /></a>
</p>

# SmartFactory TwinOps AI

**Industrial digital transformation with AI and Microsoft Azure: turning factory data into real-time decisions.**

TwinOps is an AI copilot for a factory line. It watches machine telemetry, flags abnormal behaviour early, finds the matching maintenance procedure (SOP), and drafts a work order that a person approves before anything is sent.

Built by a team of four students for the Microsoft × AIAT Hackathon 2026, where it placed 4th and received an Honorable Mention.

**The `main` branch is the front-end demo** shown on [smart-factory-alpha.vercel.app](https://smart-factory-alpha.vercel.app). It runs entirely in the browser on simulated telemetry. The team's Azure back end is on the [`Backend/AzureFullServices_2`](https://github.com/nathirad/smart-factory-TwinOpsAI-Demo/tree/Backend/AzureFullServices_2) branch (see [Back end](#back-end-on-another-branch) below).

## The problem: data rich, insight poor

Factories already collect PLC, sensor, SCADA and energy data, but it sits in silos. Abnormal signals such as vibration spikes, abnormal load or energy surges are noticed too late, which leads to unplanned downtime, maintenance delays and wasted energy. Industry surveys put the cost high: unplanned downtime costs Fortune 500 manufacturers about $1.4 trillion a year, 82% of manufacturers had an unplanned outage in the past three years, and equipment failure causes 42% of unexpected shutdowns (Siemens *True Cost of Downtime* 2024, Fluke 2025, Aberdeen).

TwinOps is designed for three roles:

| Role | Problem | What TwinOps gives them |
|---|---|---|
| Plant manager | No real-time view, unplanned downtime | Line health, downtime prediction, OEE |
| Maintenance engineer | Too many alarms, unclear root cause | Root-cause analysis, work-order drafts, predictive maintenance |
| Production supervisor | One failure stops the whole line | Digital-twin impact view, bottleneck warning |

## Architecture (Azure)

<p align="center">
  <img src="docs/assets/architecture.jpg" width="100%" alt="TwinOpsAI end-to-end Azure architecture: factory sensors and a telemetry simulator send data to Azure IoT Hub; Microsoft Fabric Real-Time Intelligence and Azure Digital Twins feed the TwinOps backend API on Azure Container Apps with Cosmos DB and Blob Storage; a multi-agent orchestrator in Azure AI Foundry with Azure OpenAI and Azure AI Search runs six agents (Sensor, Digital Twin, Maintenance, Energy, Safety, Business Impact); approved work orders go through Logic Apps to Teams, email or a CMMS; a React dashboard on Static Web Apps serves plant operators, maintenance supervisors and business managers." />
</p>

<p align="center"><sub>Architecture slide from the team's pitch deck.</sub></p>

The end-to-end flow in the design:

1. Sensors and the simulator send telemetry to IoT Hub.
2. Fabric Real-Time Intelligence analyses the stream and updates Azure Digital Twins.
3. The backend detects anomalies and works out the downstream impact on the line.
4. Agents in Azure AI Foundry retrieve SOP evidence through Azure AI Search.
5. Agents draft recommendations and work orders. They call tools (`/impact`, `/twins`, `/sop`, `/energy`, `/work-orders`, `/reports`) and do not answer from the prompt alone.
6. Critical work orders wait for a person to approve them.
7. Logic Apps sends approved work orders to the CMMS, Teams or email.
8. Dashboards report OEE, downtime, cost avoided and ROI.

Supporting services: Azure Key Vault for secrets, Azure Monitor and Application Insights for logs and metrics. Microsoft Defender for IoT and Sentinel are listed as an optional future phase.

### The six agents

The orchestrator in the design coordinates six agents: **Sensor, Digital Twin, Maintenance, Energy, Safety and Business Impact**. They use the backend's tools listed in step 5 and together produce the recommendations and work-order drafts.

### Guardrails

- **Strict RAG:** recommended actions must match a verified SOP manual.
- **Human in the loop:** critical decisions and work orders never run automatically; an expert reviews and approves them first.

## Evaluation (from the team's tests)

These tests were run by the team on 18 May 2026 for the pitch. The code and data for them are not in this repository.

### 1. Anomaly detection

Dataset: [UCI AI4I 2020 Predictive Maintenance](https://archive.ics.uci.edu/dataset/601/ai4i+2020+predictive+maintenance+dataset), 10,000 records, 339 of them failures (3.39%).

| Metric | Result | Target | |
|---|---:|---:|---|
| Accuracy | 98.56% | ≥ 85% | Pass |
| Recall | 89.09% | ≥ 85% | Pass |
| False alarm rate | 1.11% | ≤ 15% | Pass |
| Average detection latency | 4.49 ms (max 24.52 ms) | ≤ 5 s | Pass |
| **Precision** | **73.84%** | ≥ 80% | **Below target** |

|  | Predicted failure | Predicted normal |
|---|---:|---:|
| **Actual failure** | 302 (TP) | 37 (FN) |
| **Actual normal** | 107 (FP) | 9,554 (TN) |

The model catches most real failures, but about one alert in four is a false alarm. Cutting false positives is the main work before production. Accuracy is high mostly because 96.6% of the records are normal, so recall and precision are the numbers that matter here.

### 2. Agent recommendation (one case)

For Motor-A, with vibration at 3.45 mm/s RMS (threshold 2.5) and temperature at 78.6 °C (threshold 70), the agent rated the risk High with 95% confidence. It retrieved the matching procedure, SOP-MA-101 (AC motor general maintenance), and returned three actions from it: check bearing lubrication, check electrical connections, and clean the ventilation path. The result was then ready for an engineer to approve. This is one worked example, not a benchmark.

### Expected business impact

The pitch cites industry ranges for predictive maintenance: unplanned downtime down by up to 50% (Siemens 2024), OEE up 10–20% (Deloitte), and energy use down 7–15% (ResearchGate 2024). These are published figures, not results from this project.

## What this demo does

The app shows **Packaging Line 1** with three machines:

- **Motor-A:** critical scenario, with vibration, temperature and energy all rising
- **Conveyor-B:** warning, with rising energy use and an uneven load
- **Compressor-C:** normal and stable

Use **Run Demo Scenario** to trigger the Motor-A anomaly and **Reset Line** to go back to normal.

| Part | In this demo | In the target design |
|---|---|---|
| Telemetry | Generated in the browser: 5 minutes at 5-second steps, deterministic noise | IoT Hub and Fabric RTI |
| Anomaly detection | Rules: thresholds, a 12-point rolling average, z-scores against each machine's baseline | Sensor agent and tested model |
| Digital twin | Machine graph in the UI | Azure Digital Twins |
| Recommendation | Built from templates over a compact machine summary; no LLM call | Agents with Azure OpenAI and SOP retrieval |
| Work order | Mock work order with ID, priority, team and due time | Approval, then Logic Apps to the CMMS |

The risk rules:

- **High:** vibration above 7.5 mm/s **and** temperature above 85 °C
- **Medium:** vibration above 5.0 mm/s, temperature above 78 °C, energy above 16.2 kW or load above 84%
- **Low:** everything else

## Tech stack

| Layer | This demo | Target design |
|---|---|---|
| Front end | React 19, TypeScript, Vite, Tailwind CSS, Recharts, Lucide | React on Azure Static Web Apps |
| Back end | None on `main` (FastAPI on the backend branch) | FastAPI on Azure Container Apps |
| Data | Simulated in the browser | IoT Hub, Fabric RTI, Digital Twins, Cosmos DB, Blob Storage |
| AI | Rules and templates | Azure AI Foundry, Azure OpenAI, Azure AI Search |
| Integration | None | Logic Apps, Teams, email, CMMS |
| Operations | Vercel | Key Vault, Azure Monitor, Application Insights |

## Run it

```bash
npm install
npm run dev        # http://localhost:5173
npm run build      # type-check and production build
npm run preview
```

## Project structure

```text
src/
├── App.tsx                      Page layout and demo controls
├── components/                  Machine cards, telemetry chart, twin map, AI panel, work order, architecture strip
├── data/simulatedTelemetry.ts   Telemetry generator for the three machines
├── utils/anomalyDetection.ts    Risk rules, rolling averages, z-scores, machine summary, recommendation templates
└── types.ts
```

## Back end (on another branch)

The Azure back end and agent tools are on the [`Backend/AzureFullServices_2`](https://github.com/nathirad/smart-factory-TwinOpsAI-Demo/tree/Backend/AzureFullServices_2) branch:

| Folder | What it holds |
|---|---|
| `backend/` | FastAPI API with services for IoT Hub, Fabric KQL, Azure Digital Twins, Cosmos DB, Key Vault, Azure ML and Defender for IoT, plus tests |
| `backend/foundry/` | OpenAPI definition of the tools the Foundry agents call (Fabric telemetry and anomalies, twin dependencies, analyze, reports, work orders) |
| `backend/foundry_docs/`, `backend/mock-data/` | Grounding documents for the agents: the Motor-A scenario, ROI assumptions, the work-order policy and SOP-MA-101 to 103 |
| `azureml/anomaly/` | Azure ML managed online endpoint for anomaly scoring (an MVP threshold model) |
| `models/adt/` | Azure Digital Twins models for factory, production line and machine |
| `packages/device-simulator/` | Telemetry device simulator |

To run the API from that branch:

```bash
git switch Backend/AzureFullServices_2
cd backend && pip install -r requirements.txt
uvicorn main:app --reload --port 8000   # docs at http://localhost:8000/docs
```

## Roadmap (from the pitch)

1. **Production pipeline:** move from public test data to an Azure ML endpoint and stream live telemetry through IoT Hub.
2. **Per-factory calibration:** ground the agents in each customer's SOPs and machines, and reduce false positives.
3. **Closed-loop dispatch:** let low-risk actions run automatically when confidence is high, and keep human approval for critical cases.
