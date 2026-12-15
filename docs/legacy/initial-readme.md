# Legacy: Initial Repository README

> **Status:** Archived for reference. This is the original `README.md` from the
> repository (commit `50f6cb4`). It describes an early prototype idea
> (single-user Streamlit app). The current specification supersedes it.
> Any conflict between this file and `docs/` is resolved in favour of `docs/`.
> See `docs/02-architecture/architecture-decisions/ADR-0001-technology-stack.md`
> for the decision record about the prototype stack versus the target stack.

---

## Original content (verbatim)

AI Resume Screening System
Project Overview

The AI Resume Screening System is an AI-powered application that automates the initial resume screening process for recruiters and HR teams.

The system analyzes uploaded resumes, extracts important candidate information, identifies skills, and compares candidate profiles with a given job description.

It helps recruiters save time, reduce manual work, and identify suitable candidates more efficiently.

Objectives
- Automate the resume screening process.
- Extract candidate information from resumes.
- Identify technical and soft skills.
- Match candidate skills with job requirements.
- Generate AI-powered candidate summaries.
- Rank candidates based on job relevance for human review.

Key Features
- **Resume Upload:** PDF or DOCX, multiple uploads.
- **Information Extraction:** name, email, phone, education, work experience, technical skills.
- **Job Description Analysis:** accept job descriptions, extract required skills and qualifications.
- **AI Resume Matching:** compare resumes with job descriptions, identify matching and missing skills, generate summaries, calculate a relevance score.
- **Candidate Ranking:** display candidates by job relevance, show extracted information, allow recruiter review.
- **Report Generation:** screening reports, skills and experience display, matching insights.

Technology Stack (original prototype idea)

| Technology | Purpose |
|---|---|
| Python | Backend development |
| Streamlit | User interface |
| NLP | Resume text processing |
| Large Language Model API | AI-based analysis |
| PyPDF2 / pdfplumber | PDF text extraction |
| python-docx | DOCX processing |
| Pandas | Data processing |
| Scikit-learn | Similarity scoring |

Project Workflow (original)
1. Recruiter uploads candidate resumes.
2. Recruiter enters the job description.
3. System extracts text from uploaded resumes.
4. AI identifies candidate information and skills.
5. System analyzes the job requirements.
6. Resume content is compared with the job description.
7. System generates relevance scores and summaries.
8. Recruiter reviews the results and makes the final decision.

Original Project Structure (prototype idea)
```text
AI-Resume-Screening/
├── app.py
├── requirements.txt
├── README.md
├── .env.example
├── uploads/
├── modules/
│   ├── resume_parser.py
│   ├── text_extractor.py
│   ├── skill_extractor.py
│   ├── job_analyzer.py
│   └── resume_matcher.py
├── utils/
│   ├── ai_helper.py
│   └── report_generator.py
└── reports/
```

Original Deliverables Note
- Complete source code, README, requirements.txt, working application, screenshots, sample resumes for testing, demo video.

Original Important Note (still valid)
- The AI-generated matching score is only an initial screening aid.
- Recruiters must review applications and make final hiring decisions.
- The system must not rank or reject candidates based on protected characteristics.
- Candidate resumes contain personal information. Store them securely, restrict access, and delete them per the retention policy.

Original Future Enhancements
- HR management system integration, interview scheduling, candidate database management, recruiter dashboard and analytics, multi-language resume support, automated email notifications.
