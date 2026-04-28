# 🤖 AI Agency Client Onboarding Automation

## 📌 Overview

This project automates the client onboarding process for an AI/Automation agency using **n8n**, **OpenAI**, and **ClickUp**.

It transforms a client’s project brief into a fully structured project workspace with actionable tasks.

---

## 🚀 Features

* 📥 Client onboarding form with file upload (PDF/DOCX)
* 📄 Automatic extraction of project brief content
* 🧠 AI-powered task generation using GPT
* 📁 Automatic ClickUp folder & list creation
* ✅ Task breakdown with priorities, due dates, and tags
* 📧 Automated client notification via email

---

## ⚙️ Tech Stack

* **Automation**: n8n
* **AI**: OpenAI (GPT-4o Mini)
* **Project Management**: ClickUp API
* **Optional**: Notion API, Gmail API

---

## 🔄 Workflow Architecture

1. Client submits onboarding form
2. File (project brief) is uploaded
3. Text is extracted from PDF
4. AI analyzes and generates tasks
5. ClickUp workspace is created:

   * Folder
   * List
   * Tasks
6. Client receives confirmation email

---

## 🧠 AI Task Generation

The system uses structured prompting to generate:

* Task titles
* Descriptions
* Due dates
* Priorities
* Tags

Ensuring tasks are:

* Actionable
* Well-structured
* Aligned with project lifecycle

---

## 📸 Screenshots

### Workflow Overview

![Workflow](screenshots/workflow-overview.png)

### Onboarding Form

![Form](screenshots/form.png)

### ClickUp Output

![ClickUp](screenshots/clickup-output.png)

---

## 🛠️ Setup Instructions

1. Import the workflow JSON into n8n
2. Configure credentials:

   * OpenAI API
   * ClickUp OAuth2
   * Gmail (optional)
3. Update:

   * Workspace ID
   * Space ID
4. Activate the workflow

---

## 💡 Use Cases

* AI agencies
* Freelancers handling multiple clients
* SaaS onboarding automation
* Project management automation

---

## 📈 Future Improvements

* Slack integration
* Notion workspace sync
* Client dashboard
* Multi-language support

---

## 👤 Author

**Hanab**
