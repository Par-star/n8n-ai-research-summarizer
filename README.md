
# 🤖 AI Research Paper Summarizer using n8n & Gemini

An AI-powered workflow built with **n8n** and **Google Gemini** that automatically summarizes research papers, extracts key insights, generates interview questions, and explains complex concepts in simple language.

## ✨ Features

* 📄 Upload or process research papers
* 🧠 Generate concise AI-powered summaries
* 🔍 Extract key findings and important points
* 🎯 Create interview questions based on the paper
* 👶 Generate beginner-friendly explanations
* ⚡ Fully automated using n8n workflows
* 🤖 Powered by Google Gemini

## 🛠️ Tech Stack

* n8n
* Google Gemini API
* HTTP Request Node
* AI Agent / LLM Nodes
* JSON Workflow

## 📂 Project Structure

```
workflows/
└── ai-research-paper-summarizer.json

README.md
.gitignore
```

## 🚀 Getting Started

### Prerequisites

* n8n installed (Docker, Desktop, or Cloud)
* Google Gemini API Key

### Setup

1. Clone the repository.
2. Import the workflow JSON into n8n.
3. Create your Gemini API credentials.
4. Connect the required nodes.
5. Run the workflow.

## 📌 Workflow Overview

Research Paper → Extract Text → Gemini AI → Summary → Key Insights → Interview Questions → Beginner Explanation

## 📷 Workflow Screenshot

Add a screenshot of your n8n workflow here.

## 🔒 Security

This repository does **not** include API keys, credentials, or secrets. Configure your own credentials inside n8n before running the workflow.

## 🌟 Future Improvements

* Support multiple PDF uploads
* Save outputs to Notion or Google Docs
* Generate LinkedIn post summaries
* Create presentation slides automatically
* Support multiple LLM providers (OpenAI, Claude, Gemini)

## 🤝 Contributing

Contributions, issues, and feature requests are welcome.

## 📄 License

This project is licensed under the MIT License.
