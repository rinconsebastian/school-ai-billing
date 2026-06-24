# School AI Billing 🎓🤖

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Open Source Love](https://badges.frapsoft.com/os/v1/open-source.svg?v=103)](https://github.com/ellerbrock/open-source-badges/)

An open-source, omnichannel billing automation system designed specifically for educational institutions. **School AI Billing** streamlines the monthly tuition collection process by automatically generating invoices and using artificial intelligence to validate payment receipts sent by parents.

## 🚀 How it Works

Instead of manual accounting, this system leverages the **Gemini API** to act as a smart financial assistant:
1. **Invoice Generation:** Automatically generates monthly tuition statements for each student.
2. **Omnichannel Listening:** Connects to WhatsApp and Email accounts to monitor incoming messages from parents.
3. **AI Validation:** Reads and analyzes attached images or text (payment receipts) using Gemini.
4. **Automated Reconciliation:** Once a valid payment is detected and confirmed, it creates the payment record and marks the corresponding tuition as "Paid".

## ✨ Key Features

* **Monthly Tuition Generation:** Batch processing for student fee liquidations.
* **WhatsApp Integration:** Webhook listeners for incoming WhatsApp messages containing bank transfer screenshots or text.
* **Email Integration:** IMAP/Webhook monitoring for bank deposit confirmations.
* **Smart Detection (Gemini API):** Robust AI vision and text processing to extract payment dates, amounts, and reference numbers from various receipt formats.
* **Auto-Reconciliation:** Hands-free status updates from "Pending" to "Paid".

## 🛠️ Tech Stack

* **Backend:** .NET
* **Database:** SQL Server
* **AI:** Google Gemini API
* **Integrations:** WhatsApp Cloud API, ImapFlow

## 🤝 Contributing
Contributions, issues, and feature requests are welcome! We are building this to help schools reduce administrative overhead. Feel free to check the [issues page](link).
