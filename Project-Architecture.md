# 🏗️ Project Architecture

This document describes how the **Focus Tracker** operates, from data persistence to the responsive user interface.

## 1. System Overview
The application is a **Serverless Web App** that uses a Client-Side Rendering (CSR) model. The browser handles all UI logic, while Firebase provides back-end services.

## 2. Technical Stack
* **Frontend:** HTML5, CSS3 (Vanilla), JavaScript (ES6 Modules)
* **Database:** Firebase Realtime Database (NoSQL)
* **Authentication:** Firebase Auth (Google OAuth 2.0)
* **Hosting:** GitHub Pages

---

## 3. Data Schema (JSON Structure)
Data is partitioned by a unique User ID (`uid`) to ensure total data isolation and security.

```json
{
  "users": {
    "UID_12345": {
      "settings": {
        "categories": ["Work", "Personal", "VLSI"],
        "theme": "dark"
      },
      "daily": {
        "task_id": {
          "text": "Simulate ALU",
          "category": "VLSI",
          "time": "14:30",
          "completed": false
        }
      },
      "weekly": {
        "task_id": {
          "text": "PCB Design",
          "date": "2026-04-25",
          "completed": true
        }
      }
    }
  }
}