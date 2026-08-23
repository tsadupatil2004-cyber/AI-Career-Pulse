# 📊 AI Career Pulse: Decoding the AI Job Market (2025–2026)
-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
##  📌 Tableau Public Link =>
https://public.tableau.com/views/AI_Career_Pulse_Decoding_AI_Job_Market_Tanvi/AIJobMarketOverview?:language=en-US&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link
##  📌  GitHub Repository Link =>
https://github.com/tsadupatil2004-cyber/AI-Career-Pulse/
##  📌  Complete Project Documentation =>
documentation/AI_Job_Market_Story.pdf
##  📌 Flask Website =>
The published Tableau dashboards and Story were integrated into a Flask web application running
locally at http://127.0.0.1:5000.

------------------------------------------------------------------------------------------------------------------------------------------------------------------------
## An interactive, Tableau-powered Business Intelligence & Data Analytics project designed to analyze global AI hiring trends, compensation structures, high-demand technical skill sets, and remote-work dynamics across 2025–2026.

-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------
## 📌 Project Overview

**AI Career Pulse** converts complex job-market data into actionable strategic insights using **Tableau Desktop**, interactive dashboards, data storytelling, Tableau Public, and a full-stack **Flask web integration**.

This project provides data-driven clarity for students, job seekers, recruiters, and industry analysts by addressing key market questions:
* Which AI job roles and technical capabilities are experiencing the highest hiring demand?
* How does compensation vary across experience tiers, company sizes, and industry sectors?
* What is the market penetration of remote vs. hybrid work arrangements in the AI sector?
--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

## 👨‍💻 Project Metadata

* **Project Title:** AI Career Pulse: Decoding the AI Job Market
* **Author:** Tanvi Sambhaji Sadupatil
* **Domain:** Business Intelligence & Data Analytics
* **Program:** B.Tech Data Science (Semester 6) | Shivaji University, Kolhapur
* **Academic Year:** 2026

---------------------------------------------------------------------------------------------------------------------------------------------------------------------------

## 🎯 Key Objectives & Problem Statement

* **Market Demand Analysis:** Identify high-demand AI roles, job category trends, and growth distributions.
* **Compensation Structures:** Evaluate salary patterns across job titles, experience tiers, and organizational scale.
* **Skill Identification:** Highlight essential technical competencies, tool requirements, and LLM specialization premiums.
* **Interactive Visualization:** Build 4 comprehensive Tableau dashboards paired with a 4-point analytical Tableau Data Story.
* **Web Integration:** Embed Tableau views into a full-stack Flask web application (`app.py`) for browser access.

------------------------------------------------------------------------------------------------------------------------------------------------------------------------

## 📊 Dataset Architecture

| Attribute | Details |
| :--- | :--- |
| **Dataset Name** | AI Jobs Market 2025–2026 |
| **Record Count** | 1,500 Job Postings |
| **Features** | 18 Technical & Categorical Fields |
| **File Format** | CSV |
| **File Path** | `data/ai_jobs_market_2025_2026.csv` |

### Key Dataset Fields
`Job ID`, `Job Title`, `Company`, `Location`, `Industry`, `Job Category`, `Experience Level`, `Employment Type`, `Salary USD`, `Company Size`, `Skills Required`, `Remote Work Mode`, `Posting Year`, `Education Required`, `Is LLM Role`, `Demand Score`.

----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

## 🛠️ Tech Stack & Workflow
------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
### Tech Stack
* **Data Processing & Analytics:** Python 3.10+, Pandas, NumPy
* **Data Visualization:** Tableau Desktop 2024+, Tableau Public
* **Web Integration:** Flask, Jinja2, HTML5, CSS3, JavaScript
* **Development Tools:** VS Code, Git, GitHub

### Project Workflow
----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
Data Collection
       ↓
Data Cleaning & Preparation
       ↓
Exploratory Data Analysis
       ↓
Calculated Fields
       ↓
Tableau Visualizations
       ↓
Interactive Dashboards
       ↓
Tableau Story
       ↓
Tableau Public Publishing
       ↓
Flask Web Integration
       ↓
Insights & Career Analysis
----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

## 🎯 Project Structure

AI-Career-Pulse/
│
├── README.md
│
├── data/
│   └── ai_jobs_market_2025_2026.csv
│
├── tableau/
│   └── AI_Career_Pulse_Decoding_AI_Job_Market.twb
│
├── flask_app/
│   ├── app.py
│   └── templates/
│       └── index.html
│
├── documentation/
│   └── AI_Job_Market_Story.pdf
│
└── screenshots/
    ├── Dashboard_1.png
    ├── Dashboard_2.png
    ├── Dashboard_3.png
    ├── Dashboard_4.png
    ├── Data_source_IMG.png
    ├── Story_1.png
    ├── Story_2.png
    ├── Story_3.png
    ├── Story_4.png
    ├── Tableau_public_1.png
    ├── Tableau_public_2.png
    └── Flask website screenshots
---------------------------------------------------------------------------------------------------------------------------------------------------------------------------

🚀 Future Scope
------------------------------------------------------------------------------------------------------------------------------------------------------------------------
The project can be enhanced by:

Integrating real-time job-market APIs.
Adding predictive salary analysis.
Predicting future AI skill demand.
Building personalized career recommendations.
Adding job recommendation functionality.
Expanding analysis to international markets.
Automating dashboard data refresh.
Applying machine learning for career prediction.
-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------


📊 Tableau Dashboards
-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------
1️⃣ Dashboard 1 — AI Job Market Overview

Purpose

Provides a high-level overview of the AI employment market.

Key Components
Total Job Postings
Average Salary
Top Job Role
Top Skill
Jobs by Job Role
Jobs by Location
Jobs by Experience Level

Main Question==>
What does the current AI job market look like?
-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------
2️⃣ Dashboard 2 — Salary & Compensation Analysis
Purpose

Analyzes salary differences across job roles, company sizes, industries, and other job characteristics.

Key Questions
Which job roles offer higher salaries?
How does salary vary by company size?
Which industries provide stronger compensation?
How does experience affect salary?
---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
3️⃣ Dashboard 3 — AI Skills & Demand Analysis
Purpose

Identifies skills and job categories that are highly relevant in the AI employment market.

Key Questions
Which AI skills are most demanded?
Which job categories have greater demand?
What skills should candidates prioritize?
How does skill demand vary across job roles?
-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
4️⃣ Dashboard 4 — Career & Opportunity Insights
Purpose

Provides career-oriented insights by combining experience level, remote work, industry, salary, and job opportunities.

Key Questions
What opportunities are available at different experience levels?
How significant are remote opportunities?
Which industries have greater AI job opportunities?
What patterns can support career planning?
------------------------------------------------------------------------------------------------------------------------------------------------------------------------------



📖 Tableau Data Story
--------------------------------------------------------------------------------------------------------------------------------------------------------------------
The Tableau Story presents the project findings as a sequence of analytical story points.

Story Point 1 — AI Job Market Overview
The AI job market demonstrates opportunities across multiple roles, industries, locations, and experience levels. This overview establishes the scale and structure of the market before exploring specific career factors.
-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
Story Point 2 — Salary & Compensation
Salary varies across job roles, industries, company sizes, and experience levels. Comparing compensation patterns helps identify roles and market segments with stronger earning potential.
----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
Story Point 3 — AI Skills & Demand
Technical skills are an important factor in the AI job market. The analysis highlights frequently demanded skills and helps candidates understand which capabilities can strengthen their career opportunities.
----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
Story Point 4 — Career & Opportunity Insights
Combining job demand, salary, experience, industry, and work arrangements provides a broader picture of AI career opportunities and supports more informed career planning.
--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

🧮 Calculated Field
-------------------------------------------------------------------------------------------------------------------------------------------------------------------------
A Tableau calculated field was created to support analytical requirements.
Remote Jobs %
This metric calculates the percentage of job postings classified as remote opportunities.
The calculated field helps evaluate the availability of remote AI jobs within the dataset.
-------------------------------------------------------------------------------------------------------------------------------------------------------------------------

📌 WEB INTEGRATION WITH FLASK
----------------------------------------------------------------------------------------------------------------------------------------------------------------------
The published Tableau dashboards and Story were integrated into a Flask web application running
locally at http://127.0.0.1:5000. Workflow steps included:

1. Publish the Tableau workbook to Tableau Public.
2. Obtain the published view/embed information.
3. Create the Flask application and HTML templates.
4. Embed Tableau dashboards and Story into the web pages.
5. Add web navigation and test the application locally.
6. Validate dashboard and Story rendering in the browser
-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------
📌 Key Insights
-------------------------------------------------------------------------------------------------------------------------------------------------------------------
The dataset contains 1,500 AI job postings across 2025 and 2026.
The most frequently occurring AI job role is LLM Engineer.
The highest-demand skill is Advanced Statistics | Causal Inference | ML | Leadership |
Python | Statistics | cloud.
The average salary is $194,892.
The experience level with the highest job count is Entry Level.
The industry showing the strongest opportunity is Automotive Industry.
Remote Work Distribution: Fully remote - 445 | Hybrid - 686 | Onsite - 369.
Average Demand Score by Remote Work: Fully remote - 87.63 | Hybrid - 87.28 | Onsite -
87.85.
------------------------------------------------------------------------------------------------------------------------------------------------------------------------
⭐ Project Highlights
-------------------------------------------------------------------------------------------------------------------------------------------------------------------------
📊 Interactive Tableau Dashboards
📖 Tableau Data Storytelling
💰 Salary & Compensation Analysis
🧠 AI Skills Demand Analysis
💼 Career Opportunity Analysis
🌐 Tableau Public Publishing
🖥️ Flask Web Integration
📄 Complete Project Documentation
-----------------------------------------------------------------------------------------------------------------------------------------------------------------------

👩‍💻 Author
-----------------------------------------------------------------------------------------------------------------------------------------------------------------------
📌 Tanvi Sadupatil
📌 B.Tech — CSE Data Science Engineering
📌 Project: AI Career Pulse: Decoding the AI Job Market
---------------------------------------------------------------------------------------------------------------------------------------------------------------------
