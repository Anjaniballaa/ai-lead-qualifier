# 🤖 AI Lead Qualifier
### *Where AI meets CRM — turning raw bios into revenue signals.*

[![Salesforce](https://img.shields.io/badge/Platform-Salesforce-00A1E0?style=for-the-badge&logo=salesforce)](https://salesforce.com)
[![Groq](https://img.shields.io/badge/AI-Groq%20LLaMA3-F54F29?style=for-the-badge)](https://groq.com)
[![Apex](https://img.shields.io/badge/Backend-Apex-blue?style=for-the-badge)](https://developer.salesforce.com)

---

> *Built to understand how enterprise CRM systems work under the hood —*
> *this project was my deep dive into Salesforce development, Apex, LWC,*
> *and integrating external AI into a real-world business workflow.*

---

## ✨ What is this?

An AI-powered lead qualification system built on **Salesforce** using **Apex** and **Lightning Web Components**. It analyzes prospect bios — like LinkedIn summaries — and automatically scores, classifies, and creates follow-up actions inside Salesforce CRM.

---

## 🧠 What I Learned

This project was my entry point into the **Salesforce ecosystem**. Through building it, I understood:

- How **Apex** works as a server-side language inside Salesforce
- Building UI with **Lightning Web Components (LWC)**
- Creating and linking **custom Salesforce objects**
- Calling **external REST APIs** from within Salesforce
- Handling **CRM data flows** — leads, tasks, records, history
- Real-world **AI + CRM integration** patterns

---

## 🚀 Features

- 🎯 **AI Lead Scoring** — Groq LLaMA3 analyzes prospect bios
- 👔 **Seniority Detection** — C-Suite, VP, Manager, Technical, IC
- 💰 **Budget Estimation** — High, Medium, Low, Unknown
- 🔥 **Lead Classification** — Hot, Warm, Cold (fit score 0–100)
- 📋 **Auto Task Creation** — Follow-up tasks created automatically
- 📁 **Score History** — All scores stored via custom `Lead_Score__c` object
- 🔁 **Fallback Engine** — Rule-based scoring if AI API fails
- 📱 **Mobile Friendly** — Accessible via Salesforce Lightning on mobile

---

## ⚙️ How It Works

```
User inputs prospect bio
        ↓
Enrichment via Hunter.io (company details)
        ↓
Bio sent to Groq AI (LLaMA3)
        ↓
AI returns: score, seniority, budget, signals
        ↓
Salesforce updated: Lead record + Task + Score History
```

---

## 🛠️ Tech Stack

| Layer | Technology |
|-------|------------|
| Frontend | Lightning Web Components (LWC) |
| Backend | Apex (Salesforce) |
| AI | Groq API (LLaMA3) |
| Enrichment | Hunter.io |
| Data | Salesforce Objects |

---

## 💡 Example

**Input:**
```
CTO at a fintech startup. Evaluating AI tools to automate operations.
Managing a team of 50+ engineers with allocated budget for digital transformation.
```

**Output:**
```
Score     →  Hot 🔥
Fit Score →  90 / 100
Seniority →  C-Suite
Budget    →  High
Signals   →  Active buying intent · Budget allocated · Leadership role
```

---

## 🗂️ Data Model

```
Lead (Standard Object)     ←  Updated with AI score & summary
Lead_Score__c (Custom)     ←  Stores full scoring history
Task (Standard Object)     ←  Auto-created for follow-up
```

---

<div align="center">

*A project that taught me that AI is only as powerful as the system it's wired into.*

</div>