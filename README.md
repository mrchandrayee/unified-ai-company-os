# Unified AI Company OS

A single responsive React + Vite demo that unifies the agent-company concepts shown across the accessible uploaded videos:
- 137 AI agents enterprise map and department topology
- Cortex-style multi-agent intelligence and sales research workflow
- 36-agent e-commerce / marketing operations examples
- 53-agent AI CEO / CMO / CFO orchestration concept
- 48-agent company workspace and department navigation

## Run
```bash
npm install
npm run dev
```
Open the Vite URL (usually http://localhost:5173).

## Build
```bash
npm run build
npm run preview
```

## Main experience
- Overview dashboard and company metrics
- Catalogue size selector: 36, 47, 48, 53, 128, 137 agents
- 12 department directory with search and filters
- Visual agent topology and department navigation
- Individual agent detail view: purpose, functions, workflow steps, triggers, inputs, outputs, tools, safety gates, sample performance
- Sample cross-department workflows
- Activity/task feed and human approval queue
- Responsive desktop/tablet/mobile layouts

## Important accuracy note
This is a screen-based reconstruction and unified demo, not original source-code extraction. One of the six upload paths was not available for inspection; the other five were reviewed. Agent names and workflows that were not clearly legible in the source videos are modeled as illustrative demo entries. The catalogue-size selector controls the visible catalogue slice; it does not claim that all counts/names were legible in the source videos. Agent runs, task activity, metrics, approvals and integrations are local demo state only. No real AI model, Claude, CRM, email, payment, social media, e-commerce or external service is connected.

## Before production
Connect authenticated backend services and model providers, define real per-agent tools and permissions, add persistent storage, audit logs, queue/retry handling, observability, rate limits, human approval policies, and integration secrets management.
