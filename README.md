# 📧 AI Email Summarizer using n8n & Google Gemini

An AI-powered email automation workflow built with **n8n**, **Gmail**, and **Google Gemini** that analyzes emails and converts unstructured email content into concise, structured, and actionable information.

The workflow retrieves emails from Gmail, aggregates relevant email details, sends them to Gemini for analysis, and generates structured JSON containing summaries, action items, responsible people, deadlines, and priority levels.

## ✨ Features

* 📩 Retrieve multiple emails from Gmail
* 🤖 Analyze emails using Google Gemini
* 📝 Generate concise email summaries
* 🎯 Extract actionable tasks from emails
* 👤 Identify the responsible person
* ⏰ Extract deadlines when available
* 🚨 Classify actions by priority
* 📦 Return structured JSON output
* 🔄 Built as a modular n8n workflow
* 🔐 Uses n8n credential management for API authentication

## 🛠️ Tech Stack

* **n8n** — Workflow automation and orchestration
* **Gmail** — Email retrieval
* **Google Gemini** — AI-powered email analysis
* **JSON** — Structured input/output format
* **n8n Aggregate Node** — Combines email data before AI processing

## 📂 Project Structure

```text
n8n-ai-email-summariser/
│
├── workflows/
│   └── n8n-ai-email-summariser.json
│
├── README.md
└── .gitignore
```

## 🔄 Workflow Overview

```text
Manual Trigger
      ↓
Gmail - Get Emails
      ↓
Aggregate Email Data
      ↓
Google Gemini
      ↓
Structured JSON Output
```

### Workflow Steps

#### 1. Manual Trigger

The workflow currently starts with n8n's **Manual Trigger** node.

This is useful during development and testing because the workflow can be executed whenever required.

For a production implementation, this can be replaced with a scheduled trigger or an event-based Gmail trigger.

#### 2. Gmail - Get Many Messages

The Gmail node retrieves up to **5 email messages**.

The workflow currently collects the following information:

* Email ID
* Email snippet
* Sender
* Recipient
* Subject

The limit of five emails is used for the current prototype to control the amount of information sent to the LLM.

#### 3. Aggregate Email Data

The **Aggregate** node combines the information from multiple Gmail messages into a single dataset.

This allows the workflow to provide multiple emails to Gemini together rather than processing every email independently.

#### 4. Google Gemini

The aggregated email data is passed to **Google Gemini** for analysis.

The AI is instructed to identify:

* Important points
* Action items
* Responsible person
* Deadline
* Priority

The workflow requests the model to return the result as structured JSON.

### Example Output

```json
{
  "summary_of_emails": [
    "The client requested an update on the project.",
    "The team needs to submit the revised proposal."
  ],
  "actions": [
    {
      "name": "Project Team",
      "action": "Submit the revised proposal",
      "deadline": "Friday",
      "priority": "High"
    }
  ]
}
```

## 🧠 Why Structured JSON?

Instead of generating only a natural-language summary, the workflow produces structured JSON.

This makes the AI output easier to use in downstream automation.

For example:

```text
Gemini JSON
     ↓
Priority Check
     ↓
 ┌───────────────┐
 │               │
High           Medium/Low
 │               │
 ↓               ↓
Slack Alert    Create Task
```

The structured output could also be connected to:

* Slack
* Microsoft Teams
* Google Calendar
* Notion
* Task management systems
* Databases
* CRM platforms

## 🔐 Security

No API keys or passwords should be stored directly inside the workflow or repository.

The workflow uses **n8n's credential management** for Gmail and Google Gemini authentication.

Before publishing an exported n8n workflow to GitHub, make sure credentials and sensitive metadata have been removed or sanitized.

## 🚀 Getting Started

### Prerequisites

* n8n installed locally or access to n8n Cloud
* A Gmail account
* Google Gemini API access
* Appropriate Gmail and Gemini credentials configured in n8n

### Setup

1. Clone this repository.

```bash
git clone <repository-url>
```

2. Open your n8n instance.

3. Import the workflow JSON from:

```text
workflows/n8n-ai-email-summariser.json
```

4. Configure your Gmail credentials.

5. Configure your Google Gemini credentials.

6. Open the workflow and verify the connected credentials.

7. Execute the workflow using the Manual Trigger.

## ⚙️ Current Limitations

This project is currently a prototype. Some improvements are planned for a production-ready implementation.

### Current limitations include:

* The workflow uses a manual trigger.
* Only five emails are retrieved per execution.
* The workflow currently uses Gmail snippets rather than processing complete email bodies.
* There is no persistent database for storing processed email IDs.
* Duplicate email processing is not currently prevented.
* Dedicated error handling and retry mechanisms can be added.
* The generated output is not currently sent to a downstream application automatically.

## 🔮 Future Improvements

### Automation

* Add automatic Gmail triggers
* Process unread or recently received emails
* Add scheduled email summarization
* Automatically send summaries to Slack or Teams

### AI Improvements

* Process complete email bodies
* Improve prompt reliability
* Add output validation
* Add hallucination checks
* Support different LLM providers

### Productivity Automation

* Automatically create tasks from action items
* Add deadlines to Google Calendar
* Send alerts for high-priority emails
* Store summaries in Notion or Google Docs

### Scalability

* Process emails in batches
* Add persistent storage
* Prevent duplicate processing
* Add retry and error-handling workflows
* Add monitoring and execution logging

## 💡 Possible Production Architecture

A more advanced version could look like:

```text
New Email
    ↓
Gmail Trigger
    ↓
Filter Relevant Emails
    ↓
Extract Email Content
    ↓
Gemini
    ↓
Validate Structured JSON
    ↓
Priority / Action Routing
    ↓
┌──────────┬───────────┬──────────────┐
↓          ↓           ↓
Slack     Task       Calendar
Alert     System     Event
```

This would transform the project from a simple email summarizer into an **AI-powered business email automation system**.

## 📌 Key Learning Outcomes

Through this project, I explored:

* Workflow automation using n8n
* Gmail integration
* LLM integration with Google Gemini
* Prompt design
* JSON-based structured outputs
* Data aggregation
* AI-powered information extraction
* Designing workflows for downstream automation
* API credential management

## 📄 License

This project is licensed under the **MIT License**.
