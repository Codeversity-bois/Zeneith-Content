# Zenith - Content Repository

## Project Overview

Zenith is an end-to-end intelligent recruitment platform that transforms hiring through semantic candidate matching, automated assessment generation, and multi-stage fraud detection. The system combines FAISS-based vector search with AI-powered evaluation across every stage of the hiring pipeline, automating candidate discovery, verification, and ranking while ensuring assessment integrity through comprehensive proctoring and plagiarism detection. The platform operates through a systematic flow from AI-powered job description parsing, semantic profile matching, two-stage shortlisting, automated assessment generation, proctored evaluations, forensic verification, to final LLM Council decisions that produce explainable rankings with complete audit trails.

---

## Repositories

### [JD Parser & Semantic Search Service](#) : [https://github.com/Codeversity-bois/JD_parser]

This service handles job description parsing and candidate matching using FAISS-based semantic search. It extracts structured information from job descriptions using OpenRouter's GPT-4o-mini, generates embeddings for jobs and candidates, performs two-stage shortlisting (FAISS semantic matching followed by LLM evaluation), and stores all data in MongoDB. The system evaluates jobs against all candidates, eliminates the bottom 60%, and uses LLM to evaluate the remaining 40% to produce final recommendations for the OA round. It maintains separate collections for jobs (with skills, experience, education, responsibilities, benefits) and candidates (with profiles, skills, experience, projects, education).

---

### [Question-Answer Generation Service](#) : [https://github.com/Codeversity-bois/QA_generation]

This service generates coding questions with guaranteed working solutions using a retry-based orchestration system. It uses OpenRouter's GPT-4o-mini to generate DSA questions across easy, medium, and hard difficulties, automatically solves questions in sandboxed Docker containers (Python 3.11 with 256MB RAM and 10s timeout), validates solutions through test execution and LLM verification, and implements retry logic (max 3 question attempts, max 2 solver attempts per question). Only successfully validated questions with working solutions are stored in MongoDB. The system ensures 100% solution guarantee through rigorous validation before persisting questions.

---

### [Code Plagiarism Checker](#) : [https://github.com/Codeversity-bois/plagarism_check]

This service detects code plagiarism by comparing submissions against GitHub repositories while excluding user-owned repos. It fetches all repositories owned by or contributed to by the user via PyGithub, searches GitHub Code Search API for similar code patterns, calculates similarity scores using SequenceMatcher (line-by-line and normalized text comparison), and categorizes matches as high (≥80% similarity), medium (50-80% similarity), or low (<50% similarity). The system performs code normalization (removing comments and whitespace), provides detailed match reports with file paths and repository URLs, and stores all plagiarism check results in MongoDB for audit trails.

---

### [Neural Graph & Comparison System](#) : [https://github.com/Codeversity-bois/Candiate_neural_graph]

This service provides 3D skill graph visualization and AI-powered candidate comparison. It builds interactive 3D neural network visualizations of candidate skills using Three.js with force-directed layouts, color-coded categories (Frontend, Backend, Database, DevOps, Mobile, AI/ML), and node sizing based on proficiency levels. The Smart Comparison Matrix allows drag-and-drop comparison of 2-5 candidates with AI-generated trade-off analysis using GPT-4o-mini, providing strengths/weaknesses per candidate, unique advantages, team fit scores, and diversity impact assessments. Additional features include team gap analysis (identifying critical skill gaps, redundancies, and complementarity scores), graph analytics (centrality analysis, bridge detection, learning path generation), and team overlay (merging graphs into unified team view with impact prediction).

---

### [Hiring Management Service](#) : [https://github.com/Codeversity-bois/application_servicesss]

This Node.js/Express service handles core hiring workflow management and orchestration. It manages job postings, candidate applications, interview scheduling, and assessment delivery. The service integrates with MongoDB for data persistence, uses Redis for caching and session management, implements Socket.io for real-time notifications, and uses Bull queues with IORedis for background job processing. It provides RESTful APIs for recruiter and candidate operations, handles authentication with JWT tokens, and coordinates with other microservices for end-to-end recruitment workflows.

---

### [LLM Council](#) : [https://github.com/Codeversity-bois/application_servicesss](https://github.com/Codeversity-bois/llm-council)

This is a LLM council , which uses all the data accumulated from the candidate from given the apitude , coding and interview rounds on the platform , on which the council of LLMS debates , in which each LLM provides candidates rating according to their domain of expertise , which then an overseer LLM compiles into a single report and then ranks the candidates on basis of the council's verdict
---

### [Sandbox & Experimentation Service](#): [https://github.com/Codeversity-bois/sandbox]

This service provides a controlled Python-based sandbox environment for experimentation, validation, and prototyping of AI logic used across the platform. It is used to test parsing strategies, scoring logic, and model outputs in isolation before integration into production services, ensuring reliability and safety of AI-driven workflows.
---

### [Zenith Frontend](#): [https://github.com/Codeversity-bois/Zenith_frontend]

This repository contains the frontend of the Zenith platform, responsible for all recruiter and candidate interactions. It provides interfaces for job creation, application submission, assessment access, and result visualization. The frontend communicates with backend microservices through REST APIs, manages user flows across hiring stages, and presents AI-driven insights in a clear and intuitive manner.
---

### [AI Interviewer Service](#): [https://github.com/Codeversity-bois/AI-interviewer]
This service powers real-time, AI-driven technical and behavioral interviews on the Zenith platform. It orchestrates live interview sessions by combining speech-to-text processing, conversational intelligence, answer verification, and behavioral monitoring. The system manages interview flow through a centralized interview manager, evaluates candidate responses using LLM-based reasoning and verification pipelines, generates structured feedback reports, and supports proctoring features such as eye movement monitoring and interaction tracking. It integrates resume-aware questioning via RAG pipelines, provides real-time frontend interaction for candidates, and persists interview data, transcripts, evaluations, and feedback in a centralized database to ensure explainable, auditable interview outcomes.
---

## Technology Stack

- **Backend**: Python (FastAPI), Node.js (Express)
- **AI/ML**: OpenRouter (GPT-4o-mini), FAISS, Sentence Transformers
- **Databases**: MongoDB, Redis
- **Code Execution**: Docker (sandboxed containers)
- **APIs**: PyGithub, GitHub Code Search
- **Visualization**: Three.js (3D graphs)
- **Job Processing**: Bull queues with IORedis
- **Real-time**: Socket.io

---

## Getting Started

Each repository contains its own README with specific setup instructions. Generally:

1. Install dependencies (`pip install -r requirements.txt` or `npm install`)
2. Configure environment variables in `.env` files
3. Ensure MongoDB connection is available
4. Start the service (FastAPI: `uvicorn app:app`, Node.js: `npm start`)
5. Access API documentation at `/docs` (FastAPI) or respective port

---
