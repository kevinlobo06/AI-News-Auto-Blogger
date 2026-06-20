# 📰 AI News Auto Blogger

## 🎯 Project Description

AI News Auto Blogger is an automation workflow built with **n8n** that fetches the latest cybersecurity and AI news from an RSS feed, generates a professional blog article using the **Groq LLM API**, and automatically sends the formatted content via **Gmail**.

The project demonstrates how low-code automation and large language models can be combined to create an end-to-end content generation pipeline with minimal manual effort.

---

## 🚀 Features

* Fetches the latest news from an RSS feed.
* Parses XML feed data into structured fields.
* Extracts article title and description automatically.
* Uses the Groq LLM API to generate a professional blog article.
* Produces sections such as:

  * Introduction
  * Explanation
  * Key Insights
  * Conclusion
  * SEO Summary
* Sends the generated article automatically via Gmail.
* Easy to customize for different news sources or prompts.

---

## 🛠️ Technologies Used

* **n8n** – Workflow automation platform
* **Groq API** – LLM-powered content generation
* **Gmail API (OAuth2)** – Automated email delivery
* **RSS Feed** – News source ingestion
* **HTTP Request Node** – API communication
* **XML Node** – RSS parsing
* **Set Node** – Data extraction and transformation

---

## ⚙️ Workflow Overview

1. Manual Trigger starts the workflow.
2. Fetches the latest news from the RSS feed.
3. Parses the XML response.
4. Extracts the article title and description.
5. Sends the content to the Groq API for blog generation.
6. Receives the generated article.
7. Emails the final blog to the configured recipient using Gmail.

---

## 📷 Screenshots

Add your project screenshots inside a `screenshots/` folder and reference them here.

Example:

* `screenshots/workflow.png` – n8n workflow
* `screenshots/email-output.png` – Sample generated email

---

## 🔧 Setup Instructions

1. Clone this repository.
2. Import `workflows/workflow.json` into n8n.
3. Create your own Groq API key.
4. Configure the HTTP Request node with your API key.
5. Set up Gmail OAuth2 credentials in n8n.
6. Update the recipient email address if needed.
7. Execute the workflow or attach a schedule trigger for automatic execution.

---

## 🔒 Security Note

This repository **does not include any real secrets or credentials**.

Before running the workflow, configure your own:

* Groq API Key
* Gmail OAuth2 Client ID
* Gmail OAuth2 Client Secret
* Gmail account credentials

Never commit real API keys, OAuth tokens, or secrets to a public repository.

---

## 📈 Future Improvements

* Add a Schedule Trigger for daily automation.
* Publish generated articles directly to a blog or CMS.
* Save generated content to Google Sheets or a database.
* Support multiple news sources.
* Add AI-generated images for articles.
* Send HTML newsletter-style emails.

---


