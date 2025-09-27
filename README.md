# 🛠️ Contact Form Automation Workflow (n8n)

This workflow automates a **Contact Form → Google Sheets → Gmail → Slack** process using [n8n](https://n8n.io).  
It’s designed to capture customer inquiries, store them, send an automatic email reply, and notify your support team.

---

## 🚀 Features
- 📩 **Collect form submissions** (name, email, phone, product, message)  
- 📊 **Save data into Google Sheets** for record-keeping  
- ✉️ **Send auto-reply via Gmail** to acknowledge the customer  
- 🔔 **Send Slack notification** to support team with customer details  

---

## 🔄 Workflow Overview
1. **Webhook (Trigger)**  
   Receives data from the website contact form.  

2. **Google Sheets (Append Row)**  
   Saves all customer data in a structured spreadsheet.  

3. **Gmail (Send Reply)**  
   Automatically replies to the customer with a thank-you message.  

4. **Slack (Notify Team)**  
   Posts a nicely formatted message to a support channel.  

---

## 📂 Files Included
- `n8n-customer-support.json` → The sanitized n8n workflow export (safe for public sharing).  
  - All sensitive IDs/tokens are replaced with placeholders.  
  - Replace placeholders with your own credentials before running.  

---

## 🔐 Security Notes
- This example uses **placeholders** instead of real credentials:
  - `<WEBHOOK_ID>` → Replace with your actual n8n webhook ID.  
  - `<GOOGLE_SHEET_ID>` → Replace with your Google Sheet ID.  
  - `<SLACK_CHANNEL_ID>` → Replace with your Slack channel ID.  
  - `<CREDENTIAL_ID>` → Replace with your OAuth2 credential IDs in n8n.  
- Always keep your real credentials **private** and **never share them publicly**.  
- Ensure your Google Sheet permissions are locked to your account/team only.  

---

## ⚙️ Setup Instructions
1. Import the `n8n-customer-support.json` file into your **n8n instance**.  
2. Update all placeholders with your real values:
   - Google Sheets ID  
   - Slack Channel ID  
   - OAuth2 credentials for Gmail & Slack  
3. Connect your website’s contact form to the **n8n webhook URL**.  
4. Deploy the workflow.  

---

## 🧪 Example Use Case
- Customer submits a contact form on your website.  
- Workflow triggers → data is logged in **Google Sheets**, customer gets an **auto-reply email**, and your **support team is notified in Slack**.  

---

## 📖 Documentation & Resources
To make this workflow reusable and easy to integrate, here are some helpful resources:

### 📘 Setup Guide
- Import the workflow JSON into n8n.  
- Connect Google Sheets with OAuth credentials.  
- Authorize Gmail for sending customer confirmation emails.  
- Configure Slack API credentials and invite the bot to the desired channel.  

### 🔑 Integration Notes
- Google Sheets and Gmail require **OAuth 2.0 authentication**.  
- Slack integration needs a custom Slack app with scopes:
  - `chat:write`  
  - `users:read`  
  - `channels:join`  
- Store all credentials securely in **n8n’s Credentials Manager** (never hardcode them).  

### 🌐 Resource Links
- [n8n Documentation](https://docs.n8n.io/)  
- [Google Sheets API Quickstart](https://developers.google.com/sheets/api/quickstart/js)  
- [Gmail API Quickstart](https://developers.google.com/gmail/api/quickstart/js)  
- [Slack API Documentation](https://api.slack.com/start)  

---

## 📸 Case Study and Demo
[Detailed Case Study](https://zisanurhaque.vercel.app/case_studies/n8n-customer-support)

---

## 📜 License
This project is for **educational and portfolio purposes**.  
You are free to use, modify, and adapt it for your own projects.  

---
