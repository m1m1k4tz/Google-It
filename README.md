# 🤖 Helium Codebase Issue Bot

An automated, codebase-aware support bot for GitHub Issues powered by **Gemini Helium** and **Repomix**. 

When triggered by a label, this GitHub Action packs your repository's source code into a single LLM-ready context file, scans the issue for prompt injections, and posts an accurate, code-referenced answer—or automatically escalates to a human maintainer when it gets stuck.

## ✨ Features
* **Full Codebase Context:** Uses Repomix to give Gemini Helium visibility into your actual source code and documentation.
* **Two-Layer Prompt Security:** Screens incoming issues locally with Meta's `Llama-Prompt-Guard-2-22M` and isolates user text inside XML sandboxes.
* **Smart Human Escalation:** Automatically applies a `needs-human` label and fires a Slack alert when an issue requires human intervention or triggers a security check.
* **Zero-Server Architecture:** Runs completely inside GitHub Actions on a label trigger (`ask-helium`).

## 📂 Repository Structure
Place the generated files into the following paths in your repository:
* `.github/workflows/helium-issue-bot.yml` — The GitHub Actions workflow definition.
* `.github/scripts/helium_bot.py` — The Python script handling Prompt Guard checks, Gemini Helium API calls, and Slack/GitHub escalations.
* `README.md` — Project overview and documentation.

## 🚀 Quick Setup
1. **Accept the Prompt Guard License:** Log into Hugging Face, visit `meta-llama/Llama-Prompt-Guard-2-22M`, accept the terms, and generate a read-only access token.
2. **Add Repository Secrets (`Settings > Secrets and variables > Actions`):**
   * `GEMINI_API_KEY` — Your Google AI Studio API key.
   * `HF_TOKEN` — Your Hugging Face read-only token.
   * `SLACK_WEBHOOK_URL` — *(Optional)* Incoming webhook URL for human escalation alerts.
3. **Create GitHub Labels (`Issues > Labels`):**
   * `ask-helium` — Apply this label to any issue to trigger the bot.
   * `needs-human` — Applied automatically when the bot escalates an issue.
