Data Analysis using AI Agent

An AI-powered Data Analysis Agent built using " n8n and Google Gemini " that allows users to interact with spreadsheet data through natural language.

The agent retrieves data from Google Sheets, answers user questions, generates useful insights, and sends analysis reports through Gmail.

Features

- AI-Powered Data Analysis: Ask questions about spreadsheet data using natural language.
- Google Sheets Integration: Automatically retrieves the latest spreadsheet data for analysis.
-Intelligent Conversations: Uses conversation memory to maintain context across interactions.
- Automated Email Reports: Sends analysis, summaries, counts, and insights through Gmail.
- HTML Email Formatting: Generates structured and professional email reports.

Technologies Used

- n8n – Workflow Automation
- Google Gemini 3.1 Flash Lite – AI Language Model
- Google Sheets – Data Source
- Gmail – Email Integration
- Simple Memory – Conversation Memory

Workflow Architecture

1. Chat Trigger: Receives messages from users.
2. AI Agent: Understands user queries and coordinates the available tools.
3. Google Gemini: Processes requests and generates responses.
4. Google Sheets (getData): Retrieves spreadsheet records.
5. Simple Memory: Maintains conversation context.
6. Gmail: Sends formatted analysis reports when requested.

How It Works

1. User starts a conversation with the AI Data Analyst.
2. User asks questions about spreadsheet data.
3. The AI Agent retrieves the latest data from Google Sheets when required.
4. Gemini processes the request and generates an answer.
5. If the user requests an email report, the agent prepares an HTML email and sends it through Gmail.

Project Screenshots

1. Workflow Architecture
![Workflow Architecture](screenshots/01-workflow-architecture.png)

2. Chat Interaction and Analysis
![Chat Interaction and Analysis](screenshots/02-chat-interaction-analysis.png)

3. Email Summary Request
![Email Summary Request](screenshots/03-email-summary-request.png)

4. Email Output
![Email Output](screenshots/04-email-output.png)

How to Import the Workflow

1. Download 'Data Analysis using AI agent.json'.
2. Open your n8n instance.
3. Create a new workflow.
4. Select Import from File.
5. Choose the downloaded JSON file.
6. Configure your own Google Gemini, Google Sheets, and Gmail credentials.
7. Update the spreadsheet and email configuration.
8. Activate and test the workflow.

Project Files

- 'Data Analysis using AI agent.json' – Exported n8n workflow.
- 'screenshots/' – Screenshots demonstrating the workflow and its outputs.

Security Note

This repository does not contain the actual API keys or OAuth credential secrets. Users must configure their own credentials in n8n.

Author
Sujal Lohote
