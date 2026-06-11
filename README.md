# Resume Screening & Ranking System

![Python](https://img.shields.io/badge/Python-3.10-1a4d3e?style=flat-square&logo=python&logoColor=white)
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-1.3-2a6d5e?style=flat-square&logo=scikit-learn&logoColor=white)
![NLP](https://img.shields.io/badge/NLP-TF--IDF-d4a574?style=flat-square)
![Status](https://img.shields.io/badge/Status-Complete-27ae60?style=flat-square)

> Machine Learning Internship - Future Interns | Task 3
> An NLP-based resume screening system that ranks candidates against a job description and identifies skill gaps automatically.

---

## Business Problem

Recruiters manually screen hundreds of resumes per role, which is slow and inconsistent. This project builds an automated system that ranks resumes by relevance to a job description and highlights skill gaps for each top candidate.

---

## Dataset

Resume Dataset by Snehaan Bhawal
Source: https://www.kaggle.com/datasets/snehaanbhawal/resume-dataset

2,484 resumes across 24 job categories including Information Technology, Engineering, Finance, Healthcare, and more.

---

## Pipeline

Raw Resumes -> Text Cleaning -> TF-IDF Vectorization -> Cosine Similarity Matching -> Ranking -> Skill Gap Analysis -> Visualization

Steps:
- Clean and normalize resume text
- Vectorize resumes and job description with TF-IDF (1-2 grams)
- Compute cosine similarity between job description and each resume
- Rank all resumes by match score
- Extract skills from a 12-skill taxonomy for top candidates
- Identify matched vs missing skills per candidate

---

## Sample Job Description

A Software Engineer role requiring: Python, Java, SQL, machine learning, data analysis, software development, algorithms, data structures, agile, git, cloud, database.

---

## Results

Top match: Information Technology resume at 31.94% similarity, covering 8 of 12 required skills.

| Category | Avg Match | Best Match | Resume Count |
|---|---|---|---|
| Information Technology | 8.62% | 31.94% | 120 |
| Engineering | 7.88% | 27.33% | 118 |
| Consultant | 5.75% | 25.64% | 115 |
| Automobile | 5.59% | 24.97% | 36 |

- Total resumes screened: 2,484
- Average match score: 4.22%
- Resumes above 20% match: 13
- Resumes above 25% match: 5

---

## Key Insights

1. The system correctly surfaces IT and Engineering resumes as top matches for a Software Engineer role, validating the TF-IDF approach
2. Skill-gap analysis identifies that even the top candidate is missing Python and machine learning, providing actionable interview focus areas
3. Cross-category matches (Consultant, Automobile) demonstrate the value of content-based matching over category filtering alone
4. A real pipeline would shortlist roughly the top 0.5% of resumes for human review, a major reduction in manual screening effort

---

## Interactive Dashboard

The project includes an animated dashboard (resume_dashboard.html) featuring:
- Animated candidate ranking with match score bars
- Click-to-expand skill match breakdown per candidate
- Category-level match analysis across all 24 job categories
- Screening funnel showing total to shortlist reduction

---

## How to Run

pip install pandas numpy scikit-learn jupyter

jupyter notebook Resume_Screening.ipynb

Then open resume_dashboard.html in any browser for the interactive dashboard.

---

## Repository Structure

FUTURE_ML_03/
- Resume_Screening.ipynb   # Main notebook
- resume_dashboard.html    # Animated dashboard
- README.md                # This file
- data/                    # Place Kaggle dataset here

---

## Author

Vritti Chhabra - CS Student, RIT Dubai
Machine Learning Intern at Future Interns
