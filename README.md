# 📋 Attendance Management System  
**(Telegram Bot + n8n Automation + Google Sheets)**

## 🔖 Overview
This project is an **automated attendance management system** built using **n8n**, **Telegram Bot**, and **Google Sheets**.  
It allows users to **check in**, **check out**, and **request attendance reports** using **natural language commands via Telegram**.

The system automatically logs attendance, calculates working hours, and generates real-time summaries — reducing manual effort for HRs and team managers.

---

<img width="1776" height="783" alt="image" src="https://github.com/user-attachments/assets/bd129b8f-8988-434d-8132-04666783205c" />


## 🎯 Key Features
- ✅ Telegram-based Check-In & Check-Out  
- 📊 Automatic Working Hours Calculation  
- 🧠 Intent Detection (In / Out / Report)  
- 👤 Person-wise Attendance Tracking  
- 📅 Daily, Monthly & Overall Reports  
- ☁️ Google Sheets as Live Attendance Database  
- 🔄 No-code / Low-code automation using n8n  

---

## 🛠️ Tech Stack
| Component | Tool |
|--------|------|
| Automation Engine | **n8n** |
| User Interface | **Telegram Bot** |
| Database | **Google Sheets** |
| Logic Handling | **JavaScript (n8n Function Nodes)** |
| Reporting | **Telegram Messages** |

---
## 🗂️ Google Sheets Structure

- **Time In** → Filled during Check-In  
- **Time Out** → Filled during Check-Out  
- **Total Hours** → Calculated via formula or automation  
- **Status** → Present / Leave  
- **Notes** → Work summary or remarks  

---

## 🔁 Workflow Architecture

### 1️⃣ User Interaction (Telegram)
Users send commands like:
- `Shivam in`
- `Shivam out`
- `Shivam today`
- `Shivam month`
- `Shivam total`

---

### 2️⃣ Intent Detection
An **n8n Function Node** analyzes the message and classifies it into:
- `check_in`
- `check_out`
- `report`  
  - `today`
  - `month`
  - `till_now`

Natural language variations and typos are supported.

---

### 3️⃣ Attendance Handling Logic

#### ✔ Check-In Flow
- A **new row is appended** to Google Sheets  
- Fields filled:
  - Name
  - Date
  - Time In
  - Status = Present  

#### ✔ Check-Out Flow
- The system finds the **latest open check-in row** for the user and date  
- Only the **Time Out** column is updated  
- Time In is **never overwritten**

---

### 4️⃣ Report Generation
Users can request:
- 📆 Today’s attendance  
- 🗓️ Monthly summary  
- 📊 Overall total  

Reports include:
- Total working hours  
- Number of days worked  
- Clean Telegram-friendly response  

---

## 🧠 Automation Logic Highlights
- ✔ Prevents overwriting check-in data  
- ✔ Supports multiple users  
- ✔ Filters by name, date, and status  
- ✔ Gracefully handles leave entries  
- ✔ Easily extendable to Slack or WhatsApp  

---

## 📈 Benefits
- Eliminates manual attendance tracking  
- Accessible from any device via Telegram  
- Real-time reporting  
- Scalable for teams, colleges, and startups  
- No backend server required  

---

