# Thrift-demand-scrapper
An advanced, autonomous, production-ready **n8n workflow** that completely automates your social media pipeline.


# 🤖 Multi-Platform AI Content  Extractor Agent (Pinterest, Instagram, TikTok)

An advanced, autonomous, production-ready **n8n workflow** that completely automates your social media pipeline. Triggered by a schedule, this agent simultaneously pulls data from Pinterest, Instagram, and TikTok, merges the payload, handles contextual reasoning via an **AI Agent powered by Google Gemini**, executes custom JavaScript transformations, and logs execution analytics records natively on air table.It gives analysis to thrift store owner about which clothes have high demand in the market.

---

## ⚡ The Architecture

<img width="1004" height="483" alt="image" src="https://github.com/user-attachments/assets/7779a51c-6e9a-44f6-9699-cb1a37b2656f" />


This orchestration pattern solves a major engineering bottleneck: **cross-platform contextual data consolidation without API rate-limit bottlenecks**.

1. **Schedule Trigger**: Operates on a regular cron interval to pull target parameters.
2. **Multi-Source Fetching**: Pulls parallel API data nodes from **Pinterest, Instagram, and TikTok**.
3. **Data Append & Merge**: Consolidates asymmetric JSON arrays into a unified schema matrix.
4. **Agentic Layer (Google Gemini)**: Houses short-term conversational memory to reason through data formatting, engagement predicting, or automated captions.
5. **Code Sanitization (JavaScript)**: A dedicated runtime script node that sanitizes the LLM's raw payload, preventing breaking downstream arrays.
6. **Database Record Creation**: Commits structured logging data downstream to your analytical target table.

---

## 🚀 Quick Start / Installation

### Prerequisites
* A running **n8n instance** (Self-hosted Docker or Cloud)
* Google Gemini API Credentials
* Access tokens/APIs for your target social profiles

### 3-Step Setup
1. **Download the JSON:** Clone this repository and open `workflow.json`.
2. **Import into n8n:** Click **Import from File** in your n8n canvas editor space.
3. **Link Your Credentials:** Configure the `Google Gemini Chat Model` node and the social POST targets with your respective OAuth / API keys.

---

## 🛠️ Tech Stack & Architecture Nodes
* **Automation Engine:** [n8n](https://n8n.io/) (Low-code node execution runtime)
* **Core LLM Reasoning:** Google Gemini (Agentic layer with short-term active memory)
* **Custom Processing:** JavaScript (ECMAScript execution wrapper)

---

## 🤝 Contributing & License
Contributions are completely welcome! Open an issue or submit a pull request if you want to optimize the payload sorting or add custom platform connectors. Distributed under the MIT License.
Use cod
