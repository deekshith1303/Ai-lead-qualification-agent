# Ai-lead-qualification-agent
An AI-powered lead qualification agent built using n8n, Google Gemini and Google Sheet
## Project Overview

The AI Lead Qualification Agent automates the process of evaluating incoming business leads. It analyzes customer requirements, estimated budgets and buying timelines to classify leads into Hot, Warm and Cold categories.

The system uses an AI Agent powered by Google Gemini to generate qualification insights and recommended follow-up actions, then stores the structured results in Google Sheets.

## Key Features

- Automated lead collection through an n8n Form Trigger.
- AI-powered lead qualification using Google Gemini.
- Classification into Hot, Warm and Cold categories.
- Automated reasoning and recommended follow-up actions.
- JavaScript-based output processing.
- Automatic storage of qualified leads in Google Sheets.

## Workflow Architecture

1. Form Trigger – Collects customer information and requirements.
2. AI Agent – Analyzes the submitted lead information.
3. Google Gemini Chat Model – Powers the AI Agent's reasoning.
4. JavaScript Code Node – Processes the AI-generated output.
5. Google Sheets – Stores the qualification results.

## Technologies Used

- n8n – Workflow automation and AI agent orchestration.
- Google Gemini – Large Language Model.
- JavaScript – Output processing.
- Google Sheets – Lead data storage.
- JSON – Workflow configuration and data exchange.

## Lead Classification

| Category | Description |
|---|---|
| Hot | High-potential leads requiring immediate follow-up. |
| Warm | Potential customers requiring further engagement. |
| Cold | Leads with lower immediate conversion potential. |

## Project Structure

- `ai-lead-qualification-agent.json` – Exported n8n workflow.
- `screenshots/` – Workflow and execution screenshots.
- `README.md` – Project documentation.

## How to Use

1. Import the JSON workflow into your n8n instance.
2. Configure your Google Gemini credentials.
3. Connect your Google Sheets account.
4. Configure the required form and spreadsheet fields.
5. Activate the workflow and submit a test lead.
6. Review the AI-generated qualification results in Google Sheets.

## Learning Outcomes

- Understanding AI Agent workflow orchestration.
- Integrating LLMs into business automation.
- Designing prompt-driven lead qualification systems.
- Processing structured AI-generated responses.
- Integrating external services using n8n.

## Author

Developed as a hands-on project to explore Agentic AI, Generative AI and intelligent business process automation.
