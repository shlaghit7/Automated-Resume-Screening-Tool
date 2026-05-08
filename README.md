# Automated-Resume-Screening-Tool
AI-powered Resume Screening Tool built using Python, NLP, TF-IDF, Cosine Similarity, and Streamlit for automated candidate ranking, skill extraction, and HR analytics dashboard.
# Automated Resume Screening Tool

An AI-powered Resume Screening Tool built using Python, NLP, TF-IDF, Cosine Similarity, and Streamlit.

This project automatically analyzes resumes, extracts skills, compares resumes with job descriptions, ranks candidates based on similarity scores, and generates shortlist reports through an interactive dashboard.

---

# Project Overview

Recruiters often receive hundreds of resumes for a single job opening. Manually screening resumes is time-consuming and inefficient.

This project simulates an Applicant Tracking System (ATS) used by companies to automate resume screening and candidate shortlisting.

The system:
- Reads resumes in PDF/DOCX format
- Extracts text and skills
- Matches resumes with a job description
- Calculates similarity scores
- Ranks candidates
- Generates downloadable reports

---

# Features

- Resume PDF Parsing
- Resume DOCX Parsing
- Skill Extraction
- TF-IDF Vectorization
- Cosine Similarity Matching
- Resume Ranking System
- Candidate Shortlisting
- CSV Report Generation
- Interactive Streamlit Dashboard
- Resume Score Visualization Charts

---

# Tech Stack

| Technology | Purpose |
|---|---|
| Python | Core Programming |
| Pandas | Data Handling |
| Scikit-learn | TF-IDF & Cosine Similarity |
| pdfplumber | PDF Resume Extraction |
| python-docx | DOCX Resume Extraction |
| Streamlit | Dashboard UI |
| Matplotlib | Charts & Visualization |

---

# Project Architecture

```text
Recruiter Input
     │
     ▼
Resume Upload + Job Description
     │
     ▼
Text Extraction (PDF/DOCX)
     │
     ▼
Text Cleaning & Skill Extraction
     │
     ▼
TF-IDF Vectorization
     │
     ▼
Cosine Similarity Calculation
     │
     ▼
Resume Scoring & Ranking
     │
     ▼
Shortlisting + CSV Report
     │
     ▼
Streamlit Dashboard
```

---

# Project Structure

```text
Automated-Resume-Screening-Tool/
│
├── resumes/
│   ├── resume1.pdf
│   ├── resume2.docx
│   └── resume3.pdf
│
├── outputs/
│   └── ranking_report.csv
│
├── images/
│   ├── dashboard.png-<img width="1920" height="1080" alt="resume tracking dashboard image" src="https://github.com/user-attachments/assets/e7363d0b-eb3b-4950-a412-b39623d413d8" />

│   ├── ranking_table.png
│   ├── chart.png
│   ├── csv_download.png
│   └── vscode_structure.png
│
├── app.py
├── skills.py
├── requirements.txt
├── README.md
└── .gitignore
```

---

# Installation

## Clone Repository

```bash
git clone https://github.com/yourusername/automated-resume-screening-tool.git
```

## Move into Project Folder

```bash
cd automated-resume-screening-tool
```

## Install Dependencies

```bash
pip install -r requirements.txt
```

---

# Run the Project

```bash
streamlit run app.py
```

---

# Dashboard Features

## Main Dashboard
- Job description input
- Resume processing
- Interactive UI

## Resume Ranking Table
- Candidate scores
- Skill matching
- Shortlist status

## Resume Score Chart
- Visual comparison of candidates

## CSV Report Download
- Download ranked candidate report

---

# Sample Output

| Resume | Score | Skills | Status |
|---|---|---|---|
| resume1.pdf | 82.45 | python, sql, pandas | Shortlisted |
| resume2.docx | 71.20 | excel, power bi | Shortlisted |
| resume3.pdf | 22.90 | excel | Rejected |

---

# Dashboard Screenshots

## Main Dashboard-<img width="1536" height="1024" alt="Automated Resume tracking tool dashboard" src="https://github.com/user-attachments/assets/428202cb-1504-44f9-85aa-e275595b12e8" />


resume ranking Table](images/ranking_table.png)<img width="1920" height="1080" alt="resume ranking table image" src="https://github.com/user-attachments/assets/96d89252-20c2-45e3-b34d-9b93bf7d92b3" />


---

## Resume Score Chart

![Chart]<img width="1920" height="1080" alt="Screenshot (105)" src="https://github.com/user-attachments/assets/e377c3f6-8bcd-4b89-b017-3f6c664953bb" />




---

## CSV Report Download

![CSV Download](images/csv_download.png)

---

## VS Code Project Structure

![VS Code](images/vscode_structure.png)

---

# Learning Outcomes

This project helped in understanding:

- NLP Basics
- TF-IDF Vectorization
- Cosine Similarity
- Resume Parsing
- Data Processing
- Dashboard Development
- Streamlit Applications
- Data Visualization
- HR Tech Workflows
- Automation Concepts

---

# Industry Relevance

Automated Resume Screening Systems are widely used in:
- HR Tech Companies
- Applicant Tracking Systems (ATS)
- Recruitment Platforms
- Talent Acquisition Teams
- Enterprise Hiring Systems

This project demonstrates how AI and NLP can automate recruitment workflows and improve candidate shortlisting efficiency.

---

# Future Improvements

- FastAPI Backend
- AI Embeddings
- BERT-Based Resume Matching
- Recruiter Authentication
- Resume Upload Portal
- Candidate Search Engine
- SQLite Database Integration
- Docker Deployment
- Cloud Hosting

---

# Interview Explanation

## Explain Your Project

> I developed an AI-powered Resume Screening Tool using Python, NLP, TF-IDF, and Streamlit. The system extracts resume data from PDF/DOCX files, compares resumes with job descriptions using cosine similarity, ranks candidates based on matching scores, and generates shortlist reports through an interactive dashboard.

---

# Author

## SHLAGHIT AGARWAL

Python | NLP | Data Analytics | HR Tech | Machine Learning

---

# License

This project is created for educational and portfolio purposes.
