AI Resume Screening System
📌 Project Overview

The AI Resume Screening System is an AI-powered application that automates the initial resume screening process for recruiters and HR teams.

The system analyzes uploaded resumes, extracts important candidate information, identifies skills, and compares candidate profiles with a given job description.

It helps recruiters save time, reduce manual work, and identify suitable candidates more efficiently.

🎯 Objectives
Automate the resume screening process.
Extract candidate information from resumes.
Identify technical and soft skills.
Match candidate skills with job requirements.
Generate AI-powered candidate summaries.
Rank candidates based on job relevance for human review.
✨ Key Features
Resume Upload
Upload resumes in PDF or DOCX format.
Support multiple resume uploads.
Information Extraction
Extract candidate name.
Extract email address and phone number.
Identify educational qualifications.
Extract work experience.
Identify technical skills.
Job Description Analysis
Accept job descriptions from recruiters.
Extract required skills and qualifications.
Identify important job requirements.
AI Resume Matching
Compare resumes with job descriptions.
Identify matching and missing skills.
Generate candidate suitability summaries.
Calculate a relevance score.
Candidate Ranking
Display candidates based on job relevance.
Show extracted information.
Allow recruiters to review candidate profiles.
Report Generation
Generate candidate screening reports.
Display candidate skills and experience.
Provide matching insights.
🛠️ Technology Stack

The following technologies can be used:

Technology	Purpose
Python	Backend development
Streamlit	User interface
NLP	Resume text processing
Large Language Model API	AI-based analysis
PyPDF2 / pdfplumber	PDF text extraction
python-docx	DOCX processing
Pandas	Data processing
Scikit-learn	Similarity scoring
⚙️ Project Workflow
Recruiter uploads candidate resumes.
Recruiter enters the job description.
System extracts text from uploaded resumes.
AI identifies candidate information and skills.
System analyzes the job requirements.
Resume content is compared with the job description.
System generates relevance scores and summaries.
Recruiter reviews the results and makes the final decision.
📂 Project Structure
text
AI-Resume-Screening/
│
├── app.py
├── requirements.txt
├── README.md
├── .env.example
│
├── uploads/
│
├── modules/
│   ├── resume_parser.py
│   ├── text_extractor.py
│   ├── skill_extractor.py
│   ├── job_analyzer.py
│   └── resume_matcher.py
│
├── utils/
│   ├── ai_helper.py
│   └── report_generator.py
│
└── reports/

🚀 Installation and Setup
1. Clone the Repository
bash
git clone <your-repository-url>

2. Navigate to the Project Folder
bash
cd AI-Resume-Screening

3. Create a Virtual Environment
bash
python -m venv venv


Activate it:

Windows:

bash
venv\Scripts\activate


Linux / macOS:

bash
source venv/bin/activate

4. Install Dependencies
bash
pip install -r requirements.txt

5. Configure Environment Variables

Create a .env file and add your AI API key:

env
AI_API_KEY=your_api_key_here


Never upload your actual API key to GitHub.

6. Run the Application
bash
streamlit run app.py

📊 Expected Output

The application should display:

Candidate name
Email address
Contact information
Education details
Work experience
Extracted skills
Matching skills
Missing required skills
Job relevance score
AI-generated candidate summary
📋 Project Requirements

The completed project must:

Accept PDF and DOCX resumes.
Accept a job description.
Extract candidate information accurately.
Identify relevant skills.
Compare resumes against job requirements.
Generate candidate summaries.
Display candidate matching scores.
Provide a simple and user-friendly interface.
📦 Deliverables

The development team must submit:

Complete source code.
README.md documentation.
requirements.txt file.
Working application.
Screenshots of the application.
Sample resumes for testing.
Project demonstration video.
⚠️ Important Note

The AI-generated matching score is only an initial screening aid. It should not be treated as a measure of a candidate's overall ability or suitability.

The system must not rank or reject candidates based on protected characteristics or unrelated personal information. Recruiters must review applications and make final hiring decisions.

Candidate resumes contain personal information. Store them securely, restrict access, and delete them according to the organisation's retention policy.

🔮 Future Enhancements
Integration with HR management systems.
Automated interview scheduling.
Candidate database management.
Recruiter dashboard and analytics.
Multi-language resume support.
Automated email notifications.
👨‍💻 Project Information

Project Name: AI Resume Screening System

Category: AI & Automation

Project Type: Mini Project

Domain: Human Resource Management (HR)

Status: In Development

Built to simplify and automate the recruitment process using Artificial Intelligence.