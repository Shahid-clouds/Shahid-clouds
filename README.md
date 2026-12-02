<div align="center">

# SHAHID SIRAJ 👋

### DATA ANALYST  |  BUSINESS INTELLIGENCE

<p align="center">
  <a href="https://shahid-clouds.github.io/"><img src="https://img.shields.io/badge/PORTFOLIO-VISIT%20WEBSITE-1677B8?style=for-the-badge&labelColor=35465C&logo=googlechrome&logoColor=white" alt="Portfolio — Visit Website"></a>
  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
  <a href="https://linkedin.com/in/shahidsiraj"><img src="https://img.shields.io/badge/LINKEDIN-CONNECT-087F8C?style=for-the-badge&labelColor=14534C&logo=linkedin&logoColor=white" alt="LinkedIn — Connect"></a>
  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
  <a href="https://github.com/Shahid-clouds"><img src="https://img.shields.io/badge/GITHUB-PROFILE-6554A4?style=for-the-badge&labelColor=42405A&logo=github&logoColor=white" alt="GitHub — Profile"></a>
  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
  <a href="mailto:shahidsiraj06@gmail.com"><img src="https://img.shields.io/badge/EMAIL-CONTACT-B94E5A?style=for-the-badge&labelColor=70434B&logo=gmail&logoColor=white" alt="Email — Contact"></a>
</p>

</div>

🔎 I'm a **Data Analyst** who starts with the question behind the request.

📊 With **2+ years of experience** as a Data Analyst, I focus on Data Analysis and Business Intelligence, exploring performance, uncovering trends and understanding why metrics change.

🚀 **Outside work**, I build projects in **Machine Learning**, NLP and Generative AI using Python, including a local **RAG** system powered by a **Small Language Model (SLM)** and **serverless data pipelines** on **AWS**.

---

## 💼 PROFESSIONAL EXPERIENCE

### Data Analyst

**Celexsa Technologies Private Limited**  
*August 2024 – Present · Chennai, India*

- Develop and maintain interactive **Power BI reports and dashboards**, incorporating KPI reporting, drill-through navigation and bookmarks.
- Prepare, clean and transform data using **Power Query**; build data models, relationships and reusable **DAX measures** to meet reporting requirements.
- Develop SQL queries using joins, CTEs, subqueries, window functions and aggregations to support data analysis and reporting.
- Use **Excel** and analytical techniques to validate, reconcile and interpret data, identify trends and communicate findings.
- Manage report maintenance and delivery, including refresh monitoring, workspace management and performance checks.

🔗 [Company Website](https://www.celexsa.com/) · [Company LinkedIn](https://www.linkedin.com/company/celexsa/)

---

## 🚀 FEATURED PROJECTS

*All projects below were independently developed as personal projects outside my professional employment.*

### 📊 DATA ANALYTICS & BUSINESS INTELLIGENCE

#### 01  ·  📈 Data Jobs Market Dashboard — Power BI

Interactive Power BI dashboard using real-world 2024 data job postings to **explore job demand, salary trends, locations and remote-work patterns**. Includes Power Query transformations, KPI reporting, slicers, bookmarks and drill-through analysis.

**Tools:** `Power BI` · `DAX` · `Power Query` · `Data Modelling`

**Dashboard Preview**

<p align="center">
  <img src="https://raw.githubusercontent.com/Shahid-clouds/Power_BI_Dashboards/main/images/Project1_Page1.png" alt="Data Jobs Dashboard - Overview" width="49%">
  <img src="https://raw.githubusercontent.com/Shahid-clouds/Power_BI_Dashboards/main/images/Project1_Page2.png" alt="Data Jobs Dashboard - Drill Through" width="49%">
</p>

🔗 [View Source Code](https://github.com/Shahid-clouds/Power_BI_Dashboards)

---

### 🧠 GENERATIVE AI & NLP

#### 02  ·  🧠 Local Semantic RAG System

Fully local Retrieval-Augmented Generation system that **answers questions from scanned PDFs**. Combines OCR, document chunking, sentence embeddings, cosine-similarity retrieval and Phi-3 Mini through Ollama, **without cloud API dependency**.

**SYSTEM FLOW**

```mermaid
flowchart TD
    A[Scanned PDF] --> B[Tesseract OCR]
    B --> C[Text Extraction]
    C --> D[Document Chunking]
    D --> E[Sentence Embeddings]
    E --> F[Cosine Similarity Search]
    G[User Question] --> H[Question Embedding]
    H --> F
    F --> I[Relevant Context]
    I --> J[Phi-3 Mini via Ollama]
    J --> K[Grounded Answer]
```

**Tools:** `Python` · `RAG` · `Ollama` · `Phi-3 Mini` · `Sentence Transformers` · `Tesseract OCR`

🔗 [View Source Code](https://github.com/Shahid-clouds/local-semantic-rag)

---

### ☁️ CLOUD & SERVERLESS ENGINEERING

#### 03  ·  ☁️ AWS Serverless Bitcoin Price Tracker

Scheduled serverless workflow that **retrieves Bitcoin prices from a REST API** using AWS Lambda and **stores timestamped historical records as CSV files in Amazon S3**. EventBridge Scheduler triggers the workflow.

**SYSTEM FLOW**

```mermaid
flowchart LR
    A[Amazon EventBridge] -->|Scheduled trigger| B[AWS Lambda]
    B -->|HTTP request| C[Public REST API]
    C -->|JSON response| B
    B -->|CSV record| D[Amazon S3]
```

**Tools:** `Python` · `AWS Lambda` · `Amazon S3` · `EventBridge` · `Boto3` · `REST API`

🔗 [View Source Code](https://github.com/Shahid-clouds/aws-serverless-price-tracker)

---

### 🤖 DATA SCIENCE & MACHINE LEARNING

#### 04  ·  💰 Data Science Salary Predictor

Regression project using **597 data science job records**. Compares four machine-learning models and provides **salary predictions, model comparison and exploratory analysis** through a Streamlit app.

**Tools:** `Python` · `Pandas` · `Scikit-learn` · `Regression` · `Streamlit`

**Project Screenshots**

<p align="center">
  <img src="images/projects/salary.webp"
       alt="Top paying data jobs and salary distribution"
       width="100%">
  <img src="images/projects/salary%202.webp"
       alt="Salary prediction model comparison using R-squared scores"
       width="100%">
</p>

🔗 [Live Application](https://employee-salary-predict.streamlit.app/) · [Source Code](https://github.com/Shahid-clouds/Employee-Salary-Prediction)

---

---

#### 05  ·  💬 WhatsApp Chat Analyzer

Python web app that **analyses WhatsApp chat exports** and **reveals activity patterns, timelines, active users, common words and emoji usage**, with interactive filtering and demo mode.

**Tools:** `Python` · `Pandas` · `Matplotlib` · `Streamlit` · `Text Analytics`

**Project Screenshots**

<p align="center">
  <img src="images/projects/whatsapp.webp"
       alt="WhatsApp Chat Analyzer application overview"
       width="100%">
  <img src="images/projects/whatsapp%202.webp"
       alt="Most active WhatsApp users and busiest days"
       width="100%">
</p>

🔗 [Live Application](https://whatsapp-analyzer-app.streamlit.app/) · [Source Code](https://github.com/Shahid-clouds/whatsapp-analyzer)

---

---

#### 06  ·  🩺 Disease Risk Predictor

**Diabetes-risk classification application** built using the Pima Indians Diabetes dataset. Compares Logistic Regression, Decision Tree and Random Forest, with **prediction probabilities, feature importance and evaluation visualisations**.

**Tools:** `Python` · `Pandas` · `Scikit-learn` · `Classification` · `Streamlit`

**Project Screenshots**

<p align="center">
  <img src="images/projects/disease%202.webp"
       alt="Diabetes risk prediction model comparison metrics"
       width="100%">
  <img src="images/projects/disease.webp"
       alt="Feature importance in the diabetes risk prediction model"
       width="100%">
</p>

🔗 [Live Application](https://disease-risk-predictor.streamlit.app/) · [Source Code](https://github.com/Shahid-clouds/disease-risk-predictor)

---

---

#### 07  ·  🌧️ Tamil Nadu 3-Day Rainfall Forecast

Machine-learning forecasting notebook for **three-day rainfall estimates across 10 Tamil Nadu districts**. Uses weather data, engineered features, Linear Regression and Random Forest, **evaluated with MAE, RMSE and R²**.

**Forecast Output**

**Notebook Visualisations**

<p align="center">
  <img src="images/projects/rainfall-forecast-districts.png" alt="Predicted rainfall for the next three days across Tamil Nadu districts" width="49%">
  <img src="images/projects/rainfall-feature-importance.png" alt="Random Forest feature importance for the Day 1 rainfall forecast" width="49%">
</p>

**Tools:** `Python` · `Pandas` · `Scikit-learn` · `Feature Engineering` · `Open-Meteo API`

*This is a notebook-based proof of concept using 120 days of historical weather data, not a production forecasting service.*

🔗 [View Notebook & Source Code](https://github.com/Shahid-clouds/Rainfall-Prediction-Tamil-Nadu)

---

## 🧰 TECHNICAL SKILLS

<p align="center"><strong>TOOLS • TECHNOLOGIES • FUNCTIONS • CAPABILITIES</strong></p>

### 📊 Business Intelligence

<p>
  <img src="https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black" alt="Power BI">
  <img src="https://img.shields.io/badge/DAX-E8B931?style=for-the-badge&logoColor=black" alt="DAX">
  <img src="https://img.shields.io/badge/Power%20Query-217346?style=for-the-badge&logoColor=white" alt="Power Query">
</p>

**Functions & capabilities**

`Power BI` · `DAX` · `Power Query` · `Data Modelling` · `Star Schema` · `KPI Reporting` · `Drill-through` · `RLS`

---

### 📈 Excel & Reporting

<p>
  <img src="https://img.shields.io/badge/Excel-217346?style=for-the-badge&logo=microsoftexcel&logoColor=white" alt="Excel">
</p>

**Functions & capabilities**

`Excel` · `Lookup Functions` · `Logical & Conditional Functions` · `Dynamic Arrays` · `PivotTables` · `PivotCharts` · `Data Validation`

---

### 🗄️ SQL & Databases

<p>
  <img src="https://img.shields.io/badge/SQL-4479A1?style=for-the-badge&logo=postgresql&logoColor=white" alt="SQL">
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white" alt="PostgreSQL">
</p>

**Queries & database operations**

`SQL` · `PostgreSQL` · `Joins` · `Subqueries` · `CTEs` · `Window Functions` · `Set Operations` · `CASE & Conditional Aggregation` · `Date & String Functions` · `NULL Handling` · `Data Validation`

---

### 🐍 Python & Data Analysis

<p>
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white" alt="Pandas">
  <img src="https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white" alt="NumPy">
  <img src="https://img.shields.io/badge/Matplotlib-11557C?style=for-the-badge&logo=python&logoColor=white" alt="Matplotlib">
  <img src="https://img.shields.io/badge/Seaborn-4C72B0?style=for-the-badge&logo=python&logoColor=white" alt="Seaborn">
</p>

**Libraries & analytical capabilities**

`Python` · `Pandas` · `NumPy` · `Matplotlib` · `Seaborn` · `Exploratory Data Analysis` · `Data Cleaning`

---

### 🤖 Machine Learning & Generative AI

<p>
  <img src="https://img.shields.io/badge/Scikit--learn-A34F00?style=for-the-badge&logo=scikitlearn&logoColor=white" alt="Scikit-learn">
  <img src="https://img.shields.io/badge/Hugging%20Face-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black" alt="Hugging Face">
  <img src="https://img.shields.io/badge/Ollama-111111?style=for-the-badge&logo=ollama&logoColor=white" alt="Ollama">
  <img src="https://img.shields.io/badge/Streamlit-B42318?style=for-the-badge&logo=streamlit&logoColor=white" alt="Streamlit">
</p>

**Models, methods & frameworks**

`Scikit-learn` · `Linear Regression` · `Decision Trees` · `Random Forest` · `KNN` · `SVM` · `Gradient Boosting` · `Model Evaluation` · `Feature Engineering` · `NLP` · `RAG` · `Embeddings` · `Sentence Transformers` · `Semantic Search` · `Ollama` · `Phi-3 Mini` · `Tesseract OCR` · `SLMs`

---

### ☁️ Cloud & Development Tools

<p>
  <img src="https://img.shields.io/badge/AWS-232F3E?style=for-the-badge&logo=amazonaws&logoColor=FF9900" alt="AWS">
  <img src="https://img.shields.io/badge/Lambda-C45A00?style=for-the-badge&logo=awslambda&logoColor=white" alt="AWS Lambda">
  <img src="https://img.shields.io/badge/Amazon%20S3-28723F?style=for-the-badge&logo=amazons3&logoColor=white" alt="Amazon S3">
  <img src="https://img.shields.io/badge/Amazon%20EC2-A34400?style=for-the-badge&logo=amazonec2&logoColor=white" alt="Amazon EC2">
  <img src="https://img.shields.io/badge/EventBridge-A34400?style=for-the-badge&logo=amazonaws&logoColor=white" alt="EventBridge">
  <img src="https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white" alt="Git">
  <img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub">
  <img src="https://img.shields.io/badge/VS%20Code-007ACC?style=for-the-badge&logo=visualstudiocode&logoColor=white" alt="VS Code">
  <img src="https://img.shields.io/badge/Jupyter-A34400?style=for-the-badge&logo=jupyter&logoColor=white" alt="Jupyter">
  <img src="https://img.shields.io/badge/Linux%20CLI-FCC624?style=for-the-badge&logo=linux&logoColor=black" alt="Linux CLI">
</p>

**Cloud services, APIs & development tools**

`AWS Lambda` · `Amazon S3` · `EventBridge` · `IAM` · `EC2` · `Boto3` · `REST APIs` · `JSON` · `Git` · `GitHub` · `VS Code` · `Jupyter` · `Streamlit` · `Linux CLI` · `SSH`

---

## 🧪 INTERNSHIPS

<table>
  <tr>
    <td width="170" align="center" valign="middle">
      <img src="images/credentials/ibm-skillsbuild.png" alt="IBM SkillsBuild logo" width="150">
    </td>
    <td valign="top">
      <h3>AI &amp; Machine Learning Intern</h3>
      <strong>IBM SkillsBuild / AICTE — Edunet Foundation</strong><br>
      <em>June – July 2025 · 6-week internship</em>
      <ul>
        <li>Completed training in Artificial Intelligence and Machine Learning.</li>
        <li>Developed an Employee Salary Prediction capstone project.</li>
        <li>Compared Linear Regression, Decision Tree and Random Forest models.</li>
        <li>Deployed the selected model using Streamlit.</li>
      </ul>
      <a href="https://drive.google.com/file/d/1qwCvZhX_-6NbwMuPIn_waPP017ZDeYGc/view?usp=sharing">↗ View Internship Certificate</a>
    </td>
  </tr>
</table>

---

<table>
  <tr>
    <td width="170" align="center" valign="middle">
      <img src="images/credentials/tamizhan-skills.png" alt="Tamizhan Skills logo" width="150">
    </td>
    <td valign="top">
      <h3>Data Science &amp; Analytics Intern</h3>
      <strong>AICTE RISE — Tamizhan Skills</strong><br>
      <em>June – July 2025 · Internship ID: TS-RISE-DSA-2967</em>
      <ul>
        <li>Worked on data preprocessing and exploratory data analysis.</li>
        <li>Practised Python for data science and data visualisation through the internship programme.</li>
      </ul>
      <a href="https://drive.google.com/file/d/1vxxQgRjqPIlrd_sSS2pFlzMEHThcYWCP/view?usp=drive_link">↗ View Internship Certificate</a>
    </td>
  </tr>
</table>

---

## 🏅 CERTIFICATIONS

<table>
  <tr>
    <td width="150" align="center" valign="middle">
      <img src="images/credentials/credo-systemz.png" alt="Credo Systemz logo" width="150">
    </td>
    <td valign="middle">
      <h3>Data Science with GenAI</h3>
      <strong>Credo Systemz · 2025</strong><br><br>
      <a href="https://drive.google.com/file/d/1TTQ2poS9Kcc59c2vWnXV7EgQ1FAYjj3U/view">↗ View Certificate</a>
    </td>
  </tr>
</table>

---

<table>
  <tr>
    <td width="150" align="center" valign="middle">
      <img src="images/credentials/iitm-pravartak.png" alt="IITM Pravartak logo" width="132">
    </td>
    <td valign="middle">
      <h3>AI &amp; ML using Python</h3>
      <strong>IITM Pravartak Technologies Foundation · 2025</strong><br><br>
      <a href="https://drive.google.com/file/d/12b5vt1g51g7S0cYVCsHcDar_1z00Mu2z/view">↗ View Certificate</a>
    </td>
  </tr>
</table>

---

<table>
  <tr>
    <td width="150" align="center" valign="middle">
      <img src="images/credentials/isro-iirs.png" alt="ISRO logo" width="104">
    </td>
    <td valign="middle">
      <h3>Remote Sensing Data Analytics for Crop Production Forecasting</h3>
      <strong>ISRO — Indian Institute of Remote Sensing · 2025</strong><br><br>
      <a href="https://drive.google.com/file/d/1L3YccnmP9vMBCe3c74qbLJLHzhNUk45Z/view">↗ View Certificate</a>
    </td>
  </tr>
</table>

---

## 🎓 EDUCATION

**M.Sc. Physics**  
The New College, Chennai

**B.Sc. Physics**  
St. Joseph's College of Arts and Science, Cuddalore

---

## 📫 CONNECT WITH ME

I'm interested in **Data Analyst and Business Intelligence opportunities** where I can bring together data analysis, reporting and problem-solving to tackle real-world business questions.

🤝 **Open to new opportunities and collaborations.**

<p align="center">
  <a href="https://shahid-clouds.github.io/"><img src="https://img.shields.io/badge/PORTFOLIO-VISIT%20WEBSITE-1677B8?style=for-the-badge&labelColor=35465C&logo=googlechrome&logoColor=white" alt="Portfolio — Visit Website"></a>
  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
  <a href="https://linkedin.com/in/shahidsiraj"><img src="https://img.shields.io/badge/LINKEDIN-CONNECT-087F8C?style=for-the-badge&labelColor=14534C&logo=linkedin&logoColor=white" alt="LinkedIn — Connect"></a>
  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
  <a href="https://github.com/Shahid-clouds"><img src="https://img.shields.io/badge/GITHUB-PROFILE-6554A4?style=for-the-badge&labelColor=42405A&logo=github&logoColor=white" alt="GitHub — Profile"></a>
  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
  <a href="mailto:shahidsiraj06@gmail.com"><img src="https://img.shields.io/badge/EMAIL-CONTACT-B94E5A?style=for-the-badge&labelColor=70434B&logo=gmail&logoColor=white" alt="Email — Contact"></a>
</p>

---

*Thanks for visiting my profile!*
