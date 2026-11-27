# AetherOps AI — Enterprise GenAI & LLMOps FinOps Command Center

An interactive, single-page observability and FinOps dashboard for production LLM applications. Built to demonstrate how engineering, data, and product teams monitor AI unit economics, latency SLAs, evaluation quality, and guardrail safety across multi-provider model deployments.

## Live Demo

- **Hosted App:** `https://<your-username>.github.io/<your-repo-name>/`

## Key Capabilities

### 1. Executive Telemetry & KPIs
- **API Spend & Token Volume:** Tracks total spend (USD), inference request counts, and input vs. output token volume across `7D`, `30D`, and `90D` windows.
- **Latency SLAs:** Monitors P50, P95, and P99 Time-to-First-Token (TTFT) in milliseconds against an `800ms` production SLA target.
- **Quality & Caching:** Surfaces LLM-as-Judge eval pass rates, hallucination rates, and prompt prefix cache hit savings.
- **Global Filtering & Export:** Filter dynamically by environment (`All`, `Production`, `Staging`) and AI pipeline, toggle dark/light mode, or export filtered pipeline metrics to CSV.

### 2. Model FinOps & Routing Simulator
- **Production Model Registry:** Compares multi-provider unit economics (input/output rates per 1M tokens, cache hit rate, P95 TTFT, and eval scores) across **Gemini 3.8 Flash**, **Gemini 2.5 Pro**, **Gemini 3.1 Flash-Lite**, **GPT-6.2 Sol**, **GPT-6 Luna**, **Claude Sonnet 5.5**, and **Claude Haiku 5.5**.
- **Interactive What-If Simulator:** Adjust sliders for fast-tier traffic routing (`10%–95%`), target prompt cache hit rate (`0%–85%`), and monthly inference volume (`0.5M–10M` requests) to model projected monthly spend, savings, blended eval score, and blended latency in real time.

### 3. RAG Quality & Guardrail Alerts
- **Pipeline Health & SLA Matrix:** Searchable and sortable table covering `Customer Support RAG`, `Engineering Code Copilot`, `Executive Doc Summarizer`, and `Analytics SQL Agent`.
- **Anomaly & Guardrail Feed:** Filterable by severity (`Critical`, `Warning`, `Info`) with interactive acknowledge/reopen state tracking for latency spikes, hallucination drift, cache invalidations, and PII redactions.

## Tech Stack

- **Frontend:** HTML5, Vanilla JavaScript (in-memory state management)
- **Styling:** Tailwind CSS (`3.4.17`) + Inter typography
- **Visualizations:** Chart.js (`4.4.1`) — dual-axis bar/line trends, doughnut breakdowns, multi-percentile line charts, radar scorecards, and live simulation comparisons
- **Icons:** Lucide Icons (`0.460.0`)

## Running Locally

Because the dashboard is a self-contained static file with zero build dependencies:

1. Clone the repository:
   ```bash
   git clone [https://github.com/](https://github.com/)<your-username>/<your-repo-name>.git
   cd <your-repo-name>
   ```
2. Open `index.html` directly in any modern browser, or serve it with a local static server:
   ```bash
   python3 -m http.server 8080
   ```
