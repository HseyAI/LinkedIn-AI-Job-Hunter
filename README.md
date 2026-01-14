# 🤖 LinkedIn AI Job Hunter: Direct-Scrape Automator

A high-performance, independent **n8n workflow** that automates the job search and application analysis process. This project is unique because it interacts **directly with LinkedIn’s native interface**, completely eliminating the need for expensive third-party scraping APIs like Apify, ScrapingBee, or PhantomBuster.

## 💎 The Highlight: No-Cost Infrastructure

* **Zero Third-Party API Fees:** Unlike traditional scrapers, this uses native HTTP requests to fetch live data.
* **Direct LinkedIn Interaction:** Leverages your existing browser session (`li_at` cookie) to act as a real user, ensuring the most accurate and up-to-date results.
* **AI-Driven Intelligence:** Uses GPT-4o to act as a virtual technical recruiter, scoring every job against your specific resume.

---

## 🛠️ Detailed Node Explanation

### 1. Input & Trigger Layer

* **On Form Submission:** A user-friendly trigger that captures your search criteria: Job Keywords, Location (e.g., Bengaluru, Chennai), Experience Level, and Search Count.
* **Download & Extract Resume:** Automatically pulls your latest resume PDF from **Google Drive** and converts it to text for AI comparison.

### 2. Native Scraping Engine

* **Create Search URL:** A custom **JavaScript Node** that builds the LinkedIn search query. It includes advanced pagination logic to handle large search requests beyond the standard "guest view" limits.
* **Fetch Jobs from LinkedIn:** Performs a direct `GET` request using your session headers to retrieve the latest job listings.
* **Extract Job Links:** Uses **HTML Parsing** to identify and isolate individual job posting URLs.

### 3. Smart Processing Loop

* **Loop Over Items & Wait:** To protect your account, the workflow processes jobs one by one with a **20-second delay**, mimicking natural human browsing behavior.
* **Duplicate Checker (If Node):** Before using AI, the workflow checks your **Google Sheet** to see if you've already analyzed this job. This prevents duplicate alerts and saves AI tokens.
* **Fetch & Parse Job Page:** Scrapes the full job description, company name, and location from the specific job page.

### 4. Analysis & Alerts

* **AI Agent (GPT-4o):** Compares the job requirements against your resume. It outputs a `job_matching_score` and a detailed "Analysis" of your fit.
* **Append to Sheet:** Logs every new job, its score, and the AI analysis into a centralized Google Sheet.
* **Telegram Alert:** Sends a real-time notification to your phone for any job with a match score **>= 65%**.

---

## 🚀 Setup & Installation

### Prerequisites

* **n8n Instance** (Cloud or Desktop)
* **OpenAI API Key** (for job matching)
* **Google Drive & Sheets Access**
* **Telegram Bot** (via @BotFather)

### Authenticating with LinkedIn (The "Native" Secret)

To get the best results without being blocked:

1. Log into LinkedIn in your browser.
2. Open **Developer Tools** (F12) -> **Application** -> **Cookies**.
3. Copy the value of the **`li_at`** cookie.
4. In the `Fetch Jobs` node, add a Header: `Cookie: li_at=YOUR_COPIED_VALUE;`.

---

## 🛡️ Best Practices for Account Safety

* **Don't Over-Scrape:** Stick to a `Search Count` of 25-50 jobs per day.
* **Maintain the Wait Node:** Do not reduce the 20-second wait time; it is essential to mimic human interaction and avoid being flagged as a bot.

---
