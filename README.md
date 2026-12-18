
# 🌊 Agentic AI – Undersea ROV Mission Dispatch

![n8n](https://img.shields.io/badge/Automation-n8n-EA4B71)
![Gemini](https://img.shields.io/badge/AI-Google%20Gemini-4285F4)
![JavaScript](https://img.shields.io/badge/Language-JavaScript-F7DF1E)
![LangChain](https://img.shields.io/badge/Framework-LangChain-1C3C3C)
![Status](https://img.shields.io/badge/Status-Prototype-success)

## 📌 Project Overview

An intelligent multi-agent AI system designed to monitor
undersea fiber-optic cables, detect abnormal sensor readings,
analyze potential cable faults, and coordinate simulated
Remotely Operated Vehicle (ROV) inspection missions.

The system integrates specialized AI agents, rule-based
anomaly detection, ReAct-style planning, short-term memory,
and human-in-the-loop approval using n8n and Google Gemini AI.

## 🎯 Problem Statement

Submarine fiber-optic cables are critical infrastructure
for global internet connectivity. When a cable experiences
signal loss, underwater inspection missions require careful
evaluation of environmental conditions, equipment readiness,
and potential faults.

This project demonstrates how collaborative AI agents can
assist operators in analyzing sensor data and making
informed mission decisions.

## 🚀 Key Features

- Multi-agent AI collaboration
- Webhook-based sensor data ingestion
- Input validation and guardrails
- Rule-based anomaly detection
- Intelligent cable fault analysis
- ROV environmental safety assessment
- Mission readiness evaluation
- ReAct-style decision planning
- Calculator tool integration
- Short-term conversational memory
- Centralized agent orchestration
- Gmail-based human approval
- Conditional mission approval and rejection
- API testing using Hoppscotch

## 🏗️ System Architecture

```mermaid
flowchart TD
    A[Webhook] --> B[Input Guardrail]
    B --> C{Valid Sensor Data?}
    C -->|No| D[Stop and Error]
    C -->|Yes| E[Monitoring Agent]
    E --> F[Anomaly Detection]
    F --> G{Abnormal Readings?}
    G -->|Yes| H[Fault Detection Agent]
    G -->|No| I[Normal Sensor Report]
    H --> J[ROV Safety Agent]
    I --> J
    J --> K[Mission Analysis Agent]
    K --> L[ReAct Decision Planner]
    M[Simple Memory] -.-> L
    N[Calculator Tool] -.-> L
    L --> O[Orchestrator Agent]
    O --> P[Gmail Human Approval]
    P --> Q{Human Approval Check}
    Q -->|True| R[Mission Approved]
    Q -->|False| S[Mission Rejected]
```

## 🤖 Specialized AI Agents

| Agent | Responsibility |
|---|---|
| Monitoring Agent | Analyzes underwater sensor readings |
| Fault Detection Agent | Identifies potential cable faults |
| ROV Safety Agent | Evaluates environmental and equipment risks |
| Mission Analysis Agent | Assesses overall mission readiness |
| ReAct Decision Planner | Uses tools and memory to recommend actions |
| Orchestrator Agent | Consolidates agent findings into a mission report |

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| n8n | Workflow automation and orchestration |
| Google Gemini AI | Intelligent analysis and decision support |
| LangChain-based n8n nodes | AI agent integration |
| JavaScript | Input validation and anomaly detection |
| Simple Memory | Short-term mission context |
| Calculator | Numerical calculations |
| Gmail | Human-in-the-loop approval |
| Hoppscotch | API testing |
| JSON | Sensor data exchange |

## 📊 Workflow Statistics

- 25 total workflow nodes
- 6 specialized AI agents
- 6 Gemini Chat Models
- 3 conditional decision nodes
- 2 JavaScript processing nodes
- 1 memory component
- 1 calculator tool
- 1 human approval system

## 🌐 Sample API Request

Method: POST

Endpoint: /webhook-test/rov-mission

```json
{
  "mission_id": "ROV-001",
  "cable_km": 145,
  "depth": 1200,
  "pressure": 12.2,
  "signal_loss": 85,
  "temperature": 4,
  "ocean_current": 0.4,
  "rov_battery": 95
}
```

## ⚠️ Anomaly Detection Parameters

| Parameter | Simulated anomaly condition |
|---|---|
| Signal loss | Above 50% |
| Water pressure | Above 30 MPa |
| Ocean current | Above 1 m/s |
| ROV battery | Below 60% |
| Water temperature | Outside 0–30°C |
| Ocean depth | Above 2500 m |

These thresholds are illustrative and are not validated
engineering specifications.

## 👤 Human-in-the-Loop Approval

The orchestrator generates a consolidated mission report
and sends it to a human operator through Gmail.

The final decision depends on human approval and
predefined simulated operating limits.

The system does not directly control an ROV.

## 📥 Installation and Setup

1. Download ROV-Mission-Workflow.json.
2. Open your n8n dashboard.
3. Import the downloaded workflow.
4. Configure Google Gemini API credentials.
5. Configure Gmail OAuth credentials.
6. Set your approval recipient email.
7. Execute the workflow.
8. Send sensor data using Hoppscotch.
9. Review and approve or reject the mission through Gmail.
10. Inspect the final result in n8n executions.

## 🔐 Security

The published workflow excludes personal email addresses
and private credential references.

Users must configure their own credentials before execution.

## 📸 Project Screenshots

### Successful Workflow Execution
![Workflow Execution](screenshots/execution.png)

### AI Fault Detection
![Fault Detection](screenshots/fault-detection.png)

### Human-in-the-Loop Approval
![Human Approval](screenshots/human-approval.png)

### Mission Approved
![Mission Approved](screenshots/mission-approved.png)

## 🔮 Future Enhancements

- Native LangGraph StateGraph integration
- Real-time underwater sensor streaming
- Persistent mission memory
- Interactive mission monitoring dashboard
- Historical fault analysis
- Multi-ROV coordination
- Improved authentication and access control

## ⚠️ Disclaimer

This project is an educational simulation demonstrating
agentic AI and multi-agent workflow orchestration.

It is not intended for actual underwater equipment control
or safety-critical deployment decisions.

## 👨‍💻 Author

Darshan R
GitHub: https://github.com/Darshan-26-12
