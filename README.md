# EarningWhispers Intelligence Pipeline — Local Demo

This repository contains a **local-only prototype** of an EarningWhispers-style earnings intelligence system.

It simulates the full workflow of an AI-powered pipeline:

- Trae-style HTML dashboard
- User inputs: ticker, range, depth, tone, analyst notes
- Simulated EarningWhispers-style data (whisper EPS, street EPS, sentiment, risk)
- A **Master LLM Prompt** generator
- A structured **earnings intelligence report**:
  - Executive summary
  - Earnings setup
  - Sentiment & positioning
  - Scenario analysis (bull / base / bear)
  - Risk & volatility profile
  - Final takeaway
- One-click:
  - Copy Reddit-ready text
  - Download report as `.txt`

> This version runs **entirely in the browser** – no external APIs, no backend, no keys.

---

## How to run

1. Clone the repo:
   ```bash
   git clone https://github.com/juggernautscales-DEV/earningwhispers-intelligence-pipeline-local.git
   cd earningwhispers-intelligence-pipeline-local
