# Autonomous Content Engine (n8n + AI)

![Status](https://img.shields.io/badge/Production-Live-success)
![n8n](https://img.shields.io/badge/n8n-Workflow_Automation-orange)
![Claude](https://img.shields.io/badge/AI-Claude_3.5_Sonnet-purple)

A scalable, self-healing content publishing pipeline that transforms YouTube video transcripts into high-quality technical articles.

> 🚀 **Live Deployment:** This engine currently powers 100% of the content on [Geektak.com](https://geektak.com).

## 🧩 The Core Logic

*The main processing agent that chains Apify, Claude 3.5, and Flux 1.1 Pro to generate content.*

![Main Processor Workflow](./assets/process.jpg)

## 🏗️ System Architecture

Unlike simple "trigger-action" automations, this system uses a robust **Feeder-Worker** pattern backed by a persistent database queue.

```mermaid
graph TD
    subgraph "Feeder Workflow"
    T1(Schedule Trigger) --> Channels[Fetch Channels]
    Channels --> Dedup{New Video?}
    Dedup -- Yes --> DB[(Database Queue)]
    Dedup -- No --> Stop1[Stop]
    end

    subgraph "Worker Workflow"
    T2(Cron Trigger) --> CheckQ{Queue > 0?}
    CheckQ -- Yes --> Fetch[Fetch Item]
    Fetch --> Processor[[Trigger Processor]]
    Processor --> UpdateDB[Update Status: DONE]
    CheckQ -- No --> Sleep[Sleep]
    end

    subgraph "Processor Workflow"
    Processor --> Trans[Apify Transcript]
    Trans --> AI[Claude 3.5 Writing]
    Trans --> Img[Flux 1.1 Image]
    AI --> Merge(Merge Content)
    Img --> Merge
    Merge --> WP[WordPress Post]
    end
```

### 1. The Feeder (Harvesting) 📡
* **File:** `feeder.json`
* Runs on a schedule (every 6 hours).
* Monitors a configured list of YouTube channels.
* Performs deduplication against the history database.
* **Action:** Pushes new video IDs into an internal `queue` table with status `PENDING`.

### 2. The Worker (Processing) ⚙️
* **File:** `worker.json`
* Runs independently on a cron schedule (every 1 hour).
* Fetches the next single `PENDING` item from the queue.
* Locks the item to prevent double-processing.
* **Action:** Triggers the *Processor Workflow* and updates the queue status to `COMPLETED` or `ERROR`.

### 3. The Processor (Generation) 🧠
* **File:** `processor.json`
* **Extraction:** Uses **Apify** to fetch clean transcripts (bypassing YouTube API caption limits).
* **Intelligence:** Chains **Claude 3.5 Sonnet** (via OpenRouter) to analyze, summarize, and restructure the content into a blog format.
* **Visuals:** Generates context-aware thumbnails using **Flux 1.1 Pro** via Replicate.
* **Publishing:** Uploads media and HTML content to a Headless WordPress CMS via REST API.

## ⚡ Key Features

* **Anti-Hallucination Logic:** The AI is strictly bound to the transcript context.
* **Cost Optimization:** Checks transcript length and API availability before triggering expensive LLM calls.
* **Duplicate Protection:** Three-layer deduplication (Source ID, Database Record, WordPress Meta Query).
* **Style Transfer:** Dynamic prompt engineering adapts the tone to a specific editorial persona.

## 🛠️ Tech Stack

* **Orchestrator:** n8n (Self-Hosted)
* **Database:** n8n Internal Data Tables (or Postgres/Supabase)
* **AI Models:** Claude 3.5 Sonnet (Text), Flux 1.1 Pro (Image)
* **Integrations:** YouTube Data API, Apify, Replicate, WordPress

## 🚀 Usage

The workflow files provided are templates. To use them:

1.  **Import Workflows:** Import `feeder.json`, `worker.json`, and `processor.json` into your n8n instance.
2.  **Setup Data Table:** Create a table named `YouTube_Video_History` with columns: `VideoID`, `status`, `title`, `videoUrl`.
3.  **Configure Credentials:** Add your API keys for OpenRouter, Replicate, and WordPress.
4.  **Customize Prompts:** Edit the "Build Prompt" node in `processor.json` to match your writing style.

---
*Note: This repository contains the architectural logic. Specific channel lists and prompt personas have been replaced with placeholders.*
