🤖 AI-Powered Support Ticket Triage & Resolution System
An enterprise-grade automation pipeline built using n8n that transforms unstructured customer feedback into actionable, structured business data. This system utilizes Large Language Models (LLMs) to automate ticket classification, routing, and instant resolution.

🚀 The Problem
Customer support teams are often overwhelmed by "triage debt"—the time spent reading, categorizing, and assigning tickets. Manual triage is slow, prone to human error, and delays response times for critical, high-impact issues.

🛠️ The Solution
This workflow automates the entire lifecycle of a support ticket:

Data Ingestion: Captures raw input from webhooks/forms.

Enterprise Enrichment: Automatically generates unique Ticket IDs and ISO Timestamps for audit compliance.

Intelligent Classification: Uses GPT-4o to analyze sentiment, determine urgency (High/Medium/Low), and categorize the issue (Technical/Billing/Account).

Database Synchronization: Logs all enriched data and AI metadata into Google Sheets for real-time analytics.

Smart Routing:

High Urgency: Triggers an immediate escalation alert to the Technical Engineering team.

Standard Urgency: Sends an Instant AI-Generated Fix to the user, achieving zero-minute response times.

🏗️ Technical Architecture
Orchestration: n8n (Low-Code Workflow Engine)

AI/LLM: OpenAI API (GPT-4o-mini)

Database: Google Sheets API

Communications: Gmail API (SMTP/OAuth2)

Logic: JavaScript-based expressions for dynamic routing

📊 Key Features
Sentiment Awareness: Detects frustrated users to prioritize their tickets in the queue.

Auto-Resolution: Provides instant troubleshooting steps to the user based on their specific problem description.

Structured Pipeline: Moves from unstructured text to a clean, queryable database format.

📖 How to Use
Import the AI-Support-Triage-System.json file into your n8n instance.

Connect your OpenAI, Google Sheets, and Gmail credentials.

Update the Google Sheet ID in the "Log to Google Sheets" node.

Activate the workflow and point your support form to the Webhook URL.

💡 Closing Note
This project was developed under intense competition constraints, demonstrating the ability to build and iterate on complex AI integrations and logic-based routing in real-time.
