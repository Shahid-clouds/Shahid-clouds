# Hi, I'm Shahid 👋

**Data Analyst | Power BI | DAX | Python | SQL | Excel**

🔍 I'm a Data Analyst who starts with the question behind the request.

🔗 With **2+ years of experience**, I work across the whole analysis chain: SQL to pull and shape the data, Python to clean, explore and automate, and Power BI to model it, write the DAX and build reports people trust and come back to.

🎯 I enjoy the deeper side of analytics: performance analysis, multidimensional exploration and uncovering why metrics change.

🚀 Outside work, I build **ML, NLP and Generative AI projects** using Python, including a local RAG system powered by a **Small Language Model (SLM)** and a serverless data pipeline on AWS.

---

## 💼 Professional Experience

### Data Analyst

**Celexsa Technologies Private Limited**  
*August 2024 – Present · Thoraipakkam, Chennai, India*

- Develop and maintain interactive **Power BI reports and dashboards**, incorporating KPI reporting, drill-through navigation and bookmarks.
- Prepare, clean and transform data using **Power Query**; build data models, relationships and reusable **DAX measures** to meet reporting requirements.
- Develop and optimise complex **SQL queries** using advanced joins, CTEs, nested subqueries, window functions and aggregations to support data analysis and reporting.
- Use **Excel** and analytical techniques to validate, reconcile and interpret data, identify trends and communicate findings.
- Manage report maintenance and delivery, including refresh monitoring, workspace management and performance checks.

🔗 [Company Website](https://www.celexsa.com/) · [Company LinkedIn](https://www.linkedin.com/company/celexsa/)

---

## 💼 Professional Skills — Data Analytics & Business Intelligence

| Area | Skills, Tools & Concepts |
|---|---|
| **Power BI & Reporting** | Power BI Desktop, Power BI Service, Interactive Dashboards, Data Visualisation, KPI Reporting, Drill-through, Drill-down, Bookmarks, Tooltips, Report Navigation, Workspace Management, App Publishing, Scheduled Refresh, Row-Level Security (RLS) |
| **DAX & Data Modelling** | DAX Measures, Calculated Columns, Calculated Tables, Row Context, Filter Context, Context Transition, `CALCULATE`, Iterator Functions, Variables, Time Intelligence, Date Tables, Star Schema, Fact & Dimension Tables, Relationships, Cardinality, Cross-filter Direction, Semantic Models |
| **Python for Data Analytics** | Python, Pandas, NumPy, Data Cleaning, Data Manipulation, Exploratory Data Analysis (EDA), Data Validation, Data Aggregation, CSV & Excel Processing, Basic Automation, Matplotlib, Seaborn |
| **SQL & Databases** | PostgreSQL, Complex SQL Queries, Joins, Aggregations, `CASE WHEN`, Subqueries, CTEs, Window Functions, Conditional Aggregation, Set Operations, Views, Date & String Functions, NULL Handling, Data Validation, Data Reconciliation, pgAdmin |
| **Power Query & ETL** | Power Query Editor, Data Extraction, Data Cleaning, Data Transformation, Merge & Append Queries, Pivot & Unpivot, Group By, Conditional Columns, Parameters, Data Profiling, M Language, Query Folding, ETL Workflows |
| **Microsoft Excel** | Data Cleaning & Formatting, Excel Tables, PivotTables, PivotCharts, XLOOKUP, VLOOKUP, INDEX & MATCH, Logical Functions, Conditional Aggregation, Text & Date Functions, Dynamic Arrays, UNIQUE, FILTER, Conditional Formatting, Data Validation, Charts & Reporting |
| **Data Analysis & Business Intelligence** | Trend Analysis, Variance Analysis, Comparative Analysis, Descriptive Statistics, KPI Definition & Tracking, Business Performance Analysis, Root-cause Analysis, Insight Communication, Report Validation |
| **Performance & Delivery** | Performance Analyzer, Query Diagnostics, Data Model Optimisation, Visual Performance, Refresh Monitoring, Workspace Roles, Sharing & Permissions, Import Mode, DirectQuery Concepts, Deployment & Publishing |

---

## 🛠️ Additional Technical Skills — Personal Development

| Area | Skills and Tools |
|---|---|
| **Python & Data Science** | Python, Pandas, NumPy, Matplotlib, Seaborn, Scikit-learn, Joblib, Regex, Exploratory Data Analysis (EDA), Feature Engineering, Regression, Decision Trees, Random Forest, Gradient Boosting |
| **Generative AI & NLP** | Retrieval-Augmented Generation (RAG), Large Language Models (LLMs), Ollama, Phi-3 Mini, Prompt Engineering, Text Embeddings, Semantic Search, OCR, Tesseract, Sentence Transformers |
| **AWS & Cloud Services** | EC2, Lambda, S3, EventBridge, IAM, AWS Budgets, Cost Anomaly Detection |
| **Cloud & Systems** | Virtual Machine Provisioning, SSH, WinSCP, Linux Command Line, Shell Commands, Python Virtual Environments |
| **Development Environment & Tools** | PostgreSQL, pgAdmin, VS Code, Git, GitHub, Jupyter Notebook, Google Colab, Streamlit, REST API Integration, JSON, PowerShell |

---

## 🚀 Personal Projects

*All projects below were independently developed as personal projects outside my professional employment.*

### 📊 1. Data Jobs Market Dashboard — Power BI

Interactive two-page dashboard built with **2024 data science job-posting data**.

- Overview page presents job-count, median-salary and job-title insights.
- Drill-through page explores salary ranges, work-from-home statistics, hiring platforms and global job locations for a selected role.
- Includes Power Query transformations, KPI measures, slicers, bookmarks and drill-through navigation.

**Tools:** `Power BI` · `Power Query` · `DAX` · Data Modelling

🔗 [View Repository](https://github.com/Shahid-clouds/Power_BI_Dashboards)

### 🧠 2. Local Semantic RAG System

A fully local **Retrieval-Augmented Generation (RAG)** system that answers questions from scanned PDF documents without relying on external cloud-based LLM APIs.

- Uses **Tesseract OCR** to extract text from scanned PDFs.
- Generates sentence embeddings and retrieves relevant chunks using cosine similarity.
- Uses **Phi-3 Mini** through Ollama for response generation.
- Includes conversation memory and response-latency benchmarking.

**Tools:** `Python` · `Ollama` · `Phi-3 Mini` · `Sentence Transformers` · `Tesseract OCR` · `RAG`

🔗 [View Repository](https://github.com/Shahid-clouds/local-semantic-rag)

### ☁️ 3. AWS Serverless Bitcoin Price Logger

A serverless workflow that fetches Bitcoin prices from a public **REST API** every 10 minutes.

- AWS Lambda processes the JSON response.
- Timestamped records are appended to a historical CSV in Amazon S3.
- EventBridge handles scheduling and IAM controls access.

**Tools:** `Python` · `AWS Lambda` · `Amazon S3` · `EventBridge` · `Boto3` · `IAM` · `REST API`

🔗 [View Repository](https://github.com/Shahid-clouds/aws-serverless-price-tracker)

### 💰 4. Data Science Salary Predictor

Predicts data science salaries in USD using job role, experience level, company size and remote-work ratio.

- Built around **597 real job records** from 2020–2022.
- Compares Linear Regression, Decision Tree, Random Forest and Gradient Boosting.
- Includes salary trends and a Streamlit application.

**Tools:** `Python` · `Pandas` · `Scikit-learn` · `Gradient Boosting` · `Streamlit`

🔗 [Live Application](https://employee-salary-predict.streamlit.app/) · [View Repository](https://github.com/Shahid-clouds/Employee-Salary-Prediction)

### 🩺 5. Disease Risk Predictor

A Streamlit machine-learning application that estimates diabetes risk from health metrics using the **Pima Indians Diabetes dataset (768 records, 8 features)**.

- Compares Logistic Regression, Decision Tree and Random Forest.
- Selects the model with the highest F1 score.
- Presents feature importance, a confusion matrix and exploratory data analysis.

**Tools:** `Python` · `Pandas` · `Scikit-learn` · `Streamlit` · Classification

🔗 [Live Application](https://disease-risk-predictor.streamlit.app/) · [View Repository](https://github.com/Shahid-clouds/disease-risk-predictor)

### 💬 6. WhatsApp Chat Analyzer

A Streamlit data-analysis application for WhatsApp chat exports.

- Explores message and word counts, most active users, busiest days, hourly activity and monthly timelines.
- Analyses common words and emoji usage.
- Includes per-user analysis and a demo mode.

**Tools:** `Python` · `Pandas` · `Matplotlib` · `Regex` · `Streamlit` · Text Analytics

🔗 [Live Application](https://whatsapp-analyzer-app.streamlit.app/) · [View Repository](https://github.com/Shahid-clouds/whatsapp-analyzer)

### 🌧️ 7. Tamil Nadu 3-Day Rainfall Forecast

A notebook-based proof of concept that uses Open-Meteo weather data to model rainfall for the next three days across **10 Tamil Nadu districts**.

- Engineers rainfall lag and rolling features alongside forecast weather variables.
- Compares Linear Regression and Random Forest for each forecast horizon.
- Evaluates results with MAE, RMSE and R².

**Tools:** `Python` · `Pandas` · `Scikit-learn` · `Open-Meteo API` · Feature Engineering

*The project README notes the limited 120-day history and that this is not a production forecaster.*

🔗 [View Notebook & Source Code](https://github.com/Shahid-clouds/Rainfall-Prediction-Tamil-Nadu)

---

## 🎓 Education

**M.Sc. Physics**  
The New College, Chennai

**B.Sc. Physics**  
St. Joseph's College of Arts and Science, Cuddalore

---

## 🧪 Internships

### Data Science & Analytics Intern

**AICTE RISE — Tamizhan Skills**  
*June – July 2025 · Internship ID: TS-RISE-DSA-2967*

Worked on data preprocessing, exploratory data analysis, Python for data science and data visualisation through the RISE internship programme.

🔗 [View Internship Certificate](https://drive.google.com/file/d/1vxxQgRjqPIlrd_sSS2pFlzMEHThcYWCP/view?usp=drive_link)

### AI & Machine Learning Intern

**IBM SkillsBuild / AICTE — Edunet Foundation**  
*June – July 2025 · 6-week internship*

Completed AI and machine learning training and an Employee Salary Prediction capstone, comparing Linear Regression, Decision Tree and Random Forest models and deploying the selected model with Streamlit.

🔗 [View Verified IBM Credential](https://www.credly.com/badges/a86dc249-0cff-413c-822d-de15b5da52f6)

---

## 🏅 Certifications

| Certification | Issuer | Credential |
|---|---|---|
| **Data Science with GenAI** | Credo Systemz · Jun–Dec 2025 | [View Certificate](https://drive.google.com/file/d/1TTQ2poS9Kcc59c2vWnXV7EgQ1FAYjj3U/view) |
| **AI & ML using Python** | IITM Pravartak Technologies Foundation · Aug 2025 | [View Certificate](https://drive.google.com/file/d/12b5vt1g51g7S0cYVCsHcDar_1z00Mu2z/view) |
| **Remote Sensing Data Analytics for Crop Production Forecasting** | ISRO-IIRS · Jun 2025 | [View Certificate](https://drive.google.com/file/d/1L3YccnmP9vMBCe3c74qbLJLHzhNUk45Z/view) |

---

## 📫 Connect

- **Portfolio:** [shahid-clouds.github.io](https://shahid-clouds.github.io/)
- **LinkedIn:** [linkedin.com/in/shahidsiraj](https://linkedin.com/in/shahidsiraj)
- **GitHub:** [github.com/Shahid-clouds](https://github.com/Shahid-clouds)
- **Email:** [shahidsiraj06@gmail.com](mailto:shahidsiraj06@gmail.com)

---

*Thanks for visiting my profile!*
